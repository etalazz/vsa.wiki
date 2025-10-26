### VSA (Vector–Scalar Accumulator) Project Wiki

Welcome! This wiki explains what this project is, why it exists, how it works, how to run and test it, and how to extend it. It’s written to be practical and easy to follow.

---

### What this project solves (in plain English)
- Many systems update counters constantly (rate limits, quotas, likes, inventory, etc.). Writing every change to a database or cache becomes expensive and slow.
- The VSA pattern makes per-request decisions in memory at nanosecond speed and writes to storage only in batches, reducing writes by ~95–99% while keeping totals correct.
- This repo includes:
  - A tiny, thread-safe VSA library (`vsa.go` root package `vsa`)
  - A demo rate limiter service using VSA (`internal/ratelimiter/*` and `cmd/ratelimiter-api`)
  - Tests, benchmarks, telemetry (Prometheus) and a script to see the behavior live

---

### Core idea (the VSA data structure)
- Two numbers per key:
  - `scalar` (S): durable, stable total (e.g., allowed budget)
  - `vector` (V): volatile, in-memory net deltas (uncommitted usage)
- Availability formula: `Available = S - |V|` (O(1) read from in-memory atomics)
- Write rule: Persist only when `|V| >= threshold` (or on shutdown/max-age), then move the committed net from `vector → scalar` while preserving availability.
- Atomic fairness: `TryConsume(n)` atomically checks and consumes budget to prevent the “last token” race under concurrency. `TryRefund(n)` atomically gives budget back when possible.
- Implementation notes (what’s inside):
  - Striped atomics to reduce hot-key contention.
  - `Commit(committedVector)` adjusts `scalar` and an internal `committedOffset` so that `Available` is invariant across commits.

---

### Architecture overview
- `vsa` — the VSA engine (`vsa.go`)
  - `New(initialScalar)`: create a new instance
  - `Update(value)`: add to in-memory vector (fast, lock-free on hot path)
  - `Available()`: compute `S - |V|`
  - `State()`: returns `(scalar, vector)` for diagnostics/commits
  - `CheckCommit(threshold)`: ask if vector reached threshold
  - `Commit(committedVector)`: apply post-persist correction (preserves availability)
  - `TryConsume(n)`: atomically check-and-consume budget
  - `TryRefund(n)`: atomically refund previously consumed budget when possible

- `internal/ratelimiter/core`
  - `Store`: holds per-key VSAs and updates `lastAccessed` atomically; maintains a simple `armed` state for commit hysteresis
  - `Worker`: background loops
    - `commitLoop`: every interval, persist keys whose `|vector| >= commit_threshold`; supports low-watermark hysteresis (`commit_low_watermark`) and idle freshness flush (`commit_max_age`)
    - `runFinalFlush`: on shutdown, persist any non-zero vectors (flush remainders)
    - `evictionLoop`: periodically evicts stale keys and commits their last vector first
  - `Persister`: interface to a persistence layer; `mockPersister` prints to console and emits a single end-of-process summary with write-reduction metrics
  - `metrics.go`: lightweight atomic counters for attempts/admissions/refunds and a registry to print configured thresholds in the final summary

- `internal/ratelimiter/api`
  - HTTP server exposing:
    - `GET /check?api_key=<key>` — gate using `TryConsume(1)` and return headers
    - `POST/GET /release?api_key=<key>` — best-effort refund `1` unit (`204 No Content`)
    - `GET /metrics` — Prometheus endpoint on the same server for E2E/ops

- `internal/ratelimiter/telemetry/churn`
  - Optional, opt-in Prometheus metrics and a lightweight churn estimator
  - Can start a dedicated `/metrics` endpoint on a separate port if configured
  - KPIs: write-reduction ratio, churn ratio, rows per batch, commit errors

- `cmd/ratelimiter-api` — runnable demo
  - Wires `Store + Worker + Persister + API + Telemetry`
  - Configurable via flags; sensible demo defaults

- `scripts/test_ratelimiter.sh`
  - Bash script that drives the `/check` endpoint to demonstrate batching and final flush

---

### API: how to use the demo server
- Endpoints:
  - `GET /check?api_key=<your-key>`
    - Success (200): admits the request, headers include:
      - `X-RateLimit-Limit`: the configured limit (e.g., `1000`)
      - `X-RateLimit-Remaining`: remaining tokens after this request
      - `X-RateLimit-Status`: `OK`
    - Deny (429): when no tokens remain for the key
      - `X-RateLimit-Status`: `Exceeded`
      - `Retry-After`: `60` (demo value)
  - `POST/GET /release?api_key=<your-key>`
    - Attempts to refund `1` unit if there is something to refund
    - Returns `204 No Content` on success or no-op; `400` if `api_key` missing
  - `GET /metrics`
    - Prometheus metrics on the same HTTP server for quick scraping

Example:
```bash
curl -i "http://localhost:8080/check?api_key=alice-key"
```

Refund:
```bash
curl -i "http://localhost:8080/release?api_key=alice-key"
```

---

### Running the demo
- Prerequisites: Go 1.24+
- Start server:
```bash
go run ./cmd/ratelimiter-api/main.go
```
- Drive traffic using the script (Git Bash/WSL/macOS/Linux):
```bash
./scripts/test_ratelimiter.sh
```
- What you’ll see on the server during runtime:
  - Periodic batched commits near the threshold (50/51), e.g.:
    ```
    [2025-10-17T12:00:01-06:00] Persisting batch of 1 commits...
      - KEY: alice-key            VECTOR: 50
    ```
  - A one-time “Vector note” line explaining `VECTOR` on first batch by the mock persister.
  - On shutdown (Ctrl+C), final flush for any sub-threshold remainders, e.g.:
    ```
    Shutting down server...
    Stopping background worker...
    [2025-10-17T18:23:22-06:00] Persisting batch of 2 commits...
      - KEY: alice-key            VECTOR: 43
      - KEY: bob-key              VECTOR: 1
    [2025-10-17T18:23:22-06:00] Final persistence metrics
    --------------------------------------------
    ... write-reduction summary and thresholds ...
    Server gracefully stopped.
    ```
    Note: `bob-key` appears at shutdown if it never reached the commit threshold during runtime.

PowerShell manual loop (Windows alternative):
```powershell
1..1000 | ForEach-Object { Invoke-WebRequest -UseBasicParsing "http://localhost:8080/check?api_key=alice-key" | Out-Null }
```

---

### How it prevents false positives and ensures fairness
- No remote lookups on the hot path: decisions are made from exact, per-key, in-memory state.
- Atomic consume: `TryConsume(1)` ensures the final token cannot be double-consumed by concurrent requests.
- Commit invariance: `Commit(V)` changes `scalar` and the effective in-memory vector together so `Available` stays the same; batch boundaries never cause spurious denies.
- Per-key isolation: one user’s traffic does not affect another’s availability.

---

### Background worker behavior
- Commit loop (`commit_interval`, `commit_threshold`, `commit_low_watermark`, `commit_max_age`):
  - High watermark: finds keys with `|vector| >= commit_threshold`, persists them in one batch, then calls `VSA.Commit` for each.
  - Low watermark (hysteresis): after a threshold-based commit, the key must fall below `commit_low_watermark` to be re-armed, avoiding flap when traffic hovers around the threshold (set to `0` to disable).
  - Max-age freshness: if a key has a non-zero remainder and hasn’t changed for `commit_max_age`, it is persisted even if below the high watermark (set to `0` to disable).
- Final flush (`Stop()`):
  - On shutdown, persists any non-zero vectors (including sub-threshold remainders) and waits for completion.
- Eviction loop (`eviction_age`, `eviction_interval`):
  - For stale keys, does a final commit if needed, then removes the key from memory.

---

### File layout (what lives where)
- `vsa.go` — VSA core (thread-safe; `New`, `Update`, `Available`, `State`, `CheckCommit`, `Commit`, `TryConsume`, `TryRefund`)
- `internal/ratelimiter/core/store.go` — per-key VSA store with atomic `lastAccessed` and commit hysteresis `armed`
- `internal/ratelimiter/core/worker.go` — background commit/evict loops, final flush, hysteresis, max-age
- `internal/ratelimiter/core/persistence.go` — `Persister` interface + `mockPersister` with final summary
- `internal/ratelimiter/core/metrics.go` — atomic counters and threshold registry for end-of-process summary
- `internal/ratelimiter/api/server.go` — `/check`, `/release`, and `/metrics` handlers
- `internal/ratelimiter/telemetry/churn/*` — optional Prometheus KPIs and a standalone `/metrics` endpoint when enabled
- `cmd/ratelimiter-api/main.go` — wiring, config flags/defaults, graceful shutdown, telemetry setup
- `scripts/test_ratelimiter.sh` — end-to-end demo script
- `.github/workflows/ci.yml` — CI pipeline (build, test, race detector)
- `benchmarks/*` — microbenchmarks and harness

---

### Configuration and tuning (demo defaults)
Flags (from `cmd/ratelimiter-api/main.go`):
- `-rate_limit` (per key): default `1000` (initial scalar S for new keys)
- `-commit_threshold`: default `50` (high watermark)
- `-commit_low_watermark`: default `0` (disable hysteresis unless set)
- `-commit_interval`: default `100ms`
- `-commit_max_age`: default `0` (disabled unless set)
- `-eviction_age`: default `1h`
- `-eviction_interval`: default `10m`
- `-http_addr`: default `:8080`
- Telemetry (opt-in):
  - `-churn_metrics`: default `false` (enable in-process churn KPIs)
  - `-metrics_addr`: default empty (if non-empty, start a separate Prometheus `/metrics` server on that address)
  - `-churn_sample`: default `1.0` (deterministic per-key sampling 0..1)
  - `-churn_log_interval`: default `15s` (0 disables periodic logs)
  - `-churn_top_n`: default `50`
  - `-churn_key_hash_len`: default `8`

Tuning guidance:
- Lower `commit_threshold` or `commit_interval` or set `commit_max_age` to reduce unpersisted risk (more writes).
- Raise them to maximize I/O reduction (more in-memory buffering).
- Use `commit_low_watermark` to avoid rapid on/off commits around the threshold.
- `eviction_age` governs memory footprint and how quickly idle keys are finalized.
- Telemetry can quantify write reduction and churn under realistic load.

---

### Persistence: making it production-grade
- The demo uses a `mockPersister` that prints to the console and a final yellow summary with write-reduction metrics and configured thresholds.
- For a real deployment, implement `Persister` with:
  - Postgres (UPSERT): batch `INSERT ... ON CONFLICT DO UPDATE` of `(key, vector)`
  - Redis: Lua script with `HINCRBY` in a single batch
  - Kafka: emit `Commit` events for audit/materialization
- Best practices:
  - Make commits idempotent (include a batch ID or use additive upserts)
  - Add retries with jittered backoff and metrics
  - Emit metrics for commit errors and batch sizes (see telemetry section)

---

### Telemetry and metrics
- The API server exposes `GET /metrics` for Prometheus by default (on the same port as the API).
- The optional `churn` module can also start a separate `/metrics` endpoint if `-metrics_addr` is set.
- Prometheus metrics (no unbounded labels):
  - `vsa_naive_writes_total` — admitted requests (baseline naive writes)
  - `vsa_commits_rows_total` — total rows (keys) written across batches
  - `vsa_rows_per_batch` — histogram of rows per batch
  - `vsa_write_reduction_ratio` — estimated `(1 - commits/naive)` over a rolling window
  - `vsa_churn_ratio` — `sum(abs updates) / |sum(net commits)|` over a rolling window
  - `vsa_keys_tracked` — keys tracked by in-process churn aggregator
  - `vsa_commit_errors_total` — commit batch errors
- The mock persister also prints a one-time end-of-process summary with write reduction and configured thresholds.

---

### Multi-node (global limits) — recommended path
- Use token leasing against a central remaining budget:
  - Each node leases `N` tokens atomically from Redis/DB with a TTL and serves locally from VSA.
  - When local `Available()` is low, lease more.
  - Unused leases expire or are returned on shutdown.
- Benefits: strict global limits without per-request network hops; preserves the zero-hop hot path.

---

### Benchmarks (what to expect)
- Microbenchmarks provided in `benchmarks/vsa_benchmark_test.go` and harness docs under `benchmarks/harness/`:
  - `VSA.Update`/`TryConsume`: tens of nanoseconds (near `atomic.AddInt64`) depending on contention and CPU
  - The real win is I/O reduction: ~98% fewer writes at threshold `50` under bursty load.
- Run:
```bash
go test -bench=. ./benchmarks -benchmem
```

---

### Testing and CI
- Run all tests:
```bash
go test ./... -v
```
- Race detector:
```bash
go test -race ./... -v
```
- CI runs the same steps on push/PR (`.github/workflows/ci.yml`).

---

### Troubleshooting
- “I don’t see `bob-key` in logs during the script run.”
  - Expected. Bob’s single request doesn’t meet the threshold. It will appear on shutdown in the final flush.
- “Why sometimes `VECTOR: 51` instead of `50`?”
  - Normal under concurrency; a couple of requests can arrive while the worker is committing. Threshold is a minimum, not an exact batch size.
- “Data loss?”
  - Graceful shutdown flushes all remainders. In a crash, worst-case unpersisted per key is `commit_threshold` (or less). For zero-loss requirements, pair the VSA with a write-ahead (Kafka/Redis Streams) or lower the threshold.
- “I need to undo a request that already passed.”
  - Call `/release?api_key=<key>`; `TryRefund(1)` is best-effort and safe.
- “Metrics endpoint?”
  - The API exposes `/metrics`. If you set `-metrics_addr`, a second Prometheus endpoint will run on that address too (from the `churn` module).

---

### Security and headers
- This demo identifies callers via `api_key` query param. In production, use Authorization headers/JWT and HTTPS.
- Response headers:
  - `X-RateLimit-Limit`, `X-RateLimit-Remaining`, `X-RateLimit-Status` (and `Retry-After` on 429)

---

### Limitations (and how to address them)
- Not for non-commutative operations (only additive/subtractive deltas)
- Crash before flush can lose up to `commit_threshold` per key (mitigate via interval, threshold, or write-ahead)
- Single-node by default (add leasing for strict multi-node global limits)

---

### Contributing & license
- Contributions welcome! See `CONTRIBUTING.md` for setup, testing, and PR guidelines.
- License: Apache-2.0 (`LICENSE`).

---

### Quick reference snippets
- Server start:
```bash
go run ./cmd/ratelimiter-api/main.go
```
- Start with custom thresholds and telemetry:
```bash
go run ./cmd/ratelimiter-api/main.go \
  -rate_limit=1000 \
  -commit_threshold=50 \
  -commit_low_watermark=25 \
  -commit_interval=100ms \
  -commit_max_age=2s \
  -eviction_age=1h \
  -eviction_interval=10m \
  -http_addr=":8080" \
  -churn_metrics=true \
  -metrics_addr=":9090" \
  -churn_sample=1.0 \
  -churn_log_interval=30s \
  -churn_top_n=50 \
  -churn_key_hash_len=8
```
- Check a key once:
```bash
curl -i "http://localhost:8080/check?api_key=alice-key"
```
- Refund one token:
```bash
curl -i "http://localhost:8080/release?api_key=alice-key"
```
- Drive demo script (Git Bash/WSL/macOS/Linux):
```bash
./scripts/test_ratelimiter.sh
```

---

### FAQ
- Does persistence change the decision outcome?
  - No. Commits preserve `Available`. They only move net deltas from `vector → scalar`.
- How do you ensure fairness under concurrency?
  - `TryConsume` is atomic; it eliminates the last-token oversubscription race.
- How many writes will I see?
  - Roughly `requests / commit_threshold` during runtime, plus a final remainder on shutdown. With hysteresis and max-age, batch cadence is smoother and idle remainders are limited.
- Can I use this outside of rate limiting?
  - Yes. Any commutative counter under high churn (reservations, inventory, reactions, telemetry) benefits from VSA.
- What does `VECTOR` mean in logs?
  - It’s the effective in-memory net delta per key that is being persisted. The mock persister prints a one-time note with examples.

---

### Roadmap (suggested next steps)
- Production `Persister` adapters (Postgres, Redis, Kafka) with idempotency & retries
- Token leasing for multi-node strict limits
- Metrics and dashboards (Prometheus/Grafana), plus richer KPIs
- Config via env/flags; Docker/Helm examples
- Additional policies (token bucket/GCRA) reusing VSA for persistence