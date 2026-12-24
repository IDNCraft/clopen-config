---
name: frontend-lighthouse
description: "Use when adding or configuring a Lighthouse CI gate for a frontend production build, including Core Web Vitals budgets, category floors, median runs, or CI artifacts."
---

# Frontend Lighthouse (performance gate portabel)

> Skill portabel — bisa dibaca Claude Code, OpenCode, Codex, Cursor, Windsurf, dan lainnya.
> Skill ini mendeskripsikan sebuah **CI performance gate** — config Lighthouse CI plus workflow — bukan
> component library atau visual style. Pasangannya skill **frontend-seo** dan
> **frontend-architecture**: SEO menulis metadata, Lighthouse membuktikan ship-nya cepat.

Tujuan: setiap pull request **diblokir kecuali production build memenuhi budget Core Web
Vitals eksplisit dan batas skor category**. Budget tinggal di **satu** `lighthouserc.cjs`, run memakai
**median-of-N** agar gate tak flaky, dan config yang sama jalan lokal maupun di CI.

## Kapan Pakai Skill Ini

- Pakai saat menambah performance gate Lighthouse CI ke web app.
- Pakai saat menyetel budget Core Web Vitals untuk LCP, CLS, dan TBT sebagai proxy lab untuk INP.
- Pakai saat mengonfigurasi batas skor category untuk performance, SEO, accessibility, dan best practices.
- Pakai saat debugging run Lighthouse yang flaky atau membuat report terlihat sebagai CI artifact.

---

## 0. Lima ide inti

1. **Satu config, satu source of truth.** Semua budget dan assertion tinggal di satu `lighthouserc.cjs`. Konstanta bernama untuk tiap budget — tanpa magic number terkubur di objek assertion.
2. **Gate production build, jangan pernah dev.** Lighthouse jalan terhadap `build` + `start` (output optimasi nyata). Angka dev-server meaningless untuk budget.
3. **Median-of-N membunuh flakiness.** Run 3+ kali dan assert pada median run, agar jitter per-run (cold cache, noise CI) tak pernah me-red-flag build yang sehat.
4. **Budget mengkodekan threshold "good" Google.** LCP ≤ 2500 ms, INP ≤ 200 ms (digate via proxy lab TBT), CLS ≤ 0.1 — nilai yang meraih skor hijau, bukan "needs improvement".
5. **Blocking di CI, terlihat sebagai artifact.** GitHub Action menjalankan gate di setiap PR yang menyentuh app dan mengupload report HTML/JSON agar failure bisa di-debug.

---

## 1. File yang ditambahkan skill ini

```
apps/web/                          (or your app root)
├── lighthouserc.cjs               ← the gate: budgets + assertions + collect settings
├── package.json                   ← "lhci": "lhci autorun --config=./lighthouserc.cjs"
└── .github/workflows/lighthouse.yml  ← PR-blocking CI job (build → start → lhci → upload)
```

Plus dev dependency: `@lhci/cli`.

```bash
pnpm add -D @lhci/cli        # atau npm i -D / yarn add -D
```

---

## 2. Config (`lighthouserc.cjs`)

`.cjs` (CommonJS) agar loading tanpa transpilasi ESM/TS. Setiap budget adalah **konstanta bernama**
dengan komentar penjelas threshold — jangan pernah angka telanjang di dalam assertion.

```js
/**
 * Lighthouse CI configuration — Core Web Vitals budgets for the marketing surface.
 *
 * Enforces Google's mobile "good" CWV thresholds:
 *   - Largest Contentful Paint (LCP) ≤ 2500 ms
 *   - Cumulative Layout Shift (CLS)  ≤ 0.1
 *   - Interaction to Next Paint (INP) ≤ 200 ms
 *
 * INP is a *field* metric with no direct lab audit, so in the lab we gate on
 * Total Blocking Time (TBT) — Lighthouse's recommended lab proxy — at the same
 * budget, and assert the experimental INP audit directly as a warning where the
 * build exposes it.
 *
 * Collection runs against the *production* server (build + start) on Lighthouse's
 * default mobile (Moto G4 / slow 4G) emulation.
 */

/** The fixed port the production server is started on for the audit. */
const PORT = 3100;
const BASE_URL = `http://localhost:${PORT}`;

/** Pages whose budgets are enforced in CI. */
const MARKETING_URLS = [`${BASE_URL}/`];

/**
 * Core Web Vitals budgets on mobile — Google's "good" thresholds.
 * These are the values that earn the best Lighthouse scores.
 */
const LCP_BUDGET_MS = 2500; // good
const INP_BUDGET_MS = 200; // good (TBT lab proxy)
const CLS_BUDGET = 0.1; // good

module.exports = {
  ci: {
    collect: {
      // Build is run separately in CI; here we only serve the production output.
      startServerCommand: `pnpm start --port ${PORT}`,
      startServerReadyPattern: "Ready in", // framework's "server ready" log line
      startServerReadyTimeout: 120000,
      url: MARKETING_URLS,
      // Median of multiple runs keeps the gate stable against per-run jitter.
      numberOfRuns: 3,
      settings: {
        // Default mobile emulation; opt into desktop via env for a second run.
        preset:
          process.env.LHCI_FORM_FACTOR === "desktop" ? "desktop" : undefined,
        // Only gate the categories we care about; skip PWA category noise.
        onlyCategories: [
          "performance",
          "seo",
          "accessibility",
          "best-practices",
        ],
      },
    },
    assert: {
      // Median across runs is the value compared against each budget.
      aggregationMethod: "median-run",
      assertions: {
        // --- Core Web Vitals budgets (the contract) ---------------------
        "largest-contentful-paint": [
          "error",
          { maxNumericValue: LCP_BUDGET_MS },
        ],
        "cumulative-layout-shift": ["error", { maxNumericValue: CLS_BUDGET }],
        "total-blocking-time": ["error", { maxNumericValue: INP_BUDGET_MS }],
        // Direct INP audit where the Lighthouse build exposes it (else ignored).
        "interaction-to-next-paint": [
          "warn",
          { maxNumericValue: INP_BUDGET_MS },
        ],

        // --- Category floors (target top Lighthouse scores) -------------
        "categories:performance": ["error", { minScore: 0.9 }],
        "categories:seo": ["error", { minScore: 0.95 }],
        "categories:accessibility": ["error", { minScore: 0.95 }],
        "categories:best-practices": ["error", { minScore: 0.9 }],
      },
    },
    upload: {
      // Keep reports in the CI run's filesystem; no external LHCI server.
      target: "filesystem",
      outputDir: "./.lighthouseci",
    },
  },
};
```

**Aturan keras:**

- Setiap budget adalah konstanta bernama dengan unit di namanya (`LCP_BUDGET_MS`) plus komentar.
- `aggregationMethod: "median-run"` non-negotiable — gate single-run flake terus.
- `numberOfRuns` ≥ 3 (angka ganjil memberi median bersih).
- Assert TBT untuk INP di lab; perlakukan audit eksperimental `interaction-to-next-paint` sebagai `warn`, bukan `error` (tak ada di setiap build Lighthouse).
- Pertahankan `onlyCategories` tepat pada yang di-gate — audit lebih sedikit, lebih cepat, less noise.

---

## 3. Memilih severity dan threshold budget

| Audit / category            | Severity | Threshold | Why                                                   |
| --------------------------- | -------- | --------- | ----------------------------------------------------- |
| `largest-contentful-paint`  | `error`  | ≤ 2500 ms | Google "good" LCP                                     |
| `cumulative-layout-shift`   | `error`  | ≤ 0.1     | Google "good" CLS                                     |
| `total-blocking-time`       | `error`  | ≤ 200 ms  | INP lab proxy                                         |
| `interaction-to-next-paint` | `warn`   | ≤ 200 ms  | not in all builds; don't hard-fail on a missing audit |
| `categories:performance`    | `error`  | ≥ 0.9     | top (green) band                                      |
| `categories:seo`            | `error`  | ≥ 0.95    | SEO is cheap to keep perfect                          |
| `categories:accessibility`  | `error`  | ≥ 0.95    | a11y regressions must block                           |
| `categories:best-practices` | `error`  | ≥ 0.9     | green band                                            |

Pakai `error` untuk kontrak yang wajib terpenuhi dan `warn` untuk audit yang environment-dependent atau
aspirasional. **Mulai ketat dan longgarkan hanya dengan alasan tercatat** — budget yang terus dinaikkan
agar CI lolos adalah budget yang tak lagi melindungi apa pun.

---

## 4. npm script

```jsonc
// package.json
{
  "scripts": {
    "lhci": "lhci autorun --config=./lighthouserc.cjs"
  }
}
```

`lhci autorun` menjalankan `collect` → `assert` → `upload` berurutan. Jalankan lokal sebelum push untuk
mereproduksi persis apa yang dilakukan CI:

```bash
pnpm build && pnpm lhci
# form factor desktop:
LHCI_FORM_FACTOR=desktop pnpm build && LHCI_FORM_FACTOR=desktop pnpm lhci
```

---

## 5. Workflow GitHub Actions

Jalan di PR yang menyentuh app atau workflow itu sendiri. Build output production, jalankan
gate, dan **selalu** upload report (bahkan saat failure) agar check merah bisa di-debug.

```yaml
name: Lighthouse CWV

on:
  pull_request:
    branches: [main]
    paths:
      - "apps/web/**"
      - ".github/workflows/lighthouse.yml"

permissions:
  contents: read

jobs:
  lighthouse:
    name: Lighthouse CWV (marketing pages)
    runs-on: ubuntu-latest
    defaults:
      run:
        working-directory: apps/web
    steps:
      - uses: actions/checkout@v4

      - name: Setup pnpm
        uses: pnpm/action-setup@v4 # version comes from root package.json packageManager

      - name: Setup Node
        uses: actions/setup-node@v4
        with:
          node-version: 22
          cache: pnpm

      - name: Install dependencies
        working-directory: .
        run: pnpm install --frozen-lockfile

      - name: Build web app
        run: pnpm build

      # build + start the production server, run Lighthouse on mobile emulation,
      # fail the job if any budget in lighthouserc.cjs is exceeded.
      - name: Run Lighthouse CI
        run: pnpm lhci

      - name: Upload Lighthouse reports
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: lighthouse-reports
          path: apps/web/.lighthouseci
          if-no-files-found: ignore
```

**Aturan keras:**

- Trigger pada path app **dan** file workflow agar perubahan config self-testing.
- `if: always()` pada step upload — report paling dibutuhkan saat gate gagal.
- Gate pada **production** build (`pnpm build` lalu server `start` di `collect`).
- Samakan versi Node/pnpm CI dengan versi pinned repo agar tak ada lockfile drift.

---

## 6. Adapter framework

Config ini framework-neutral kecuali `startServerCommand` dan `startServerReadyPattern`.

| Framework     | `startServerCommand`                                              | `startServerReadyPattern`                   |
| ------------- | ----------------------------------------------------------------- | ------------------------------------------- |
| **Next.js**   | `pnpm start --port 3100` (after `next build`)                     | `"Ready in"`                                |
| **Remix**     | `pnpm start` (serve the built app)                                | server's listening log line                 |
| **Astro**     | `node ./dist/server/entry.mjs` (SSR) or `npx serve dist` (static) | the adapter's ready line / serve's URL line |
| **SvelteKit** | `node build` (node adapter)                                       | `"Listening on"`                            |
| **Vite SPA**  | `npx vite preview --port 3100`                                    | `"Local:"`                                  |

Untuk output purely static, server bisa di-skip dan arahkan `collect.staticDistDir` ke folder build
alih-alih `startServerCommand` — Lighthouse men-serve-nya secara internal.

---

## 7. Debugging run yang gagal atau flaky

- **LCP/TBT flaky** → naikkan `numberOfRuns` (5), pastikan `median-run`, dan pastikan tak ada proses lain berebut CPU di runner.
- **Error `interaction-to-next-paint`** → seharusnya `warn`, bukan `error`; audit hilang di sebagian versi Lighthouse.
- **Timeout "server not ready"** → perbaiki `startServerReadyPattern` agar match log ready aktual framework, dan naikkan `startServerReadyTimeout`.
- **Regresi nyata** → buka artifact report terupload, baca "Opportunities"/"Diagnostics" audit yang gagal, perbaiki penyebab (image oversized, JS render-blocking, layout shift dari media tanpa ukuran) — jangan sekadar menaikkan budget.
- **Divergensi desktop vs mobile** → jalankan kedua form factor; mobile adalah gate yang lebih ketat dan harus jadi default.

---

## 8. Checklist konvensi (tegakkan saat review)

- [ ] Semua budget adalah konstanta bernama ber-unit plus komentar — tanpa magic number di assertion.
- [ ] Gate jalan terhadap **production** build, jangan pernah dev server.
- [ ] `aggregationMethod: "median-run"` dengan `numberOfRuns` ≥ 3.
- [ ] Budget CWV pada threshold "good" Google (LCP ≤ 2500, TBT ≤ 200, CLS ≤ 0.1).
- [ ] INP digate via TBT (`error`); audit INP eksperimental adalah `warn`.
- [ ] Batas category diset sebagai `error` (perf ≥ 0.9, SEO/a11y ≥ 0.95, best-practices ≥ 0.9).
- [ ] `onlyCategories` memuat tepat category yang di-gate.
- [ ] CI trigger pada path app **dan** file workflow; report terupload dengan `if: always()`.
- [ ] `pnpm lhci` lokal mereproduksi run CI.
- [ ] Budget diketatkan seiring waktu, dilonggarkan hanya dengan alasan tercatat.

---

## 9. Cara menerapkan skill ini

**Menambah gate ke proyek:** install `@lhci/cli`, taruh `lighthouserc.cjs` dengan URL
plus `startServerCommand` milikmu, tambah script `lhci`, lalu tambah workflow. Jalankan `pnpm build && pnpm lhci`
lokal untuk pastikan lolos sebelum buka PR.

**Menambah halaman ke gate:** append URL-nya ke `MARKETING_URLS` (atau array URL kedua). Tiap URL
diaudit independen terhadap budget yang sama.

**Tuning budget:** ubah konstanta bernama, bukan assertion. Catat alasan di komentar. Utamakan
memperbaiki regresi daripada menaikkan budget.

**Review performance:** jalankan checklist di §8. Tangkap paling bernilai adalah gate yang jalan
terhadap dev server (angka meaningless) dan assertion single-run (flakiness kronis).

---

## Mempublikasikan / menginstal skill ini

Skill ini mengikuti format `SKILL.md` Anthropic dan portabel antar agent.

1. Pertahankan di `skills/frontend-lighthouse/SKILL.md` di repo GitHub publik.
2. Pertahankan frontmatter `name` dan `description` high-signal — discovery index match terhadapnya.
3. Install dengan: `npx skills add <org>/<repo> --skill "frontend-lighthouse"`.
4. Agent non-`SKILL.md` bisa diarahkan ke sini dari `AGENTS.md` / `CLAUDE.md`; Kiro bisa mirror sebagai steering file.

## Batasan

- Lighthouse CI adalah sinyal lab dan tak menggantikan field monitoring dari real-user metrics.
- Budget wajib di-tune ke route app aktual, platform hosting, dan asumsi device/network.
- Gate Lighthouse yang lolos tak membuktikan flow business-critical, visual correctness, atau ketersediaan backend.
