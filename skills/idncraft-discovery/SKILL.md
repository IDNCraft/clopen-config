---
name: idncraft-discovery
description: Use when starting an IDNCraft Indonesian Markdown backlog through structured brainstorming and a read-only audit of feature opportunities, bugs, test gaps, refactors, docs, security, and performance. Do not edit source code or delegate.
argument-hint: "Describe the product goal, repository scope, or behavior to investigate"
user-invocable: false
---

# IDNCraft Discovery

Ubah request open-ended menjadi tasks berbasis bukti untuk Copilot Chat. Tulis discovery notes dalam Bahasa Indonesia secara default. Biarkan canonical task names, code symbols, commands, paths, URLs, dan exact provider labels tidak berubah. Fase ini tidak edit source code, tidak create Trello cards, tidak create GitHub issues, tidak create branches, dan tidak dispatch agent workers.

## Prosedur

1. Baca request dan identifikasi product goal, scope repository atau direktori, constraints, dan desired outcome. Ajukan satu pertanyaan fokus hanya bila ada fakta hilang yang memblokir discovery yang berguna.
2. Jalankan satu pass brainstorming singkat. Pisahkan user value, opsi teknis, non-goals, risks, dan success signals. Pakai ulang `superpowers-brainstorming` saat request berupa fitur baru atau behavior change.
3. Inspeksi permukaan code relevan terkecil: entrypoints, owning modules, nearby tests, configuration, docs, dan direct callers. Utamakan search terarah dan read-only tools. Jangan scan repo yang tidak terkait atau tulis temporary project files.
4. Catat bukti untuk setiap temuan: file path dan symbol, nama test, hasil perintah, konteks issue, atau catatan `unverified` eksplisit. Jangan pernah menyajikan asumsi sebagai bug terkonfirmasi.
5. Klasifikasikan tiap temuan sebagai tepat satu dari `feature`, `bug`, `test`, `refactor`, `docs`, `security`, atau `perf`.
6. Rekomendasikan grouping sebelum pembuatan backlog. Satukan items saat satu implementasi dan satu PR bisa memenuhinya. Pisahkan items saat punya owner, lifecycle, blocker, acceptance criteria, atau PR yang independen.

## Kontrak Finding

Kembalikan satu record terstruktur per kandidat task:

- `task_name`: nama imperatif ringkas, unik dalam satu run dan tidak berubah antar reruns; jangan sintesis ID, slug, atau counter
- `type`: satu klasifikasi yang diizinkan
- `title`: title imperatif ringkas
- `evidence`: paths, symbols, tests, atau detail repro yang persis
- `observed`: perilaku saat ini, bila relevan
- `expected`: perilaku yang diinginkan, bila relevan
- `impact`: dampak user, produk, reliabilitas, security, atau maintenance
- `confidence`: `confirmed`, `likely`, atau `unverified`
- `recommendation`: next action terkecil yang berguna
- `acceptance_criteria`: kondisi selesai yang observable
- `test_plan`: proposal test atau verifikasi yang fokus
- `priority`: `P0`, `P1`, `P2`, atau `P3`, beserta alasan
- `dependencies`: blocker yang diketahui atau `none identified`
- `grouping`: parent task yang diusulkan dan checklist items, atau `standalone`

Untuk bugs, sertakan langkah repro dan suspected controlling code path. Untuk temuan security, hindari mengekspos secrets atau exploit payloads di artefak. Untuk test gaps, sebutkan perilaku yang belum ter-cover dan regresi yang akan dicegah.

## Aturan Output

- Temuan dulu; summary singkat kemudian.
- Bedakan bukti terkonfirmasi dari hipotesis.
- Pertahankan pertanyaan yang belum terjawab untuk backlog alih-alih memilih diam-diam.
- Akhiri dengan daftar task yang diusulkan dan handoff yang jelas ke `idncraft-backlog`.
