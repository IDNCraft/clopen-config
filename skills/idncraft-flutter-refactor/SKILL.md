---
name: idncraft-flutter-refactor
description: "Use when refactoring Flutter/Dart: split large widgets/screens, state ownership, GetX/Bloc/Provider, clean architecture, form validation, API boundaries, i18n, theme tokens, lifecycle, duplicate code, and testability. Use flutter-pro for normal features."
---

# Refactor Flutter
## Kapan Dipakai
Flutter/Dart -> widget split, screen kebesaran, concern campur, ownership state, GetX/Bloc/Provider, validasi form, batas API, i18n, token theme, lifecycle, kode duplikat, testability. Build generik -> `flutter-pro`.

## Aturan Refactor
### Widget + Batas Feature
- Baca feature tree, pola state, `AppTheme`, lokalisasi, `pubspec.yaml` lebih dulu.
- >200 baris -> inspect; split berdasar batas concern/reuse, bukan jumlah baris saja.
- `build()` -> komposisi/render saja; tanpa blocking I/O, parse besar, orkestrasi bisnis, mutasi.
- UI berulang -> private method untuk reuse lokal; widget terpisah untuk reuse/state independen.
- Feature/domain > dumping ground per tipe file; tipikal `screen/`, `widgets/`, `controller`/`bloc`, `model`, `repository`.
- Pertahankan route, perilaku, semantik, API kecuali perubahan eksplisit.
### Ownership State
- Satu pola state yang disetujui; tanpa campur GetX + Bloc + Provider sembarangan.
- UI lokal -> widget; server/API -> controller/cubit/view-model; rule domain -> service/use case; data -> repository.
- Nilai terkomputasi -> derive; tanpa state duplikat.
- Rebuild sempit -> `Obx` minimal, `BlocSelector`/`buildWhen`, `Selector`/`context.select` sesuai pola proyek.
- Mutasi async -> state pending/success/error/retry/duplicate-submit.
- Akhir widget/controller -> cancel atau abaikan req basi.
### Arsitektur + Validasi
- Widget -> UI; controller/cubit -> transisi; service/use case -> rule bisnis; repository -> network/storage.
- API -> client/repository terpusat; tanpa Dio/http mentah di widget.
- Form -> validator terpusat; validasi struktural di boundary; validasi bisnis sebelum mutasi.
- Error mapper -> domain/UI state typed; tanpa string exception mentah sebagai user copy.
- Constructor injection bila didukung; tanpa dep global mutable tersembunyi.
### i18n + Theme
- User copy hardcoded -> translation key; tanpa branch bahasa di widget/controller.
- `AppTheme`/token -> sumber color, type, spacing, radius, tinggi kontrol, state komponen.
- Nilai visual mentah -> hindari; tambah token semantik hanya untuk peran nyata; tanpa token nyaris duplikat.
- Refactor theme -> update token, bukan sapuan luas; pertahankan dark/light + kontras.
### Lifecycle + Cleanup
- `TextEditingController`, `AnimationController`, `ScrollController`, focus node, stream, timer, listener, observer -> dispose/cancel/remove.
- Setelah `await` -> `mounted`/`context.mounted` sebelum akses context/UI.
- Network/storage -> timeout, pembatalan, error aman, policy retry.
- Hapus import tak terpakai, kode mati, log debug, cfg basi, helper duplikat.
- Naming Dart -> `snake_case.dart`, `PascalCase`, `camelCase`, private `_camelCase`.
### Test
- Refactor -> perilaku, state widget, failure validasi, jalur nav/error.
- Batas state -> transisi unit; journey kritis -> integrasi bila didukung.
- Theme/i18n -> locale/theme representatif; tanpa regresi screenshot/layout.
- Concurrency/lifecycle -> pembatalan, dispose, respons basi, aksi duplikat.

## Alur Refactor
1. Audit widget, feature tree, state, aliran data, string, token, lifecycle, test.
2. Definisikan batas target, owner state, kontrak perilaku, risiko kompatibilitas.
3. Ekstrak unit widget/controller/service/repository terkecil yang koheren.
4. Hapus kode duplikat/mati; pertahankan UI, route, API, semantik.
5. Tambahkan validasi, i18n, token, error aman, cleanup, route state.
6. Jalankan test terfokus, `dart format`, `flutter analyze`, cek build relevan.
7. Review scope rebuild, aksesibilitas, layout responsif, dampak rollback.

## Matriks Verifikasi
- Struktur -> ownership feature, satu pola state, tanpa logika data di widget.
- UI -> loading/empty/error/success, semantik, focus, layout responsif, token.
- Data -> batas typed, timeout/cancel, error aman, tanpa request duplikat.
- Lifecycle -> release controller/listener/timer/subscription.
- Kualitas -> test, format, analyze, build, regresi i18n/theme.

## Output
- Smell + root cause.
- Batas widget/state/data target.
- Diff aman terkecil.
- Dampak perilaku, test, validasi.
