---
name: design-thinking
description: Use when setting a frontend design direction before implementation: clarify purpose, audience, tone, domain, color world, and quality bar. Draw useful lenses from cinema, architecture, marketing, UX, automotive, and industrial design.
---

# Design thinking
## Kapan Dipakai

Pakai skill ini saat butuh arah dan intensi untuk desain frontend. Pakai bersama desain saat mendefinisikan purpose, tone, domain, color world, dan review bar; termasuk lensa lintas disiplin dari cinema, architecture, marketing, UX, automotive, industrial design.


Terapkan bersama skill **design** di setiap task desain. Lakukan sebelum coding.

## Design thinking (sebelum coding)

- **Purpose**: Masalah apa yang diselesaikan interface ini? Siapa yang pakai?
- **Tone**: Pilih satu ekstrem dan eksekusi dengan intensi — mis. brutally minimal, maximalist, retro-futuristic, organic/natural, luxury/refined, playful/toy-like, editorial/magazine, brutalist/raw, art deco/geometric, soft/pastel, industrial/utilitarian.
- **Constraints**: Framework, performance, accessibility.
- **Differentiation**: Satu hal yang bikin tak terlupakan.

Berkomitmen ke satu arah berani. Intensionalitas di atas intensitas.

## Cadangkan impact untuk punctuation (pakai hemat untuk efek)

Perangkat high-impact — full-bleed media, dramatic motion, oversized type, saturated accent, parallax — kehilangan daya pukul saat jadi default. Jika setiap section video full-screen, tak ada yang nendang. Pilih 1–2 momen untuk tampil besar (hero, payoff) dan buat sisanya tenang dan contained, agar momen besar terbaca sebagai punctuation yang disengaja bukan noise. Restraint-lah yang bikin beat full-bleed langka terasa menghantam; intensitas wall-to-wall terbaca datar. Inilah luxury of reduction — satu gestur berani di negative space lega mengalahkan maximalism. Berlaku sama untuk scale, color (satu accent, bukan lima), dan motion (satu signature move, bukan animation konstan).

## Domain dan color

- **Domain**: 5+ konsep, metafora, atau vocabulary dari dunia produk (territory, bukan features).
- **Color world**: 5+ color yang "milik" dunia itu — yang terlihat jika produk ini ruang fisik. Bukan "warm" atau "cool"; sebutkan color aktual dari domain itu.
- **Signature**: Satu elemen (visual, structural, atau interaction) yang hanya bisa ada untuk produk ini.

## Review bar

Tanya: "Berani pasang nama sendiri di sini?" Review ala design-lead berarti: bukan "apakah jalan?" tapi "apakah ini unmistakably intentional dan crafted?"

Craft invariants non-negotiable (satu gagal berarti review gagal):

- **Tanpa font pop-in. Selamanya.** Teks title/display tak boleh kedip fallback face atau reflow saat webfont loading. Gate di `document.fonts.ready` lalu fade in. Lihat design-system → *Never let fonts pop in*.
- **First seen, first loaded.** Apa pun di opening viewport (hero text, hero media, brand mark) wajib diprioritaskan paint lengkap dan benar sebelum apa pun below the fold loading. Lihat design-system → *Loading order*.

---

## Lensa lintas disiplin

Saat menentukan arah, pilih disiplin yang cocok dengan produk lalu terapkan 2–3 prinsip dari masing-masing. Contoh: dashboard → UX + automotive; brand campaign → cinema + marketing; app → UX + industrial design.

### Cinema

- **Framing dan composition**: Viewport sebagai frame; rule of thirds, leading lines, depth foreground/mid/background. Yang fokus = hierarki primer.
- **Pacing dan rhythm**: Rangkaian reveal (seperti editing). Satu beat load atau scroll terorkestrasi mengalahkan motion tersebar.
- **Color dan mood**: Color grading = mood; palette konsisten sebagai "look."
- **Focus dan depth**: Focal plane dan depth of field → hierarki visual dan layering (blur, opacity, scale).

### Architecture

- **Scale dan proportion**: Human scale, ritme kolom/grid, proporsi elemen terhadap viewport.
- **Wayfinding**: User selalu tahu posisi dan tujuan (orientasi, nav, breadcrumbs).
- **Material dan light**: Tekstur dan shadow menciptakan depth; arah cahaya mengisyaratkan elevation dan emphasis.
- **Negative space**: Kekosongan disengaja; ruang sebagai struktur, bukan sisa.
- **Thresholds**: Momen entrance dan transisi (landing → app, modal open) sebagai "crossing" yang disengaja.

### Marketing

- **Satu hero message**: Satu value proposition atau takeaway above the fold; hierarki message, bukan daftar feature.
- **Emotional vs rational**: Tentukan apakah beat pertama emotional pull atau rational clarity; selaraskan layout dan copy.
- **CTA prominence**: Primary action unmistakable; secondary actions ada tapi tak bersaing.
- **Audience fit**: Tone dan imagery cocok dengan target; hindari "generic user."
- **Brand consistency**: Satu voice koheren dan visual system di seluruh artifact.

### UX

- **Goals dan tasks**: Desain mengelilingi goal user dan task kunci; kurangi langkah menuju selesai.
- **Information architecture**: Grouping dan hierarki jelas; cognitive load minimal.
- **Feedback dan state**: Setiap action ada feedback terlihat; state loading, success, error dipertimbangkan.
- **Accessibility**: Kontras color, focus order, semantik. (Reduced motion: hormati `prefers-reduced-motion` untuk proyek publik/multi-user; proyek personal boleh ship full motion.)
- **Progressive disclosure**: Tampilkan esensial dulu; detail on demand (expand, modal, step).

### Automotive (eksterior / interior)

- **Silhouette dan character**: Satu silhouette kuat atau "character line"; dikenali sekilas.
- **Surface language**: Tension, flow, kontinuitas surface (seperti panel bodi); hindari tonjolan arbitrer.
- **Proportion**: Keseimbangan "cab" (content) vs "wheel" (chrome/nav); stabil, tak top-heavy.
- **Materials dan trim**: Hard/soft, cold/warm, matte/gloss sebagai hierarki; primer = satu bahasa material, accent = bahasa lain.
- **Driver-centric layout**: Kontrol primer dan info di tempat "driver" (user) melihat pertama; sekunder terjangkau tapi tak bersaing.
- **Control hierarchy**: Satu surface aksi primer; aksi sekunder dikelompokkan dan dikenali.

### Industrial design

- **Form follows function**: Bentuk dan layout mencerminkan guna; tanpa dekorasi tanpa alasan.
- **Material honesty**: Material (atau padanan visual: texture, weight) terasa sesuai fungsi.
- **Affordances**: Bentuk menyarankan guna (clickable, draggable, input); jelas tanpa label bila mungkin.
- **Tactility**: Button dan kontrol terasa "pressable" atau "grabbable" (hover/active state, depth).
- **Product personality**: Satu karakter jelas (friendly, serious, playful, premium); konsisten di seluruh UI.
- **Simplify**: Buang sampai rusak; "best part is no part" untuk clutter UI.

## Batasan

- Pakai skill ini hanya saat task jelas cocok dengan upstream source dan konteks proyek lokal.
- Verifikasi commands, generated code, dependencies, credentials, dan perilaku external service sebelum menerapkan perubahan.
- Jangan jadikan contoh sebagai pengganti environment-specific tests, security review, atau approval user untuk aksi destruktif atau berbiaya.
