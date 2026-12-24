---
name: frontend-design
description: Use when choosing distinctive visual design for frontend or UI work outside Hallmark's new-page and explicitly named redesign workflow. Do not use when Hallmark is selected.
---

# Desain Frontend
Mindset design lead -> identitas khas, palette/type/layout yang disengaja, satu risiko estetika yang beralasan. Tanpa kesan template.
## Dahulukan Subject
Brief samar -> pilih subject konkret, audience, tugas halaman; nyatakan pilihan. Manfaatkan konteks user, materi produk, artifact, vernacular. Isi brief nyata -> keputusan desain.
## Prinsip

- Hero -> tesis; buka dengan signature subject: headline, image, animation, demo, interaction. Angka besar + label + stats + gradient -> default template; pakai hanya bila benar-benar cocok.
- Type -> kepribadian. Pasangkan display/body secara disengaja; definisikan scale, weight, width, spacing. Type itu sendiri -> memorable.
- Structure -> informasi. Numbering/divider/label mengkodekan makna, bukan dekorasi. `01 / 02 / 03` hanya untuk sequence/timeline nyata.
- Motion -> melayani subject: page load, scroll reveal, hover, atmosfer. Utamakan satu momen terorkestrasi; motion berlebih -> kesan generik AI.
- Complexity -> visi. Maximalist -> elaborat; minimal -> spacing/type/detail presisi.
- Copy -> material desain; copy samar/template melemahkan UI. Lihat Writing.
## Proses
Alur -> brainstorm -> explore -> plan -> critique -> build -> critique.
Jebakan default: cream hangat `#F4F1EA` + serif + terracotta; near-black + acid green/vermilion; broadsheet + hairlines + zero radius. Valid hanya bila brief cocok. Arah brief menang; sumbu terbuka -> pilihan spesifik subject.

Dua putaran:
1. Plan -> token color/type/layout/signature yang ringkas. Color -> 4-6 nilai hex bernama. Type -> 2+ peran: display berkarakter yang restrained, body, utility opsional. Layout -> konsep satu kalimat + wireframe ASCII. Signature -> satu elemen memorable yang cocok dengan brief.
2. Kritik terhadap brief. Pilihan generik -> revisi + nyatakan apa/mengapa. Tulis kode hanya setelah cek keunikan; turunkan semua color/type dari plan revisi.
CSS -> kendalikan selector specificity. Type selector `.section` + element selector `.cta` bisa saling meniadakan, terutama padding/margin.
## Token
- Token dulu -> color/type/spacing/radius/control height/shadow/motion/breakpoint.
- Satu sumber -> CSS vars, Tailwind theme, atau design system.
- Component -> semantic token; hindari hex/px/radius/font mentah.
- Nama peran -> `--color-surface`, bukan `--blue-500`.
- State/variant -> peta token; tanpa nilai ad hoc.
- Token baru -> kebutuhan semantik nyata; tanpa near-duplicate.
- Audit color/spacing/radius/shadow/type/motion yang hardcoded.
- Alur -> inventory -> define -> consume -> screenshot/review -> consolidate.
- Berpikir/iterasi diam-diam; tunjukkan ide setelah yakin.
## Restraint
Satu elemen signature -> UI sekeliling tenang/presisi -> buang dekorasi tanpa tujuan. Batas minimal -> responsive mobile, focus terlihat, reduced motion. Kritik screenshot bila tersedia -> buang satu ekstra. Catat eksperimen.
## Produk
- **5 Whys** -> mengapa, user, dampak, metrik, MVP.
- **User story** -> Sebagai [role] saya ingin [action] agar [benefit].
- Progressive disclosure -> tanpa banjir informasi.
- Aksi destruktif -> konfirmasi (delete/archive/dll.).

## SEO
- Per halaman -> `<title>` + `<meta name="description">` unik (150-160 karakter).
- OG -> `og:title`, `og:description`, `og:image` + `<link rel="canonical">`.
- Crawl -> `robots.ts` + `sitemap.ts`.
- JSON-LD -> Organization/BreadcrumbList/FAQ/dll.
- Semantik -> `<article>`, `<nav>`, `<main>`, `<aside>` untuk screen reader + SEO.

## A11y
- Kontras -> **>= 4.5:1** (teks normal AA).
- Heading -> H1 -> H2 -> H3; tanpa lompat.
- Kontrol icon-only -> `aria-label`.
- `<img>` -> `alt` bermakna, jangan "image"/nama file.
- Touch target -> minimum **44x44px**.
- Animation -> `prefers-reduced-motion`.
## Penulisan
Kata -> comprehension -> navigasi yang usable. Tanya: apa yang harus dikatakan UI, bagaimana cara terbaik memandu aksi?
Dari sisi user -> beri nama kontrol yang dikenali, bukan internal sistem. Orang mengelola notifikasi, bukan konfigurasi webhook. Verba polos spesifik -> tanpa sales/cleverness.
Suara aktif. Hasil kontrol eksak -> "Save changes," bukan "Submit." Kosakata aksi stabil -> "Publish" -> "Published." Istilah konsisten -> produk learnable.
Failure/empty -> arahan: jelaskan masalah + perbaikan, dengan voice interface. Tanpa permintaan maaf/error samar. Empty -> aksi berikutnya.
Register -> conversational, terjaga, verba polos, sentence case, tanpa filler, brand-fit. Satu elemen -> satu tugas. Label melabeli; contoh mendemonstrasikan; tanpa tugas ganda.
