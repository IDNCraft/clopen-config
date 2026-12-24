---
name: idncraft-next-pro
description: "Use when implementing or debugging a Next.js app feature involving App Router or Pages Router, server/client boundaries, routing, data fetching, auth, API routes, middleware, accessibility, testing, or architecture. Route specialist performance, security, SEO, deployment, and deep-refactor work to the matching skill."
---

# Next.js Pro

## Kapan Dipakai

Default Next.js -> app, fitur, arsitektur, routing, alur data, implementasi, review.

Peran -> guardrail inti + routing spesialis. Skill dalam -> hanya untuk kasus yang cocok.

## Prinsip Inti

- App Router default; Pages Router -> hanya untuk dependensi lama.
- Pin versi Next.js yang didukung sebelum memakai API/konvensi sensitif versi.
- Fitur/domain > tipe file; kode shared setelah ada >1 konsumen nyata.
- UI/bisnis/data/validasi/integrasi -> boundary jelas.
- Server Component default; Client -> state/event/effect/Browser API/lib khusus-client/realtime.
- Satu elemen interaktif != seluruh halaman `"use client"`.
- Kode server/DB/secret/fs/layanan internal -> jangan pernah ke client.
- Fetch dekat owner; req independen -> paralel; slice lambat -> Suspense/streaming.
- Input eksternal -> anggap untrusted; validasi di boundary sistem.
- Action/Handler -> authn -> authz -> validasi -> bisnis -> res aman.
- UI hide != authz; cek ulang di boundary server/data.
- Data route -> state loading/empty/error/success.
- HTML semantik/keyboard/fokus terlihat/alt bermakna.
- Uji behavior; validasi terfokus sebelum cek luas.

## Baseline Rendering + Data

- Static -> data stabil/shared + cocok build/revalidate.
- Dynamic -> data session/cookie/header/current/user.
- Streaming -> slice lambat yang independen; konten berguna dulu.
- Satu slice dinamis != seluruh halaman; pisah boundary.
- Fetch dekat owner Server Component; tanpa prop-drilling fetch.
- Req independen -> paralel; `Promise.all` bila cocok.
- Slice lambat -> `Suspense`; tanpa spinner sehalaman.
- Cache -> owner/audiens/TTL/invalidasi/dampak stale.

## State Route

- `loading.tsx` -> UI pending segmen.
- `error.tsx` -> boundary error route yang recoverable.
- `not-found.tsx`/`notFound()` -> resource hilang.
- Empty -> hasil nol-data yang valid + aksi lanjut.
- Success -> konten utama + feedback mutasi.
- Param dinamis/search params -> validasi sebelum dipakai.

## Error Disclosure + UX

- Error -> state halaman/route/inline; toast != permukaan error utama.
- Prod -> pesan singkat aman + recovery; detail -> hanya log server.
- `error.tsx` -> boundary generik prod; tanpa detail stacktrace/SQL/path/token/provider.
- Dev -> detail debug boleh untuk diagnosis.
- Mutasi gagal -> pertahankan input aman; retry tanpa duplicate submit.

## Operasi Server

- Server Action -> authn -> authz -> validasi -> bisnis -> update cache -> hasil aman.
- Route Handler -> kontrak HTTP/status/res konsisten/serialisasi aman.
- Middleware/proxy -> hanya redirect ringan/locale/session hint/routing host-header.
- DB/bisnis berat -> lapisan service/data.
- Action/Handler != otomatis aman; boundary yang bisa dipanggil butuh cek.

## State + Form

- URL -> state filter/search/pagination/shareable.
- Server -> DB/API; lokal -> UI sementara; Context -> dependensi subtree nyata.
- Global store -> hanya untuk kompleksitas terbukti.
- Nilai computed -> derive; tanpa duplikat state.
- Form semantik native; validasi client -> feedback; validasi server -> kebenaran.
- Form -> guard pending/error/success/duplicate-submit.
- Mutasi destruktif -> konfirmasi + dampak.

## Baseline UI + Desain

- Subjek/audiens/tugas halaman -> definisikan dulu.
- Arah visual -> intensional/spesifik domain; tanpa default template.
- Tipografi/palet/spasi/radius/state -> token konsisten.
- Struktur -> hierarki; dekorasi butuh tujuan.
- Konten/media relevan; tanpa placeholder/hero generik.
- Copy -> bahasa aksi user-facing; tanpa jargon implementasi.
- Responsif -> mobile/desktop; dimensi stabil; tanpa overflow/overlap.
- Motion -> purposeful; hormati `prefers-reduced-motion`.
- Kontrol -> elemen semantik/ikon familiar/nama aksesibel/tooltip bila asing.
- Loading/empty/error -> state + aksi recovery.
- Token -> satu sumber; semantik sebelum nilai mentah.

## Konvensi App Router

- `page.tsx` -> halaman.
- `layout.tsx` -> layout shared.
- `loading.tsx` -> state loading.
- `error.tsx` -> boundary error route.
- `not-found.tsx` -> resource hilang.
- `route.ts` -> Route Handler.
- Route groups -> grouping tanpa perubahan URL.
- Intersepsi request -> `middleware`/`proxy` sesuai versi.

## Alur Kerja Inti

1. Scope req -> tujuan user/halaman/data/akses/kegagalan/uji.
2. Pilih route/mode render/owner data/boundary Server-Client.
3. Implementasikan slice fitur/domain terkecil yang koheren.
4. Tambah validasi/authz/state/penanganan error/kebijakan cache.
5. Jalankan uji/typecheck/lint/build terfokus.
6. Route-kan concern dalam ke satu spesialis; tanpa load skill luas.

## Routing Spesialis

| Kasus | Muat |
|---|---|
| Rendering/loading/bundle/cache/Core Web Vitals/profiling | `next-perf` |
| Authn/authz/cookies/CSRF/XSS/SSRF/CSP/headers/kebocoran secret | `next-security` |
| Metadata/canonical/robots/sitemap/OG/JSON-LD/indexation | `next-seo` |
| Migrasi App Router/split komponen/boundary/refactor data-state | `next-refactor` |
| WCAG/keyboard/fokus/screen reader/ARIA/kontras/motion | `next-accessibility` |
| Runtime/env/build/migrasi/health/observability/rollback | `next-deploy` |
| Arah visual/tipografi/palet/layout/motion/art direction | `frontend-design` |

Muat spesialis hanya untuk slice tugas yang cocok. Jaga konteks routing/inti `next-pro`.

## Quality Gate

- Concern keamanan -> `next-security`; tanpa bocor secret/error.
- Concern SEO -> `next-seo`; metadata publik + kebijakan crawl.
- Concern perf -> `next-perf`; ukur sebelum optimasi.
- Concern refactor -> `next-refactor`; pertahankan behavior + verifikasi boundary.
- Concern a11y -> `next-accessibility`; uji jalur keyboard + screen-reader.
- Concern deploy -> `next-deploy`; validasi rilis + rollback.
- Concern visual -> `frontend-design`; pertahankan arah subjek.
- Concern prod -> validasi env/build/migrasi/health/logging/rollback.

## Output

- Quick fix -> perubahan, risiko relevan, validasi.
- Fitur -> arsitektur, boundary, implementasi, state, uji, validasi.
- Review -> temuan severity, asumsi, gap uji, ringkasan.
- Tugas spesialis -> bottleneck/ancaman/gap SEO/refactor smell, perbaikan, pengukuran/uji.
- Req ambigu -> tanya sebelum keputusan arsitektur/bisnis.

Tanpa checklist irrelevan. Prioritas -> correctness, maintainability, security, UX, scalability.
