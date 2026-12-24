---
name: idncraft-next-accessibility
description: "Use when a Next.js accessibility task or review involves WCAG, a11y, semantic HTML, keyboard navigation, focus management, forms, dialogs, ARIA, screen readers, contrast, motion, reduced motion, loading/error states, or touch targets."
---

# A11y Next.js
## Kapan Dipakai
UI Next.js + WCAG, keyboard/fokus, screen reader, HTML semantik, error form, dialog, ARIA, kontras, motion, review a11y.
## Aturan
### Struktur
- HTML native dulu; ARIA hanya bila semantik kurang.
- Satu H1; urutan -> H1 -> H2 -> H3.
- Landmarks -> `main`, `nav`, `header`, `footer`, `article`, `aside`.
- Label link/button -> aksi atau destinasi.
- Urutan DOM = urutan visual; tanpa makna khusus-CSS.
- Skip link -> focus-visible; lewati nav berulang.
### Keyboard + Fokus
- Flow inti -> bisa dipakai keyboard.
- Fokus -> terlihat, logis, tanpa trap nyasar.
- Perubahan route/modal -> target fokus bermakna.
- Ring fokus -> terlihat di setiap background.
- Target sentuh -> ~44x44px bila platform memungkinkan.
- Trap -> hanya modal intensional; Escape keluar.
### Form + Dialog
- Setiap kontrol -> label terlihat.
- Error -> teks + asosiasi programatik; warna bukan satu-satunya sinyal.
- Submit invalid -> fokus ke error/ringkasan pertama.
- Dialog -> nama, focus trap, tutup Escape, restore fokus.
- Loading/pending -> umumkan sesuai kebutuhan; tanpa dead-end disabled.
- `autocomplete`, tipe input, required -> sesuai intent.
- Ringkasan error -> link ke kontrol invalid; pertahankan input.
### Live + Navigasi
- Success/error/loading async -> `aria-live`/status bila delta visual kurang.
- Transisi route -> umumkan destinasi/status; hindari curi fokus.
- Error -> state halaman/inline; toast hanya success/info nonkritis.
- Toast -> terbaca, dismissible, nonesensial; jangan pernah jadi satu-satunya error.
- List infinite/pagination -> posisi, loading, akhir, retry.
### Media + Visual
- Alt image -> bermakna; dekoratif -> alt kosong.
- Kontras -> target WCAG; warna bukan satu-satunya sinyal.
- Motion -> hormati `prefers-reduced-motion`.
- Kontrol icon-only -> nama aksesibel.
- Teks normal >= 4.5:1; teks besar >= 3:1 target.
- Zoom/reflow -> 200%+ usable; tanpa clip horizontal esensial.
- Warna/fokus/error/selected -> cue non-warna redundan.
### State Next.js
- `loading.tsx`, `error.tsx`, empty -> status/pesan bermakna.
- Streaming/hydration client -> tanpa mismatch fokus/semantik.
- State link/navigasi -> lokasi kini diumumkan/exposed.
## Audit
1. Petakan journey + state route.
2. Inspeksi semantik, urutan tab, fokus, label, error, announcements.
3. Uji jalur keyboard + screen-reader.
4. Jalankan otomasi axe/WCAG + cek manual wajib.
5. Uji reduced motion, kontras, zoom, mobile/touch.
6. Perbaiki blocker dampak-tertinggi -> uji ulang.
## Verifikasi
- Keyboard-only -> Tab, Shift+Tab, Enter, Space, Escape, skip link.
- Screen reader -> headings, landmarks, names, fokus, status live, error.
- Visual -> kontras, fokus, zoom/reflow, reduced motion, dark/light.
- Touch -> ukuran target, spacing, orientasi, obstruksi sticky/fixed.
- Otomatis -> axe/Playwright/setara; jalur manual wajib.
## Output
- Isu WCAG + flow terdampak.
- Severity/dampak + reproduksi.
- Perbaikan semantik/fokus/state.
- Bukti otomatis + manual.
