---
name: idncraft-resep-design
description: "Use when creating, revising, or approving RESEP design variants for a project workspace. Ask user to choose a Design System, then AI auto-selects hero pattern, navbar, CSS background, and assets based on PRD. Write briefs under the project's .drafts/RESEP workspace, wait for explicit user confirmation after the PRD/brief before racik (generating) design variants, and support explicit routing, revision, approval, preview, and opt-in Open Design arguments."
argument-hint: "[--role <ROLE>] [--product <PRODUCT>] [--brief <PATH>] [--type <PAGE_TYPE>] [--vertical <VERTICAL>] [--variants <N>] [--revise <THEME_CODE>|--approve <THEME_CODE>] [--opendesign] [--preview] <request>"
user-invocable: true
---

# IDNCraft RESEP Design

Jalankan workflow desain RESEP untuk workspace proyek aktif. RESEP mengacu
pada Design System kurasi (`DESIGN_SYSTEM/`) dan pola Platform spesifik (`sources/PLATFORMS/`).
Pakai PRD proyek sebagai product truth untuk racik varian desain.

## Kontrak Argumen

Invocation:

```text
/idncraft-resep-design [--role <ROLE>] [--product <PRODUCT>] [--brief <PATH>] [--type <PAGE_TYPE>] [--vertical <VERTICAL>] [--variants <N>] [--revise <THEME_CODE>] [--approve <THEME_CODE>] [--opendesign] [--preview] [request]
```

Argumen yang didukung:

- `--role <ROLE>`: pilih direktori role persis di bawah `.drafts/RESEP/`.
  Tanpa ini, pakai `.drafts/RESEP/SOFTWARE_ENGINEER/`. Pakai argumen ini saat
  role lain dimaksudkan.
- `--product <PRODUCT>`: pilih folder/PRD produk persis di bawah
  `BRIEF/` role yang di-resolve. Jangan menebak saat banyak produk cocok.
- `--brief <PATH>`: pilih path PRD persis relatif terhadap workspace aktif.
  Ia harus tetap di bawah `BRIEF/` role yang di-resolve dan tetap dicek terhadap
  `START.md`.
- `--type <PAGE_TYPE>`: berikan hint page-type, divalidasi terhadap
  direktori di `~/.agents/skills/idncraft-resep-design/sources/PLATFORMS/`.
  PRD dan router platform tetap otoritatif.
- `--vertical <VERTICAL>`: berikan hint vertical landing/service. Validasi
  terhadap pack terpilih; jangan berpura-pura pack dekat adalah persis.
- `--variants <N>`: set jumlah positif variants fase-1. Default
  satu bila dihilangkan. Nilai hanya mengubah count, bukan source rules.
- `--revise <THEME_CODE>`: masuk mode revisi untuk satu variant existing yang persis.
- `--approve <THEME_CODE>`: masuk mode approval untuk satu variant existing yang persis;
  setara dengan perintah teks `approve [THEME_CODE]`.
- `--opendesign`: opt-in ke cek ketersediaan Open Design dan gate delegasi
  setelah hasil lokal fase-1. Konfirmasi eksplisit user tetap dibutuhkan.
- `--preview`: tampilkan resolved routing, Design System terpilih, dan pilihan hero/navbar/assets.

Aturan argumen:

- Tolak unknown arguments, missing values, repeated single-value arguments,
  empty values, dan `--variants` non-positive/non-numeric.
- Tolak kombinasi `--revise` dengan `--approve` atau `--preview`.
- Tolak kombinasi `--approve` dengan `--preview` atau `--opendesign`.
- Tolak kombinasi `--preview` dengan `--opendesign`.
- Argumen hanya prefill keputusan routing dan lifecycle; tidak pernah mem-bypass
  source constraints, Design System selection, explicit approval, atau
  no-invent rules.
- Pilihan visual bukan argumen free-form. AI auto-pilih hero, navbar, CSS background, dan assets
  berdasarkan PRD. Design System dipilih user di step 2.

Examples:

```text
/idncraft-resep-design --product Acme --type LANDING --variants 3 Buat landing page booking
/idncraft-resep-design --brief .drafts/RESEP/DESIGNER/BRIEF/Acme/PRD.md --preview
/idncraft-resep-design --revise ACME-EDITORIAL "Hero terlalu generik; perkuat proof visual"
/idncraft-resep-design --approve ACME-EDITORIAL
/idncraft-resep-design --product Acme --variants 2 --opendesign Buat tiga arah homepage
/idncraft-resep-design --product Acme --type LANDING --variants 4 Buat empat variant landing page
```

## Aturan Non-Negotiable

- Baca `~/.agents/skills/idncraft-resep-design/sources/START.md`
  dulu. Ia global RESEP entrypoint dan wajib di-load sebelum file
  draft lokal proyek apa pun.
- Baca PRD proyek yang relevan sebelum memilih arah desain atau menulis
  variant.
- Bangun semua opsi desain mengacu pada katalog di
  `~/.agents/skills/idncraft-resep-design/DESIGN_SYSTEM` dan pola
  `~/.agents/skills/idncraft-resep-design/sources/PLATFORMS/`. Jangan mengarang token atau komponen di luar design system.
- Pakai `vscode_askQuestions` untuk satu pilihan Design System (step 2).
  AI auto-pilih hero, navbar, CSS background, dan assets berdasarkan PRD.
  Jangan ajukan pertanyaan terpisah untuk hero, layout, palette, typography, motion, atau variant count.
- Setiap pertanyaan pilihan wajib punya opsi `Auto` terakhir. `Auto` berarti AI
  memilih berdasarkan PRD dan source rules; ia tidak mengotorisasi
  pilihan arbitrer di luar source files.
- Setelah PRD/brief ditulis, berhenti dan tunggu konfirmasi eksplisit user
  sebelum meng-generate (racik) variant desain apa pun. Silence, jawaban Design System question,
  atau nilai `--variants` yang lebih awal bukan konfirmasi racik.
- Jaga working state proyek dan generated artifacts di direktori
  `.drafts/RESEP/<ROLE>/` yang di-resolve.
- Jangan pernah mengarang features, data, metrics, prices, ratings, testimonials,
  availability, people, assets, routes, atau API fields yang absen dari PRD.
  Scope yang tidak tercantum dalam PRD wajib masuk `Data Not Available / Do Not Invent`.
- Saat PRD diekstrak dari proyek existing, flows, loops, screens, commands, dan vocabulary nyata proyek
  adalah otoritatif. Mirror
  seperti yang didokumentasikan. Jangan tambah onboarding, signup, checkout, pricing,
  community, atau flow lain yang tidak dimiliki proyek, dan jangan
  "improve" cerita produk di luar sources-nya.
- Jangan buat `PLAYBOOK.md` atau `ERD.md` sebelum user eksplisit menulis
  `approve [THEME_CODE]`.
- Open Design adalah opt-in. Tanpa `--opendesign`, jangan cek, tanya tentang, atau
  delegasikan ke Open Design. Dengan `--opendesign`, cek ketersediaan tool saat ini
  dan tetap wajibkan konfirmasi eksplisit user sebelum delegasi.
- Jangan overwrite PRD, variant, atau approval artifact yang ada secara diam-diam.

## Paths

Skill sources, relatif terhadap direktori skill ini:

```text
~/.agents/skills/idncraft-resep-design/DESIGN_SYSTEM
~/.agents/skills/idncraft-resep-design/sources/PLATFORMS/
```

Project working tree:

```text
.drafts/RESEP/<ROLE>/
  BRIEF/
  CODING/
  DESIGN_RESULTS/
```

Global RESEP sources tinggal di bawah
`~/.agents/skills/idncraft-resep-design/sources/` (memiliki `PLATFORMS/` dan `START.md`).
Saat merujuk source di output, pakai logical path
`~/.agents/skills/idncraft-resep-design/DESIGN_SYSTEM...` atau `~/.agents/skills/idncraft-resep-design/sources/PLATFORMS/...`.

## Workflow

### 1. Resolve proyek dan baca entrypoint

1. Baca `~/.agents/skills/idncraft-resep-design/sources/START.md` lengkap
  sebelum file proyek apa pun. Jika hilang, berhenti dengan skill installation error.
2. Jika `--role` diberikan, resolve direktori role persis itu di bawah
  `.drafts/RESEP/`. Jika tidak, resolve
  `.drafts/RESEP/SOFTWARE_ENGINEER/`. Jika direktori role terpilih tidak
  ada, berhenti dengan missing-path message dan sarankan `--role <ROLE>`.
3. Perlakukan urutan dan rules `START.md` global sebagai otoritatif. Direktori
  role yang di-resolve hanya container lokal-proyek untuk `BRIEF/`, `CODING/`, dan
  `DESIGN_RESULTS/`; ia tidak butuh `START.md` sendiri.
4. Jika `--brief` diberikan, resolve path workspace-relative persis itu, wajibkan
  ia tetap di bawah `BRIEF/` role yang di-resolve, dan validasi terhadap
  `START.md`. Jika tidak, bila `--product` diberikan, resolve
  folder/PRD produk persis itu di bawah `BRIEF/` role yang di-resolve. Jika keduanya tidak
  diberikan, resolve PRD produk memakai struktur di `START.md`:
  `.drafts/RESEP/<ROLE>/BRIEF/{TYPE}/{PROJECT}/PRD.md`.
5. Jika user memulai produk baru dan belum ada PRD, inspeksi
   `BRIEF/_TEMPLATES/PRD.md`, tanya hanya blocking questions yang hilang, lalu
  tulis PRD produk baru di bawah direktori role yang di-resolve. Jangan pernah edit
  template.
  5a. **Mode ekstraksi** — saat user minta extract/derive PRD dari proyek
  existing ("extract PRD dari project ini"), delegasikan ke `idncraft-prd-extract`
  SKILL.md sebagai single source of truth; jangan definisikan ulang kontraknya di sini.
  Resep hanya mengonsumsi path PRD hasil untuk brief/redesign.
6. Jika `--revise <THEME_CODE>` diberikan, atau user merevisi
  variant existing, resolve satu folder hasil yang persis dan baca variant plus
  file variant canonical sebelum menanyakan pilihan baru.
7. Resolve Design System dari
  `~/.agents/skills/idncraft-resep-design/DESIGN_SYSTEM` (misal: `TRYLLE_AGENTIC.md`).
  Resolve Platform Pattern dari
  `~/.agents/skills/idncraft-resep-design/sources/PLATFORMS/` (misal: `sources/PLATFORMS/LANDING/`).

Jika project root atau PRD yang diharapkan tidak bisa di-resolve, berhenti dan nyatakan
missing path. Jangan menebak proyek lain atau diam-diam fallback ke saran
desain generik.

### 2. Ajukan pertanyaan Design System

Sebelum memilih hero, navbar, atau assets, tanyakan ke user mau pakai Design System mana.
Pakai `vscode_askQuestions` dengan format header `🎖️ Kapten — Pilih Design System`.

Baca semua file di `~/.agents/skills/idncraft-resep-design/DESIGN_SYSTEM/` dan tampilkan sebagai opsi:

- `TRYLLE_AGENTIC` — The Git platform where agents ship like engineers (Obsidian dark, precision engineering)
- `SUBTAPE_STUDIO` — Creative studio for connecting equipment (Warm terracotta, tactile minimalism)
- `BLUME_SIDECAR` — Monitor and improve coding agents (Warm cream editorial, serif+sans typography)
- `Auto — AI pilih design system berdasarkan PRD, product domain, target audience, dan brand positioning.`

Question harus Bahasa Indonesia, set `allowFreeformInput: true`.

Setelah user memilih (atau Auto), lanjut ke step 3 untuk AI memilih hero, navbar, dan assets yang tepat.

### 3. Pilih platform, hero pattern, navbar, dan assets

Setelah Design System terpilih, AI memilih semua komponen visual secara otomatis berdasarkan PRD:

1. **Identifikasi platform type** dari PRD atau argumen `--type` (misal: `LANDING`).

2. **Pilih Hero Pattern** dari `~/.agents/skills/idncraft-resep-design/sources/PLATFORMS/{TYPE}/HERO/`:
   - `COMMAND_CENTER` — Operational / telemetry / agent infrastructure
   - `SPLIT_PRODUCT` — Product UI preview / interactive diff
   - `TERMINAL_INTRO` — CLI / developer / install prompt
   - `KINETIC_WORDMARK` — High impact typography / bold statement
   - `PROOF_STACK` — Benchmark / social proof / metrics
   - `AGENT_ORCHESTRATION` — DAG pipeline / node communication
   - `MINIMAL_STATEMENT` — Clean single value proposition
   - `INTERACTIVE_PLAYGROUND` — Live code sandbox / interactive test
   - `FULL_BLEED_SHOWCASE` — Immersive visual / hardware canvas
   - `CYBER_PULSE` — Cyberpunk grid / network infrastructure

3. **Pilih Navbar Pattern** dari `~/.agents/skills/idncraft-resep-design/sources/PLATFORMS/{TYPE}/NAVBAR/`:
   - `FLOATING_GLASS` — Glassmorphism pill, elegant
   - `NEON_UNDERLINE` — Minimal dark with accent underline
   - `MINIMAL_PILL` — Ultra-minimal floating pill
   - `SPLIT_LEVEL` — Two-row with status indicator
   - `CENTERED_LOGO` — Logo centered, split nav
   - `GRADIENT_BORDER` — Gradient border accent
   - `MEGA_MENU` — Full-width mega dropdown (complex products)
   - `FLOATING_TABS` — Compact pill with dropdowns
   - `SIDEBAR_HYBRID` — Sidebar for dashboard contexts

4. **Pilih CSS Background** dari `~/.agents/skills/idncraft-resep-design/sources/PLATFORMS/{TYPE}/HERO/ASSETS/CSS/`:
   - `octa-starfield` — Deep space with stars and grid
   - `aurora-veil` — Northern lights, flowing colors
   - `neon-grid` — Cyberpunk grid with glowing nodes
   - `cosmic-dust` — Deep space with nebula
   - `liquid-chrome` — Metallic liquid surface
   - `plasma-orb` — Energy orb with pulse
   - `matrix-rain` — Digital rain effect
   - `holographic-wave` — Flowing iridescent waves
   - `cyber-pulse` — Cyberpunk grid with pulsing nodes

5. **Pilih Image/Video Assets** dari `~/.agents/skills/idncraft-resep-design/sources/PLATFORMS/{TYPE}/HERO/ASSETS/`:
   - Jika PRD menyediakan asset real, gunakan path real.
   - Jika tidak, gunakan CSS background atau fallback pattern.

**AI Selection Criteria:**
- Product domain & industry → match dengan visual metaphor design system
- Target audience → developer tools vs consumer vs enterprise
- Brand positioning → technical precision vs creative warmth vs editorial sophistication
- Content type → data-heavy vs visual-heavy vs text-heavy
- Conversion goal → demo signup vs purchase vs learn more

Catat semua pilihan (hero, navbar, CSS background, assets) beserta alasan di brief dan file variant canonical.


### 4. Terapkan Design System Tokens dan Rules

Baca file Design System terpilih di `~/.agents/skills/idncraft-resep-design/DESIGN_SYSTEM/` (misal: `TRYLLE_AGENTIC.md`).
Terapkan token dan aturan berikut secara konsisten ke hero, navbar, dan semua komponen:
- **Visual Theme & Atmosphere**: Filosofi visual, tone emosional, dan metafora.
- **Color Palette & Roles**: Canvas base, panel surface, interactive accents, text tiers.
- **Typography Rules**: Skala modular, letter-spacing (tracking), line-height, dan casing rules.
- **Component Stylings**: Varian tombol (Variant 1-4), specular bevel insets, card borders & padding.
- **Layout Principles**: Kontainer max-width, bento grid 12-kolom, ritme whitespace.
- **Depth & Elevation**: Level 0-4 (specular edge highlights vs blur shadows).
- **Do's and Don'ts**: Batasan kaku desain.
- **Responsive Behavior**: Strategi breakpoint, touch targets minimal 44px di mobile.
- **Agent Prompt Guide**: Token acuan dan template generasi komponen.


### 5. AI pilih arah desain

TREND.md tidak tersedia di source. AI memilih arah desain berdasarkan:
- PRD (product domain, target audience, conversion goal)
- Design System terpilih (visual theme, color palette, typography)
- Hero pattern yang sudah dipilih di step 3
- Navbar pattern yang sudah dipilih di step 3
- CSS background yang sudah dipilih di step 3

Catat semua keputusan desain beserta alasan di brief dan file variant canonical.
Jangan bertanya ke user tentang trend/visual direction — semua sudah di-resolve di step 2-4.

### 6. Tulis brief

Setelah semua komponen visual terpilih (Design System + Hero + Navbar + Assets):

- Pakai PRD produk existing hanya saat user meminta revisi atau
  run saat ini eksplisit mengupdate produk itu.
- Untuk produk baru, tulis
  `.drafts/RESEP/<ROLE>/BRIEF/{PRODUCT}/PRD.md` dan biarkan
  `BRIEF/_TEMPLATES/PRD.md` tidak berubah.
- Jangan overwrite PRD existing tanpa intent eksplisit user.
- Mode scope: `extract` (PRD via `idncraft-prd-extract`) → `SCOPE_DEFAULTS.md`
  DISABLED, mirror verbatim. `greenfield` (PRD baru / Scope Lock kosong) →
  propose defaults dari `SCOPE_DEFAULTS.md` per pack, label
  `Proposed — belum approved`, catat source path + reason per view di brief.
  `locked` (Scope Lock terisi) → pakai itu, jangan propose ulang.
- Catat page type, pack terpilih, goal, audience, opsi source terpilih,
  resolusi `Auto`, active constraints, data/assets tersedia, data
  tak tersedia, dan implementation notes.
- Biarkan canonical project fields dan exact technical names tidak berubah.
- Jaga brief reproducible oleh AI lain: sertakan source paths dan
  alasan tiap arah terpilih diterima.

Proyek boleh memakai folder nested `BRIEF/{TYPE}/{PROJECT}/PRD.md`. Ikuti
konvensi proyek yang ada saat berbeda dari simple product path;
jangan buat lokasi PRD kompetitor kedua.

### 7b. Tunggu konfirmasi racik

Setelah PRD/brief ditulis (baru atau update), berhenti. Tampilkan summary singkat
tentang path PRD/brief, Design System terpilih, pilihan hero/navbar/assets, scope proposal (approved vs proposed vs
ditolak), dan planned variant count, lalu
minta konfirmasi dengan `vscode_askQuestions` memakai question seperti
`🎖️ Kapten — Konfirmasi racik` dengan opsi:

- `Racik sekarang — lanjut generate variant desain` (scope terkunci: approved masuk
  Section Plan + Navigation Map, unapproved ke Do Not Invent);
- `Revisi PRD/brief dulu`;
- `Batal`.

Jangan generate variant desain apa pun (step 7) hingga user memilih
`Racik sekarang`. Jawaban `Revisi PRD/brief dulu` menjaga workflow di
brief loop: tanya apa yang direvisi, update PRD/brief dengan intent eksplisit,
lalu tanyakan konfirmasi ini lagi. `Batal` mengakhiri run dengan PRD/brief
dipertahankan. Silence bukan konfirmasi, begitu juga jawaban Design System
lebih awal. Skip gate ini hanya dalam mode `--preview`, `--revise`, atau `--approve`
runs, di mana gate mereka sendiri berlaku.

### 8. Generate hasil desain lokal

Jalankan step ini hanya setelah gate konfirmasi racik lolos.

**Asset & Media check:** baca `Image Assets` di
PRD/brief. Bila asset real sudah tersedia, gunakan path real; bila belum ada atau PRD melarang generated media, gunakan fallback pattern yang didefinisikan dalam platform hero spec.

**Asset Reuse Strategy:**
- **Image/Video files**: Copy dari `sources/PLATFORMS/LANDING/HERO/ASSETS/IMAGE/` atau `ASSETS/VIDEO/` ke draft folder sebelum import ke HTML. Jangan import langsung dari source folder.
- **CSS backgrounds/effects**: Extract dari `sources/PLATFORMS/LANDING/HERO/ASSETS/CSS/` dan embed inline di HTML atau dokumentasikan di `.md` variant. Jangan import CSS file langsung.
- **Rationale**: Draft folder harus self-contained dan portable. Assets fisik (image/video) perlu copy agar HTML bisa dibuka standalone. CSS patterns lebih baik didokumentasikan sebagai token/inline style agar variant tetap readable.

Racik varian dengan mengintegrasikan Design System terpilih (`DESIGN_SYSTEM/`) dan pola platform (`sources/PLATFORMS/`) ke dalam template hasil di `.drafts/RESEP/<ROLE>/DESIGN_RESULTS/`.

### Canonical Racik Output

Hasil akhir racik berupa satu file Markdown utuh dan satu file HTML standalone siap render untuk setiap variant.
Jangan menjadikan file ringkasan terpisah sebagai pengganti variant utama.

Urutan section wajib mengikuti format racik lengkap:

`Theme Code Name` -> `Variant Name` -> `Application Overview` -> `Brand Identity`
-> `Design System` -> `Core Concept` -> `Selected Components` -> page-type Experience
-> `Project Fit` -> `Visual Direction` -> `User Goals` -> `Content Inputs`
-> `Hard Constraints` -> `Brief Scope Lock` -> `Page Scope` -> `Experience Intensity`
-> `Hero Showpiece Direction` -> `Hero Alive Mechanism`
-> `Owner / Stakeholder Showcase Check` -> `Navigation / Header`
-> `Navigation Strategy` -> `Navigation Map` -> `Summary / Overview Strategy`
-> `Data Display Strategy` -> `Section Plan` -> `Component Direction`
-> `Layout System` -> `Palette` -> `Colors — Light Mode` -> `Colors — Dark Mode`
-> `Typography` -> `Spacing & Layout` -> `Radius` -> `Shadow / Elevation`
-> `Component Tokens` -> `Material / Surface` -> `Effects` -> `3D / Spatial`
-> `Particle / Ambient` -> `Background System` -> `Overlay System`
-> `Decoration System` -> `Interaction System` -> `Interaction Rules`
-> `Image Management Plan` -> `Imagery / Media Direction`
-> `Motion / Media Fallback` -> `Mobile Behavior` -> `Accessibility`
-> `Language & Tone` -> `Technical Requirements` -> `Expected Output`
-> `Project API Fit` -> `Data State Handling` -> `Data Used`
-> `Data Not Available / Do Not Invent` -> `Implementation Notes` -> `Why It Works` -> `Avoid`.

Section boleh menyesuaikan nama page type, tetapi detail tidak boleh diringkas
menjadi output pendek. Dashboard wajib memuat resource flows, routes, API fields,
tokens, state matrix, responsive behavior, accessibility, motion, dan constraints.
Nilai yang tidak tersedia wajib ditulis sebagai `Data Not Available / Do Not Invent`.

### Reference-Grade Quality Bar

Untuk semua racik LANDING/marketing, wajib default `racik-reference-grade` — tanpa tunggu user sebut referensi. Benchmark live berikut jadi patokan kualitas visual + struktur:

- `https://trylle.com/home`
- `https://v0-optimus-delta.vercel.app/`
- `https://v0-compute-11.vercel.app/`
- `https://v0-irl-landing-template-is.vercel.app/`
- `https://v0-gigi-energy-drink-landing-page.vercel.app/`
- `https://v0-modern-agentic.vercel.app/`

Referensi hanya untuk mengabstraksikan pola, bukan menyalin copy, asset, logo,
layout pixel, atau identitas brand. Racik wajib melewati benchmark berikut:

- First viewport punya subject nyata, thesis headline, supporting copy, dan satu CTA.
- Hero punya signature visual/interaction yang relevan dengan produk, bukan kumpulan card generik.
- Page punya argument chain lengkap: problem -> mechanism -> capabilities -> workflow/proof -> objection handling -> CTA.
- Selling page punya cukup depth untuk menjawab evaluasi buyer; jangan berhenti di hero + tiga card.
- Copy menjual outcome dan specificity; semua angka, proof, pricing, logo, dan claim harus PRD-backed.
- Visual identity dibentuk oleh typography, composition, media, and motion; bukan hanya ganti warna.
- Include product evidence, workflow explanation, trust/security, integration/ecosystem, and final CTA bila relevan dan datanya tersedia.
- Bila data/proof belum tersedia, gunakan honest placeholder state atau hilangkan section; jangan mengisi angka palsu.
- Audit desktop dan mobile; cek hierarchy, density, contrast, overflow, CTA visibility, and reduced motion.

Sebelum menyajikan hasil, lakukan self-critique terhadap enam benchmark:
`memorability`, `selling clarity`, `product evidence`, `visual signature`,
`content depth`, dan `conversion path`. Variant yang hanya terlihat seperti
dashboard demo atau template SaaS pendek dianggap belum selesai.

### HTML Deliverable Contract

Jika request mengandung `HTML`, `html`, `bikin halaman`, `buat website`, `buatin html`,
atau `bikin HTML-nya`, otomatis terapkan `racik-html` + `racik-reference-grade`: setelah racik variant Markdown buat juga file runnable 1:1 tanpa konfirmasi tambahan:

```text
.drafts/RESEP/<ROLE>/DESIGN_RESULTS/[PAGE_TYPE]/[DOMAIN]/[VARIANT_CODE]/
  [VARIANT_CODE].md
  [VARIANT_CODE].html
```

HTML wajib:

- Standalone dan bisa dibuka langsung via `file://` tanpa build step wajib.
- Mengimplementasikan seluruh section penting dari variant, bukan mockup hero saja.
- Memakai semantic HTML, one H1, accessible labels, visible focus, keyboard flow,
  responsive mobile layout, dan `prefers-reduced-motion`.
- Memuat selling copy dan CTA sesuai variant; CTA harus menuju URL nyata bila tersedia.
- Bila URL/flow CTA belum tersedia, jangan berpura-pura submit sukses; tampilkan
  status jujur dan tandai destination sebagai `Data Not Available / Do Not Invent`.
- Memakai CSS custom properties untuk tokens; hindari style ad hoc berulang.
- Menyediakan meaningful interaction: nav/menu, CTA feedback, section links,
  hover/focus states, and any product demo state promised by the variant.
- Menggunakan real/approved/generated media bila tersedia; bila tidak, gunakan
  semantic CSS/HTML product visual dengan fallback, bukan stock image placeholder.
- Divalidasi dengan browser pada desktop dan viewport mobile: title, H1, nonblank
  hero, no horizontal overflow, CTA behavior, and responsive navigation.

Untuk HTML landing, target kualitas adalah halaman marketing lengkap seperti
referensi benchmark: hero, capability, workflow, proof/trust, product evidence,
objection handling bila source tersedia, dan final CTA. Jangan menghasilkan
landing satu layar yang berhenti setelah tiga card.

Pakai `--variants <N>` bila diberikan; jika tidak default satu variant. Untuk setiap variant:

- Tiap variant mengembangkan Design System terpilih lewat kombinasi
  pick berbeda (hero, layout rhythm, palette strategy, typography) sehingga tidak ada
  variant yang sekadar color swap dari lainnya.
- AI melakukan distribusi dan pemilihan komponen secara otomatis berdasarkan PRD,
  mencatat reasoning-nya di file variant.

Simpan hasil fase 1 di bawah path page-type/domain yang didefinisikan `RACIK.md`:

```text
.drafts/RESEP/<ROLE>/DESIGN_RESULTS/
  [PAGE_TYPE]/[DOMAIN]/[VARIANT_CODE]/
    [VARIANT_CODE].md
```

  Dalam mode `--preview`, berhenti setelah menyajikan resolved routing, Design System
  terpilih, dan pilihan hero/navbar/assets. Jangan tulis brief atau variants, dan jangan
  cek atau panggil Open Design.

Untuk setiap variant:

- Mulai file dengan `# [THEME_CODE]`.
- Tulis semua section canonical di atas dalam file variant yang sama.
- Sertakan source path dan alasan untuk setiap acuan Design System dan Platform pattern.
- Pertahankan struktur variant lengkap yang disyaratkan oleh Design System terpilih dan
  Platform hero pattern.
- Sertakan `Project Fit`, `Experience Intensity`, `Hero Showpiece Direction`,
  `Hero Alive Mechanism`, `Owner / Stakeholder Showcase Check`, `Image
  Management Plan`, `Motion / Media Fallback`, `Data Used`, `Data Not
  Available / Do Not Invent`, dan `Implementation Notes`.
- Sertakan source path untuk setiap keputusan shortlist penting.
- Approved scope wajib masuk Section Plan + Navigation Map + Data State per view;
  scope tak approve dilarang masuk plan, tulis di Do Not Invent.
- Jelaskan kenapa kombinasi bekerja, trade-offs, dan token implementation di file variant
  yang sama.
- Hormati kepemilikan data PRD, section contracts, aksesibilitas, perilaku responsive,
  perilaku reduced-motion, dan boundaries komponen existing.
- Jaga generated copy tetap source-backed. Tandai proof tak tersedia sebagai
  `Data Not Available / Do Not Invent`.
- Pertahankan folders hasil existing; buat variant code baru saat target
  sudah ada kecuali user eksplisit meminta revisi.

Jika HTML diminta, validasi file `.html` secara browser sebelum menyajikan hasil.
Jalankan minimal satu desktop check dan satu mobile check; cek CTA, menu mobile,
horizontal overflow, dan first-viewport rendering.

Setelah menulis tiap spec variant, jalankan langkah quality wajib sebelum
menyajikan hasil:

1. **Gate Design System self-review** — baca ulang variant terhadap aturan
   Design System terpilih (typography tuning, spacing scale,
   specular highlights, contrast, performance guards, touch targets 44px). Catat pass di section `Review Gate` dalam file variant.

Setelah fase 1, minta feedback untuk setiap variant yang dihasilkan.
Revisi spec atas feedback. Lanjutkan
feedback loop di setiap respons berikutnya hingga user menulis
`approve [THEME_CODE]`. Silence bukan approval.

### 9. Artefak approval

Saat user menulis `approve [THEME_CODE]` atau memanggil
`--approve <THEME_CODE>`:

1. Resolve variant code yang persis dan tolak match ambigu.
2. Baca approved variant, PRD, dan
   approval templates.
3. Generate hanya `PLAYBOOK.md` dan `ERD.md` milik approved variant.
4. Ikuti `RACIK.md` untuk lokasi ERD saat ini. Dalam workflow RESEP
   saat ini, ERD produk berada di bawah folder `BRIEF/` produk; jangan
   mengasumsikan ia di dalam `DESIGN_RESULTS/`.
5. Jaga `ERD.md` dalam DBML dan turunkan hanya dari fitur PRD dan flow approved
   variant.
6. Buat `PLAYBOOK.md` spesifik untuk hero type yang di-approve, media needs, asset
   platforms, fonts, implementation order, dan fallback plan.
7. Sertakan **token contract** siap-paste di `PLAYBOOK.md`: blok CSS custom
   properties (atau blok Tailwind v4 `@theme` sesuai stack proyek)
   mencakup color, type scale, spacing, radius, shadow, motion duration dan
   easing — values di-copy persis dari approved variant spec, plus
   CRAFT state matrix (default/hover/focus/active/disabled/loading/error/
   success/empty) untuk kelas komponen yang diperkenalkan variant. Implementer
   paste tokens dulu dan tidak pernah re-derive values dari prosa.
8. Jangan pernah generate approval artifacts untuk variants yang belum di-approve.

### 10. Gate delegasi Open Design

Open Design adalah adapter opsional setelah hasil lokal fase 1 ada. Section
ini aktif hanya saat invokasi menyertakan `--opendesign`. Generate brief dan variant lokal
wajib tetap bisa dipakai tanpanya.

Kontrak invokasi:

- Tanpa `--opendesign`, selesaikan workflow lokal tanpa cek ketersediaan Open
  Design dan tanpa mengajukan pertanyaan delegasi.
- Dengan `--opendesign`, cek ketersediaan setelah hasil lokal fase 1, tampilkan
  summary delegasi, dan minta konfirmasi eksplisit sebelum run.

1. Dengan `--opendesign`, cek apakah kapabilitas Open Design tersedia di sesi
   saat ini. Jangan hardcode binary path, version, socket, credential,
   endpoint, project id, atau URL dari konfigurasi MCP lokal.
2. Jika tak tersedia, lanjut lokal dan laporkan `Open Design unavailable`.
3. Jika tersedia, summary-kan variant persis, PRD/brief, keputusan source,
   constraints, kebutuhan asset, intended output path, dan acceptance
   criteria.
4. Minta konfirmasi eksplisit dengan `vscode_askQuestions` sebelum delegasi.
   Pakai question seperti `🎖️ Kapten — Delegasi Open Design` dengan opsi:
   - `Delegasikan ke Open Design Cloud sekarang`;
   - `Lanjutkan lokal saja`.
5. Jangan mulai Open Design run sebelum user memilih delegasi.
6. Untuk artefak baru, ikuti lifecycle saat ini: collect/confirm brief,
   lalu start run. Untuk refinement, pakai ulang project/artifact aktif hanya
   saat cocok dengan variant terpilih.
7. Teruskan PRD/brief, variant terpilih, keputusan source, constraints, kebutuhan
   asset, output path, dan acceptance criteria ke delegasi.
8. Jaga hasil `.drafts` lokal utuh. Jangan overwrite diam-diam dengan
   delegated output. Tulis delegated output hanya ke path yang disepakati eksplisit,
   lalu validasi files dan status run.
9. Jika delegasi gagal atau dibatalkan, pertahankan hasil lokal dan laporkan
   blocker. Jangan retry otomatis.

Pakai hanya nama produk `Open Design Cloud` dan `Local Codex` di messages
user-facing. Jangan pernah ekspos internal run ids, draft ids, nonces, atau runtime paths.

## Penanganan Kegagalan

Berhenti dengan message ringkas dan actionable saat:

- `~/.agents/skills/idncraft-resep-design/sources/START.md` hilang;
- PRD proyek tidak bisa di-resolve;
- page pack terpilih hilang atau ambigu;
- arah desain yang diminta membutuhkan data atau assets tak tersedia;
- output existing akan tertimpa tanpa intent eksplisit;
- scope konflik (user tolak defaults tapi minta lengkap, atau request vs Scope Lock
  bertentangan) — tanya ulang, jangan tebak;
- delegasi Open Design diminta tapi kapabilitasnya tak tersedia;
- approval code tidak cocok dengan tepat satu variant existing.

Pertahankan outputs lokal kapan pun integrasi opsional gagal.

## Checklist Validasi

Sebelum mengklaim workflow selesai:

- Verifikasi nama folder skill dan frontmatter `SKILL.md` cocok dengan
  `idncraft-resep-design`.
- Verifikasi argumen yang didukung ter-parse deterministik, menolak kombinasi invalid/konflik,
  dan mempertahankan gates mandatory question, approval, dan no-invent.
- Verifikasi `~/.agents/skills/idncraft-resep-design/DESIGN_SYSTEM` dan `~/.agents/skills/idncraft-resep-design/sources/PLATFORMS/` memuat katalog spesifikasi lengkap.
- Verifikasi `~/.agents/skills/idncraft-resep-design/sources/START.md`
  tetap entrypoint proyek pertama dan mengarahkan agents ke lokasi source
  global.
- Verifikasi `BRIEF/` dan `DESIGN_RESULTS/` masih memuat working
  files existing setelah migrasi source.
- Latih flow desain baru: PRD -> Design System question -> AI pilih hero/navbar/assets -> brief -> konfirmasi racik -> variants lokal, dan konfirmasi tidak ada
  variant yang di-generate sebelum gate konfirmasi lolos.
- Konfirmasi setiap file variant fase-1 diakhiri record `CRAFT Gate`;
  konfirmasi CRAFT self-review jalan sebelum hasil disajikan, bukan setelah
  feedback.
- Konfirmasi `PLAYBOOK.md` yang di-approve membawa blok token contract dengan
  values identik dengan spec yang di-approve (spot-check 5 tokens).
- Konfirmasi variant dashboard memuat struktur penuh `DASHBOARD/VARIANT_RULES.md`
  (bukan ringkas): Overview, Brand, Design System, Visual, Goals, Inputs, Scope Lock,
  Page Scope, Nav/Header + Map, Summary + Display Strategy, Section Plan, Component +
  Tokens, Spacing, Colors Light + Dark, Type Scale, Radius, Shadow, Imagery Direction,
  Motion tokens, Interaction Rules, A11y, Language, Technical, Expected Output, API Fit.
- Konfirmasi Design System question menawarkan semua design system yang tersedia
  (TRYLLE_AGENTIC, SUBTAPE_STUDIO, BLUME_SIDECAR) dengan opsi `Auto`, dan AI
  auto-pilih hero/navbar/assets berdasarkan PRD setelah Design System terpilih.
- Latih kasus PRD/page-pack/data hilang dan konfirmasi skill berhenti alih-alih
  mengarang.
- Latih mode ekstraksi via `idncraft-prd-extract`: konfirmasi delegasi,
  tiap statement PRD membawa source path proyek, flow di-mirror tanpa
  added steps, ekspektasi undocumented mendarat di
  `Data Not Available / Do Not Invent`.
- Latih scope defaults: greenfield kosong → propose tercatat + lock di gate;
  extract → no propose; unapproved → DNAnI; nav map cover approved scope.
- Latih path Open Design tersedia/tak tersedia dan konfirmasi delegasi
  diblokir hingga konfirmasi eksplisit.
- Latih `approve [THEME_CODE]` dan konfirmasi hanya approved variant yang dapat
  `PLAYBOOK.md` dan `ERD.md`.
- Jalankan focused executable check setelah edits. Jangan klaim sukses hanya dari diff.
