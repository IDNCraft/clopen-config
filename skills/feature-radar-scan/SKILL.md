---
name: feature-radar-scan
description: Use when generating new feature opportunities from brainstorming, feedback, ecosystem trends, research, or adjacent tools in .feature-radar/opportunities/. Do not use to evaluate or prioritize existing ideas.
---

# Scan Opportunities

Temukan opportunities feature baru dan tambahkan ke `.feature-radar/opportunities/`.

## Deep Read

<HARD-GATE>
Baca dan ikuti `../feature-radar/references/DEEP-READ.md` — selesaikan semua 6 langkah sebelum lanjut.
</HARD-GATE>

## Behavioral Directives

<HARD-GATE>
Baca dan ikuti `../feature-radar/references/DIRECTIVES.md`.

Direktif tambahan untuk skill ini:
- **Filter agresif** — JANGAN buat file opportunity untuk sinyal lemah. Bila tidak bisa cite demand evidence yang konkret, skip.
</HARD-GATE>

## Brainstorm Intake

<HARD-GATE>
Evaluasi apakah user datang dengan ide yang vague atau eksploratif.

Masuk Brainstorm Intake bila SALAH SATU ini benar:
- User berkata "I have an idea", "what if we...", "I was thinking about...", "brainstorm"
- User mendeskripsikan masalah tanpa bentuk feature yang jelas
- Input user kekurangan demand signals spesifik, estimasi impact/effort, atau nama feature konkret

Lewati Brainstorm Intake bila SEMUA ini benar:
- User memberi direktif spesifik seperti "scan opportunities", "scan ecosystem", "find new features"
- Input user tidak mengandung ide personal atau eksplorasi vague

Bila melewati, lompat langsung ke ## Workflow.
</HARD-GATE>

### Phase 1: Core Questions

Tanyakan satu per satu. Utamakan multiple-choice bila memungkinkan.

1. **Problem space** — "Masalah apa yang coba diselesaikan, atau experience apa yang ingin di-improve?"
   - Cross-reference: search `opportunities/` dan `archive/` existing untuk tema terkait.
   - Bila match ditemukan, surface: "Apakah ini terkait #{nn} {title}, atau arah yang completely berbeda?"
2. **Target user** — "Siapa yang benefit dari feature ini?"
   - Tawarkan pilihan dari `base.md` Project Context bila tersedia.
3. **Spark** — "Apa yang memicu ide ini?"
   - (A) Pain point dari pemakaian sendiri
   - (B) Melihat feature serupa di tool/proyek lain
   - (C) Kemungkinan teknis baru (API baru, library baru)
   - (D) Feedback komunitas/user
   - (E) Eksplorasi kreatif murni

### Phase 2: Adaptive Depth

Setelah Phase 1, nilai kematangan ide:

**Mature** (punya problem + user + demand signal yang jelas):
→ Tanya 1 closing question untuk konfirmasi scope, lalu lanjut ke Exit.

**Emerging** (punya problem tapi bentuk fuzzy):
→ Tanya hingga 3 pertanyaan tambahan untuk mempertajam:
  - "Usage-nya seperti apa di bayanganmu?"
  - "Pernah melihat implementasi yang disukai?" (bila ya, pertimbangkan membuat entry `references/`)
  - "Scope minimum yang terasa useful?" (MVP scoping)

**Raw** (eksplorasi murni, belum ada problem jelas):
→ Ganti ke dialog open-ended. Tanya hingga 5 pertanyaan tambahan:
  - Eksplorasi kemungkinan adjacent
  - Challenge asumsi: "Bila tidak build ini, loss terbesar apa?"
  - Cari demand signals: "Adakah (termasuk dirimu) yang berulang kena masalah ini?"
  - Berhenti saat: bentuk feature jelas muncul, ATAU user berkata "enough"

### Exit: Output Options

Ringkas ide yang disempurnakan:

"Berikut ringkasan diskusi kita:
- **Problem:** {problem}
- **Target user:** {target user}
- **Direction:** {feature shape}
- **Demand signal:** {demand evidence atau 'creative exploration'}
- **Related items:** {related opportunities/archive/specs, atau 'none found'}"

Lalu tanya:

"Apa yang ingin dilakukan berikutnya?"
- **(A) Proceed to scan** — gunakan direction ini sebagai konteks fokus, search semua 6 sources untuk evidence pendukung dan related opportunities
- **(B) Save as opportunity draft** — tulis ke `opportunities/{nn}-{slug}.md` dengan Status: Open, putuskan nanti apakah scan

Bila (A): Pass ringkasan sebagai konteks ke ## Workflow Step 1, dengan fokus menyempit ke direction teridentifikasi.
Bila (B): Buat file opportunity mengikuti `../feature-radar/references/SPEC.md` § 3.3, isi fields dari ringkasan intake, lalu jalankan Annotation Checkpoint per `../feature-radar/references/WORKFLOW-PATTERNS.md`. Setelah approval, sajikan Completion Summary dan sarankan "run a focused scan around this direction" sebagai next step.

## Workflow

1. **Identifikasi sources** — di mana mencari ide:
   - **User signals**: issues, discussions, forum posts, support requests
   - **Creative exploration**: brainstorming "what if we...", mengombinasikan existing features dengan cara baru
   - **Ecosystem evolution**: adjacent tools, emerging standards, kapabilitas baru di dependencies
   - **Technical possibilities**: API, library, atau teknik baru yang membuka hal yang sebelumnya impossible
   - **Cross-project research**: pendekatan menarik dari proyek terkait (dari base.md Inspiration Sources)
   - **Community conversations**: Reddit, HN, Discord, blog posts
   - **Bila Brainstorm Intake selesai**: gunakan ringkasan intake sebagai arah fokus utama. Prioritaskan sources paling relevan dengan problem space teridentifikasi. Tetap scan semua 6 tipe source, tapi bobotkan hasil ke arah intake.
2. **Scan dan kumpulkan** — untuk tiap source, cari:
   - Unmet user needs dan recurring pain points
   - Ide feature dengan demand signals (upvotes, comments, banyak permintaan independen)
   - Pendekatan kreatif yang bisa enhance fungsionalitas existing
   - Technical breakthroughs yang membuka kemungkinan baru
   - Patterns yang emerging di banyak tools
3. **Deduplikasi** — cek terhadap file `opportunities/` dan `archive/` existing
4. **Cross-reference codebase** — untuk tiap kandidat, search proyek untuk cek:
   - Sudah partially implemented? → tandai "Partially Done"
   - Apakah arsitektur existing mendukung ini? → catat di "Design Notes"
   - TODOs atau FIXMEs terkait di kode? → cite
5. **Evaluasi tiap kandidat**:

<HARD-GATE>
Sebelum membuat file opportunity apapun, evaluasi kandidat terhadap SEMUA 6 kriteria.
Tiap kriteria wajib dibahas eksplisit — jangan skip satupun.
</HARD-GATE>

| Kriteria | Pertanyaan |
|-----------|----------|
| **Real user demand** | Apakah users benar-benar meminta ini, atau ini menyelesaikan latent need? |
| **Value uplift** | Apakah ini bermakna meningkatkan user experience atau membuka kemungkinan baru? |
| **Innovation potential** | Apakah ini membawa creative breakthrough atau pendekatan unik? |
| **Effort / impact ratio** | Apakah cost justified oleh benefit? |
| **Architectural fit** | Apakah selaras dengan filosofi inti kita? |
| **Ecosystem timing** | Apakah ekosistem sudah siap? |

6. **Buat file opportunity** — untuk tiap kandidat viable, tulis `.feature-radar/opportunities/{nn}-{slug}.md`
7. **Checkpoint — Review & Annotate** per `../feature-radar/references/WORKFLOW-PATTERNS.md`

Sajikan hasil scan memakai format ini:

```
Scan complete: {n} new opportunities
| # | Opportunity | Demand Signal | Impact | Effort | Source |
|---|------------|---------------|--------|--------|--------|
| {nn} | {title} | {evidence} | H/M/L | H/M/L | {where found} |
```

8. **Update base.md** — increment opportunities count, update Value & Innovation Landscape bila perlu

## Format File Opportunity

Gunakan format yang didefinisikan di `../feature-radar/references/SPEC.md` § 3.3 (`opportunities/{nn}-{slug}.md`).

## Guidelines

- Jangan buat opportunities untuk tiap ide yang ditemukan. Filter agresif — sinyal lemah buang atensi.
- 1 issue tanpa comments = sinyal lemah. Banyak permintaan independen = sinyal kuat.
- Ide kreatif tanpa demand existing tetap bisa valid — nilai innovation potential secara terpisah.
- Tulis "Our Position" yang jujur — boleh bilang "we don't want this" atau "not yet."
- Number berurutan dari nomor tertinggi existing di `opportunities/` dan `archive/`.
- Bila scanning mengungkap masalah orang lain yang sudah kita selesaikan, tambah ke `references/` sebagai gantinya.

## Example Output

```
→ Created opportunities/07-streaming-output.md (Impact: High, Effort: Medium)
→ Skipped: "hook system" already exists as opportunities/03-hook-system.md
→ Updated base.md: opportunities 6 → 7
```

### Brainstorm Intake Example

```
User: "I was thinking... what if we could automatically detect when a feature is getting stale?"

Phase 1:
  Q1 (Problem): "What problem are you trying to solve?" → Feature opportunities sitting unreviewed
  Cross-ref: Found #05 role-assignment — user confirms: different direction
  Q2 (Target): "Who benefits?" → Project maintainers managing backlogs
  Q3 (Spark): (A) Pain point from own usage

Phase 2 (Emerging → 2 follow-ups):
  Q4: "What does usage look like?" → Periodic check, flag items older than N days with no activity
  Q5: "Minimum useful scope?" → Just a reminder in completion summary, no automation needed

Exit summary:
  Problem: Stale opportunities go unnoticed
  Target user: Project maintainers
  Direction: Staleness detection in completion summaries
  Demand signal: Personal pain point (single user)
  Related: None found

User chose: (B) Save as opportunity draft
→ Created opportunities/06-staleness-detection.md (Impact: Low, Effort: Low)
→ Suggested next step: "run a focused scan around staleness detection"
```

## Completion Summary

Ikuti template di `../feature-radar/references/DIRECTIVES.md`, dengan nama skill "Scan Complete".
