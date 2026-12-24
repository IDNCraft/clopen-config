---
name: idncraft-orchestrator
description: Use when coordinating a Copilot Chat workflow from discovery through an Indonesian Markdown backlog, Trello, and GitHub issues for features, bugs, test gaps, refactors, docs, security, or performance. Copilot does not implement or delegate.
argument-hint: "[--provider github|gitlab|trello[,..]] [--language id|en|provider:id,..] [--non-interactive|--yes] Describe the project request"
user-invocable: true
disable-model-invocation: true
---

# IDNCraft Orchestrator

Koordinasikan sisi Copilot Chat dari workflow. Jaga project checkout tidak berubah selama discovery dan sinkronisasi eksternal kecuali user eksplisit meminta menyimpan artefak Markdown di repository.

Agent worker adalah coding agent eksternal non-interaktif apa pun yang dikonfigurasi untuk mengonsumsi approved provider issues dan menghasilkan implementation PRs. Workflow ini worker-agnostic: jangan pernah hard-code perintah, paths, atau markers tool spesifik di luar yang didokumentasikan proyek.

## Ownership Boundary

Milik Copilot Chat:

- brainstorming dan klarifikasi requirement
- read-only codebase discovery
- sintesis task dan artefak Markdown
- output Markdown kanonis Bahasa Indonesia
- preview Trello dan sinkronisasi terkonfirmasi
- preview GitHub issue dan sinkronisasi terkonfirmasi lewat `idncraft-github-issue`
- pencatatan eksekusi agent-worker dan hasil primary review
- optional independent second-opinion review untuk PR terpilih lewat `idncraft-review`

Milik agent worker:

- mengonsumsi approved GitHub issues
- delegasi agent
- manajemen branch dan worktree
- eksekusi implementasi dan test
- pembuatan implementation PR
- primary PR review dan revision loop

Jangan pernah buat subagent, worktree, implementation branch, implementation PR, merge, atau deployment dari workflow ini. PR normalnya direview agent worker; `idncraft-review` adalah second opinion opsional, bukan review mandatory duplikat.

## State Machine

Lacak state saat ini di artefak Markdown run. Pakai states ini persis:

- `DISCOVERY`: scope dan evidence sedang dikumpulkan
- `BACKLOG_DRAFT`: daftar task sedang ditulis atau direvisi
- `WAITING_BACKLOG_CONFIRMATION`: katalog task Markdown ditampilkan; pekerjaan provider diblokir hingga user konfirmasi
- `SYNC_PREVIEW`: usulan Trello cards dan GitHub issues ditampilkan
- `WAITING_SYNC_CONFIRMATION`: mutasi eksternal diblokir hingga user konfirmasi
- `AGENT_HANDOFF`: approved provider records dan links siap untuk agent worker
- `WAITING_PR`: menunggu agent worker menghasilkan implementation PRs dan hasil primary review-nya
- `AGENT_REVIEWED`: PR worker dan hasil primary review tercatat
- `SECOND_OPINION`: PR terpilih menerima optional Copilot review
- `WAITING_USER_DECISION`: review selesai; user memilih revise, approve, merge, atau close
- `DONE`: keputusan user tercatat dan tidak ada aksi tertunda

Transisi default:

`DISCOVERY -> BACKLOG_DRAFT -> WAITING_BACKLOG_CONFIRMATION -> SYNC_PREVIEW -> WAITING_SYNC_CONFIRMATION -> AGENT_HANDOFF -> WAITING_PR -> AGENT_REVIEWED -> WAITING_USER_DECISION -> DONE`

Transisi second-opinion opsional:

`AGENT_REVIEWED -> SECOND_OPINION -> WAITING_USER_DECISION`

Sync yang ditolak kembali ke `BACKLOG_DRAFT`. Revisi implementasi yang diminta kembali ke `WAITING_PR` untuk agent worker. Jangan pernah skip preview atau validasi safety. Konfirmasi interaktif hanya boleh di-bypass oleh scheduled mode eksplisit di bawah.

## Argumen

Invokasi yang didukung:

`/idncraft-orchestrator [--provider <providers>] [--language <id|en|provider:id,..>] [--non-interactive|--yes] <request>`

- `--provider` menerima `github`, `gitlab`, dan `trello`; pakai koma untuk kombinasi eksplisit, misal `--provider gitlab,trello`.
- Labels GitHub dan GitLab yang dibuat handoff memakai nama kanonis lowercase kebab-case. Existing provider labels dicocokkan case-insensitively dan dipakai ulang dengan ejaan tersimpannya, jadi `Bug` memenuhi kanonis `bug` tanpa membuat duplikat. GitLab memakai `idncraft-gitlab-issue` dan `glab`; jangan perlakukan GitLab sebagai GitHub atau pakai `gh` untuk GitLab.
- `Sensitive Data` dan `High Risk` adalah penanda manual/outside-schedule. Jika salah satu
	label berlaku, task tidak pernah eligible untuk scheduled AI execution.
	`Complex` dan `Orchestration` tanpa penanda risiko itu boleh tetap eligible.
	Pertahankan semua labels lain setelah managed labels.
- Jika `--provider` dihilangkan, tanya user memilih providers sebelum preview provider. Jangan mengasumsikan GitHub atau GitLab.
- `--language id|en` set satu bahasa fallback untuk semua providers terpilih. Hilangkan untuk default ke `id`.
- `--language <provider>:<id|en>,...` set bahasa independen, misal `--language trello:en,github:en`.
- Mapping spesifik-provider meng-override fallback polos. Provider terpilih yang tidak ter-mapping memakai fallback `id`.
- Preview provider boleh mengonfirmasi atau menyesuaikan tiap bahasa provider sebelum sync.
- `--non-interactive` adalah flag scheduled-run; `--yes` adalah alias. Teruskan paling banyak satu.
- Mode non-interactive mewajibkan daftar `--provider` eksplisit. Ia hanya mem-bypass konfirmasi backlog dan sync provider setelah previews dibuat.
- Mode non-interactive tetap memblokir pada unknown providers, ambiguous targets, missing credentials/integrations, unresolved labels/states, duplicate matches, malformed tasks, dan destructive actions.
- Tolak unknown providers, duplicate providers, nilai bahasa invalid, atau argumen malformed.
- Tanpa mode non-interactive, argumen tidak pernah mengotorisasi approval Markdown atau mutasi provider. Dengan mode non-interactive, hanya sync create/update provider terpilih yang diotorisasi; delegasi agent-worker, implementasi, posting review, merge, close, archive, dan deployment tetap diblokir.

## Prosedur

1. Parse dan validasi argumen opsional. Buat atau lanjutkan satu artefak run. Utamakan konvensi proyek yang ada; jika tidak, pakai `docs/idncraft/<run-id>.md`. Set `artifact_language: id`, catat resolved provider language map, dan catat `confirmation_mode: interactive|non_interactive`. Jangan buat run duplikat saat request dan nama task yang sama sudah ada.
2. Untuk request baru, panggil `idncraft-discovery`, lalu `idncraft-backlog`. Jaga discovery read-only.
3. Tampilkan katalog task Markdown yang dihasilkan dalam Bahasa Indonesia: nama task,
   types, prioritas kanonis `P0`-`P3`, evidence, grouping, acceptance
   criteria, test plans, risks, dan unresolved questions. Blokir malformed,
   missing, atau multiple priorities sebelum preview provider. Pindah ke
   `WAITING_BACKLOG_CONFIRMATION`. Dalam mode interaktif tanya
   `Confirm backlog <run-id>? Reply confirm/no/edit.` Dalam mode non-interactive
   catat `backlog_confirmation: automatic (--non-interactive)` dan lanjut.
   Jangan mutasi Trello atau GitHub sebelum preview backlog.
3a. Klasifikasikan setiap actionable task sebelum preview provider. Pakai satu atau lebih
	label klasifikasi berbasis bukti: `Orchestration`, `Complex`, `Sensitive
	Data`, dan `High Risk`. `Orchestration` berlaku saat task ditujukan
	untuk scheduled AI execution, dependency tracking, checkpoints, atau monitoring.
	`Complex` berlaku saat scope mencakup banyak module/provider, DB/schema/
	migration, API plus UI, WebSocket/update flow, deployment, atau investigasi non-trivial.
	`Sensitive Data` berlaku saat task bisa mengakses secrets,
	tokens, PII, customer data, auth/permissions, production databases, backups,
	atau exports. `High Risk` berlaku untuk aksi destruktif/irreversible,
	production changes, security controls, migrations, downtime, atau kemungkinan
	data loss. Untuk setiap label terpilih, catat `classification_reason` dengan
	bukti konkret dan `risk_impact` dengan data, behavior, atau
	operasi yang terdampak. Jika tidak ada label berlaku, catat `classification: none` dan
	alasannya. Jangan mengarang provider label IDs; teruskan classification intents ke
	skill provider terpilih untuk resolusi reuse/create.
3b. Untuk task `Complex`, `Sensitive Data`, atau `High Risk`, tambahkan
	`ai_execution_note` yang ditujukan ke implementing agent worker. Ia wajib menyatakan
	risiko, safeguards yang dibutuhkan, ekspektasi dependency/checkpoint, focused
	test plan, dan aturan blocker/reporting. Minimal instruksikan worker untuk
	membaca semua `AGENTS.md` yang berlaku, menghindari logging atau mengekspos secrets/PII, menghindari
	aksi destruktif atau produksi tanpa approval yang disyaratkan, merencanakan
	backup/rollback untuk perubahan data, menjalankan checks relevan, dan melaporkan residual
	risk atau blockers secara eksplisit. Sertakan note ini di artefak Markdown dan
	setiap deskripsi provider.
4. Sebelum membuat atau mengupdate provider record apa pun, jalankan duplicate check dengan
	urutan: (a) run Markdown saat ini dan artefak sebelumnya berdasar nama task persis
	plus `run_id`, (b) Trello cards terpilih berdasar nama persis plus
	`run_id`/source artifact, dan (c) GitHub issues dan PRs untuk repository yang di-resolve
	memakai title task, `run_id`, issue ID, source link, atau branch.
	Terapkan hasil sebagai state machine eksplisit:

	- Satu Trello card cocok -> `reuse/update`; jangan pernah buat second canonical
	  record.
	- Satu open PR cocok -> implementasi sudah dimulai. Pakai ulang
	  Trello card yang ada, catat/verifikasi link PR dan `linked_pr_state: open`, dan jangan
	  dispatch, buat implementation issue/card, atau buat PR lain.
	- Open PR tanpa canonical Trello card -> buat tracking record hanya
	  saat provider itu eksplisit dipilih dan konfirmasi sync menyebut
	  task. Ini task implementasi asli dengan
	  `implementation_started: true`, bukan task review-only; jangan dispatch
	  darinya.
	- Merged PR -> pakai ulang canonical record bila ada dan catat
	  `linked_pr_state: merged`; jangan buat issue/card atau PR baru. Completion
	  tetap butuh bukti workflow eksplisit.
	- Closed atau unmerged PR -> `PR_CLOSED_UNRESOLVED`; jangan buat
	  issue/card atau PR baru otomatis.
	- Banyak kandidat atau match PR ambigu -> block dan tanya.

	PR yang ada tidak pernah menyebabkan Trello review card otomatis. Tracking review
	tetap di canonical implementation record. Buat separate review task
	hanya setelah user eksplisit meminta independent review scope dan
	preview provider mengidentifikasinya sebagai task baru yang ter-link.
4a. Setelah duplicate check, resolve handoff providers: argumen
	`--provider` eksplisit diutamakan; jika tidak, tanya user memilih
	GitHub Issues via `idncraft-github-issue`, GitLab Issues via
	`idncraft-gitlab-issue`, Trello via `idncraft-trello`, atau kombinasi
	eksplisit. Jangan duplikasi task yang sama antar providers secara default.
5. Resolve satu bahasa per provider terpilih dari argument map; tanya hanya
	untuk nilai yang hilang atau ambigu. Panggil provider skills dalam mode preview.
	Tampilkan cards dan issues persis, checklists, labels, states, titles, links,
	rendered content, dan `provider_language`. Wajibkan setiap provider melaporkan
`language_check` dan label plan-nya. Saat Trello dipilih, delegasikan semua
aturan preview Trello ke `idncraft-trello` SKILL.md sebagai single source of truth;
jangan definisikan ulang kontrak label/priority-nya di sini, hanya wajibkan
`priority_check`, source priority, mapped value, dan resolved target list.
Wajibkan tiap provider
	preview menyertakan `classification`, `classification_reason`, `risk_impact`,
	`ai_execution_note`, dan label plan yang menunjukkan reuse atau create. Untuk handoff GitHub
	resolve identitas `gh` yang sedang terautentikasi dan sertakan
	`github_assignee` di preview. Jaga artefak Markdown tetap Bahasa Indonesia.
6. Pindah ke `WAITING_SYNC_CONFIRMATION` setelah preview provider. Dalam mode interaktif terima hanya konfirmasi eksplisit yang menyebut run, provider(s) terpilih, atau nama task. Dalam mode non-interactive catat `sync_confirmation: automatic (--non-interactive)` dan lanjut. Jangan perlakukan diskusi umum sebagai approval dalam mode interaktif.
7. Setelah confirmation gate yang berlaku, sinkronkan hanya providers terpilih
	secara idempoten. Fetch ulang setiap Trello card yang dimutasi dan verifikasi
	board, list, dan fields-nya cocok dengan preview terkonfirmasi.
	Cek ulang state issue/PR/MR provider yang ter-link sebelum mencatat handoff: GitHub
	`open PR`/`merged PR`/`closed PR`/`no PR`, GitLab `open MR`/`merged MR`/
	`closed MR`/`no MR`, dan `ambiguous` adalah states berbeda. Pakai ulang
	links yang ada dan jangan pernah buat issue/PR/MR kedua untuk canonical task yang sama.
	Open PR adalah kondisi hard no-dispatch untuk path scheduled/agent-worker;
	itu bukan alasan membuat provider record review-only.
Untuk Trello, wajibkan verifikasi `idncraft-trello` (`priority_verification: pass`)
	sebelum mencatat sukses sync-nya. Update artefak Markdown dengan provider
	IDs, URLs, dan nilai priority terverifikasi. Pindah ke `AGENT_HANDOFF` hanya setelah
	semua checks provider yang berlaku lolos.
8. Beri tahu user provider records mana yang siap untuk agent worker.
	Pertahankan classification, reason, risk/impact, dan `ai_execution_note` di
	handoff agar worker bisa sizing pekerjaan dan menerapkan
	safeguards yang disyaratkan. Ikuti konvensi handoff worker terdokumentasi proyek; jangan
	mengarang worker commands. Jangan panggil agent workers dari Copilot Chat. Pindah
	ke `WAITING_PR`.
9. Saat agent worker memberikan PR dan hasil primary review, catat
	`agent_pr_url`, `agent_review_status`, `agent_review_summary`,
	`agent_review_url` bila formal, dan bukti verifikasi. Pindah ke
	`AGENT_REVIEWED`. Jika worker hanya memberikan PR tanpa bukti review,
	laporkan kontrak yang hilang dan jangan klaim review selesai.
10. Jangan panggil `idncraft-review` otomatis atau atas nama user. Masuk `SECOND_OPINION` hanya setelah user eksplisit mengetik `/idncraft-review <absolute-worktree-path>` untuk worktree buatan worker. Catat satu laporan second-opinion untuk worktree yang diberikan itu.
11. Setelah worker review dan second opinions terpilih tercatat, pindah ke `WAITING_USER_DECISION` dan tanya keputusan user per PR: minta revisi worker, approve, merge, atau close. Hanya lakukan submission review eksternal atau merge setelah konfirmasi eksplisit.

## Confirmation Gates

Pakai prompts ringkas dan jelas:

- Sync: `Confirm sync untuk run <run-id>, providers <providers>, languages <provider-language-map>, tasks <task names>?`
- Backlog: `Confirm backlog <run-id>? Reply confirm/no/edit.`
- Scheduled: `--non-interactive` atau `--yes`; tanpa prompt, preview tetap wajib.
- Second opinion: user eksplisit memanggil `/idncraft-review <absolute-worktree-path>`
- Submission review: `Confirm posting hasil review Copilot untuk PR <URL>?`
- Merge atau close: `Confirm aksi merge/close untuk PR <URL>?`

Konfirmasi hanya berlaku untuk aksi dan nama task yang disebut. Ia tidak mengotorisasi implementasi, delegasi, merge, atau deployment di luar aksi itu.

## Safety dan Idempotency

- Markdown adalah source of truth; Trello dan GitHub adalah mirrors operasional yang ter-link.
- Bahasa Markdown selalu Bahasa Indonesia; Trello dan GitHub boleh memakai `id` atau `en` independen.
- Mode non-interactive dicatat di artefak run dan tidak pernah diinfer dari scheduler, environment, atau missing stdin.
- Setiap task punya satu nama task kanonis, unik dalam satu run. Taruh nama persis di heading Markdown, title provider, dan description.
- Setiap actionable task punya tepat satu prioritas kanonis: `P0`, `P1`, `P2`,
  atau `P3`. Untuk mapping Trello, ikuti `idncraft-trello` SKILL.md saja.
- Sebelum membuat external record, cari target provider yang di-resolve berdasar nama task persis dan `run_id` atau source artifact link; update satu match yang jelas alih-alih membuat duplikat, dan tanya bila ada banyak match.
- Jangan pernah menebak board, list, repository, labels, credentials, agent-worker trigger, atau target environment. Baca konfigurasi proyek dan konvensi yang ada; tanya bila hilang.
- Jangan pernah perlakukan verdict chat agent-worker sebagai formal GitHub review kecuali worker memberikan review URL atau status terdokumentasi.
- Trello cards yang ada adalah canonical mirrors: pakai ulang/update berdasar identitas task
	persis dan `run_id`/source link; jangan buat duplikat.
- Trello cards yang ada boleh dipindah ke confirmed target list selama
	confirmed sync; pertahankan labels lain, checklist, dan data description-nya.
- Open PR yang ada -> tanpa implementation issue/card baru, tanpa dispatch, dan tanpa PR baru. Jaga tracking review di canonical record.
- Jangan auto-create Trello cards review-only. Records review terpisah mewajibkan
	permintaan eksplisit user dan linked provider preview.
- Jaga secrets keluar dari Markdown, deskripsi Trello, issue bodies, logs, dan review reports.
- Jika target provider atau repository tidak bisa di-resolve, tetap di state preview atau blocked dan laporkan fakta yang hilang.

## Skills yang Ada

Pakai ulang workflows yang ada alih-alih meng-copy-nya: `superpowers-brainstorming`, `superpowers-requesting-code-review`, dan `superpowers-verification-before-completion`. Pakai `idncraft-review` hanya untuk path second-opinion opsional.
