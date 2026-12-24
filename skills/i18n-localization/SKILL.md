---
name: i18n-localization
description: "Use when adding or reviewing internationalization or localization, including hardcoded-string detection, translation resources, locale files, or right-to-left language support."
---

# i18n & Localization

> Praktik terbaik Internationalization (i18n) dan Localization (L10n).

---

## 1. Konsep Inti

| Istilah | Arti |
|------|---------|
| **i18n** | Internationalization - membuat app bisa diterjemahkan |
| **L10n** | Localization - terjemahan aktual |
| **Locale** | Bahasa + Region (en-US, tr-TR) |
| **RTL** | Bahasa right-to-left (Arabic, Hebrew) |

---

## 2. Kapan Menggunakan i18n

| Tipe Project | Butuh i18n? |
|--------------|--------------|
| Aplikasi web publik | ✅ Ya |
| Produk SaaS | ✅ Ya |
| Internal tool | ⚠️ Mungkin |
| Aplikasi single-region | ⚠️ Pertimbangkan nanti |
| Project personal | ❌ Opsional |

---

## 3. Pola Implementasi

### React (react-i18next)

```tsx
import { useTranslation } from 'react-i18next';

function Welcome() {
  const { t } = useTranslation();
  return <h1>{t('welcome.title')}</h1>;
}
```

### Next.js (next-intl)

```tsx
import { useTranslations } from 'next-intl';

export default function Page() {
  const t = useTranslations('Home');
  return <h1>{t('title')}</h1>;
}
```

### Python (gettext)

```python
from gettext import gettext as _

print(_("Welcome to our app"))
```

---

## 4. Struktur File

```
locales/
├── en/
│   ├── common.json
│   ├── auth.json
│   └── errors.json
├── tr/
│   ├── common.json
│   ├── auth.json
│   └── errors.json
└── ar/          # RTL
    └── ...
```

---

## 5. Praktik Terbaik

### LAKUKAN ✅

- Gunakan translation keys, bukan raw text
- Namespace translations per fitur
- Dukung pluralization
- Tangani format date/number per locale
- Rencanakan RTL sejak awal
- Gunakan ICU message format untuk complex strings

### JANGAN ❌

- Jangan hardcode strings di components
- Jangan concatenate translated strings
- Jangan asumsikan panjang text (German 30% lebih panjang)
- Jangan lupakan RTL layout
- Jangan campur bahasa dalam file yang sama

---

## 6. Masalah Umum

| Masalah | Solusi |
|-------|----------|
| Missing translation | Fallback ke default language |
| Hardcoded strings | Gunakan linter/checker script |
| Format date | Gunakan Intl.DateTimeFormat |
| Format number | Gunakan Intl.NumberFormat |
| Pluralization | Gunakan ICU message format |

---

## 7. Dukungan RTL

```css
/* CSS Logical Properties */
.container {
  margin-inline-start: 1rem;  /* Not margin-left */
  padding-inline-end: 1rem;   /* Not padding-right */
}

[dir="rtl"] .icon {
  transform: scaleX(-1);
}
```

---

## 8. Checklist

Sebelum shipping:

- [ ] Semua user-facing strings memakai translation keys
- [ ] File locale tersedia untuk semua bahasa yang didukung
- [ ] Format date/number memakai Intl API
- [ ] RTL layout sudah ditest (jika relevan)
- [ ] Fallback language sudah dikonfigurasi
- [ ] Tidak ada hardcoded strings di components

---

## Script

| Script | Tujuan | Command |
|--------|---------|---------|
| `scripts/i18n_checker.py` | Deteksi hardcoded strings & missing translations | `python scripts/i18n_checker.py <project_path>` |

## Kapan Digunakan
Skill ini berlaku untuk mengeksekusi workflow atau actions yang dijelaskan di overview.

## Batasan
- Gunakan skill ini hanya bila task jelas cocok dengan scope di atas.
- Jangan jadikan output sebagai pengganti validasi, testing, atau expert review yang spesifik environment.
- Berhenti dan minta klarifikasi jika required inputs, permissions, safety boundaries, atau success criteria belum lengkap.
