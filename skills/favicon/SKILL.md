---
name: favicon
description: Use when generating a complete favicon set from a source image and updating project HTML link tags for the framework's static assets.
---

Generate satu set lengkap favicon dari source image di `$1` lalu update HTML proyek dengan link tags yang sesuai.

## Kapan Dipakai
- Perlu generate satu set favicon lengkap dari satu source image.
- Task mencakup menaruh asset di static directory spesifik framework dan update link tags HTML.
- Ingin satu workflow yang memvalidasi source image, mendeteksi tipe proyek, dan menulis output favicon yang benar.

## Prerequisites

Pertama, verifikasi ImageMagick v7+ terinstal dengan menjalankan:
```bash
which magick
```

Jika tak ditemukan, berhenti dan minta user menginstal:
- **macOS**: `brew install imagemagick`
- **Linux**: `sudo apt install imagemagick`

## Langkah 1: Validasi Source Image

1. Verifikasi source image ada di path yang diberikan: `$1`
2. Cek ekstensi file adalah format yang didukung (PNG, JPG, JPEG, SVG, WEBP, GIF)
3. Jika file tak ada atau bukan format image valid, laporkan error dan berhenti

Catat apakah source berupa file SVG - jika ya, file itu juga akan dicopy sebagai `favicon.svg`.

## Langkah 2: Deteksi Tipe Proyek dan Direktori Static Assets

Deteksi tipe proyek dan tentukan tempat static assets harus ditaruh. Cek dengan urutan ini:

| Framework | Detection | Static Assets Directory |
|-----------|-----------|------------------------|
| **Rails** | `config/routes.rb` exists | `public/` |
| **Next.js** | `next.config.*` exists | `public/` |
| **Gatsby** | `gatsby-config.*` exists | `static/` |
| **SvelteKit** | `svelte.config.*` exists | `static/` |
| **Astro** | `astro.config.*` exists | `public/` |
| **Hugo** | `hugo.toml` or `config.toml` with Hugo markers | `static/` |
| **Jekyll** | `_config.yml` with Jekyll markers | Root directory (same as `index.html`) |
| **Vite** | `vite.config.*` exists | `public/` |
| **Create React App** | `package.json` has `react-scripts` dependency | `public/` |
| **Vue CLI** | `vue.config.*` exists | `public/` |
| **Angular** | `angular.json` exists | `src/assets/` |
| **Eleventy** | `.eleventy.js` or `eleventy.config.*` exists | Check `_site` output or root |
| **Static HTML** | `index.html` in root | Same directory as `index.html` |

**Penting**: Jika file favicon existing ditemukan (mis. `favicon.ico`, `apple-touch-icon.png`), pakai lokasinya sebagai direktori target terlepas dari hasil deteksi framework.

Laporkan tipe proyek terdeteksi dan direktori static assets yang akan dipakai.

**Bila ragu, tanya**: Jika tidak 100% yakin soal lokasi static assets (mis. struktur proyek ambigu, banyak lokasi potensial, framework tak dikenal), pakai `AskUserQuestionTool` untuk konfirmasi direktori target sebelum lanjut. Lebih baik tanya daripada menaruh file di tempat salah.

## Langkah 3: Tentukan Nama App

Cari nama app dari sumber ini (urutan prioritas):

1. **`site.webmanifest` existing** - Cek direktori static assets terdeteksi untuk manifest existing lalu ekstrak field `name`
2. **`package.json`** - Ekstrak field `name` jika ada
3. **Rails `config/application.rb`** - Ekstrak nama module (mis. `module MyApp` → "MyApp")
4. **Nama direktori** - Pakai nama working directory saat ini sebagai fallback

Ubah nama ke title case bila perlu (mis. "my-app" → "My App").

## Langkah 4: Pastikan Direktori Static Assets Ada

Cek apakah direktori static assets terdeteksi ada. Jika tidak, buat.

## Langkah 5: Generate File Favicon

Jalankan perintah ImageMagick ini untuk generate semua file favicon. Ganti `[STATIC_DIR]` dengan direktori static assets terdeteksi dari Langkah 2.

**Penting**: Flag `-background none` harus datang SEBELUM file input agar transparansi terjaga saat render SVG. Menaruhnya setelah input menghasilkan background putih.

### favicon.ico (multi-resolution: 16x16, 32x32, 48x48)
```bash
magick -background none "$1" \
  \( -clone 0 -resize 16x16 \) \
  \( -clone 0 -resize 32x32 \) \
  \( -clone 0 -resize 48x48 \) \
  -delete 0 -alpha on \
  [STATIC_DIR]/favicon.ico
```

### favicon-96x96.png
```bash
magick -background none "$1" -resize 96x96 -alpha on [STATIC_DIR]/favicon-96x96.png
```

### apple-touch-icon.png (180x180)
```bash
magick -background none "$1" -resize 180x180 -alpha on [STATIC_DIR]/apple-touch-icon.png
```

### web-app-manifest-192x192.png
```bash
magick -background none "$1" -resize 192x192 -alpha on [STATIC_DIR]/web-app-manifest-192x192.png
```

### web-app-manifest-512x512.png
```bash
magick -background none "$1" -resize 512x512 -alpha on [STATIC_DIR]/web-app-manifest-512x512.png
```

### favicon.svg (hanya jika source berupa SVG)
Jika file source berekstensi `.svg`, copy:
```bash
cp "$1" [STATIC_DIR]/favicon.svg
```

## Langkah 6: Buat/Update site.webmanifest

Buat atau update `[STATIC_DIR]/site.webmanifest` dengan konten ini (substitusi nama app terdeteksi):

```json
{
  "name": "[APP_NAME]",
  "short_name": "[APP_NAME]",
  "icons": [
    {
      "src": "/web-app-manifest-192x192.png",
      "sizes": "192x192",
      "type": "image/png",
      "purpose": "maskable"
    },
    {
      "src": "/web-app-manifest-512x512.png",
      "sizes": "512x512",
      "type": "image/png",
      "purpose": "maskable"
    }
  ],
  "theme_color": "#ffffff",
  "background_color": "#ffffff",
  "display": "standalone"
}
```

Jika `site.webmanifest` sudah ada di direktori static, pertahankan nilai `theme_color`, `background_color`, dan `display` existing sambil update array `name`, `short_name`, dan `icons`.

## Langkah 7: Update File HTML/Layout

Berdasarkan tipe proyek terdeteksi, update file yang sesuai. Sesuaikan path `href` berdasarkan posisi direktori static assets terhadap web root:
- Jika file static di `public/` atau `static/` dan diserve dari root → pakai `/favicon.ico`
- Jika file static di `src/assets/` → pakai `/assets/favicon.ico`
- Jika file static se-direktori dengan HTML → pakai `./favicon.ico` atau cukup `favicon.ico`

### Untuk Proyek Rails

Edit `app/views/layouts/application.html.erb`. Cari section `<head>` lalu tambah/ganti tags terkait favicon dengan:

```html
<link rel="icon" type="image/png" href="/favicon-96x96.png" sizes="96x96" />
<link rel="icon" type="image/svg+xml" href="/favicon.svg" />
<link rel="shortcut icon" href="/favicon.ico" />
<link rel="apple-touch-icon" sizes="180x180" href="/apple-touch-icon.png" />
<meta name="apple-mobile-web-app-title" content="[APP_NAME]" />
<link rel="manifest" href="/site.webmanifest" />
```

**Penting**:
- Jika source BUKAN SVG, omit baris `<link rel="icon" type="image/svg+xml" href="/favicon.svg" />`
- Hapus tags `<link rel="icon"`, `<link rel="shortcut icon"`, `<link rel="apple-touch-icon"`, atau `<link rel="manifest"` existing sebelum tambah yang baru
- Taruh tags ini dekat atas section `<head>`, setelah `<meta charset>` dan `<meta name="viewport">` jika ada

### Untuk Proyek Next.js

Edit file layout terdeteksi (`app/layout.tsx` atau `src/app/layout.tsx`). Update atau tambah export `metadata` agar mencakup konfigurasi icons:

```typescript
export const metadata: Metadata = {
  // ... keep existing metadata fields
  icons: {
    icon: [
      { url: '/favicon.ico' },
      { url: '/favicon-96x96.png', sizes: '96x96', type: 'image/png' },
      { url: '/favicon.svg', type: 'image/svg+xml' },
    ],
    shortcut: '/favicon.ico',
    apple: '/apple-touch-icon.png',
  },
  manifest: '/site.webmanifest',
  appleWebApp: {
    title: '[APP_NAME]',
  },
};
```

**Penting**:
- Jika source BUKAN SVG, omit entri `{ url: '/favicon.svg', type: 'image/svg+xml' }` dari array icon
- Jika export metadata belum ada, buat dengan field terkait icons saja
- Jika export metadata sudah ada, merge konfigurasi icons dengan field existing

### Untuk Proyek Static HTML

Edit file `index.html` terdeteksi. Tambahkan HTML yang sama seperti Rails di dalam section `<head>`.

### Jika Tak Ada Proyek Terdeteksi

Skip update HTML dan beri tahu user agar manual tambah berikut ke `<head>` HTML:

```html
<link rel="icon" type="image/png" href="/favicon-96x96.png" sizes="96x96" />
<link rel="icon" type="image/svg+xml" href="/favicon.svg" />
<link rel="shortcut icon" href="/favicon.ico" />
<link rel="apple-touch-icon" sizes="180x180" href="/apple-touch-icon.png" />
<meta name="apple-mobile-web-app-title" content="[APP_NAME]" />
<link rel="manifest" href="/site.webmanifest" />
```

## Langkah 8: Ringkasan

Laporkan penyelesaian dengan:
- Tipe proyek dan framework terdeteksi
- Direktori static assets yang dipakai
- Daftar file yang di-generate
- Nama app yang dipakai di manifest dan HTML
- File layout yang diupdate (atau catatan jika update manual dibutuhkan)
- Catatan jika ada file existing yang dioverwrite

## Error Handling

- Jika ImageMagick belum terinstal, berikan instruksi instalasi dan berhenti
- Jika source image tak ada, laporkan path persis yang dicoba dan berhenti
- Jika perintah ImageMagick gagal, laporkan pesan error spesifik
- Jika file layout tak ditemukan untuk update HTML, tetap generate file dan instruksikan penambahan HTML manual

## Batasan
- Pakai skill ini hanya saat task jelas cocok dengan scope yang dijelaskan di atas.
- Jangan jadikan output sebagai pengganti validasi environment-specific, testing, atau expert review.
- Berhenti dan minta klarifikasi jika input, permission, safety boundary, atau kriteria sukses yang dibutuhkan hilang.
