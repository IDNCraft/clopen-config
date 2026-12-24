# OKTACLOUD-EDITORIAL — Content Upgrade Plan (Mode C)

Scope: navbar/hero/cta/footer freeze. Fokus: capabilities + benefits + trust.
Real products only: Create Server, Kubernetes, Object Storage, Block Storage.
Goal: konten UI se-level navbar/hero/cta/footer → editorial + premium + konkret.

## Diagnosis

- capabilities 2-card generik → vague → mismatch 4 produk real → trust drop.
- benefits 3-card abstrak → no specs → no proof → konversi lemah.
- trust quote puitis → zero metrics → kredibilitas nol.
- visual konten flat → vs hero/CTA rich → hierarki pecah.

## Design Direction

- Pertahankan tokens: --accent #7c3aed, --canvas #fffcf2, Gelica + SN Pro + mono.
- Capabilities → bento 2x2 product grid + mono kicker + spec chips + hover glow ala btn-primary.
- Benefits → 3 proof cards → metric + use-case → bukan jargon.
- Trust → spec strip + stack list → ganti quote kosong.

## Changes

### [MODIFY] `#capabilities` header

- label: `Produk` (bukan `Kemampuan`).
- title: `Empat fondasi. Satu control plane.`
- desc: `Okta Cloud baru meluas ke empat layanan inti — compute sampai storage — dalam satu dashboard, satu API, satu tagihan.`
- Reason: jujur scope → ekspektasi pas → trust naik.

### [MODIFY] `.capabilities-grid` → 4-card product grid

- Layout: 1col mobile → 2col ≥768px. Card equal height.
- Tiap card struktur:
  - row atas: icon 48px + mono kicker `01 — COMPUTE` + status dot `Live`
  - h3 + desc 1-2 kalimat konkret
  - ul specs 3 bullets mono/chip (contoh: `NVMe • Snapshot • Cloud-init`)
  - link `Pelajari →` anchor `#pricing` / `#docs`
- Konten 4 kartu:
  1. Create Server — VPS cepat deploy menit, NVMe, snapshot, cloud-init. Specs: `KVM • NVMe • Snapshot`.
  2. Kubernetes — managed K8s, control plane managed, worker scale, LB integrasi. Specs: `Managed CP • Autoscale • LB`.
  3. Object Storage — S3-compatible, bucket, CDN-ready, akses API. Specs: `S3 API • Bucket • CDN-ready`.
  4. Block Storage — volume attach ke server/K8s, snapshot, expand online. Specs: `SSD • Snapshot • Attach`.
- Visual: border 1px rgba(124,58,237,.14), radius-lg, bg #fff + inner top highlight, hover: translateY(-4px) + shadow-4 + border-accent. Icon stroke accent, bg accent 8%.
- Reason: konkret → scan cepat → setara hero/CTA.

### [MODIFY] `#benefits` → proof grid

- label tetap `Keuntungan`. Title: `Kenapa mulai dari empat ini`.
- 3 cards ganti isi:
  1. `Deploy menit, bukan jam` — server + K8s + volume dari satu flow. Metric: `<5 mnt`.
  2. `Storage nyambung compute` — object buat artefak, block buat stateful. Metric: `S3 + CSI`.
  3. `Operasi satu pintu` — dashboard/API/tagihan satu. Metric: `1 panel`.
- Visual: number → metric mono accent. Tambah top gradient line 2px accent-light → premium.
- Reason: benefit terikat produk real → no klaim kosong.

### [MODIFY] `#trust` → spec strip

- Hapus quote puitis. Ganti:
  - eyebrow `Platform`
  - h2 `Infrastruktur simpel, siap scale.`
  - p 2 kalimat: scope 4 produk, region ID, roadmap jujur.
  - row 4 mini-stats: `4 Produk inti | S3-Compatible | Managed K8s | 1 Tagihan`.
- Visual: center, max 720px, stats mono chips border.
- Reason: proof > puisi → B2B trust.

### [MODIFY] CSS elevation (tanpa rombak system)

- `.capability-card`: tambah position relative + ::before top-line gradient accent-light→transparent, opacity 0→1 hover.
- `.spec-list`: flex wrap gap 8px, chip: mono 11px, bg #f4efff, border accent 12%, radius-pill, padding 4px 10px.
- `.capability-link`: 14px 600 accent-dark, arrow ↗ translate hover.
- `.benefit-number`: mono 13px 700 accent, bukan serif 32px → modern.
- Mobile: gap 16px, padding card 24px → napas.
- Reason: detail micro → se-level navbar/blur + CTA/photo.

### [DELETE]

- `.cta-note` sisa (sudah hapus) → verify zero ref.
- `.capability-icon` generik compute/storage → ganti 4 ikon spesifik (server, helm/k8s, bucket, disk).
- Quote trust lama → hapus.

### [NEW]

- `.spec-list`, `.spec-chip`, `.capability-top`, `.capability-status`, `.trust-stats`, `.trust-stat`.
- Anchor IDs tetap: #capabilities #benefits #trust #pricing → nav/mega-menu no break.

## Execution Checklist (task.md next)

1. CSS block capabilities bento + specs + hover.
2. HTML 2→4 cards + copy konkret.
3. Benefits copy + metric style.
4. Trust rewrite + stats.
5. Grep zero `cta-note`, `Infrastruktur Compute` generik.
6. Visual check desktop 1320 + mobile 390, reduced-motion safe.

## Verify

- 4 produk only → no VPS/Apps/BareMetal klaim baru di konten (footer list biarkan, beda scope).
- Hover/transition pakai --transition-base, no layout shift.
- Kontras accent #7c3aed on #fff pass AA untuk body? body tetap #8a8270, accent hanya heading/chip border.

Approval needed → eksekusi diff presisi.
