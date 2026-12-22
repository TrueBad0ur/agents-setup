# Performance and optimality

Read during Phase 7. Heuristics only — report what you can point at.

- **N+1 queries:** DB/API calls inside loops or ORM lazy relations; missing eager loading.
- **Unbounded queries:** `SELECT *`, `.find({})`, no `LIMIT`, full scans on hot paths,
  missing indexes for filtered columns.
- **Blocking I/O in request paths:** `readFileSync`, synchronous HTTP, `subprocess` per
  request, per-request regex compilation, `JSON.parse/stringify` of large payloads.
- **Allocations/copies in loops:** Rust `clone()` in hot loops, Go `append` without
  capacity, string concatenation in loops, repeated `map/filter` chains over big data.
- **Unbounded concurrency:** goroutines/threads per item without a pool; missing
  timeouts; retries without backoff; connection pool sizing.
- **Caching:** repeated identical expensive calls, no memoization where safe.
- **Build/runtime:** image size, layer count, dev deps in production, source maps
  shipped.

Each finding needs `path:line` and a sentence on why it matters at this scale. No
"this could be faster" without a mechanism.
