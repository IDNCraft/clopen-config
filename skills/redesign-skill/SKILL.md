---
name: redesign-skill
description: Use when refining an existing website or app while preserving structure and behavior, especially for targeted polish without Hallmark. Route an explicitly named full Hallmark redesign to Hallmark.
---

# Skill Redesign

## Cara Kerja

Saat diterapkan ke proyek existing, ikuti urutan ini:

1. **Scan** — Baca codebase. Identifikasi framework, metode styling (Tailwind, vanilla CSS, styled-components, dll.), dan pola desain saat ini.
2. **Diagnose** — Susuri audit di bawah. Daftar setiap pola generik, titik lemah, dan missing state yang ditemukan.
3. **Fix** — Terapkan upgrade terarah dengan stack existing. Jangan rewrite dari nol. Improve yang ada.

## Audit Desain

### Typography

Cek masalah ini dan perbaiki:

- **Font default browser atau Inter di mana-mana.** Ganti dengan font berkarakter. Opsi bagus: `Geist`, `Outfit`, `Cabinet Grotesk`, `Satoshi`. Untuk proyek editorial/kreatif, pasangkan serif header dengan sans-serif body.
- **Headline kurang presence.** Perbesar size untuk display text, rapatkan letter-spacing, kurangi line-height. Headline harus terasa berat dan disengaja.
- **Body text terlalu lebar.** Batasi lebar paragraf kira-kira 65 karakter. Naikkan line-height agar readable.
- **Hanya weight Regular (400) dan Bold (700).** Hadirkan Medium (500) dan SemiBold (600) untuk hierarki lebih halus.
- **Angka dalam proportional font.** Pakai monospace font atau aktifkan tabular figures (`font-variant-numeric: tabular-nums`) untuk interface padat data.
- **Tanpa penyesuaian letter-spacing.** Pakai negative tracking untuk header besar, positive tracking untuk small caps atau label.
- **Subheader all-caps di mana-mana.** Coba lowercase italics, sentence case, atau small-caps sebagai gantinya.
- **Kata yatim.** Satu kata sendirian di baris terakhir. Perbaiki dengan `text-wrap: balance` atau `text-wrap: pretty`.

### Color dan Surfaces

- **Background `#000000` murni.** Ganti dengan off-black, dark charcoal, atau tinted dark (`#0a0a0a`, `#121212`, atau dark navy).
- **Accent color oversaturated.** Jaga saturation di bawah 80%. Desaturasi accent agar blend dengan neutrals, bukan berteriak.
- **Lebih dari satu accent color.** Pilih satu. Buang sisanya. Konsistensi mengalahkan variasi.
- **Campur gray hangat dan dingin.** Patuhi satu famili gray. Tint semua gray dengan hue konsisten (warm atau cool, bukan keduanya).
- **Estetika "AI gradient" ungu/biru.** Ini fingerprint desain AI paling umum. Ganti dengan neutral base dan satu accent yang dipertimbangkan.
- **`box-shadow` generik.** Tint shadow agar match hue background. Pakai colored shadow (mis. dark blue shadow di atas background biru) alih-alih hitam murni opacity rendah.
- **Desain flat tanpa texture.** Tambah noise halus, grain, atau micro-pattern ke background. Vektor flat murni terasa steril.
- **Gradient rata sempurna.** Pecah uniformity dengan radial gradient, noise overlay, atau mesh gradient alih-alih fade linear 45 derajat standar.
- **Arah lighting inkonsisten.** Audit semua shadow agar mengisyaratkan satu light source yang konsisten.
- **Section gelap acak di halaman light mode (atau sebaliknya).** Satu section background gelap yang memutus halaman light terlihat seperti kecelakaan copy-paste. Komit ke full dark mode atau jaga tone background konsisten. Jika butuh kontras, pakai shade sedikit lebih gelap dari palette sama — bukan lompat tiba-tiba ke `#111` di tengah halaman cream.
- **Section kosong, flat, tanpa depth visual.** Section yang hanya teks di atas background polos terasa belum jadi. Tambah background imagery berkualitas (blurred, overlaid, atau masked), pola halus, atau ambient gradient. Pakai source placeholder reliabel seperti `https://picsum.photos/seed/{name}/1920/1080` bila asset nyata belum ada. Eksperimen dengan background image di balik hero section, feature block, atau CTA — bahkan foto full-width halus opacity rendah menambah presence.

### Layout

- **Semua centered dan simetris.** Pecah simetri dengan offset margin, aspect ratio campuran, atau header left-aligned di atas content centered.
- **Tiga kolom card sama sebagai feature row.** Ini layout AI paling generik. Ganti dengan zig-zag 2 kolom, asymmetric grid, horizontal scroll, atau masonry layout.
- **Pakai `height: 100vh` untuk full-screen section.** Ganti dengan `min-height: 100dvh` agar layout tak lompat di browser mobile (bug viewport iOS Safari).
- **Matematika persentase flexbox kompleks.** Ganti dengan CSS Grid untuk struktur multi-kolom reliabel.
- **Tanpa container max-width.** Tambah constraint container (sekitar 1200-1440px) dengan auto margin agar content tak melebar edge-to-edge di layar lebar.
- **Card tinggi sama dipaksa flexbox.** Biarkan tinggi variatif atau pakai masonry saat panjang content bervariasi.
- **Border-radius seragam di semua.** Variasikan radius: lebih ketat di elemen dalam, lebih lembut di container.
- **Tanpa overlap atau depth.** Elemen duduk datar berdampingan. Pakai negative margin untuk layering dan depth visual.
- **Padding vertikal simetris.** Padding atas dan bawah selalu identik. Sesuaikan optis — padding bawah sering perlu sedikit lebih besar.
- **Dashboard selalu sidebar kiri.** Coba top navigation, floating command menu, atau collapsible panel sebagai gantinya.
- **Whitespace kurang.** Gandakan spacing. Biarkan desain bernapas. Layout padat cocok untuk data dashboard, bukan marketing page.
- **Button tak bottom-aligned di grup card.** Saat card beda panjang content, CTA berakhir di tinggi acak. Pin button ke bawah tiap card agar membentuk garis horizontal rapi terlepas dari content di atas.
- **Daftar feature mulai di posisi vertikal beda.** Di pricing table atau comparison card, daftar feature harus mulai di posisi Y sama di semua kolom. Pakai spacing konsisten di atas list atau blok title/price fixed-height.
- **Ritme vertikal inkonsisten di elemen berdampingan.** Saat menaruh card, kolom, atau panel bersebelahan, sejajarkan elemen bersama (title, description, price, button) di semua item. Baseline misaligned membuat layout terlihat rusak.
- **Alignment matematis yang terlihat salah optis.** Centering secara matematis tak selalu terlihat centered di mata. Icon di samping teks, play button dalam lingkaran, atau teks dalam button sering butuh penyesuaian optis 1-2px agar terasa pas.

### Interactivity dan States

- **Tanpa hover state di button.** Tambah background shift, scale ringan, atau translate saat hover.
- **Tanpa feedback active/pressed.** Tambah `scale(0.98)` atau `translateY(1px)` halus saat press untuk simulasi klik fisik.
- **Transisi instan durasi nol.** Tambah smooth transition (200-300ms) ke semua elemen interaktif.
- **Focus ring hilang.** Pastikan indikator focus terlihat untuk navigasi keyboard. Ini syarat accessibility, bukan opsional.
- **Tanpa loading state.** Ganti spinner lingkaran generik dengan skeleton loader yang match bentuk layout.
- **Tanpa empty state.** Dashboard kosong yang menampilkan nothing adalah missed opportunity. Desain tampilan "getting started" yang composed.
- **Tanpa error state.** Tambah pesan error inline yang jelas untuk form. Jangan pakai `window.alert()`.
- **Link mati.** Button yang link ke `#`. Tautkan ke destinasi nyata atau disable secara visual.
- **Tanpa indikasi halaman aktif di navigation.** Style active nav link secara beda agar user tahu posisi.
- **Scroll jumping.** Klik anchor lompat instan. Tambah `scroll-behavior: smooth`.
- **Animation memakai `top`, `left`, `width`, `height`.** Alihkan ke `transform` dan `opacity` untuk animation GPU-accelerated yang smooth.

### Content

- **Nama generik seperti "John Doe" atau "Jane Smith".** Pakai nama realistis yang beragam.
- **Angka bulat palsu seperti `99.99%`, `50%`, `$100.00`.** Pakai data organik yang messy: `47.2%`, `$99.00`, `+1 (312) 847-1928`.
- **Nama perusahaan placeholder seperti "Acme Corp", "Nexus", "SmartFlow".** Ciptakan brand name kontekstual yang believable.
- **Klise copywriting AI.** Jangan pernah pakai "Elevate", "Seamless", "Unleash", "Next-Gen", "Game-changer", "Delve", "Tapestry", atau "In the world of...". Tulis bahasa polos yang spesifik.
- **Tanda seru di success message.** Hapus. Tampil yakin, bukan berisik.
- **Pesan error "Oops!".** Langsung to the point: "Connection failed. Please try again."
- **Suara pasif.** Pakai suara aktif: "We couldn't save your changes" bukan "Mistakes were made."
- **Semua tanggal blog post identik.** Acak tanggal agar terlihat nyata.
- **Avatar image sama untuk banyak user.** Pakai asset unik untuk tiap orang berbeda.
- **Lorem Ipsum.** Jangan pernah pakai teks latin placeholder. Tulis draft copy nyata.
- **Title Case Di Setiap Header.** Pakai sentence case sebagai gantinya.

### Pola Component

- **Tampilan card generik (border + shadow + background putih).** Hapus border, atau pakai hanya background color, atau pakai hanya spacing. Card harus ada hanya saat elevation mengomunikasikan hierarki.
- **Selalu satu filled button + satu ghost button.** Tambah text link atau tertiary style untuk kurangi noise visual.
- **Badge "New" dan "Beta" bentuk pill.** Coba square badge, flag, atau plain text label.
- **Section FAQ accordion.** Pakai side-by-side list, searchable help, atau inline progressive disclosure.
- **Testimoni carousel 3-card dengan dots.** Ganti dengan masonry wall, embedded social post, atau satu rotating quote.
- **Pricing table 3 tower.** Highlight tier rekomendasi dengan color dan emphasis, bukan sekadar tinggi ekstra.
- **Modal untuk semua.** Pakai inline editing, slide-over panel, atau expandable section alih-alih popup untuk aksi simpel.
- **Avatar circles eksklusif.** Coba squircle atau rounded square untuk tampilan less generik.
- **Toggle light/dark selalu switch sun/moon.** Pakai dropdown, deteksi system preference, atau integrasikan ke settings.
- **Footer link farm 4 kolom.** Sederhanakan. Fokus ke path navigasi utama dan link legal yang wajib.

### Iconography

- **Eksklusif icon Lucide atau Feather.** Ini pilihan icon default AI. Pakai Phosphor, Heroicons, atau custom set untuk diferensiasi.
- **Rocketship untuk "Launch", shield untuk "Security".** Ganti metafora klise dengan icon less obvious (bolt, fingerprint, spark, vault).
- **Stroke width icon inkonsisten.** Audit semua icon dan standarkan ke satu stroke weight.
- **Favicon hilang.** Selalu sertakan branded favicon.
- **Foto stock "diverse team".** Pakai foto tim nyata, candid shot, atau illustration style konsisten alih-alih stock imagery yang uncanny.

### Kualitas Kode

- **Div soup.** Pakai semantic HTML: `<nav>`, `<main>`, `<article>`, `<aside>`, `<section>`.
- **Inline style campur dengan CSS classes.** Pindahkan semua styling ke styling system proyek.
- **Lebar pixel hardcoded.** Pakai relative unit (`%`, `rem`, `em`, `max-width`) untuk layout fleksibel.
- **Alt text hilang di image.** Deskripsikan isi image untuk screen reader. Jangan biarkan `alt=""` atau `alt="image"` pada meaningful image.
- **Nilai z-index arbitrer seperti `9999`.** Tetapkan z-index scale rapi di theme/variables.
- **Dead code yang di-comment.** Hapus semua artifact debug sebelum ship.
- **Halusinasi import.** Cek setiap import benar-benar ada di `package.json` atau dependencies proyek.
- **Meta tag hilang.** Tambah `<title>`, `description`, `og:image`, dan meta tag social sharing yang proper.

### Strategic Omissions (yang biasanya dilupakan AI)

- **Tanpa legal link.** Tambah link privacy policy dan terms of service di footer.
- **Tanpa navigasi "back".** Dead end di user flow. Setiap halaman butuh jalan kembali.
- **Tanpa custom 404 page.** Desain pengalaman "page not found" yang helpful dan branded.
- **Tanpa validasi form.** Tambah client-side validation untuk email, required field, dan cek format.
- **Tanpa link "skip to content".** Esensial untuk keyboard user. Tambah skip-link tersembunyi.
- **Tanpa cookie consent.** Jika diwajibkan yurisdiksi, tambah consent banner yang compliant.

## Teknik Upgrade

Saat upgrade proyek, ambil dari teknik high-impact ini untuk ganti pola generik:

### Upgrade Typography
- **Animation variable font.** Interpolasi weight atau width saat scroll atau hover agar teks terasa hidup.
- **Transisi outlined-to-fill.** Teks mulai sebagai outline stroke lalu terisi color saat scroll entry atau interaction.
- **Text mask reveal.** Typography besar sebagai jendela ke video atau animated imagery di baliknya.

### Upgrade Layout
- **Broken grid / asymmetry.** Elemen yang sengaja mengabaikan struktur kolom — overlapping, bleeding off-screen, atau offset dengan randomness terkalkulasi.
- **Maksimalisasi whitespace.** Pemakaian negative space agresif untuk memaksa fokus ke satu elemen.
- **Parallax card stack.** Section yang stick dan menumpuk fisik satu sama lain selama scroll.
- **Split-screen scroll.** Dua sisi layar meluncur berlawanan arah.

### Upgrade Motion
- **Smooth scroll dengan inertia.** Lepaskan scrolling dari default browser untuk rasa heavier dan cinematic.
- **Staggered entry.** Elemen cascade masuk dengan delay ringan, kombinasikan translasi Y-axis dengan opacity fade. Jangan mount semua sekaligus.
- **Spring physics.** Ganti linear easing dengan spring-based motion untuk rasa natural dan weighty di semua elemen interaktif.
- **Scroll-driven reveal.** Content masuk lewat expanding mask, wipe, atau draw-on SVG path yang terikat progres scroll.

### Upgrade Surface
- **True glassmorphism.** Lampaui `backdrop-filter: blur`. Tambah 1px inner border dan inner shadow halus untuk simulasi refraksi tepi.
- **Spotlight border.** Border card yang menyala dinamis di bawah kursor.
- **Overlay grain dan noise.** Overlay fixed pointer-events-none dengan noise halus untuk memecah flatness digital.
- **Shadow tinted berwarna.** Shadow yang membawa hue background, bukan hitam generik.

## Prioritas Fix

Terapkan perubahan dengan urutan ini untuk impact visual maksimal dengan risiko minimal:

1. **Swap font** — improvement instan terbesar, risiko terendah
2. **Bereskan color palette** — buang color bentrok atau oversaturated
3. **Hover dan active state** — membuat interface terasa hidup
4. **Layout dan spacing** — grid proper, max-width, padding konsisten
5. **Ganti component generik** — tukar pola klise dengan alternatif modern
6. **Tambah loading, empty, dan error state** — membuat terasa finished
7. **Poles scale typography dan spacing** — sentuhan final premium

## Aturan

- Kerja dengan tech stack existing. Jangan migrasi framework atau styling library.
- Jangan rusak fungsionalitas existing. Test setelah setiap perubahan.
- Sebelum import library baru, cek file dependency proyek dulu.
- Jika proyek pakai Tailwind, cek versi (v3 vs v4) sebelum ubah config.
- Jika proyek tanpa framework, pakai vanilla CSS.
- Jaga perubahan reviewable dan fokus. Improvement kecil terarah di atas rewrite besar.
