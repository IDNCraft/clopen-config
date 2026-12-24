---
name: feature-radar-ref
description: Use when recording external observations, ecosystem trends, articles, tools, or creative inspiration in .feature-radar/references/. Do not use for internal learnings or feature prioritization.
---

# Tambah Reference

Rekam observasi eksternal ke `.feature-radar/references/`.

## Deep Read

<HARD-GATE>
Baca dan ikuti `../feature-radar/references/DEEP-READ.md` — selesaikan semua 6 langkah sebelum lanjut.
</HARD-GATE>

## Behavioral Directives

<HARD-GATE>
Baca dan ikuti `../feature-radar/references/DIRECTIVES.md`.
</HARD-GATE>

## Workflow

1. **Identifikasi source** — tanya user apa yang mereka amati:
   - Proyek, teknik, atau pendekatan kreatif yang menarik?
   - Trend ekosistem atau pattern yang emerging?
   - Feature atau solusi notable dari proyek terkait?
   - Komparasi, feedback, atau pertanyaan user?
   - Riset, artikel, atau talk dengan insights relevan?
2. **Kumpulkan konteks** — URL, tanggal, detail kunci. Bila user memberi URL GitHub, fetch issue/PR untuk konteks penuh.
3. **Klasifikasi** — tentukan file yang tepat:
   - File reference existing → append entry baru
   - Topik baru → buat `.feature-radar/references/{topic}.md`
4. **Nilai impact**:

<HARD-GATE>
Sebelum menulis ke references/, nilai impact dengan menjawab SEMUA ini:
- Opportunity atau ide feature baru? → nyatakan ya/tidak, sarankan file bila ya
- Cara enhance features existing? → nyatakan ya/tidak, sarankan update bila ya
- Trend ekosistem? → nyatakan ya/tidak, sarankan update specs/ecosystem-trends.md bila ya
</HARD-GATE>
5. **Checkpoint** — Nyatakan apa yang ditulis dan hasil penilaian impact. Tanya: "Saya sudah update `references/{topic}.md`. Apakah ini terlihat benar, atau harus saya sesuaikan?" Tunggu konfirmasi user sebelum lanjut.
6. **Update base.md** — increment references count di Tracking Summary

## Format File

Gunakan format yang didefinisikan di `../feature-radar/references/SPEC.md` § 3.5 (`references/{topic}.md`).

## Konvensi Naming

Namai berdasarkan subjek yang di-track, bukan event:

- Bagus: `vercel-skills-ecosystem.md`, `agent-path-conventions.md`, `cli-ux-patterns.md`
- Jelek: `2026-02-18-update.md`, `interesting-finding.md`

## Guidelines

- Selalu cite URL source dan tanggal untuk traceability.
- Append entries baru secara kronologis ke file existing — jangan buat file baru per observasi.
- Bersikap objektif. Rekam apa yang terjadi, lalu nilai implikasinya secara terpisah.
- Bila observasi mengungkap need yang belum terpenuhi atau innovation opportunity, proaktif sarankan membuat opportunity.
- Cari inspirasi kreatif, bukan hanya feature gaps — cara orang lain menyelesaikan masalah bisa memicu ide baru.

## Example Output

```
→ Appended to references/cli-ux-patterns.md
→ Suggested: new opportunity "interactive config wizard"
→ Updated base.md: references 3 → 3 (appended, not new file)
```

## Completion Summary

Ikuti template di `../feature-radar/references/DIRECTIVES.md`, dengan nama skill "Ref Complete".
