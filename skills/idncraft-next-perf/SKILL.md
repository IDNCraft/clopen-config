---
name: idncraft-next-perf
description: Use when investigating Next.js performance, including slow pages/load/render, bundles, waterfalls, N+1 or slow queries, cache/Redis, Core Web Vitals, memory/CPU/concurrency, profiling, or measurable regressions. Use next-pro for normal features.
---

# Next.js Perf
## Kapan Dipakai

Halaman/load/render Next.js lambat, bundle/waterfall, query N+1/lambat, pool/memori/concurrency/CPU, cache/Redis, Core Web Vitals, profiling, regresi terukur.

Fitur Next.js normal -> `next-pro`.
## Prinsip

- Jaringan/perangkat lambat/skala prod -> constraint.
- Server Components > Client Components; streaming > spinner blocking.
- Cache/dedupe > fetch berulang; kirim JS lebih sedikit.
- Memoize setelah profiling; tanpa optimasi prematur.
## Rendering + Loading

- Server Component default; Client -> interaksi/state/effect/Browser API/lib khusus-client.
- Boundary `"use client"` tinggi -> JS lebih besar; jaga tetap rendah.
- Slice independen lambat -> Suspense/streaming.
- Editor/chart/map/modal/dashboard berat -> `next/dynamic` bila justified.
- `next/image` -> ukuran responsif, format teroptimasi, placeholder; `priority` hanya above fold.
- Data besar -> pagination/infinite/incremental; tanpa render awal ribuan baris.
## Data + Cache

- Fetch server-side dekat owner; req independen -> paralel; dedupe resource identik.
- Cache/revalidate/tag -> TTL, owner, invalidasi, dampak stale eksplisit.
- Data privat -> tanpa shared cache.
- Search -> debounce ~300ms kecuali butuh feedback segera.
### Query + N+1

- Trace jumlah/latensi query per req, route, komponen, jumlah item.
- List loop/Server Component nested -> query per-item -> `1 + N` = N+1.
- Perbaikan -> eager load/join/batch/`IN` -> fields/index -> paginate -> ukur.
- Data loader/dedupe -> request-scoped untuk key valid berulang.
- Cache != perbaikan N+1; query root dulu.
- Budget -> jumlah maks, p95, rows scanned, dampak CPU/lock DB.
### Backend Runtime

- Pool DB -> release rows/clients/transactions; monitor wait, active/idle, max, timeout.
- Body/stream HTTP/fetch -> consume/close; timeout + `AbortController` untuk req remote.
- `Promise.all` -> hanya independen; batasi concurrency input besar.
- Queue/backpressure -> batasi fan-out, spike memori, rate-limit provider.
- CPU -> hindari O(n²), parse/regex panas, `SELECT *`, JSON unbounded.
- Memori -> batasi arrays/maps/cache; inspeksi closures, buffers, timers, listeners.
- Race shared -> state immutable/request-scoped; strategi lock/queue/atomic.
## Komponen + Bundle

- Satu Client Component -> biaya JS terukur.
- Import export yang dibutuhkan; hindari dep duplikat/berat.
- `useMemo`, `useCallback`, `React.memo` -> hanya berbasis profiling.
- Editor/chart/map/modal berat -> load dinamis saat dibutuhkan.
- Bundle Analyzer -> route/dep terbesar -> hapus paket low-value.
- Script third-party -> strategi load, owner, kebutuhan user eksplisit.
## Hydration + Browser

- Hydration mismatch -> output server deterministik; nilai khusus-browser setelah mount.
- State client -> hanya slice interaktif; tanpa mirror data-server.
- Komputasi browser -> defer/chunk/sisi-server bila memungkinkan.
- `use()`/Suspense -> data server progresif bila versi mendukung.
- Re-render -> identitas prop, breadth context, loop effect, key list.
### React Runtime

- Context -> persempit value/scope; state lokal jangan rerender seluruh tree.
- Dep `useEffect` -> lengkap; tanpa loop atau duplikasi derived-state.
- `useLayoutEffect` -> hanya pengukuran DOM pre-paint yang wajib.
- Timer/listener/observer/subscription -> cleanup saat unmount.
- Fetch client -> abort req stale/unmounted; abaikan respons stale.
- Long task -> split/defer; Worker untuk CPU berat bila justified.
## Jaringan + Media

- Waterfall -> trace dep; paralelkan call independen.
- Over-fetch -> seleksi fields, paginate, stream, load incremental.
- `next/image` -> dimensi/aspect ratio, ukuran responsif, format modern.
- `priority`/preload -> hanya aset kritis above-fold.
- Font/script -> subset/self-host/optimasi; hindari render blocking.
- Search/filter -> debounce + cancel req client stale.
## Matriks Cache

- Data shared publik -> shared cache/CDN boleh.
- User/privat -> cache request-scoped/privat.
- Mutasi -> invalidasi tag/path eksak; tanpa purge luas.
- Hasil stale -> umur wajar + owner revalidasi.
- Hit/miss -> ukur; cache != speedup otomatis.
## Cache vs Redis

- In-process -> single instance/short-lived/reuse lokal; tanpa butuh invalidasi shared.
- Redis shared -> reuse multi-instance, invalidasi cross-process, reuse baca tinggi, key/TTL bounded.
- Redis tambah network hop, serialisasi, cost, ops, jalur timeout/failure -> bukan speedup otomatis.
- N+1/index/over-fetch/query lambat -> perbaiki root dulu sebelum Redis.
### Gate Migrasi Redis

Migrasi hanya dengan bukti butuh shared-cache:

1. Baseline jumlah DB, p50/p95, hit/miss, error, memori, dampak stale.
2. Definisikan skema key, namespace/versi, scope tenant/auth, TTL, invalidasi, batas serialisasi.
3. Load-test concurrency realistis, cache dingin/hangat, stampede, eviction, timeout/outage.
4. Fallback → timeout bounded, circuit breaker, jalur origin, respons degraded.
5. Canary/shadow atau dual read/write → correctness, hit rate, latensi, cost.
6. Rollback → feature flag/config, rencana flush/warm cache, tanpa dependensi data-loss.
Gate gagal -> tanpa rollout; pertahankan cache kini, perbaiki gap bukti.
## Pengukuran
Target -> LCP < 2.5s; INP < 200ms; CLS < 0.1.
Ukur dulu -> React DevTools Profiler, Chrome DevTools Performance, Lighthouse, Web Vitals, Bundle Analyzer.
Metrik -> bottleneck -> perbaikan terkecil -> uji ulang.
## Budget + Alert

- Budget route -> transfer JS, jumlah req, payload, bobot image, p95 API, jumlah query DB.
- Heuristik alert -> JS route >200KB, API >500ms, LCP >2.5s, INP >200ms, CLS >0.1; tune SLO/perangkat.
- Backend -> CPU, heap, p95 DB, pool wait, rows scanned, hit/miss cache, error.
- Pelanggaran -> investigasi; blokir PR/rilis hanya per baseline/SLO.
- Lighthouse -> sinyal arah, bukan satu-satunya gate prod.
## Core Web Vitals
### LCP < 2.5s
- TTFB tinggi -> server/DB/cache/CDN.
- Aset hero/LCP -> dimensi, sumber responsif, preload/`priority` hanya bila kritis.
- CSS/JS/font blocking -> defer/split/subset; kecilkan boundary client.
### INP < 200ms
- Task klik/input panjang -> hindari komputasi handler sync berat.
- Feedback segera -> debounce input + batch update state.
- Kerja nonkritis -> defer; Worker untuk CPU berat bila justified.
- `useLayoutEffect`/rerender context besar -> inspeksi sebelum memoization.
### CLS < 0.1
- Cadangkan dimensi image/video/ad/embed.
- Skeleton -> layout stabil; tanpa injeksi above-fold telat.
- Swap font/layout -> strategi fallback/metrik stabil.
- Uji transisi loading/error/empty, bukan hanya success.
## Alur
1. Baseline metrik user + server/query/cache.
2. Trace waterfall, render, query, bundle, cache.
3. Perbaiki bottleneck root; tanpa rewrite cache/Redis spekulatif.
4. Ukur ulang dingin/hangat, perangkat low-end, concurrency realistis.
5. Canary -> monitor -> rollback saat regresi.
## Validasi
- 3G lambat + CPU low-end; desktop + mobile.
- Load dingin + cache hangat + pasca-mutasi.
- JS route, jumlah req, transfer, LCP/INP/CLS.
- Query, rows, p95 DB, hit/miss cache, latensi/eviction Redis.
- N+1 -> jumlah query bounded saat jumlah item tumbuh.
- Migrasi cache -> correctness, isolasi tenant, invalidasi, fallback outage, rollback.
- Loading/error/empty -> tanpa layout shift atau blokir konten inti.
- Aksesibilitas + performa -> validasi bersama; tanpa regresi UX.
## Sinyal Audit
- Query dalam loop, `.map(async ...)`, `await` sekuensial -> N+1/waterfall.
- `Promise.all`, queue, `map`, `push`, cache unbounded -> concurrency/memori.
- `setInterval`, event listener, observer, subscription -> butuh cleanup.
- `useLayoutEffect`, context besar, obj/fn inline, key hilang -> rerender/INP.
- `<img>` mentah, dimensi hilang, import oversized, `SELECT *`, JSON besar -> LCP/CLS/bundle.
- Client/transaksi/respons pool tak direlease -> exhaustion/leak.
## Guardrail Aksesibilitas
Performa != izin drop akses keyboard, HTML semantik, state loading terlihat, `prefers-reduced-motion`, alt bermakna.
## Output
- Metrik/bukti; bottleneck/root cause.
- Jumlah query/dampak DB bila relevan.
- Keputusan rendering/bundle/cache; gate Cache vs Redis.
- Perbaikan terukur terkecil + validasi sebelum/sesudah.
