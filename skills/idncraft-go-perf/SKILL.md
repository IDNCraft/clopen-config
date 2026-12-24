---
name: idncraft-go-perf
description: Use when investigating Go performance issues such as slow APIs or DBs, N+1 queries, indexes, connection pools, CPU/heap, goroutine or memory leaks, pprof, benchmarks, cache/Redis, concurrency, or measurable regressions. Use go-pro for normal features.
---

# Performa Go

## Kapan Dipakai

Slow API/DB, N+1, index, pool, CPU/heap, kebocoran goroutine/memory, race, cache/Redis, concurrency, profile, benchmark, regresi -> pakai. Feature normal -> `go-pro`.

## Aturan

### Ukur Dulu

- Baseline -> throughput, p50/p95, err, query count, rows, CPU/lock DB.
- Runtime -> CPU, heap/alloc, goroutine, GC, pool wait/active/idle, cache hit/miss.
- Profile/benchmark -> metrik -> bottleneck -> fix terkecil -> ulangi.
- Bandingkan cache cold/warm, concurrency realistis, env resource kecil secara terpisah.

### Query + N+1

- Query loop -> batch/eager-load/`IN` sebelum cache.
- Plan -> index/selektivitas/lock/rows; tanpa blind index.
- Select kolom yang dibutuhkan; tanpa `SELECT *`; paginate hasil besar.
- Budget query count/p95 vs jumlah item; uji `1 + N`.
- Cache != fix akar N+1.

### Pool + I/O

- `rows` -> close + cek `rows.Err()`; release client/conn/tx DB di setiap jalur.
- Tx -> rollback saat err; commit sekali; scope pendek.
- HTTP body -> consume/close; remote call -> timeout + cancel.
- Monitor pool wait/max/open/idle, query timeout, saturasi; tanpa blind pool increase.
- Req/res besar -> size limit, page, stream, backpressure; tanpa buffer unbounded.

### CPU + Payload

- Hindari O(n^2), parse/regex panas, busy loop, DB call serial, `SELECT *`.
- Compile regex/cfg immutable sekali; batasi decode JSON/XML + input.
- Kerja paralel -> kapasitas downstream; worker/semaphore yang bounded.
- `sync.Pool`/memo -> hanya dengan bukti + ownership aman.

### Goroutine + Memory + Race

- Goroutine -> owner, ctx/stop, err, shutdown; tanpa `go func` tak dikelola.
- Worker/queue -> batasi jobs/hasil/memory/rate; backpressure.
- Ticker/timer -> `Stop`; channel -> owner close jelas; tanpa blok selamanya.
- Batasi slice/map/cache/buffer; inspect closure/ref yang tertahan.
- Shared state -> mutex/atomic/channel atau immutable request state; jalankan race detector.

### Cache + Redis

- Request-local -> key berulang; TTL in-process -> data panas single-instance.
- Redis/shared -> reuse/invalidasi multi-instance hanya dengan bukti; perhitungkan network/serialisasi/failure.
- Definisikan namespace/versi key, scope tenant/auth, TTL, invalidasi, stale policy, size, kontrol stampede.
- Hanya read-heavy/stabil; tanpa cache sensitif lintas user; fallback bounded yang observable.

#### Gerbang Redis

1. Baseline DB/query/latency, hit/miss, memory, dampak stale, cost, err.
2. Definisikan skema/scope/TTL/invalidasi key, batas serialisasi, timeout, failure.
3. Load-test cold/warm, concurrency realistis, stampede, eviction, outage, fallback origin.
4. Canary/shadow atau dual read/write -> bandingkan correctness/latency/hit rate/cost.
5. Rollback flag/cfg; cache jangan pernah jadi dependensi correctness/data-loss.

## Alur

1. Repro + baseline.
2. Trace req, plan/count, pool, goroutine, heap, CPU, cache, payload.
3. Perbaiki bottleneck akar; tolak rewrite Redis spekulatif.
4. Ukur ulang cold/warm, load, failure, pasca-mutasi.
5. Canary -> monitor -> rollback regresi.

## Validasi

- Query count bounded saat jumlah item bertambah.
- Shared/concurrent -> `go test -race`.
- `go test -bench`/profile -> gain target; tanpa regresi alloc.
- Rows/tx/body/ticker/goroutine/buffer -> release saat err/cancel.
- Pool/heap/goroutine/CPU/p95/hit-miss/err -> sesuai budget.
- Isolasi tenant cache, invalidasi, fallback outage, rollback -> benar.

## Output

- Metrik + bukti.
- Bottleneck + root cause.
- Dampak query/pool/concurrency/cache.
- Fix terukur terkecil.
- Validasi sebelum/sesudah + residual risk.
