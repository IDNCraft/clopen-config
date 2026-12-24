---
name: idncraft-algorithm-complexity
description: Use when evaluating algorithm complexity, data structures, scalability, database efficiency, or practical performance trade-offs during software planning, implementation, debugging, review, refactoring, or system design.
---

# Algorithm Complexity

## Trigger

Semua task software → aktif. Feature, bug, refactor, review, API, DB,
data process, system design, perf.

Analisis internal dulu. Laporkan hanya decision/risk material.

## North Star

Correctness → security/data integrity → business behavior → simplicity → scale.

- Jangan optimasi cuma demi Big O kecil.
- Jangan invent workload/metric. Data unknown → state assumption material.
- KISS/YAGNI. Reuse pattern project.
- Preserve API, ordering, duplicate handling, null/error behavior, auth,
  tenant isolation, transaction, consistency.
- Performance claim → profile, benchmark, execution plan, atau representative test.
  Big O saja ≠ speed claim.

## Decision Pass

Sebelum implement:

1. Trace input size/cardinality, bounded vs unbounded, access pattern, repeat work.
2. Check request rate, concurrency, growth, CPU/RAM/I/O/network/DB cost.
3. Compare simplest viable choices: time, aux memory, output memory, latency,
   ops cost, maintainability, consistency, security.
4. Pilih solusi paling sederhana yang cukup scale.
5. Validate behavior; measure hanya bila perf decision material.

## Complexity Rules

| Pattern | Cost | Check |
|---|---:|---|
| direct access | O(1) | hidden copy/hash? |
| traversal/filter | O(n) | data/response bounded? |
| binary search/tree | O(log n) | sorted/indexed? |
| sort | O(n log n) | needed ordering? |
| nested independent | O(n × m) | map/set/join/batch? |
| recursion | recurrence | depth + stack + repeat work |

- Input independent → retain variables: O(n + m), O(n × m). Jangan collapse.
- Sequential → dominant term; dependent loop → sum actual bound.
- Nested loop ≠ otomatis O(n²). Two pointer bisa O(n).
- Callback, comparator, serialization, hash, copy, library fn → hitung biaya nyata.
- Output k item → minimal Ω(k).
- Preprocess vs query: `build + queries × lookup`; Map/Set hanya bila repeat lookup
  menutup build + memory cost.
- Big O = growth bound, bukan latency/operation count aktual.

## Structures + Algorithms

- Array → order/traversal/index. Middle insert/delete → O(n).
- Map → repeated key lookup/group/join. Expected O(1); key uniqueness + memory check.
- Set → membership/dedupe. Expected O(1); construction + memory check.
- Tree → ordered/range. O(log n) + returned rows.
- Heap → priority/top-k. Build O(n), push/pop O(log n).
- Graph → relationship. Track vertices V + edges E; choose list vs matrix by density.
- Sorted data → binary search/two-pointer. Repeated ranges → prefix sum.
- Overlap subproblem → memo/DP only when saved work > memory/complexity cost.
- Large input → batch/stream/paginate; avoid materializing all data.

## Hidden Cost Checks

- `map/filter/reduce/forEach` + `find/filter/includes` → possible O(n × m).
- Repeated sort, spread/copy, serialization, query, API call, async wait in loop.
- `reduce` accumulating copied object/array → quadratic allocation risk.
- Cache only with repeat-cost evidence + key, TTL, invalidation, size, stampede,
  auth, tenant, stale-data plan.

## DB

- Inspect engine, schema, cardinality, predicate selectivity, joins, index, order,
  returned rows, transaction, contention.
- Avoid N+1 → join/batch/eager load/prefetch sesuai data shape.
- Select fields needed. Filter/aggregate DB-side. Bound results; paginate/keyset when needed.
- Inspect safe query plan. `EXPLAIN ANALYZE` may execute → obey DB safety gate.
- Index proposal → predicate + order + selectivity + write/storage overhead evidence.
- Perf never authorizes schema/index/query mutation. Follow DB approval rules.
- Never trade auth, tenancy, lock/transaction correctness, or consistency for speed.

## API + Network

- Minimize payload, round trips, serialization, external calls.
- Independent I/O → bounded concurrency; avoid sequential waits and unbounded fan-out.
- Apply timeout, cancellation, retry, rate-limit, partial-failure behavior.
- Batch/paginate/stream when payload growth justifies. Parallel ≠ lower complexity.

## Scale + Architecture

Check current, 10×, 100× only if relevant. Locate bottleneck: CPU, RAM, I/O,
network, DB connection/lock, external latency, queue, GC/event loop.

No automatic cache, microservice, queue, new DB, partition/shard, dependency,
or concurrency layer. Escalate material architecture change.

## Validate + Report

Test edge cases: empty, one, duplicate, missing/null, boundary, invalid, large,
concurrent, failure.

Significant decision → state:

- scale assumption + selected approach;
- time/aux/output complexity;
- DB/network cost + trade-off;
- behavior preserved;
- actual tests, plans, benchmarks; remaining limit.

## Done

Correct behavior. Security/data integrity intact. Input/resource bounds addressed.
No avoidable repeated work/N+1. Complexity enough for known workload. Code remains
readable, maintainable, conventional. Unknowns disclosed.
