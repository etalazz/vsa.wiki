### VSA (Vector–Scalar Accumulator) Project Wiki

Welcome! This wiki explains what this project is, why it exists, how it works, how to run and test it, and how to extend it. It’s written to be practical and easy to follow.

---

### What this project solves (in plain English)
- Many systems update counters constantly (rate limits, quotas, likes, inventory, etc.). Writing every change to a database or cache (e.g., Redis) becomes expensive and slow.
- The VSA pattern makes per-request decisions in memory at nanosecond speed and writes to storage only in batches, reducing writes by ~95–99% while keeping totals correct.
- This repo includes:
  - A tiny, thread-safe VSA library (`pkg/vsa`)
  - A demo rate limiter service using VSA (`internal/ratelimiter/*` and `cmd/ratelimiter-api`)
  - Tests, benchmarks, and a script to see the behavior live

---

### Core idea (the VSA data structure)
- Two numbers per key:
  - `scalar` (S): durable, stable total (e.g., allowed budget)
  - `vector` (V): volatile, in-memory net deltas (uncommitted usage)
- Availability formula: `Available = S - |V|` (O(1) read)
- Write rule: Persist only when `|V| >= threshold` (or on shutdown), then move the committed net from `vector → scalar` while preserving availability.
- Atomic fairness: `TryConsume(n)` atomically checks and consumes budget to prevent the “last token” race under concurrency.

---

### Architecture overview
- `pkg/vsa` — the VSA engine
  - `Update(value)`: add to in-memory vector (fast)
  - `Available()`: compute `S - |V|`
  - `CheckCommit(threshold)`: ask if vector reached threshold
  - `Commit(committedVector)`: apply post-persist correction (preserves availability)
  - `TryConsume(n)`: atomically check-and-consume budget
- `internal/ratelimiter/core`
  - `Store`: holds per-key VSAs; updates `lastAccessed` atomically
  - `Worker`: two background loops
    - `commitLoop`: every interval, persist keys whose `|vector| >= threshold`
    - `runFinalFlush`: on shutdown, persist any non-zero vectors (flush remainders)
    - `evictionLoop`: periodically evicts stale keys and commits their last vector first
  - `Persister`: interface to a persistence layer; `mockPersister` prints to console
- `internal/ratelimiter/api`
  - HTTP server exposing `/check?api_key=<key>`
  - Uses `TryConsume(1)` for strict, atomic admission
  - Returns standard rate-limit headers
- `cmd/ratelimiter-api` — runnable demo
  - Wires `Store + Worker + Persister + API`
  - Default settings: `rateLimit=1000`, `commitThreshold=50`, `commitInterval=100ms`, `evictionAge=1h`, `evictionInterval=10m`
- `scripts/test_ratelimiter.sh`
  - Bash script that drives the `/check` endpoint to demonstrate batching and final flush

---

### API: how to use the demo server
- Endpoint: `GET /check?api_key=<your-key>`
- Success (200): admits the request, headers include:
  - `X-RateLimit-Limit`: the configured limit (e.g., `1000`)
  - `X-RateLimit-Remaining`: remaining tokens after this request
  - `X-RateLimit-Status`: `OK`
- Deny (429): when no tokens remain for the key
  - `X-RateLimit-Status`: `Exceeded`
  - `Retry-After`: `60` (demo value)

Example:
```bash
curl -i "http://localhost:8080/check?api_key=alice-key"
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
- What you’ll see on the server:
  - Periodic batched commits near the threshold (50/51), e.g.:
    ```
    [2025-10-17T12:00:01-06:00] Persisting batch of 1 commits...
      - KEY: alice-key            VECTOR: 50
    ```
  - On shutdown (Ctrl+C), final flush for any sub-threshold remainders, e.g.:
    ```
    Shutting down server...
    Stopping background worker...
    [2025-10-17T18:23:22-06:00] Persisting batch of 2 commits...
      - KEY: alice-key            VECTOR: 43
      - KEY: bob-key              VECTOR: 1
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
- Commit invariance: `Commit(V)` changes `scalar` and `vector` together so `Available` stays the same; batch boundaries never cause spurious denies.
- Per-key isolation: one user’s traffic does not affect another’s availability.

---

### Background worker behavior
- Commit loop (`commitInterval`, `commitThreshold`):
  - Finds keys with `|vector| >= threshold`, persists them in one batch, then calls `VSA.Commit` for each.
  - Reduces write amplification: thousands of requests → ~N/threshold writes.
- Final flush (`Stop()`):
  - On shutdown, persists any non-zero vectors (including sub-threshold remainders) and waits for completion.
- Eviction loop (`evictionAge`, `evictionInterval`):
  - For stale keys, does a final commit if needed, then removes the key from memory.

---

### File layout (what lives where)
- `pkg/vsa/vsa.go` — VSA core (thread-safe; `Update`, `Available`, `CheckCommit`, `Commit`, `TryConsume`)
- `internal/ratelimiter/core/store.go` — per-key VSA store with atomic `lastAccessed`
- `internal/ratelimiter/core/worker.go` — background commit/evict loops and final flush
- `internal/ratelimiter/core/persistence.go` — `Persister` interface + `mockPersister`
- `internal/ratelimiter/api/server.go` — `/check` handler and headers
- `cmd/ratelimiter-api/main.go` — wiring, config defaults, graceful shutdown
- `scripts/test_ratelimiter.sh` — end-to-end demo script
- `.github/workflows/test.yml` — CI pipeline (build, test, race detector)

---

### Configuration and tuning (demo defaults)
- `rateLimit` (per key): default `1000` (in `main.go`)
- `commitThreshold`: default `50`
- `commitInterval`: default `100ms`
- `evictionAge`: default `1h`
- `evictionInterval`: default `10m`

Tuning guidance:
- Lower `commitThreshold` or interval to reduce unpersisted risk (more writes).
- Raise them to maximize I/O reduction (more in-memory buffering).
- `evictionAge` governs memory footprint and how quickly idle keys are finalized.

---

### Persistence: making it production-grade
- The demo uses a `mockPersister` that prints to the console.
- For a real deployment, implement `Persister` with:
  - Postgres (UPSERT): batch `INSERT ... ON CONFLICT DO UPDATE` of `(key, vector)`
  - Redis: Lua script with `HINCRBY` in a single batch
  - Kafka: emit `Commit` events for audit/materialization
- Best practices:
  - Make commits idempotent (include a batch ID or use additive upserts)
  - Add retries with jittered backoff and metrics

---

### Multi-node (global limits) — recommended path
- Use token leasing against a central remaining budget:
  - Each node leases `N` tokens atomically from Redis/DB with a TTL and serves locally from VSA.
  - When local `Available()` is low, lease more.
  - Unused leases expire or are returned on shutdown.
- Benefits: strict global limits without per-request network hops; preserves the zero-hop hot path.

---

### Benchmarks (what to expect)
- Microbenchmarks provided in `benchmarks/vsa_benchmark_test.go`:
  - `VSA.Update`/`TryConsume`: tens of nanoseconds (near `atomic.AddInt64`)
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
- CI runs the same steps on push/PR (`.github/workflows/test.yml`).

---

### Troubleshooting
- “I don’t see `bob-key` in logs during the script run.”
  - Expected. Bob’s single request doesn’t meet the threshold. It will appear on shutdown in the final flush.
- “Why sometimes `VECTOR: 51` instead of `50`?”
  - Normal under concurrency; a couple of requests can arrive while the worker is committing. Threshold is a minimum, not an exact batch size.
- “Data loss?”
  - Graceful shutdown flushes all remainders. In a crash, worst-case unpersisted per key is `commitThreshold` (or less). For zero-loss requirements, pair the VSA with a write-ahead (Kafka/Redis Streams) or lower the threshold.

---

### Security and headers
- This demo identifies callers via `api_key` query param. In production, use Authorization headers/JWT and HTTPS.
- Response headers:
  - `X-RateLimit-Limit`, `X-RateLimit-Remaining`, `X-RateLimit-Status` (and `Retry-After` on 429)

---

### Limitations (and how to address them)
- Not for non-commutative operations (only additive/subtractive deltas)
- Crash before flush can lose up to `commitThreshold` per key (mitigate via interval, threshold, or write-ahead)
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
- Check a key once:
```bash
curl -i "http://localhost:8080/check?api_key=alice-key"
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
  - Roughly `requests / commitThreshold` during runtime, plus a final remainder on shutdown.
- Can I use this outside of rate limiting?
  - Yes. Any commutative counter under high churn (reservations, inventory, reactions, telemetry) benefits from VSA.

---

### Roadmap (suggested next steps)
- Production `Persister` adapters (Postgres, Redis, Kafka) with idempotency & retries
- Token leasing for multi-node strict limits
- Metrics and dashboards (Prometheus/Grafana)
- Config via env/flags; Docker/Helm examples
- Additional policies (token bucket/GCRA) reusing VSA for persistence
