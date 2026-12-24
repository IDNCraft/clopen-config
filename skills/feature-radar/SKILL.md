---
name: feature-radar
description: Use when prioritizing, ranking, comparing, or planning features and roadmaps, including what to build next, backlog review, or .feature-radar/ reassessment. Use feature-radar-scan to generate new ideas first.
---

# Discovery & Prioritisasi Feature

## Routing Mode

<HARD-GATE>
Parse argumen user SEBELUM logic lain. Tentukan mode:

| Argument | Mode | Phases |
|----------|------|--------|
| (none) or `full` | full | 1-6 (all) |
| `quick` | quick | 1-3 only |
| `evaluate` | evaluate | reconciliation → 5-6 (skip 1-3) |
| `#N` (e.g. `#2`) | focus | Read opportunity N → Phase 5 (single item) → Phase 6 |

Aturan routing:
- **full**: Ikuti workflow normal (Phase 1-6).
- **quick**: Eksekusi Phase 1-3, lalu lompat ke Completion Summary.
- **evaluate**: Jalankan rekonsiliasi "Subsequent Runs" (langkah 1-2), lalu lompat langsung ke Phase 5-6.
- **focus (#N)**: Baca `.feature-radar/opportunities/{N}-*.md`. Jika tidak ditemukan, list opportunities yang tersedia dan minta user memilih. Lalu jalankan Phase 5 untuk opportunity tunggal itu, diikuti Phase 6.

Nyatakan mode yang terdeteksi sebelum lanjut: "Mode: {mode}"
</HARD-GATE>

## Bootstrap (Run Pertama)

Jika `.feature-radar/` belum ada di project root, buat:

```
.feature-radar/
├── base.md
├── archive/
├── opportunities/
├── specs/
└── references/
```

Lalu generate `base.md` dengan menyelesaikan berikut:

<HARD-GATE>
Selesaikan SEMUA langkah sebelum menyajikan base.md ke user:

1. **Deteksi stack** — baca `go.mod`, `package.json`, `Cargo.toml`, `pyproject.toml`. Ikuti imports untuk memahami dependency graph. Jangan hanya baca config — pahami arsitektur.
2. **Petakan struktur** — list direktori top-level. Untuk tiap direktori, baca minimal satu file untuk memahami tujuannya. Identifikasi: entry points, core logic, tests, docs, configuration.
3. **Ekstrak features** — scan exports, commands, API routes, atau public functions. Baca implementasinya, bukan hanya namanya. Pahami apa yang tiap feature lakukan.
4. **Temukan sumber inspirasi** — baca README, CONTRIBUTING, docs/ untuk proyek dan komunitas terkait
5. **Verifikasi dengan user** — sajikan base.md yang dihasilkan dan tanya: "Apakah ini akurat menggambarkan proyekmu?"
</HARD-GATE>

Setelah menyajikan base.md, dukung refinement iteratif per `references/WORKFLOW-PATTERNS.md`.

<HARD-GATE>
JANGAN lanjut ke Workflow sampai user menyetujui base.md.
</HARD-GATE>

### Template base.md

Generate `base.md` mengikuti struktur di `references/SPEC.md` (sections 2-5).
Baca `references/SPEC.md` dulu, lalu isi `{placeholders}` dengan analisis spesifik proyek.

Section kunci yang di-generate:
- **Project Context** — bahasa terdeteksi, arsitektur, area feature kunci, filosofi inti, sumber inspirasi
- **Feature Inventory** — tabel implemented features + tabel value & innovation landscape
- **Tracking Summary** — counts per kategori (mulai dari 0)
- **Directory Layout** — tree view
- **Classification Rules** — per references/SPEC.md §3.2-3.5
- **Maintenance Workflow** — alur feature antar direktori
- **Archive Extraction Checklist** — per references/SPEC.md §4.3

Setelah membuat direktori, tanya user:
**"Haruskah saya tambahkan `.feature-radar/` ke `.gitignore`?"**
(Direkomendasikan bila data tracking bersifat internal dan tidak boleh di-commit.)

## Subsequent Runs

Pada run berikutnya (`.feature-radar/` sudah ada):
1. Baca `base.md` yang ada — JANGAN overwrite
2. Jalankan rekonsiliasi per `references/DEEP-READ.md` langkah 2-6
3. Lanjut ke Mode Routing

## Behavioral Directives

<HARD-GATE>
Baca dan ikuti `references/DIRECTIVES.md`.

Direktif tambahan untuk skill ini:
- **Jangan skip phase di luar aturan mode** — ikuti HARD-GATE Mode Routing dan eksekusi Phase. Untuk phase kondisional, nyatakan hasil cek kondisi skip sebelum memutuskan skip.
- **Rekonsiliasi pada subsequent runs** — lihat section "Subsequent Runs" di atas.
</HARD-GATE>

## Workflow

Eksekusi phases berurutan.

<HARD-GATE>
Aturan eksekusi Phase (tergantung mode):

**full mode** (default):
- Phase 1-3: SELALU eksekusi.
- Phase 4: Skip HANYA bila tidak ada direktori dokumentasi.
- Phase 5-6: Skip HANYA bila tidak ada open opportunities.

**quick mode**:
- Phase 1-3: Eksekusi. Berhenti setelah Phase 3 → Completion Summary.

**evaluate mode**:
- Phase 1-4: Skip (rekonsiliasi sudah dilakukan di Subsequent Runs).
- Phase 5-6: Eksekusi. Skip HANYA bila tidak ada open opportunities.

**focus mode (#N)**:
- Phase 1-4: Skip.
- Phase 5: Evaluasi hanya opportunity yang ditarget.
- Phase 6: Propose hanya untuk opportunity itu.

Untuk tiap phase yang selesai, nyatakan apa yang dihasilkan sebelum lanjut ke phase berikutnya.
</HARD-GATE>

### Phase 1: Scan & Classify

1. Baca source files (ide feature, user feedback, observasi ekosistem, proposal kreatif, issue trackers)
2. Cross-reference tiap entry terhadap codebase
3. Klasifikasi:
   - **Done / Covered / Rejected / N/A** → archive
   - **Open / Partially Done** → opportunity
   - **Cross-cutting pattern** → specs
   - **External observation** → references

**Checkpoint**: Sajikan hasil klasifikasi memakai format ini, lalu tanya "Lanjut ke Phase 2?"

```
Phase 1 complete:
| Classification | Count | Items |
|---------------|-------|-------|
| Archive       | {n}   | {list} |
| Opportunity   | {n}   | {list} |
| Spec          | {n}   | {list} |
| Reference     | {n}   | {list} |
```

### Phase 2: Archive Completed Features

Untuk tiap kandidat archive:

1. Buat `archive/{nn}-{slug}.md`
2. Jalankan **Archive Extraction Checklist** (wajib):
   - Extract learnings → `specs/`
   - Derive opportunities baru → `opportunities/`
   - Update references → `references/`
   - Update ecosystem trends → `specs/ecosystem-trends.md`
3. Tandai entry sebagai processed di source (strikethrough + status)

### Phase 3: Organize Open Opportunities

1. Buat `opportunities/{nn}-{slug}.md`
2. Nilai **Impact** dan **Effort** secara realistis
3. Tulis "Our Position" yang jujur — apakah kita benar-benar menginginkan ini?

**Checkpoint**: Sajikan opportunities memakai format ini, lalu tanya "Lanjut ke Phase 4?"

```
Phase 3 complete: {n} opportunities organized
| # | Opportunity | Impact | Effort | Our Position |
|---|------------|--------|--------|-------------|
| {nn} | {title} | High/Med/Low | High/Med/Low | {1-line stance} |
```

### Phase 4: Gap Analysis

Temukan implemented features yang tidak disebut docs:

1. Scan dokumentasi untuk coverage implemented features
2. Untuk tiap gap: feature mana, halaman mana yang harus mencakupnya, standalone guide atau section

### Phase 5: Evaluate & Prioritize

| Kriteria | Pertanyaan |
|-----------|----------|
| **Real user demand** | Apakah users benar-benar meminta ini? |
| **Value uplift** | Apakah ini bermakna meningkatkan user experience atau membuka kemungkinan baru? |
| **Innovation potential** | Apakah ini membawa creative breakthrough atau pendekatan unik? |
| **Effort / impact ratio** | Apakah cost justified oleh benefit? |
| **Architectural fit** | Apakah selaras dengan filosofi inti kita? |
| **Ecosystem timing** | Apakah ekosistem sudah siap? |

Rank ke tiers:
- **Build next**: Value tinggi + demand kuat atau innovation potential + effort wajar
- **Build soon**: Value bagus + demand moderat
- **Monitor**: Demand rendah atau prematur
- **Skip**: Konflik dengan filosofi atau value negligible

**Checkpoint**: Sajikan tier ranking memakai format ini, lalu tanya "Lanjut ke Phase 6 (Propose)?"

```
Phase 5 complete:
| Tier | # | Opportunity | Demand | Value | Innovation | Effort/Impact | Fit | Timing |
|------|---|------------|--------|-------|------------|--------------|-----|--------|
| Build next | {nn} | {title} | {H/M/L} | {H/M/L} | {H/M/L} | {H/M/L} | {H/M/L} | {H/M/L} |
| Build soon | ... | | | | | | |
| Monitor    | ... | | | | | | |
| Skip       | ... | | | | | | |
```

### Phase 6: Propose & Decide

Untuk tiap feature "Build next" (top 1-3), sajikan proposal card:

```
### {nn}. {Title}
**Pitch**: {Satu paragraf — value apa yang diciptakan?}
**Effort**: {N days} — {justifikasi singkat}
**Key decisions**:
- {decision 1}
- {decision 2}
```

Setelah semua cards, tanya: **"Haruskah kita masuk plan mode untuk [feature]?"**

## Completion Summary

Ikuti template di `references/DIRECTIVES.md`, dengan nama skill "Complete" dan baris tambahan:
`Top recommendation: {feature name} — {one-line pitch}`

## Guardrails

- **Jangan copy membabi buta.** Evaluasi fit dengan arsitektur dan users MU, bukan milik orang lain.
- **Jangan overcount.** 1 issue tanpa comments = sinyal lemah.
- **Jangan undercount.** Banyak permintaan independen = sinyal kuat.
- **Kejar value, bukan features.** Tanya "masalah apa yang diselesaikan?" sebelum "ini melakukan apa?"
- **Jujur soal effort.** Low < 1 hari. Medium 1-3 hari. High 1+ minggu.
- **Challenge items deferred.** "Deferred" ≠ "selamanya" — evaluasi ulang tiap sesi.
- **Berpikir kreatif.** Features terbaik tidak selalu yang obvious — cari sudut novel.
