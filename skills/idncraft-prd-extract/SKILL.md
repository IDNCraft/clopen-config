---
name: idncraft-prd-extract
description: Use when extracting evidence-backed, clone-ready product requirements from an existing production project before a rebuild, clone, or redesign. Read-only; do not invent requirements.
metadata: {"idncraft":{"requires":{"bins":[],"env":[]}}}
argument-hint: "Project path and optional output PRD path"
user-invocable: false
---

# IDNCraft PRD Extract

Strip proyek prod → PRD siap-clone → rebuild 1:1 + redesign. Target read-only. Output MD = kebenaran untuk `idncraft-backlog`, `idncraft-resep-design`, rebuild worker.

## Kebijakan Bahasa

- Set metadata run `artifact_language: id`.
- Tulis headings, summary, flows, acceptance, run log dalam Bahasa Indonesia.
- Biarkan verbatim: nama task/feature kanonis, code symbols, commands, paths,
  routes, screens, product vocab, API fields, URLs, provider labels.
- Tanpa parafrase flow → "better journey". Quote / normalisasi ringan saja.

## Invokasi

```text
/idncraft-prd-extract <project-path> [--brief <output-prd-path>]
```

- `<project-path>`: root proyek prod untuk di-strip. Wajib.
- `--brief <output-prd-path>`: target PRD. Default
  `docs/idncraft/<run-id>-prd.md`. Redesign langsung → target
  `.drafts/RESEP/<ROLE>/BRIEF/{TYPE}/{PROJECT}/PRD.md`.
- Scope ambigu (multi-app/monorepo) → list kandidat roots + tanya. Tanpa menebak.

## Safety

- Target read-only. Tanpa edit source, migrate, seed,
  Trello, GitHub issue, branch, worktree, PR, merge, deploy, dispatch agent.
- Tanpa exfiltrate secrets: token, password, private key, PII customer.
  Redact → `<redacted>`, source path tetap dicatat.
- Zero invent: feature, data, metric, price, rating, testimonial, screen, route,
  API field, flow yang absen dari source.

## Prosedur

1. Resolve scope: catat root path, stack (manifest), entrypoints, batas in/out.
   Satu blocking Q hanya saat ekstraksi macet.
2. Docs pass dulu: `README.md`, `docs/`, `AGENTS.md`/`CONTRIBUTING.md`,
   `CHANGELOG.md`, manifests, `.env.example`, config compose/infra.
   Catat claim vs fakta code.
3. Code pass minimal namun penuh:
   - entrypoints: main, server, CLI root, mobile `main.dart`, route tables
   - surface: pages/screens/routes, CLI commands/flags, API handlers,
     jobs/workers/cron, webhook receivers
   - state: auth/session, roles/permissions, state machine, lokal vs server
   - data: migrations/schema, models, kontrak request/response, validasi
   - integrations: DB, cache, queue, storage, email/SMS, payment, analytics,
     third-party SDK/API, deep links, push
   - NFR prod: limit, quota, pagination, timeout, retry, cache TTL, backup,
     observability (log/metric/trace), feature flags
   - error path: empty, loading, offline, 4xx/5xx, permission denied, edge prod
4. Bukti per statement: tiap feature/flow/field → source path
   (file + heading/line bila praktis). Tanpa source → drop / pindah ke
   `Data Not Available / Do Not Invent` + alasan.
5. Tulis PRD sesuai kontrak di bawah. Jaga canonical flow verbatim: urutan step,
   nama step, loop, guard, product vocab = persis source.
6. Self-check pre-handoff: tiap draf flow/feature/step → sebutkan source file.
   Tanpa source → hapus / tandai `Inferred` hanya untuk framing marketing landing
   (goal, audience, CTA), jangan pernah capability.
7. Handoff: berikan path PRD, coverage vs gap, suggest next
   (`idncraft-backlog` → rebuild tasks, `idncraft-resep-design` → redesign).

## Kontrak PRD

PRD wajib memuat sections ini, urutan fixed:

1. Metadata run: run ID, source root, stack, tanggal, `artifact_language: id`,
   output path, scope in/out.
2. Product summary: apa, siapa, main work loop (1 para + steps).
3. Surface inventory: tabel `surface | path/command/route | source`.
   Split: screens/pages, CLI, API endpoints, jobs/workers/cron, webhooks.
4. Canonical flows: per core flow — trigger, precond, numbered verbatim steps,
   branch/guard, postcond. Quote wording proyek; normalisasi ringan OK.
5. State + roles: auth model, roles matrix (`role | access | source`),
   state machine, persistence (lokal/server/cache).
6. Data + kontrak API: entities/collections/tables, key fields, relasi,
   validasi, kontrak request/response per key endpoint, pagination/sort/filter.
7. Integrations + external deps: service, arah data, config key
   (tanpa secret value), webhook event + payload shape.
8. NFR prod: observed perf, limit/quota, timeout/retry, cache, backup/restore,
   observability, flags. Tandai `unverified` bila docs-only, tanpa code.
9. Error + edge: tabel `condition | observed behavior | source`.
10. Prod non-goals: scope terbukti-absen (pricing, auth,
    dst saat bukti menunjukkan absen).
11. Data Not Available / Do Not Invent: tiap item ekspektasi-user tanpa source.
    AI rebuild dilarang invent dari section ini.
12. Truth Sources: list semua files yang dibaca (path). Cukup untuk AI lain re-verify.
13. Run log: coverage, gap, decisions, next handoff.

## Aturan Output

- PRD dulu, summary kemudian.
- Pisahkan `confirmed` (code) vs `docs-only` vs `unverified`.
- Satu PRD per run. Rerun sama → update file sama, tanpa duplikat.
- Catat Trello/GitHub ID hanya post-sync; extract saja tidak pernah sync.
