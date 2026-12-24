---
name: idncraft-github-issue
description: Use when previewing or synchronizing IDNCraft backlog tasks to GitHub issues for agent-worker handoff, with Indonesian or English content, labels, criteria, evidence, test plans, and links. Do not dispatch agents or create implementation PRs.
argument-hint: "Provide an IDNCraft Markdown artifact, issue policy, and selected task names"
user-invocable: false
---

# IDNCraft GitHub Issue Handoff

Buat records GitHub issue yang dikonsumsi agent worker sebagai input delegasi. Agent worker adalah coding agent eksternal non-interaktif apa pun yang dikonfigurasi untuk mengambil labeled issues; skill ini tidak pernah bergantung pada satu spesifik. Copilot Chat memiliki kualitas issue dan sinkronisasi; agent worker memiliki delegasi, implementasi, tests, branches, worktrees, implementation PRs, dan primary PR review. `idncraft-review` tidak dipanggil skill ini. Markdown kanonis tetap Bahasa Indonesia.

## Bahasa

Pilih `provider_language: id` atau `provider_language: en` untuk sync ini; default `id`. Terjemahkan title issue, body, langkah repro, acceptance criteria, dan test plan ke bahasa terpilih. Biarkan canonical task names, code, paths, URLs, API names, dan nama GitHub label yang ada tidak berubah.

## Issue Policy

Pertahankan policy eksplisit run:

- `bug-only`: buat issues untuk tasks berklasifikasi `bug`; default bila tidak ada policy tercatat.
- `all-actionable`: buat issues untuk `feature`, `bug`, `test`, `refactor`, `docs`, `security`, dan `perf` terpilih saat agent worker dikonfigurasi mengonsumsi semua actionable issues.

Jangan infer `all-actionable` dari request samar. Tampilkan policy di preview dan tanya bila memengaruhi records mana yang akan dibuat.

## Prosedur

1. Resolve repository GitHub dari workspace aktif, remote terkonfigurasi, atau settings proyek terdokumentasi. Jangan pernah menebak owner, repository, credential, label, atau agent-worker trigger.
2. Verifikasi autentikasi GitHub CLI dan resolve akun saat ini; jangan
   pernah menebak username:

   ```bash
   gh auth status
   gh api user --jq .login
   ```

   Pakai login itu sebagai `github_assignee` untuk setiap issue yang dibuat. Preview
   login dan verifikasi repository mengizinkan assign sebelum mutasi. Jika
   auth gagal, identitas ambigu, atau assignment tidak diizinkan, blokir
   sync GitHub. Saat update, pertahankan assignee berbeda yang sudah ada kecuali
   user eksplisit meminta reassignment.
3. Pilih tasks sesuai issue policy run dan pilih `provider_language: id` atau `provider_language: en`, default `id`. Untuk tiap task terpilih, preview title issue, labels, body, bahasa, links, dan `github_assignee` yang persis.
4. Pakai nama task kanonis persis sebagai title issue. Jangan prepend identifier atau slug sintetis `IDNC-*`. Sertakan `run_id` dan link artefak sumber di body untuk rerun matching.
5. Bangun body dari sumber Markdown:
   - konteks dan impact
   - evidence dan repro untuk bugs
   - observed versus expected behavior bila relevan
   - acceptance criteria
   - focused test plan
   - risks dan dependencies
   - URL Trello dan URL Markdown sumber
   - note eksplisit bahwa issue siap untuk agent handoff setelah konfirmasi user
6. Terapkan repository labels yang ada bila tersedia. Intents label kanonis GitHub
   memakai lowercase kebab-case: `bug`, `feature`, `test`, `refactor`,
   `docs`, `security`, `perf`, `orchestration`, `complex`, `sensitive-data`,
   dan `high-risk`. Cocokkan repository labels yang ada secara case-insensitive dan
   pakai ulang ejaan tersimpannya; misal `Bug` yang ada memenuhi `bug`.
   Buat label yang hilang hanya dengan nama kanonis lowercase kebab-case-nya.
   Minimal pertahankan type, priority, dan area task; bugs wajib membawa
   bug label repo. Jangan buat duplikat labels yang hanya beda case, atau mengarang markers worker-spesifik tanpa konvensi terdokumentasi.
7. Berhenti untuk konfirmasi eksplisit sebelum membuat atau mengupdate issues saat skill ini dipanggil standalone. Konfirmasi sync orchestrator bisa mencakup mutasi issue saat menyebut nama task. Jika orchestrator mencatat `confirmation_mode: non_interactive` dari `--non-interactive` atau `--yes`, skip prompt hanya setelah preview issue lengkap.
8. Cari berdasar nama task persis dan `run_id` atau source artifact link. Update satu canonical issue saat rerun alih-alih membuat duplikat; jika ada banyak match, berhenti dan tanya. Catat nomor issue, URL, assignee, labels, dan timestamp sync di artefak Markdown.
8a. Untuk issue baru, teruskan login yang di-resolve ke pembuatan GitHub issue:

    ```bash
    gh issue create --repo "<GITHUB_REPO>" \
       --title "<ISSUE_TITLE>" \
       --body-file "<ISSUE_BODY_FILE>" \
       --assignee "<github_assignee>"
    ```

    Untuk canonical existing issue, pertahankan assignee berbeda secara default.
    Jika issue unassigned dan login yang di-resolve diizinkan, assign:

    ```bash
    gh issue edit "<ISSUE_NUMBER>" --repo "<GITHUB_REPO>" \
       --add-assignee "<github_assignee>"
    ```

    Jangan hapus atau ganti assignment orang lain tanpa instruksi eksplisit user.
9. Setelah create/update, fetch ulang issue dan verifikasi identitas dan
    assignment:

    ```bash
    gh issue view "<ISSUE_NUMBER>" --repo "<GITHUB_REPO>" \
       --json number,url,assignees
    ```

    Wajibkan login yang di-resolve ada di `assignees` untuk issue baru dibuat atau baru
    di-assign. Untuk existing assignee yang sengaja dipertahankan, catat
    `assignment_status: preserved` dan login saat ini. Verifikasi gagal
    memblokir handoff.
10. Kembalikan URL issue terpilih ke `idncraft-orchestrator` untuk `AGENT_HANDOFF`. Handoff agent berikutnya wajib mencatat implementation PR dan hasil primary review agent worker kembali di artefak task yang sama. Second opinion Copilot terjadi hanya lewat perintah eksplisit user `/idncraft-review <absolute-worktree-path>`.

## Batasan

Jangan panggil agent worker, jangan buat subagents, jangan buat branches atau worktrees, jangan implement code, jangan buat implementation PRs, jangan review PRs, atau merge/deploy. PR dan hasil primary review agent worker dicatat kemudian saat pekerjaannya selesai. Jika worker terkonfigurasi membutuhkan shape issue berbeda, pakai kontrak terdokumentasinya alih-alih mengarang.
