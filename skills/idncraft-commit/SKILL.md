---
name: idncraft-commit
description: Use when proposing a Conventional Commit title, body, and short dev# branch for staged changes, including multi-repo workspaces with separately staged nested repositories.
argument-hint: "Optional: scope hint or intent (e.g. 'ini bug fix header')"
user-invocable: true
---

# IDNCraft Commit

Baca perubahan **staged** lalu usulkan commit title, commit body, dan branch name. Hanya usulkan — jangan pernah jalankan `git add`, `git commit`, `git checkout`, `git branch`, `git merge`, atau `git push`. Semua git write dikerjakan user.

## Bahasa

Konvensi repo (Conventional Commits, branch slug) tetap dalam English. Penjelasan di sekitarnya mengikuti bahasa user (default Bahasa Indonesia, sapa sebagai "Mas").

## Input

Inspeksi staging area, bukan seluruh working tree:

```bash
git status --short
git diff --cached --stat
git diff --cached
```

Baca diff aktual untuk memahami intent — nama file saja tidak cukup. Jika user memberi hint, pakai untuk memilih type/scope tapi tetap verifikasi terhadap diff.

### Multi-repo / submodule

Workspace bisa berisi nested git repository (submodule atau sub-repo mandiri dengan `.git` sendiri). Perubahan staged di sub-repo **tidak** terlihat dari staging area parent repo (parent hanya melihat penanda gitlink/dirty), jadi scan semuanya:

```bash
# Declared submodules (fast path):
git submodule status
# Orphan sub-repos not tracked as submodules:
find . -mindepth 2 -name .git -not -path "*/node_modules/*" -prune -print
```

Klasifikasikan setiap repository sebelum inspeksi:

- **root repository**: repository tempat workflow dimulai.
- **submodule**: path yang tercantum oleh `git submodule status`.
- **subrepo**: nested repository dengan `.git` sendiri tetapi tidak tercantum sebagai submodule.

Nama repo = basename root Git-nya. Untuk setiap nested repo yang ditemukan, jalankan tiga perintah inspeksi yang sama **di dalamnya** (`git -C <path> status --short`, `git -C <path> diff --cached --stat`, `git -C <path> diff --cached`). Kumpulkan setiap repo (parent + nested repo) yang punya staged changes. Baca `AGENTS.md`/`CONTRIBUTING.md` milik tiap nested repo jika ada — konvensi bisa berbeda per repo.

## Konvensi

Baca dulu Git rules repo di `AGENTS.md` (fallback ke `CONTRIBUTING.md`); jika ada, ikuti persis. Jika tidak ada, pakai default ini:

- **Title:** `<type>(<scope>): <imperative summary>` — type dari `feat fix refactor docs test perf chore build ci style`, scope = area yang disentuh (infer dari path, misal `cli`, `api`, `mobile`), summary imperatif, lowercase, tanpa titik akhir, ≤ 72 karakter.
- **Body:** apa yang berubah + kenapa + dampak utama. Jelaskan reasoning; jangan hanya mengulang title. Satu baris kosong setelah title.
- **Branch:** `dev#<lowercase-kebab-context>`, **HARD MAX 3 segmen hyphen setelah `#`** (hitung `-`: `dev#a-b-c` = 3 = batas; `dev#a-b-c-d` = 4 = DITOLAK). Utamakan 2 segmen. Buang filler words (`fix`, `add`, `the`, `for`, `and`, `update`) kecuali bermakna — commit type sudah menyatakan fix/feat/dll. Bagus: `dev#macos-install-sigkill` (3), `dev#sidecar-state-dir` (3), `dev#header-wrap` (2). Jelek: `dev#fix-macos-install-sigkill` (4 — `fix` adalah filler, potong). Jika nama natural melebihi 3, kompres: gabung kata (`sig-kill`→`sigkill`, `dashboard`→`dash`) atau buang noun paling tidak penting.

## Prosedur

1. Jika tidak ada yang staged, katakan lalu berhenti — jangan mengarang message. Jika hanya ada perubahan unstaged, catat bahwa staging adalah keputusan user.
2. **Multi-repo:** jika lebih dari satu repo punya staged changes, buat **proposal independen per repo** — masing-masing dengan branch, title, dan body sendiri, diturunkan dari diff repo itu dan rules AGENTS.md-nya. Setiap proposal wajib mencantumkan nama repo, path relatif workspace, dan tipe `root repository`, `submodule`, atau `subrepo`. Jangan gabung perubahan dari dua repo ke satu commit message. Jika commit submodule mengubah gitlink (misal SHA submodule baru), sebutkan bahwa parent mungkin butuh follow-up commit untuk bump referensi — usulkan hanya jika parent juga punya gitlink itu dalam staged.
3. Kelompokkan file staged. Jika jelas mencakup scope/concern yang tidak terkait, tandai dan tawarkan split ke commit terpisah (satu proposal per grup logis), tapi tetap berikan satu proposal gabungan sebagai default.
4. Turunkan type + scope dari perubahan dominan; jika satu commit mencampur `feat` dan `fix` yang tidak terkait, sebutkan split-nya.
5. Tulis body dari reason dan impact aktual di diff, bukan dari nama file.
6. Sebelum emit, HITUNG hyphen setelah `#` di branch name yang diusulkan. Jika > 3, tulis ulang hingga ≤ 3 (buang filler, lalu kompres) — jangan pernah kirim nama 4 segmen.
7. Emit hasil final dan blok perintah copy-paste untuk dijalankan user sendiri.

## Output

Tampilkan persis:

```
## Repo: <repo-name> (<root repository|submodule|subrepo>)
Path: <path relative to workspace root>
Branch:  dev#<kebab>
Title:   <type>(<scope>): <imperative summary>
Body:    <what + why + impact>
```

Lalu blok siap-copy:

```bash
git checkout -b dev#<kebab>
git commit -m "<type>(<scope>): <summary>" -m "<body>"
```

Saat satu atau beberapa repo punya staged changes, ulangi Block + command block per repo. Selalu tampilkan identitas repo, termasuk untuk root repository:

```
## Repo: <repo-name> (<root repository|submodule|subrepo>)
Path: <path relative to workspace root>
Branch:  dev#<kebab>
Title:   ...
Body:    ...
```

```bash
cd <path>
git checkout -b dev#<kebab>
git commit -m "<type>(<scope>): <summary>" -m "<body>"
```

## Guardrails

- Hanya usulkan; user yang menjalankan git. Jangan pernah eksekusi git write atas namanya.
- Jangan pernah mengarang scope, type, atau file — turunkan dari `git diff --cached`.
- Multi-repo: jangan pernah mengatribusikan file staged nested repo ke commit parent repo atau sebaliknya; tiap repo dapat branch + proposal commit sendiri. Label `submodule` hanya untuk path yang tercantum oleh `git submodule status`; nested repo lain wajib dilabel `subrepo`. Cek nested repo bahkan saat staging area parent terlihat kosong.
- Jaga branch ≤ 3 segmen hyphen setelah `#` — ini hard cap, verifikasi dengan menghitung sebelum mengusulkan; jika repo menunjukkan nama lebih panjang, tetap utamakan ringkas kecuali AGENTS.md menyatakan lain.
- Jangan sertakan secrets, tokens, atau absolute home paths di message yang diusulkan.
