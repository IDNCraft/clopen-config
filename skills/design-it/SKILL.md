---
name: design-it
description: "Use when the user requests a specific visual aesthetic or style for a website, app screen, or UI component and needs help selecting a design direction from the available style catalog."
---

# Design-It: Router Gaya UI Sophisticated

Ini entry point utama untuk sistem skill **design-it**. Alih-alih fallback ke estetika generik "AI slop", tersedia 48 gaya desain khas yang deeply opinionated.

## Kapan Dipakai
Pakai skill ini saat user minta bangun interface frontend (website, app screen, UI component) dan ingin menerapkan estetika spesifik yang opinionated alih-alih default generik.

## Cara Pakai Skill Ini

Saat user minta bangun interface frontend (web atau app):
1. **Identifikasi Style (Fuzzy Matching)**: Cari keyword di prompt (mis. "minimal", "glass", "retro"). Tak perlu exact match. Pakai pemahaman semantik untuk petakan request ke salah satu dari 48 style. Contoh:
   - "Apple style" atau "VisionOS" -> `spatial-design`, `bento-ui`, atau `glassmorphism`
   - "Windows 8" atau "Metro" -> `tile-design`
   - "Terminal" atau "Hacker" -> `sci-fi-interface` atau `brutalist-typography`
   - "Bauhaus" atau "Clean" -> `swiss-design`
   - "Cyber" atau "Matrix" -> `cyberpunk-ui`
   Jika tak sebut style, pilih yang paling cocok dengan konteks proyek.
2. **Baca Referensi Style**: Cek **Style Index** di bawah untuk path style yang benar. Pakai tool `view_file` untuk baca `SKILL.md` spesifiknya.
3. **Pilih Palette**: Jika user definisikan tema atau color eksplisit, **pakai color request mereka**. Jika TIDAK sebut color, WAJIB pilih dari salah satu **10 Universal Palettes** di bawah.
4. **Eksekusi**: Tulis kode mengikuti prinsip spesifik style terpilih. Jangan blend styles kecuali diminta.

## Universal Color Palettes
Jika user kasih color sendiri, pakai itu. Jika tidak, WAJIB pakai salah satu dari 10 palette award-winning yang sophisticated ini agar terhindar dari gradient neon/purplish generik. Saat pilih palette, patuhi hex code persis dan tetapkan CSS variables untuknya.

1. **Yacht Club** (Nautical / Classic Elegance)
   - Backgrounds: `#F9F6F0`
   - Primary Text/Accents: `#1B2A49`
   - CTA/Highlights: `#C85A32`
   - Secondary Base: `#E2D8C9`
2. **Desert Mirage** (Warm / Organic)
   - Backgrounds: `#F4EFEA`
   - Primary Text/Accents: `#2D2B2A`
   - CTA/Highlights: `#A65E44`
   - Secondary Base: `#8C8781`
3. **Industrial Chic** (Strong / Minimalist)
   - Backgrounds: `#D1D1D1`
   - Primary Text/Accents: `#111111`
   - CTA/Highlights: `#9A3B3B`
   - Secondary Base: `#757575`
4. **Monochromatic Brown** (Comfort / Nostalgic)
   - Backgrounds: `#D9CBBF`
   - Primary Text/Accents: `#4A362D`
   - CTA/Highlights: `#7A4C3A`
   - Secondary Base: `#948275`
5. **Earth-Grounded Elegance** (Calm / Sustainable)
   - Backgrounds: `#F7F5F0`
   - Primary Text/Accents: `#3A4B3A`
   - CTA/Highlights: `#8A9A86`
   - Secondary Base: `#D3CEC4`
6. **Minimalist Slate** (Professional / Tech)
   - Backgrounds: `#F4F4F9`
   - Primary Text/Accents: `#2B303A`
   - CTA/Highlights: `#5C6B73`
   - Secondary Base: `#C0C5C1`
7. **Midnight Luxury** (Premium / Dark Mode)
   - Backgrounds: `#0A0A0A`
   - Primary Text/Accents: `#F5F5F0`
   - CTA/Highlights: `#B59A5F`
   - Secondary Base: `#1C1C1C`
8. **Sophisticated Neutral** (Upscale / Lifestyle)
   - Backgrounds: `#E6E2DD`
   - Primary Text/Accents: `#1F1C1B`
   - CTA/Highlights: `#524036`
   - Secondary Base: `#B8B0A8`
9. **Warm Tech** (Corporate / Modern)
   - Backgrounds: `#EAEAEA`
   - Primary Text/Accents: `#1C252E`
   - CTA/Highlights: `#C28F79`
   - Secondary Base: `#2C3E50`
10. **Modern Editorial** (Magazine / High Contrast)
    - Backgrounds: `#F9F9F9`
    - Primary Text/Accents: `#121212`
    - CTA/Highlights: `#D44A3A`
    - Secondary Base: `#8F8F8F`

## Aturan 60-30-10
- **60%**: Backgrounds / Secondary Base
- **30%**: Primary Text / Accents
- **10%**: CTA / Highlights

---

## Style Index (48 Styles)

Untuk pakai style, WAJIB baca file-nya di `<style-folder>/SKILL.md` relatif terhadap direktori file ini.

### Modern UI
- `minimalism`
- `flat-design`
- `flat-design-2`
- `material-design`
- `glassmorphism`
- `neumorphism`
- `skeuomorphism`
- `claymorphism`
- `aurora-ui`
- `bento-ui`

### Depth & 3D
- `3d-ui`
- `isometric-design`
- `layered-design`
- `floating-ui`
- `spatial-design`

### Typography
- `swiss-design`
- `editorial-design`
- `typography-first`
- `brutalist-typography`

### Retro & Historical
- `brutalism`
- `neo-brutalism`
- `retro-design`
- `y2k-design`
- `cyber-y2k`
- `vaporwave`
- `synthwave`
- `frutiger-aero`
- `retro-futurism`

### Modern Trends
- `dark-mode`
- `monochromatic-ui`
- `gradient-design`
- `duotone-design`
- `color-blocking`
- `soft-pastel`
- `high-contrast`
- `vibrant-maximalism`
- `maximalism`

### Futuristic
- `cyberpunk-ui`
- `sci-fi-interface`
- `holographic-ui`
- `ai-native-ui`
- `spatial-computing-ui`

### Data & Product
- `dashboard-design`
- `card-based-design`
- `widget-based-design`
- `tile-design`
- `data-dense-design`
- `command-center-ui`

## Implementasi Web vs App
- **Web (React/Vue/HTML)**: Pakai CSS variables secara native. Prioritaskan CSS grid/flexbox untuk layout. Pakai CSS transitions untuk hover states.
- **App (React Native/Flutter/SwiftUI)**: Petakan palette ke theme engine framework. Pakai shadow (elevation) dan animation spesifik platform alih-alih CSS transitions. Pertahankan prinsip visual inti sambil adaptasi ke constraint mobile.

## Batasan

- Skill ini tak menggantikan validasi environment-specific, testing, atau expert review.
- Berhenti dan minta klarifikasi jika input, permission, atau safety boundary yang dibutuhkan hilang.
