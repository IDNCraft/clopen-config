---
name: superpowers-brainstorming
description: Use when clarifying user intent, constraints, options, or success criteria before implementing a new feature, creative work, UI change, or behavior change.
---

# Brainstorming

Gunakan skill ini untuk pekerjaan feature, refactor, UX, atau perubahan behavior. Lewati untuk fix kecil yang scopenya sudah jelas.

## Proses

1. Inspeksi file proyek yang relevan, docs, dan implementasi di sekitarnya.
2. Nyatakan masalah saat ini dan satu hipotesis yang falsifiable atau satu goal.
3. Ajukan pertanyaan yang fokus satu per satu saat requirement belum jelas.
4. Tawarkan 2-3 opsi implementasi beserta tradeoff dan rekomendasi.
5. Sajikan desain ringkas yang mencakup scope, data flow, error, dan testing.
6. Tunggu approval user sebelum menulis kode implementasi.
7. Setelah disetujui, transisi ke `writing-plans` untuk pekerjaan multi-step.

## Aturan Scope

- Jaga desain proporsional terhadap risiko task.
- Buang improvement yang tidak terkait dan feature spekulatif.
- Utamakan pattern proyek yang sudah ada dan perubahan terkecil yang viable.
- Sebutkan asumsi yang belum resolved secara eksplisit.

## Hard Gate

Jangan implementasikan feature baru atau perubahan behavior sebelum desain disetujui. Probe kecil yang reversible hanya diizinkan saat dibutuhkan untuk menyelesaikan unknown yang konkret.
