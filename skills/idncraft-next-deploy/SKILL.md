---
name: idncraft-next-deploy
description: Use when deploying or releasing Next.js apps, including production build/hosting, runtime, environment/secrets, migrations, health/readiness, observability, rollout, rollback, CDN, or cache.
---

# Deployment Next.js

## Kapan Dipakai

Build/host prod Next.js, runtime, env, migrasi, health, observability, rilis, rollback.

## Aturan Deployment

### Runtime

- Runtime -> cocok dep/workload.
- Node.js -> Node API, DB tradisional, pkg/process inkompatibel.
- Edge -> benefit terukur + kompat dep penuh; bukan auto-lebih-cepat.
- Pin Node/Next/pkg; env build ~= env runtime.
- Static/ISR/server render -> cocok freshness/session/mutasi.
- Region/runtime -> latensi/residensi/ketersediaan dep.
- Adapter -> verifikasi fs/WebSocket/cron/image/streaming.

### Environment + Secrets

- Env wajib -> validasi boundary startup/build.
- Env secret -> server-only; cfg publik -> eksplisit `NEXT_PUBLIC_*`.
- Secret absen dari bundle client/log/artifact/source map/res error.
- Perubahan env -> kebijakan redeploy/restart eksplisit.
- Skema env -> required/optional/tipe/nilai allowed.
- Build-time vs runtime -> pisahkan; tanpa secret mutable di artifact.
- Preview/staging/prod -> target DB/API terisolasi.

### Build + Migrasi

- Build -> artifact reproducible/deterministik/bersih.
- Kompat route static/dynamic + aset wajib -> verifikasi.
- Urutan migrasi -> backup -> expand -> migrate -> contract.
- Migrasi destruktif -> approval eksplisit + backup + jalur rollback.
- Expand -> skema backward-compatible dulu.
- Migrate -> batch/throttle; awasi lock/latensi/beban resource.
- Contract -> app lama hilang + window recovery, lalu hapus col/index.
- Artifact -> immutable/traceable commit/versi; lockfile dihormati.

### CDN + Cache

- Aset statis -> hash immutable/kebijakan cache.
- HTML/data -> kebijakan publik/privat/revalidate eksplisit.
- Invalidasi ISR/tag/path -> verifikasi pasca mutasi/deploy.
- Header CDN/origin -> res privat jangan ter-cache publik.
- Purge gagal -> alert + kebijakan stale-data.

### Health + Operasi

- Readiness -> status app + dep kritis.
- Liveness -> responsivitas proc; liveness != health dep.
- Log -> terstruktur + req ID; tanpa noise secret/PII.
- Metrik -> error rate/latensi/throughput/saturasi.
- Smoke -> auth/route publik/mutasi/integrasi kritis.
- Readiness gagal -> keluarkan instance dari traffic.
- SLO/alert -> latensi/5xx/saturasi/queue-error/failure dep.
- Versi deploy/req ID -> korelasi insiden.

### Rilis + Rollback

- Staging -> build + migrasi + smoke sebelum prod.
- Blast radius tinggi -> rollout canary/bertahap.
- Rollback -> artifact known + kompat skema + recovery data.
- Pasca-deploy -> monitor; trigger eksplisit.
- Rollback app != rollback DB; utamakan window skema backward-compatible.
- Feature flag -> matikan behavior berisiko sebelum full rollback bila memungkinkan.
- Owner + command + deadline -> known sebelum rilis.

## Alur Deployment

1. Inspeksi risiko platform/runtime/env/dep/data.
2. Clean install -> build -> typecheck -> uji.
3. Validasi migrasi/backup/rollback.
4. Deploy staging -> health + smoke.
5. Rilis prod -> metrik/log.
6. Trigger breach -> rollback + bukti insiden.

## Output

- Risiko runtime/env/build.
- Rencana migrasi/health/rollback.
- Langkah rilis + smoke check.
- Sinyal monitoring + trigger rollback.
