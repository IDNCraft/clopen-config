---
name: idncraft-backlog
description: Use when converting IDNCraft brainstorming or read-only discovery into a stable Bahasa Indonesia Markdown backlog with IDs, priorities, dependencies, acceptance criteria, and provider-link placeholders. Do not sync providers or implement code.
argument-hint: "Provide discovery findings or an existing IDNCraft run to synthesize"
user-invocable: false
---

# IDNCraft Backlog

Buat artefak Markdown kanonis yang dirujuk Copilot Chat, Trello, GitHub issues, dan agent worker. Bahasa Indonesia adalah bahasa artefak. Fase ini hanya mengubah artefak Markdown yang diminta.

## Kebijakan Bahasa

- Set metadata run `artifact_language: id`.
- Tulis headings, summaries, findings, acceptance criteria, test plans, risks, dan run logs dalam Bahasa Indonesia.
- Biarkan canonical task names, code symbols, commands, file paths, URLs, API names, dan exact existing provider labels tidak berubah.
- Simpan bahasa output provider terpisah sebagai `provider_language: id` atau `provider_language: en`; jangan pernah tulis ulang Markdown kanonis agar cocok dengan provider.
- Default setiap preview provider ke `id` kecuali user memilih `en` untuk provider itu.

## Lokasi Artefak

Utamakan konvensi proyek yang ada untuk planning documents. Jika tidak ada, pakai `docs/idncraft/<run-id>.md`. Satu run per request dan lanjutkan artefak yang ada saat task IDs cocok. Jangan buat file kedua untuk rerun.

## Aturan Penamaan Task

Pakai nama task imperatif ringkas yang persis sebagai identitas kanonis. Nama harus unik dalam satu run dan tetap tidak berubah di semua edit dan reruns. Jangan prepend `IDNC-`, jangan generate slug, atau tambah counter. Taruh nama task persis di setiap heading task dan title provider. Catat identifier native provider seperti `IDN-123`, nomor GitHub issue, atau Trello card ID hanya setelah sinkronisasi.

## Kontrak Prioritas Kanonis

Setiap actionable task wajib memuat tepat satu prioritas kanonis:

| Markdown | Trello label |
| --- | --- |
| `P0` | `priority:P0` |
| `P1` | `priority:P1` |
| `P2` | `priority:P2` |
| `P3` | `priority:P3` |

Jangan pakai `no priority` untuk actionable task. Prioritas hilang, ganda,
atau nilai di luar `P0`-`P3` membuat task malformed dan memblokir semua
sync provider untuk task itu. Provider wajib map dari field ini persis; mereka
tidak boleh menginfer prioritas dari urutan list, labels, wording title, state issue, atau
tipe task.

## Kontrak Markdown

Tulis sections ini:

1. Metadata run: run ID, repository, scope, tanggal, `artifact_language: id`, state saat ini, issue policy, pilihan bahasa provider, `confirmation_mode`, dan source evidence.
2. Ringkasan keputusan: asumsi, non-goals, pertanyaan yang belum terjawab, dan rationale grouping.
3. Katalog task: satu heading per parent task dengan:
   - nama task kanonis yang persis
   - type, priority, area, confidence, status, dan owner boundary
   - evidence dan perilaku saat ini
   - expected behavior atau user value
   - acceptance criteria
   - focused test plan
   - dependencies dan risks
   - perilaku Trello card dan GitHub issue yang diusulkan
   - external links: Trello, GitHub issue, agent worker, PR
4. Subitem checklist di bawah tiap parent bila berbagi satu deliverable dan PR.
5. Run log: preview provider dan bahasa, konfirmasi, external IDs Trello/GitHub, eksekusi agent-worker dan laporan primary review, laporan second-opinion Copilot opsional, dan keputusan user.

Pakai status dari orchestrator: `DISCOVERY`, `BACKLOG_DRAFT`, `WAITING_BACKLOG_CONFIRMATION`, `SYNC_PREVIEW`, `WAITING_SYNC_CONFIRMATION`, `AGENT_HANDOFF`, `WAITING_PR`, `AGENT_REVIEWED`, `SECOND_OPINION`, `WAITING_USER_DECISION`, dan `DONE`.

## Aturan Grouping

Buat satu parent task bila semua items berbagi implementasi, owner boundary, acceptance outcome, dan PR. Pakai Markdown checkboxes untuk subitem implementasi, test, dokumentasi, atau verifikasi. Buat parent tasks terpisah bila item punya blocker, priority, owner, release risk, atau PR yang independen. Catat alasan setiap split atau merge.

## Quality Gate

Sebelum handoff:

- Setiap task punya evidence atau penanda `unverified` eksplisit.
- Setiap bug punya observed behavior, expected behavior, impact, repro, dan regression test plan.
- Setiap feature punya user value, non-goals, acceptance criteria, dan test plan.
- Setiap task punya satu type, priority, area, dan nama task kanonis yang unik.
- Setiap prioritas tepat satu dari `P0`, `P1`, `P2`, atau `P3` dan dipetakan lewat
   kontrak prioritas kanonis.
- Tanpa secret, credential, token, atau sensitive payload.
- Records eksternal masih ditandai `pending` hingga sync gate lolos.
- Approval Markdown masih `pending` hingga user mengonfirmasi katalog task yang dihasilkan.
- Dalam `confirmation_mode: non_interactive`, catat automatic backlog dan sync approvals hanya setelah previews dibuat; jangan pernah sembunyikan preview dari run log.

Akhiri dengan memanggil skills provider terpilih (`idncraft-trello`, `idncraft-github-issue`, dan/atau `idncraft-gitlab-issue`) dalam mode preview. Jangan create atau update external records dari skill ini.
