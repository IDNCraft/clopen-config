---
name: idncraft-go-pro
description: "Use when building or debugging Go software, including APIs, gRPC/REST, microservices, CLIs, package architecture, context, errors, concurrency, and tests. Route deep refactors, performance, and security work to the matching specialist."
---
# Go Pro

## Kapan Dipakai

Default Go -> build/feature/package/API/CLI/review. Guardrail inti + routing spesialis. Concern mendalam -> hanya `go-*` yang cocok.

## Inti

- Go yang idiomatis -> sederhana/mudah dibaca/composable/eksplisit.
- Package per domain; owner jelas; tanpa dumping ground generik.
- Consumer interface kecil; terima interface, kembalikan concrete.
- Constructor injection; tanpa global mutable dep.
- Blocking/cancelable -> `context.Context` dulu; propagate, jangan pernah store.
- Err -> handle, wrap `%w`, klasifikasikan; tanpa panic untuk failure yang terduga.
- Goroutine -> owner/cancel/shutdown/jalur err/lifetime yang bounded.
- Cfg -> env/file/opts; business logic bebas cfg.
- Log -> terstruktur/actionable; tanpa secret/token/sensitive payload.
- Optimasi hanya dengan bukti profile/benchmark.

## Alur

1. Scope behavior, owner, deps, lifecycle, failure path.
2. Pilih boundary domain + transport/data; contract hanya bila berguna.
3. Impl terkecil yang koheren; ctx/err eksplisit.
4. Behavior test; table/subtest; fuzz/bench bila relevan.
5. Cek terfokus -> `gofmt`, `go vet`, lint, `go test -race`.
6. Concern mendalam -> satu spesialis; lewati checklist yang tidak terkait.

## Routing

| Kasus | Skill |
|---|---|
| Package split, handler/service/repo, interface, validasi, err, cleanup | `go-refactor` |
| Slow API/DB, N+1, query/index, CPU, heap, goroutine, pool, cache, profile | `go-perf` |
| Authn/z, SQLi, crypto, SSRF, path/upload, CORS, header, DoS, secret | `go-security` |

Hanya slice yang cocok; pertahankan inti `go-pro`.

## Gate

- Correctness -> err, ctx, owner, cancel, resource release.
- Maintainability -> domain pkg, contract kecil, tanpa kode duplikat/mati.
- Concurrency -> bebas race, bounded, teruji shutdown.
- Test -> behavior terfokus sebelum suite luas.
- Prod -> review gofmt/vet/lint/race + log/cfg.
- Sebelum commit -> race; perf -> bench; optimasi -> profile dulu.

## Hindari

- Err diabaikan, panic yang terduga, goroutine tak dikelola, cancel hilang.
- Interface besar/tak perlu, reflection tanpa alasan, global mutable state.
- Cfg hardcoded, optimasi prematur, kompleksitas tak perlu.

## Output

- Quick fix -> perubahan/risiko/validasi.
- Feature -> contract/owner/behavior/test/validasi.
- Review -> severity + dampak exploit/perf/refactor + test gap.
- Spesialis -> root cause/fix terkecil/bukti measurement/test.

Urutan feature Go -> analisis -> contract -> package -> impl -> table test -> rasional concurrency/arsitektur -> `gofmt`/`go vet`/`golangci-lint`/`go test -race`/bench bila relevan. Idiom/readability/maintainability/correctness/reliability Go > abstraksi cerdas.
