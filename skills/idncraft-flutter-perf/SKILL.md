---
name: idncraft-flutter-perf
description: Use when investigating or improving Flutter/Dart performance, including jank, frame drops, rebuild storms, scroll lag, startup, memory, image/cache use, isolates, battery, profiling, benchmarks, or measurable regressions. Use flutter-pro for normal features.
---

# Performa Flutter
## Kapan Dipakai
Task Flutter/Dart -> jank, frame drop, rebuild storm, scroll lag, startup lambat, memory bertambah, image/cache bloat, baterai boros, isolate, profiling, benchmark, regresi. Feature normal -> `flutter-pro`.
## Aturan Performa
### Ukur Dulu
- Baseline device/mode -> frame, raster/UI, startup, memory, CPU, baterai, network, error.
- 60Hz -> ~16.67ms; 120Hz -> ukur terpisah; tanpa optimasi tebakan.
- Mode profile + DevTools Performance/Memory/CPU, timeline, frame chart, device low-end nyata.
- Bandingkan start cold/warm, scroll panjang, foreground/background, offline/network lambat, data realistis.
- Metrik -> bottleneck -> fix terkecil -> ukur ulang.
### Rebuild + Render
- `setState` parent/wrapper reaktif luas -> inspect scope subtree.
- Utamakan `const`, key stabil, widget terpisah, selector sempit, `RepaintBoundary` untuk paint mahal.
- GetX -> `Obx` minimal/`GetBuilder` scoped; Bloc -> `buildWhen`/`BlocSelector`; Provider -> `Selector`/`context.select`.
- Hindari `watch` luas, wrapper global, `GlobalKey` berubah, key list tak stabil, memoization membabi buta.
- `build()` -> UI deterministik; tanpa API, loop besar, parse, file sync, olah image, compute mahal.
### List + Image
- List panjang/dinamis -> `ListView.builder`/sliver lazy build; extent stabil -> `itemExtent`/`prototypeItem`.
- Item berat -> widget const-friendly + subtree visible kecil; paginate/infinite-load data besar.
- Image -> dimensi display/cache, `cacheWidth`/`cacheHeight` benar, cache bounded, placeholder/ukuran layout, format modern.
- Hindari thumbnail full-res, `Column` eager semua item, download duplikat, cache lokal unbounded.
### Startup + Isolate
- Sebelum frame pertama -> hanya kerja kritis; tunda plugin/Firebase/route nonkritis.
- Compute JSON/regex/file/image besar -> `compute()`/`Isolate.run` terukur; jangan pernah blok UI isolate.
- `initState()` -> setup saja; fetch async setelah frame/controller; tanpa network/file/parse sync.
- Lacak first frame, time-to-interactive, init plugin, load font/asset, preload route.
### Memory + Lifecycle
- Controller, subscription stream, animasi, timer, listener, observer, platform channel -> dispose/cancel/remove.
- Callback async -> cek mounted; cancel req basi; blok update pasca-dispose.
- Batasi list/map/image/cache/buffer; inspect closure, context, singleton state yang tertahan.
- Background/foreground -> pause/resume polling, stream, animasi, kerja mahal.
- Leak -> ulangi siklus navigasi/scroll; heap sebelum/sesudah cleanup.
### Network + Baterai
- Deduplikasi req; paginate; cache dengan TTL/invalidasi/size/scope eksplisit.
- Batch dalam kapasitas API/device; hindari fan-out/retry storm.
- Req background -> timeout/cancel; backoff eksponensial + retry sadar konektivitas.
- Baterai -> kurangi polling, wakeup, animasi, GPS/sensor, serialisasi, kerja image tersembunyi.
## Alur Performa
1. Profile build + device/data realistis -> reproduksi.
2. Catat baseline frame, rebuild, startup, memory, CPU, network, baterai.
3. Trace widget tree, scope state, build/init, list/image, lifecycle, jalur isolate.
4. Perbaiki bottleneck akar; tolak `const`, cache, isolate, rewrite package spekulatif.
5. Ukur ulang cold/warm, scroll, background, failure, jalur low-end.
6. Monitor canary/release; rollback saat regresi frame, memory, startup, baterai, correctness.
## Matriks Validasi
- Frame/raster/UI -> target di bawah scroll/interaksi.
- Jumlah/scope rebuild -> turun; tanpa stale UI/state loss.
- Startup/first frame -> lebih cepat; konten kritis tidak berubah.
- Heap, image cache, controller, subscription, timer, isolate -> bounded.
- List besar -> lazy; memory/transfer image -> display-fit.
- Offline/network lambat, pembatalan, background, retry -> benar.
- Bukti profile -> membaik; `flutter analyze` + test -> lolos.
## Output
- Metrik saat ini + bukti device/data.
- Bottleneck + root cause.
- Keputusan rebuild/render/memory/startup.
- Fix terukur terkecil.
- Validasi sebelum/sesudah + residual risk.
