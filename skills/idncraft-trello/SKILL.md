---
name: idncraft-trello
description: Use when previewing or syncing an IDNCraft Markdown backlog to Trello boards, lists, cards, labels, checklists, comments, or links in Indonesian or English. Requires TRELLO_API_KEY and TRELLO_TOKEN; confirm before writes.
homepage: https://developer.atlassian.com/cloud/trello/rest/
metadata: {"idncraft":{"requires":{"bins":["curl","jq"],"env":["TRELLO_API_KEY","TRELLO_TOKEN"]}}}
argument-hint: "Markdown backlog path and optional board/list target"
user-invocable: false
---

# IDNCraft Trello

Kelola Trello langsung lewat REST API. Markdown tetap source of truth dan tetap Bahasa Indonesia. Pakai `curl` untuk requests dan `jq` untuk inspeksi JSON yang aman.

## Bahasa

Pilih `provider_language: id` atau `provider_language: en` untuk sync ini; default `id`. Terjemahkan title card, descriptions, checklist items, dan comments ke bahasa terpilih. Biarkan canonical task names, code, paths, URLs, dan nama label Trello yang ada tidak berubah.

## Setup

Pakai credentials yang ada saja. Pertama cek shell saat ini untuk `TRELLO_API_KEY` dan `TRELLO_TOKEN`. Jika salah satu hilang, cek `~/.bashrc`; di macOS cek juga `~/.zshrc`, lalu load nilai exported yang ada ke shell saat ini.

```bash
if [[ -z "${TRELLO_API_KEY:-}" || -z "${TRELLO_TOKEN:-}" ]]; then
   for startup_file in "$HOME/.bashrc" "$HOME/.zshrc"; do
      [[ -r "$startup_file" ]] || continue
      source "$startup_file"
      [[ -n "${TRELLO_API_KEY:-}" && -n "${TRELLO_TOKEN:-}" ]] && break
   done
fi
```

Jangan pernah print, commit, atau taruh nilai ini di Markdown, deskripsi card, comments, logs, atau chat. Jangan minta user membuat atau re-export credentials saat sudah ada. Berhenti jika salah satu variabel masih hilang. Wajibkan `curl` dan `jq`.

## Invokasi

```text
/idncraft-trello <backlog-path>
```

Pakai board/list ID dari konteks perintah, URL Trello, config proyek terdokumentasi, atau output discovery. Jika target ambigu, list kandidat dan tanya. Jangan pernah menebak board atau list.

## API Base

Semua contoh memakai:

```bash
TRELLO_API="https://api.trello.com/1"
AUTH="key=$TRELLO_API_KEY&token=$TRELLO_TOKEN"
```

Pakai `curl -sS` dan pipe response bodies lewat `jq`. Perlakukan respons non-2xx sebagai failures; jangan lanjut dengan ID tebakan.

## Discover Boards, Lists, dan Cards

List boards:

```bash
curl -sS "$TRELLO_API/members/me/boards?$AUTH&fields=name,id,url" \
   | jq '.[] | {name, id, url}'
```

List lists dalam board:

```bash
curl -sS "$TRELLO_API/boards/<boardId>/lists?$AUTH&fields=name,id,closed" \
   | jq '.[] | {name, id, closed}'
```

List cards dalam board:

```bash
curl -sS "$TRELLO_API/boards/<boardId>/cards?$AUTH&fields=name,id,idList,desc,url,labels" \
   | jq '.[] | {name, id, idList, url, labels}'
```

Pakai respons board card untuk mencari nama task kanonis yang persis, lalu verifikasi `run_id` atau source artifact link di description sebelum membuat apa pun. Periksa juga linked GitHub issue/PR URLs, task identifiers, dan branches. Satu card cocok adalah kanonis; update alih-alih membuat duplikat. Open PR berarti implementasi sudah dimulai: pakai ulang canonical card, catat/verifikasi link PR dan `linked_pr_state: open`, dan blokir dispatch agent-worker. Jangan pernah buat second implementation card atau review-only card otomatis karena ada PR. Merged PR mendukung completion hanya setelah bukti workflow eksplisit; closed atau unmerged PR tetap unresolved dan tidak boleh membuat card baru. Jika ada banyak match atau run/source tidak cocok, berhenti dan tanya. Separate review card mewajibkan permintaan eksplisit user, scope review yang distinct, dan linked preview.

## Preview IDNCraft

Baca backlog Markdown dan bangun dry-run preview. Untuk tiap task terpilih tampilkan:

- nama task kanonis dan nama card yang persis
- `create` atau `update`
- target board dan list
- resolved target list ID
- prioritas Markdown sumber dan label prioritas Trello yang dipetakan persis
- existing labels untuk ditambahkan
- stale managed priority labels untuk dihapus
- missing labels untuk dibuat
- ringkasan description dan link Markdown sumber
- checklist items
- linked GitHub issue, bila ada
- duplicate check: `reuse|create|block`, beserta bukti card/issue/PR cocok
- linked PR state: `none|open|merged|closed|ambiguous`
- bahasa provider: `id` atau `en`
- `priority_check: pass|block`

Grouping default: satu parent task = satu card; subitems bersama = checklist. Split ke card lain hanya saat backlog mencatat owner, blocker, lifecycle, priority, atau PR yang independen.

Nama label yang disarankan (pakai ulang exact Agent Sync board labels, tanpa prefix):

- `SECURITY` (orange), `API` (orange)
- `TEST` (green), `CLI-UX` (lime)
- `PERF` (pink), `RELEASE` (purple)
- `BUG` (red), `DOCS` (yellow)
- `WINDOWS` (blue), `INSTALL` (sky)

## Kontrak Prioritas Kanonis

Petakan prioritas Markdown secara persis:

| Markdown | Trello label | New-label color |
| --- | --- | --- |
| `P0` | `priority:P0` | `red` |
| `P1` | `priority:P1` | `orange` |
| `P2` | `priority:P2` | `yellow` |
| `P3` | `priority:P3` | `blue` |

Wajibkan tepat satu source priority dari `P0`-`P3`. Nilai hilang, ganda, atau
tidak dikenal set `priority_check: block`; jangan pernah infer prioritas dari list,
posisi, urutan card, title, type, atau warna. Preview nilai sumber, label yang diinginkan,
managed priority labels yang sedang terpasang, labels untuk dihapus, dan label
untuk dipakai ulang atau dibuat. Pakai ulang exact existing label terlepas dari warna saat ini.
Saat membuat label yang hilang, pakai hanya warna deterministik dari
tabel; jangan pilih warna secara heuristik.

Pakai exact existing label bila tersedia. Labels yang hilang boleh dibuat hanya setelah konfirmasi. Tampilkan warna dan deskripsi yang diusulkan untuk tiap label hilang. Jangan diam-diam mengarang labels dari bukti lemah.

Setelah preview, tanya hanya dalam mode interaktif:

```text
Apply Trello preview? Reply confirm/no.
```

`confirm` hanya berlaku untuk preview yang langsung mendahuluinya. Tanpa preview aktif, atau setelah `no`, jangan lakukan mutasi.

Saat orchestrator mencatat `confirmation_mode: non_interactive` dari `--non-interactive` atau `--yes`, jangan tanya `confirm`; lanjut hanya dengan preview yang langsung mendahuluinya dan tasks terpilih. Mode ini tidak mengizinkan guessed targets, duplicate matches, atau destructive actions.

## Buat atau Update Card

Buat card di resolved target list:

```bash
curl -sS -X POST "$TRELLO_API/cards?$AUTH" \
   --data-urlencode "idList=<listId>" \
   --data-urlencode "name=<card title>" \
   --data-urlencode "desc=<task name, acceptance criteria, test plan, links>" \
   | jq '{id, name, idList, url}'
```

Update card dan pindah ke resolved target list:

```bash
curl -sS -X PUT "$TRELLO_API/cards/<cardId>?$AUTH" \
   --data-urlencode "name=<card title>" \
   --data-urlencode "desc=<updated description>" \
   --data-urlencode "idList=<listId>" \
   | jq '{id, name, idList, url}'
```

Deskripsi card wajib menyertakan nama task kanonis yang persis, `run_id`, acceptance criteria, focused test plan, link Markdown sumber, dan link GitHub issue bila ada. Jangan pernah sertakan secrets.

## Labels

List labels dalam board:

```bash
curl -sS "$TRELLO_API/boards/<boardId>/labels?$AUTH&fields=name,id,color" \
   | jq '.[] | {name, id, color}'
```

Buat label yang hilang hanya setelah `confirm`:

```bash
curl -sS -X POST "$TRELLO_API/labels?$AUTH" \
   --data-urlencode "name=<label name>" \
   --data-urlencode "color=<yellow|purple|blue|red|green|orange|black|sky|pink|lime>" \
   --data-urlencode "idBoard=<boardId>" \
   | jq '{id, name, color}'
```

Tambah label ke card:

```bash
curl -sS -X POST "$TRELLO_API/cards/<cardId>/idLabels?$AUTH" \
   --data-urlencode "value=<labelId>" \
   | jq '{id, name, labels}'
```

Hapus stale managed priority label hanya setelah konfirmasi:

```bash
curl -sS -X DELETE \
   "$TRELLO_API/cards/<cardId>/idLabels/<stalePriorityLabelId>?$AUTH" \
   | jq .
```

Rekonsiliasi prioritas untuk setiap create/update card:

1. Resolve label `priority:P0`-`priority:P3` yang diinginkan secara persis.
2. Pertahankan setiap non-priority label, termasuk labels yang ditambah aktor lain.
3. Hapus hanya stale labels yang normalized names-nya persis cocok dengan nilai
   managed `priority:P0`-`priority:P3` lain.
4. Tambah priority label yang diinginkan bila absen.
5. Fetch ulang card dan wajibkan tepat satu managed priority label, cocok dengan
   sumber kanonis. Catat `priority_verification: pass|block`.

Pakai ulang matching label yang dibuat konkuren. Jangan pernah hapus atau ganti labels
di luar namespace managed priority.

## Checklists

Buat checklist:

```bash
curl -sS -X POST "$TRELLO_API/checklists?$AUTH" \
   --data-urlencode "idCard=<cardId>" \
   --data-urlencode "name=<task checklist>" \
   | jq '{id, name, idCard}'
```

Tambah checklist item:

```bash
curl -sS -X POST "$TRELLO_API/checklists/<checklistId>/checkItems?$AUTH" \
   --data-urlencode "name=<subitem>" \
   | jq '{id, name, state}'
```

Pakai checklists untuk subitems bersama. Jangan buat duplikat checklists atau items saat rerun; cocokkan berdasar nama dan update Markdown sync log.

## Move, Comment, dan Archive

Move card:

```bash
curl -sS -X PUT "$TRELLO_API/cards/<cardId>?$AUTH" \
   --data-urlencode "idList=<newListId>" \
   | jq '{id, idList, url}'
```

Tambah comment:

```bash
curl -sS -X POST "$TRELLO_API/cards/<cardId>/actions/comments?$AUTH" \
   --data-urlencode "text=<comment>" \
   | jq '{id, data}'
```

Archive card hanya bila eksplisit diminta:

```bash
curl -sS -X PUT "$TRELLO_API/cards/<cardId>?$AUTH" \
   --data-urlencode "closed=true" \
   | jq '{id, closed, url}'
```

## Safety dan Handoff

- Operasi GET/list diizinkan selama preview.
- Semua operasi POST/PUT card/list mewajibkan respons `confirm` yang langsung,
   kecuali orchestrator eksplisit mencatat `confirmation_mode: non_interactive` setelah preview selesai.
- Operasi DELETE priority-label memakai confirmation gate yang sama dan boleh
   menghapus hanya stale managed labels `priority:P0`-`priority:P3`.
- Sync interaktif dan non-interactive sama-sama mewajibkan `priority_check: pass` dan
   `priority_verification: pass` post-write.
- Nama task persis plus `run_id` membuat reruns idempoten; Trello card ID dicatat setelah sync.
- Jika board, list, credentials, atau respons API tidak tersedia, tetap di state preview atau blocked.
- Jangan buat GitHub issues, branches, worktrees, PRs, merges, deployments, atau dispatch agent-worker.
- Setelah sync sukses, catat card IDs, URLs, list, labels, checklist state, dan timestamp di run log Markdown, lalu serahkan Trello dan issue URLs ke `idncraft-orchestrator`.
