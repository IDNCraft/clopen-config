---
name: idncraft-next-refactor
description: "Use when refactoring Next.js/React architecture: App Router, component split, Server/Client boundaries, data/state, route states, caching, dynamic imports, layering, validation, concurrency, streaming, i18n, and maintainability."
---

# Next.js Refactor

## Kapan Dipakai

Refactor Next.js: App Router, split komponen, boundary Server/Client, data/state, route states, cache, dynamic import, layering, validasi, concurrency, streaming, i18n, maintainability.

Refactor React/TypeScript generik -> `refactor-web`.

## Aturan Refactor

### Arsitektur

- Fitur/domain > tipe file.
- Pertahankan file App Router: `page.tsx`, `layout.tsx`, `loading.tsx`, `error.tsx`, `not-found.tsx`, `route.ts`.
- UI/bisnis/data/validasi/integrasi -> boundary terpisah.
- Kode shared -> hanya untuk >1 konsumen nyata.
- Kompat behavior/API -> pertahankan kecuali req berubah.

### Layering + Ownership

- File >300 baris -> inspeksi; split hanya bila concern campur/boundary jelas.
- Route Handler -> parse + authn/authz + use case + res HTTP; tanpa bisnis/DB mentah.
- Server Action -> validasi + use case + hasil serializable; tanpa aturan duplikat.
- Service/use case -> aturan/orkestrasi/error map; tanpa `Request`/`Response`/transport Next.
- Repository -> hanya DB/API eksternal; tanpa bisnis/HTTP.
- Abstraksi shared -> hanya >1 konsumen nyata; tanpa base generik tanpa reuse.
- Prompt/system text panjang -> `.md`/template; tanpa inline di route/komponen.

### Validasi + Tipe

- Input user -> validasi skema di boundary Handler/Action.
- Validitas bisnis/scope authz -> service/use case; constraint DB -> guard final.
- TypeScript strict -> tanpa `any` implisit; inference skema/discriminated unions/state hasil bertipe.
- Kontrak error -> kode/status stabil; detail internal -> hasil client yang aman.

### Route Tree + Migrasi

- URL publik -> pertahankan; redirect/rewrites -> kontrak eksplisit.
- Pages -> App Router inkremental; ownership route jelas.
- Dynamic/parallel/intercepting -> boundary params/loading/error/auth terverifikasi.
- Nesting layout -> hanya state/data shared dengan ownership nyata; tanpa coupling tersembunyi.
- Hapus route/komponen lama -> path baru + rollback terverifikasi dulu.

### Server/Client

- Server Component default; Client -> state/event/effect/Browser API/lib khusus-client/realtime.
- Satu elemen interaktif != seluruh halaman `"use client"`.
- Kode server/secret/DB/layanan internal -> jangan pernah ke client.
- `server-only`/`client-only` -> tandai bila keamanan import perlu ditegakkan.
- Env -> server-only kecuali cfg publik eksplisit.
- Import graph -> tanpa bocor server->client; tanpa dep sirkular.

### Data + Rendering

- Fetch dekat owner; tanpa prop-drilling fetch.
- Req independen -> paralel; slice lambat -> Suspense/streaming.
- UI client berat -> `next/dynamic` bila justified.
- Data route -> loading/empty/error/success eksplisit.
- Cache -> owner/TTL/invalidasi/dampak stale; key auth/user/locale; tanpa bocor sensitif.
- Migrasi cache -> baseline hit/latency, stampede/eviction, invalidasi, fallback, rollback.

### Mutasi + State

- Action/Handler -> validasi -> authz -> bisnis -> res aman.
- URL -> state filter/search/pagination/shareable.
- Server -> DB/API; lokal -> UI sementara.
- Nilai computed -> tanpa duplikat state.
- Form -> pertahankan behavior pending/error/success/duplicate-submit.
- Optimistic update -> butuh rollback/recovery.

### Concurrency + Streaming

- Operasi server independen -> `Promise.all`; semantik failure eksplisit; tanpa partial success tak disengaja.
- Batch besar -> concurrency terbatas; tanpa `Promise.all` unbounded ke DB/API.
- Async -> propagasikan `AbortSignal`, timeout, cancellation; tanpa rejection tak tertangkap.
- Respons besar/kontinu -> Suspense/stream/stream Handler; disconnect client + cleanup.
- Backpressure -> tanpa buffer unbounded; tutup upstream saat abort/error.

### Konsistensi + Cleanup

- Query/validasi/error berulang -> repository/validator/error map shared; tanpa copy-paste.
- Fungsi -> satu concern/early return; hapus kode mati/commented + magic strings.
- Copy user -> i18n proyek; tanpa branching bahasa di komponen/action.
- Naming/import/folder -> konvensi lokal; hapus ref env/config tak terpakai/mati.

### UI + Design Tokens

- UI Next -> sumber design-token proyek.
- Server/Client -> token warna/tipe/spasi/radius/kontrol semantik yang sama.
- Nilai visual mentah -> hindari; token existing dulu.
- Token baru -> butuh semantik + owner; tanpa near-duplikat.
- Varian/state -> token map; perubahan tema -> update token.
- Audit UI -> nilai hardcoded/drift/state inkonsisten/regression screenshot.
- Token/art direction -> `frontend-design`; struktur -> skill ini.

### Risiko Refactor

- Scope authz/key-tag cache/serialisasi/status error -> permukaan kompat.
- Metadata SEO/canonical/robots/structured data -> cek ulang setelah pindah route.
- Analytics/logging/req ID/feature flag -> pertahankan observability.
- Hapus dep -> cari pemakaian transitif/env/config/fixtures/scripts.

## Alur Refactor

1. Audit route tree/ukuran/boundary/data/state/uji.
2. Audit validasi/authz/duplikat/i18n/lifecycle cancel/stream.
3. Klasifikasikan concern -> owner target.
4. Ekstrak unit koheren terkecil; pertahankan behavior; hapus kode mati/duplikat.
5. Tambah route states/validasi/cache/boundary.
6. Formatter -> lint -> typecheck -> uji -> build.
7. Review bundle + diff Server/Client; jalankan flow + cek rollback.

## Matriks Verifikasi

- Route -> URL/params/layout/loading/error/not-found.
- Data -> jumlah fetch/paralelisme/cache/invalidasi/serialisasi.
- Mutasi -> authz/validasi/pending/failure/recovery.
- Layering -> Handler/Action/use case/repository; tanpa bocor transport.
- Async -> concurrency terbatas/timeout/cancel/cleanup disconnect.
- Bundle client -> boundary/ukuran/hydration/browser API.
- Kualitas -> uji/a11y/SEO/i18n/log/build/rollback.

## Output

- Smell + root cause.
- Struktur target + boundary.
- Perubahan aman terkecil.
- Dampak behavior/uji/validasi.
