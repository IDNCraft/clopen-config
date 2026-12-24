---
name: idncraft-flutter-pro
description: "Use when building or debugging a Flutter/Dart app feature involving widgets, navigation, networking/API, forms, state management, theming, i18n, testing, or platform integration. Route deep refactors, performance, security, and release work to the matching specialist."
---

# Flutter Pro
## Kapan Dipakai
Default Flutter/Dart -> app, feature, widget, nav, API, form, state, impl, review. Guardrail inti + rute spesialis. Concern mendalam -> satu skill `flutter-*` yang cocok.

## Prinsip Inti
- Baca `pubspec.yaml`, arsitektur, pola state, theme, lokalisasi, cfg platform lebih dulu.
- Ownership feature/domain > dumping ground per tipe file; kode shared -> >1 consumer nyata.
- Widget -> render/compose; controller/cubit/view-model -> UI state; service/repository -> integrasi/data.
- Pola state yang ada -> ikuti; tanpa campur GetX/Bloc/Provider sembarangan.
- `build()` -> UI deterministik; tanpa blocking I/O/orkestrasi bisnis.
- `BuildContext` async -> `mounted`/`context.mounted` sebelum nav, dialog, snackbar, akses theme.
- Input eksternal -> validasi boundary; state loading/empty/error/success/retry/duplicate-submit eksplisit.
- `AppTheme`/design token -> sumber color, type, spacing, radius, tinggi kontrol, theme komponen.
- User copy -> translation key; tanpa branch bahasa di widget/controller.
- Data sensitif -> secure storage/cache terenkripsi; tanpa secret di log/source/preferences.
- Controller, stream, timer, animasi, listener, subscription -> dispose/cancel.
- Perf berbasis bukti; default `const`, lazy list, key stabil, rebuild sempit.

## Alur Kerja Inti
1. Scope flow, platform, route, data, auth, state, offline/failure, jalur test.
2. Pilih batas feature, owner state, kontrak repo/API, owner theme/i18n, adapter platform.
3. Implementasikan slice widget/state/data terkecil yang koheren; pertahankan perilaku publik.
4. Tambahkan validasi, cleanup lifecycle, error aman, aksesibilitas, state responsif.
5. Jalankan test/analyze terfokus; lalu `dart format`, `flutter analyze`, cek build relevan.
6. Rute concern mendalam ke satu spesialis; lewati checklist yang tidak terkait.

## Routing Spesialis

| Kasus | Load |
|---|---|
| Widget split, arsitektur state, form/i18n/theme, boundary, testability | `flutter-refactor` |
| Rebuild storm, jank, frame time, memory, startup, list/image, isolate, battery | `flutter-perf` |
| Secure storage, enkripsi, TLS/pinning, deep link, context gap, privasi, obfuscation | `flutter-security` |
| Version/build, signing, APK/IPA, artifact, publish, update manifest | `idncraft-mobile-release` |

Hanya slice yang cocok. Pertahankan `flutter-pro` sebagai konteks inti.

## Gate Kualitas
- Correctness -> route, state, validasi, error/retry, lifecycle, perilaku platform.
- UI -> kontrol semantik, keyboard/focus, layout responsif, token stabil.
- State -> satu owner; derived state tanpa duplikat; pembatalan/respons basi ditangani.
- Data -> batas API typed, timeout, map error aman, tanpa kebocoran secret.
- Testing -> cakupan widget/unit/integration untuk jalur kritis + failure.
- Release -> `flutter analyze`, artifact signed, version/build cocok, sadar rollback.

## Output
- Quick fix -> perubahan, risiko, validasi.
- Feature -> arsitektur, boundary, state, test, validasi.
- Review -> severity, dampak regresi/security/perf, test gap, ringkasan.
- Spesialis -> root cause, fix terkecil, bukti measurement/test.

Prioritas -> correctness, maintainability, security, UX, reliability, performance.
