---
name: idncraft-go-refactor
description: "Use when refactoring Go/Golang code or architecture: package boundaries, fat handlers, handler/service/repository ownership, interfaces, validation, context cancellation, errors, concurrency, tests, duplicate code, and maintainability. Use go-pro for new features, general debugging, or normal implementation."
---

# Go Refactor

## Kapan Dipakai

Package split, concern campur, handler/service/repo, interface, validasi, kontrak err, ctx, lifecycle concurrency, duplikat, i18n, maintainability -> pakai. Build generik -> `go-pro`.

## Aturan

### Arsitektur + Ownership

- Audit graf module/pkg, arah dep, aliran data, owner resource.
- >300 baris -> inspect; split berdasar concern/boundary, bukan jumlah baris saja.
- Domain pkg; tanpa dumping ground `utils`/`helpers`/`common`/`misc`.
- Handler -> parse, panggil use case, map HTTP/CLI; tanpa business/raw SQL.
- Service/use case -> rule/orkestrasi/validasi/authz; tanpa detail transport/repo.
- Repo -> hanya DB/API eksternal; tanpa business/HTTP.
- Abstraksi shared -> >1 consumer nyata; tanpa base repo generik tanpa reuse.

### Kontrak + Validasi

- Terima interface, kembalikan concrete; interface kecil milik consumer.
- Constructor injection; tanpa global mutable dep.
- User input -> validasi struktural/skema di boundary.
- Validitas bisnis + authz -> service/use case.
- DB constraint -> guard integritas terakhir; duplikat/FK -> hasil domain yang stabil.
- Exported API -> dokumentasikan contract, perilaku err, owner ctx.

### Error + Context

- Err -> handle/wrap `%w`/klasifikasi; jangan pernah swallow.
- Boundary -> kode/pesan aman yang stabil; detail teknis -> server log terstruktur.
- Blocking/cancelable -> `context.Context` dulu; propagate ctx yang ada.
- Jangan pernah store ctx; jangan pernah `context.Background()` di dalam request path.

### Concurrency + Resource

- Goroutine -> owner/cancel/shutdown/propagasi err/lifetime yang bounded.
- `errgroup`/pool/semaphore/channel/mutex -> pilih berdasar owner; yang paling sederhana menang.
- Shared state -> sync atau immutable request scope.
- Response besar/stream AI/event -> stream + cleanup disconnect; tanpa buffer unbounded.
- DB rows/tx/files/HTTP bodies/tickers -> release di jalur success + err.

### Konsistensi + Test

- Query/validasi/err berulang -> helper/repo/mapper yang owned; hapus copy-paste.
- Fn -> satu concern; early return; hapus kode mati/commented/magic strings.
- User copy -> file translasi; tanpa branch bahasa di business logic.
- Prompt/teks sistem panjang -> `.md`/template, bukan inline Go.
- Naming/import/folder -> konvensi repo; hapus dep tak terpakai/cfg basi.
- Perubahan bermakna -> behavior/table/failure test.
- Boundary interface -> fake/stub hanya untuk kontrak consumer.
- Concurrent -> race; cover cancel/timeout/duplikat/disconnect.
- Refactor -> perilaku/API publik dipertahankan kecuali eksplisit.

## Alur

1. Audit graf/ukuran/campuran/duplikat/validasi/err/ctx/resource/test.
2. Definisikan owner + contract + risiko kompatibilitas.
3. Ekstrak pkg/fn terkecil yang koheren; pertahankan arah dep.
4. Hapus duplikat/mati; pisahkan transport/domain/data.
5. Tambahkan validasi/cancel/cleanup/err aman/route state.
6. Test terfokus + `gofmt` + `go vet` + lint + `go test -race`.
7. Review API/log/cfg/migrasi/rollback.

## Verifikasi

- Struktur -> owner + arah dep; tanpa transport leak.
- Input -> skema + bisnis + authz + guard DB.
- Err -> wrap + boundary stabil; tanpa disclosure sensitif.
- Async -> bounded/cancelled; tanpa race/deadlock/leak.
- Resource -> release rows/tx/body/file/ticker juga saat failure.
- Kualitas -> tests/gofmt/vet/lint/race/compat.

## Output

- Smell + root cause.
- Target owner/boundary + contract.
- Diff aman terkecil.
- Dampak behavior/test/validasi.
