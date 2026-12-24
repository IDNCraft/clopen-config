---
name: feature-radar-validate
description: Use when validating SKILL.md frontmatter or .feature-radar/ files, after any related edit, before commits touching those paths, or when checking format and registration health.
---

# Validasi Feature Radar

Jalankan `skills/feature-radar-validate/scripts/validate.sh` dari project root untuk cek frontmatter SKILL.md dan kepatuhan SPEC `.feature-radar/`, lalu fix issues yang ditemukan.

## Kenapa Ini Penting

Field `description` di SKILL.md punya batas keras 1024 karakter yang ditegakkan skill registry. Melebihinya diam-diam merusak registrasi skill. Begitu pula, file `.feature-radar/` harus mengikuti konvensi naming dan metadata SPEC.md atau downstream tools tidak bisa memparsenya. Skill ini menangkap issues itu sebelum menimbulkan masalah.

## Workflow

### Step 1: Jalankan Validasi

```bash
bash skills/feature-radar-validate/scripts/validate.sh
```

Baca output penuh. Perhatikan exit code:
- **Exit 0**: semua cek lolos (masih bisa ada warnings)
- **Exit 1**: errors ditemukan — wajib diperbaiki

### Step 2: Laporkan Hasil

Sajikan hasil dengan jelas:

```
── Feature Radar: Validate ──

Errors:   {n}
Warnings: {n}

{List each error/warning with file path and issue}
```

Bila semua lolos, nyatakan dan berhenti. Tidak perlu aksi lanjut.

### Step 3: Auto-Fix (bila errors atau warnings ditemukan)

Untuk tiap issue, terapkan fix yang sesuai:

| Issue | Strategi Fix |
|-------|-------------|
| `description` > 1024 chars | Pangkas agar muat — potong trigger phrases atau examples yang paling tidak esensial dulu, jaga inti "what it does" dan "Use when" tetap utuh. Tunjukkan char count sebelum/sesudah. |
| `description` tanpa "Use when" | Tambahkan section "Use when:" berdasar tujuan skill |
| `name` bukan kebab-case | Rename ke kebab-case |
| `name` hilang | Derive dari nama direktori |
| Body > 500 baris | Flag ke user — ini butuh judgment tentang apa yang diekstrak ke reference files |
| Filename bukan `{nn}-{slug}.md` | Rename file ke format yang benar |
| Hilang `**Status**:` / `**Impact**:` / `**Effort**:` | Tambahkan field dengan placeholder value, minta user konfirmasi |
| `base.md` count mismatch | Update counts Tabel Tracking Summary |

Setelah fix, jalankan ulang `bash skills/feature-radar-validate/scripts/validate.sh` untuk konfirmasi semua errors resolved.

### Step 4: Completion Summary

```
── Feature Radar: Validate Complete ──

Files fixed:   ~ {path} ({apa yang berubah})
Errors fixed:  {n}
Warnings fixed: {n}
Remaining:     {n} (butuh input user)
```

## Proactive Triggering

Saat menyadari sedang mengedit `skills/*/SKILL.md` atau `.feature-radar/**/*.md`, jalankan validasi setelahnya tanpa diminta. Cek cepat `bash skills/feature-radar-validate/scripts/validate.sh` hanya hitungan detik dan mencegah silent breakage.
