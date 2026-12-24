---
name: idncraft-next-seo
description: Use when implementing or reviewing Next.js SEO, including metadata, dynamic titles, canonical URLs, robots/sitemap, Open Graph/Twitter, JSON-LD, i18n/hreflang, crawl/indexation, or semantic HTML.
---

# SEO Next.js
## Kapan Dipakai
SEO Next.js publik -> metadata, title/description dinamis, canonical, OG/Twitter, `robots.ts`, `sitemap.ts`, JSON-LD, locale, indexation.
Privat/auth/error -> default `noindex` sesuai kebutuhan produk.
## Fondasi Portabel
- Identitas situs -> sentralkan `SITE_URL`, nama situs, deskripsi, locale, author, handle sosial, image OG, dan token verifikasi dalam satu modul konstanta SEO.
- Canonical URL -> pakai satu builder `canonicalUrl(path)` untuk canonical, sitemap, robots, Open Graph, Twitter, RSS, dan URL JSON-LD; jangan concat base URL manual.
- Builder murni -> jaga builder route metadata, sitemap, robots, RSS, dan JSON-LD tetap netral-framework; jaga tipe `Metadata` Next.js atau tipe framework lain di adapter tipis.
- React/Vite -> umpankan shape metadata polos yang sama ke head manager dan generate `sitemap.xml`/`robots.txt` saat build bila route publik dan indexable.
- Permukaan discovery -> turunkan entri sitemap dan robots dari konten/route publik sama yang dirender app; deduplikasi URL absolut dan kecualikan permukaan privat, preview, API, dan internal-search.
- Structured data -> emit hanya skema yang terlihat, faktual, spesifik-halaman; pakai nilai `@id` entitas stabil alih-alih duplikasi field antar objek JSON-LD.
- RSS -> tambah hanya bila produk menerbitkan feed konten nyata; skip untuk dashboard privat dan permukaan app-only.
## Aturan
### Metadata
- App Router -> `metadata` statis atau `generateMetadata`.
- Title + description -> unik, spesifik-konten, user-facing.
- Route dinamis -> validasi params/data -> metadata.
- Layout parent -> default; child -> override spesifik.
- `metadataBase` -> sekali per origin deployment; tanpa localhost nyasar.
- Template title -> suffix/prefix brand konsisten; tanpa judul duplikat.
- Fetch metadata -> cache/revalidate; tanpa output secret/privat.
### Canonical + Crawl
- Canonical URL -> absolut, stabil, satu URL preferen.
- Redirect/alias/query duplikat -> kebijakan canonical eksplisit.
- `robots.ts` -> blokir privat/admin/preview/internal search.
- `sitemap.ts` -> hanya URL publik, canonical, indexable.
- `noindex` -> kebijakan HTTP/halaman untuk privat/unauthorized/soft-deleted/preview.
- 404/410 -> resource hilang; tanpa success status soft-404.
- Facet/search/filter/pagination -> kebijakan crawl + canonical eksplisit.
### i18n
- URL locale -> satu canonical per bahasa/region.
- Alternates/`hreflang` -> locale/URL valid resiprokal; tanpa mixed content.
- Default locale/fallback -> metadata/redirect/sitemap prediktabel.
- OG image/title/description lokal -> locale cocok bila didukung.
### Social + Structured Data
- Open Graph + Twitter -> title/description/image/URL konsisten.
- Image -> URL absolut valid, dimensi layak, konten bermakna.
- JSON-LD -> skema konten-terlihat; sanitasi serialisasi.
- Tanpa rating palsu/keyword tersembunyi/structured data duplikat.
### Struktur Konten
- Satu H1; urutan -> H1 -> H2 -> H3.
- HTML semantik -> `main`, `nav`, `article`, `section`.
- Link deskriptif; alt image bermakna.
- Route locale -> `hreflang`/alternates bila didukung.
### Konten Indexable
- Halaman publik -> konten render bermakna; tanpa tunggu khusus-client.
- Auth/privat/duplikat/search -> noindex/blocked sesuai kebijakan.
- Structured data -> terlihat, faktual, spesifik-halaman; tanpa keyword stuffing.
- Pagination/infinite scroll -> halaman canonical crawlable bila layak-index.
## Audit
1. Identifikasi route publik/indexable.
2. Cek sumber metadata + inheritance.
3. Verifikasi canonical/robots/sitemap/OG/JSON-LD.
4. Inspeksi HTML final + preview sosial.
5. Uji route duplikat/privat/preview/locale/error.
6. Cek status, origin canonical, robots, URL sitemap, validitas JSON-LD.
7. Preview mobile/sosial -> tanpa metadata secret/placeholder/localhost.
## Output
- Status indexation.
- Gap metadata/canonical/crawl.
- Perubahan route/file minimal.
- Hasil validasi.
