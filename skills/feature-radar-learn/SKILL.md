---
name: feature-radar-learn
description: Use when documenting reusable patterns, architectural decisions, or pitfalls from completed work in .feature-radar/specs/, including lessons learned and approaches to reuse or avoid. Do not use for external observations or terminal feature archiving.
---

# Ekstrak Learnings

Tangkap knowledge reusable dari pekerjaan yang selesai ke `.feature-radar/specs/`.

## Deep Read

<HARD-GATE>
Baca dan ikuti `../feature-radar/references/DEEP-READ.md` — selesaikan semua 6 langkah sebelum lanjut.
</HARD-GATE>

## Behavioral Directives

<HARD-GATE>
Baca dan ikuti `../feature-radar/references/DIRECTIVES.md`.
</HARD-GATE>

## Workflow

1. **Identifikasi source** — tanya user apa yang baru diselesaikan (feature, bug fix, refactor, investigasi)
2. **Analisis pekerjaan** — review commits terbaru, file yang berubah, dan keputusan implementasi
3. **Ekstrak knowledge** — identifikasi apa yang reusable:
   - **Patterns**: solusi berulang yang layak direplikasi (mis., "three-tier config merge")
   - **Decisions**: pilihan arsitektural beserta rationale (mis., "YAML over JSON karena...")
   - **Pitfalls**: kesalahan atau dead ends yang harus dihindari orang lain
   - **Techniques**: pendekatan implementasi yang terbukti berhasil
<HARD-GATE>
Sebelum menulis ke specs/, klasifikasikan tiap knowledge ke tepat satu kategori:
- **Pattern**: solusi berulang yang layak direplikasi
- **Decision**: pilihan arsitektural beserta rationale
- **Pitfall**: kesalahan atau dead end yang harus dihindari
- **Technique**: pendekatan implementasi yang terbukti berhasil

Nyatakan klasifikasi secara eksplisit di output.
</HARD-GATE>

4. **Tulis ke specs** — buat atau append ke `.feature-radar/specs/{topic}.md`
5. **Checkpoint** — Nyatakan apa yang ditulis dan tanya: "Saya sudah menulis ke `specs/{topic}.md` ({tipe klasifikasi}). Apakah ini terlihat benar, atau harus saya sesuaikan?" Tunggu konfirmasi user sebelum lanjut.
6. **Update base.md** — increment specs count di Tracking Summary

## Format File

Gunakan format yang didefinisikan di `../feature-radar/references/SPEC.md` § 3.4 (`specs/{topic}.md`).

## Guidelines

- Satu topik per file. Bila learning mencakup banyak topik, buat banyak file.
- Namai file berdasarkan pattern, bukan feature yang menghasilkannya.
  - Bagus: `yaml-config-merge.md`, `symlink-vs-copy-tradeoffs.md`
  - Jelek: `audit-feature-learnings.md`, `v2-refactor-notes.md`
- Append ke file existing bila learning baru memperluas topik yang dikenal.
- Jaga ringkas — pembaca masa depan butuh insight, bukan cerita penuh.

## Example Output

```
→ Created specs/symlink-vs-copy-tradeoffs.md (Decision)
→ Updated base.md: specs 2 → 3
```

## Completion Summary

Ikuti template di `../feature-radar/references/DIRECTIVES.md`, dengan nama skill "Learn Complete".
