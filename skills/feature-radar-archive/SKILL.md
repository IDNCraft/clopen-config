---
name: feature-radar-archive
description: Use when archiving a feature marked done, rejected, covered, deferred, or N/A in .feature-radar/archive/, with mandatory learning extraction and reference updates. Do not use to discover new opportunities.
---

# Archive Feature

Pindahkan feature ke `.feature-radar/archive/` dan jalankan extraction checklist yang wajib.

## Deep Read

<HARD-GATE>
Baca dan ikuti `../feature-radar/references/DEEP-READ.md` — selesaikan semua 6 langkah sebelum lanjut.
</HARD-GATE>

## Behavioral Directives

<HARD-GATE>
Baca dan ikuti `../feature-radar/references/DIRECTIVES.md`.
</HARD-GATE>

## Workflow

1. **Identifikasi feature** — tanya user feature mana yang di-archive. Cek `opportunities/` untuk file existing yang dipindah.
2. **Tentukan status**:
   - **Done** — fully implemented dan working
   - **Covered** — fungsionalitas existing menangani use case
   - **Rejected** — diputuskan tidak diimplementasikan
   - **N/A** — tidak applicable untuk arsitektur kita
   - **Deferred** — valuable tapi ditunda dengan rationale
3. **Buat file archive** — tulis `.feature-radar/archive/{nn}-{slug}.md`
4. **Checkpoint — Review & Annotate** per `../feature-radar/references/WORKFLOW-PATTERNS.md`

5. **Jalankan extraction checklist**:

### Extraction Checklist

<HARD-GATE>
Selesaikan SEMUA 5 cek di bawah. Untuk tiap cek, kamu WAJIB menyatakan finding secara eksplisit.
JANGAN lanjut ke step 5 sampai tiap cek punya respons tertulis.

□ archive/{nn}-{slug}.md dibuat dengan status yang benar
□ Extract learnings      → specs/{topic}.md
□ Derive opportunities baru → opportunities/{nn}-{slug}.md
□ Update references       → references/{topic}.md
□ Update ecosystem trends → specs/ecosystem-trends.md

Respons yang acceptable per cek:
- "No learnings to extract" — acceptable, tapi harus dinyatakan
- "New opportunity identified: {description}" — buat filenya
- "No reference updates needed" — acceptable, tapi harus dinyatakan
</HARD-GATE>

6. **Hapus dari opportunities** — bila feature punya file `opportunities/`, delete
7. **Update base.md** — sesuaikan counts di Tracking Summary

**Checkpoint**: Sajikan hasil ekstraksi memakai format ini:

```
Archive: {nn}-{slug} ({status})
| Check | Result |
|-------|--------|
| Learnings | {created specs/X.md / updated specs/X.md / none} |
| Opportunities | {created opportunities/X.md / none} |
| References | {updated references/X.md / none} |
| Ecosystem | {updated specs/ecosystem-trends.md / none} |
```

## Format File Archive

Gunakan format yang didefinisikan di `../feature-radar/references/SPEC.md` § 3.2 (`archive/{nn}-{slug}.md`).

## Guidelines

- Extraction checklist TIDAK opsional. Tiap aksi archive harus melewati semua 5 cek.
- Bila feature ada di `opportunities/`, pakai nomor yang sama. Bila baru, pakai nomor berikutnya yang tersedia.
- "Deferred" bukan tempat sampah — sertakan rationale yang jelas dan kondisi untuk evaluasi ulang.

## Example Output

```
→ Moved opportunities/04-config-merge.md → archive/04-config-merge.md (Done)
→ Learnings: specs/yaml-config-merge.md (new)
→ New opportunity: opportunities/09-config-validation.md
→ References: no updates | Ecosystem: no changes
→ Updated base.md: archive 3→4, specs 2→3
```

## Completion Summary

Ikuti template di `../feature-radar/references/DIRECTIVES.md`, dengan nama skill "Archive Complete".
