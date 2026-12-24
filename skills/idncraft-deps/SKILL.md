---
name: idncraft-deps
description: Use when checking dependencies, auditing CVEs, or planning safe Next.js, Go, or Flutter upgrades with outdated checks, breaking-change review, grouped bumps, and validation.
argument-hint: "[--audit|--upgrade] [--stack go|next|flutter|all]"
user-invocable: true
---

# IDNCraft Deps

Audit dependency tanpa merusak build. Usulkan bump yang dikelompokkan aman, bukan `upgrade all` membabi buta. Satu major bump yang pecah lebih mahal dari sepuluh patch yang tertunda.

## Kapan Dipakai

- User bilang "cek deps", "ada CVE?", "bump aman?", "upgrade dependency".
- Sebelum rilis: pastikan tidak ada CVE kritis di dependency production.
- Setelah `idncraft-review` menemukan dependency usang/rentan.
- Backlog `idncraft-discovery` mencatat temuan tipe `security` yang sumbernya dependency.

Bukan untuk: bump version rilis (`idncraft-release` yang putuskan), tambah dependency baru untuk fitur (itu kerjaan skill `*-pro` saat implementasi), fix bug aplikasi (pakai `systematic-debugging`).

## Prinsip

1. Read-only dulu, mutasi belakangan. Mode `--audit` tidak boleh mengubah file apa pun (`package.json`, `go.mod`, `pubspec.yaml`, lockfile). Mode `--upgrade` hanya jalan setelah user menyetujui proposal.
2. Jangan pernah upgrade buta. Setiap bump wajib tahu: versi sekarang → versi target, tipe (`major`/`minor`/`patch`), `direct` vs `transitive`, `prod` vs `dev`, dan ada breaking change atau tidak.
3. Patch batch, minor hati-hati, major satu per satu. Patch boleh digabung satu grup. Minor digabung hanya bila satu ekosistem. Major selalu satu proposal satu package + baca changelog dulu.
4. Ikuti `antigravity-protocol`: jangan dump ratusan baris output `npm audit` ke chat. Tulis ringkasan + file proposal via tool, tutup 1 kalimat.
5. Prefix semua command shell dengan `rtk`, misal `rtk npm outdated`.
6. Jangan invent registry, versi, CVE, atau URL advisory. Semua klaim versi/CVE wajib dari output command atau lockfile yang dibaca.

## Input

1. Deteksi stack dari manifest yang ada. Satu repo bisa multi-stack:

| Manifest | Stack | Package manager |
| --- | --- | --- |
| `package.json` + `package-lock.json` | Next.js / JS | `npm` |
| `package.json` + `pnpm-lock.yaml` | Next.js / JS | `pnpm` |
| `package.json` + `yarn.lock` | Next.js / JS | `yarn` |
| `go.mod` + `go.sum` | Go | `go mod` |
| `pubspec.yaml` + `pubspec.lock` | Flutter / Dart | `flutter pub` / `dart pub` |

2. Baca manifest + lockfile yang relevan. Jangan scan `node_modules`, `.dart_tool`, atau vendor directory.
3. Bila `--stack` diberikan, hanya audit stack itu. Default `all` = semua manifest yang ditemukan.

## Prosedur

### Fase 1: Inventarisasi (selalu read-only)

Jalankan checker tersempit per stack yang ada:

**Next.js / JS** (pilih sesuai lockfile):

```bash
rtk npm outdated
rtk npm audit --omit=dev
```

```bash
rtk pnpm outdated
rtk pnpm audit
```

```bash
rtk yarn outdated
rtk yarn npm audit
```

**Go:**

```bash
rtk go list -m -u all
rtk govulncheck ./...
```

Bila `govulncheck` belum terinstal, tawarkan instalasi dulu, jangan skip diam-diam:

```bash
rtk go install golang.org/x/vuln/cmd/govulncheck@latest
```

**Flutter / Dart:**

```bash
rtk flutter pub outdated
rtk dart pub audit
```

Bila `dart pub audit` tidak tersedia di toolchain user, fallback ke `osv-scanner` bila terinstal, atau catat eksplisit "audit CVE Dart tidak bisa dijalankan di mesin ini".

### Fase 2: Triase

Klasifikasikan setiap temuan ke tabel:

| Kolom | Isi |
| --- | --- |
| Package | nama + versi sekarang → target |
| Tipe | `major` / `minor` / `patch` |
| Scope | `prod-direct` / `prod-transitive` / `dev` |
| CVE | ID + severity (`critical`/`high`/`medium`/`low`/`none`) |
| Breaking | ya/tidak + sumber (changelog, migration guide) |
| Grup | `patch-batch` / `minor-<ekosistem>` / `major-<nama>` |

Aturan triase:

- CVE `critical`/`high` di `prod` → prioritas P0, usulkan fix walau major (dengan rencana migrasi).
- CVE hanya di `dev` → P2, jangan campur dengan grup production.
- `transitive` rentan tapi `direct` parent sudah ada fix → bump parent, jangan override transitive manual kecuali tidak ada jalan lain.
- Tidak ada CVE + hanya `patch` tertinggal → gabung satu grup `patch-batch`.
- `major` → satu grup per package. Wajib baca changelog/migration notes sebelum diusulkan. Bila changelog tidak ditemukan, tulis `changelog tidak ditemukan` — jangan karang isi breaking change.

### Fase 3: Proposal (tanpa mutasi)

Tulis proposal ke chat dengan format:

```
## Deps Proposal

### Grup 1: patch-batch (aman, gabung)
- <pkg>: <cur> → <target> (patch, prod-direct, CVE none)

### Grup 2: minor-react (perlu test UI)
- <pkg>: <cur> → <target> (minor, prod-direct, CVE none, breaking: tidak)

### Grup 3: major-lodash (satu per satu, baca migrasi dulu)
- <pkg>: <cur> → <target> (major, prod-direct, CVE HIGH-2026-xxxx, breaking: ya — <ringkasan migrasi>)

Validasi per grup: <command test tersempit>
Keputusan versi rilis: teruskan ke idncraft-release (skill ini tidak bump version files)
```

Lalu tanya: **"Jalankan grup mana? (nomor grup / semua / batal)"**. Jangan lanjut ke Fase 4 tanpa jawaban eksplisit.

### Fase 4: Eksekusi (hanya grup yang disetujui)

Jalankan per grup yang disetujui, satu grup selesai + tervalidasi baru lanjut grup berikut:

**Next.js / JS:**

```bash
rtk npm update <pkg>
rtk npm audit --omit=dev
rtk npx tsc --noEmit
```

**Go:**

```bash
rtk go get <module>@<version>
rtk go mod tidy
rtk go vet ./...
rtk go test ./...
```

**Flutter / Dart:**

```bash
rtk dart pub upgrade <pkg>
rtk flutter analyze
rtk flutter test
```

Setelah tiap grup: jalankan validasi tersempit dulu (`tsc` / `vet` / `analyze` + test fokus per `idncraft-test`). Bila merah, rollback grup itu (`git checkout -- <manifest> <lockfile>`) dan laporkan — jangan tumpuk grup berikutnya di atas grup yang rusak.

## Output

Laporkan singkat per grup:

```
Deps: Grup patch-batch APPLIED (4 pkg, npm update) → rtk npx tsc --noEmit PASS, audit clean
Deps: Grup major-lodash SKIPPED (tunggu migrasi, changelog: <link>)
Tanpa bump: version files tidak disentuh (keputusan idncraft-release)
```

Wajib sebutkan: grup yang dijalankan, grup yang ditunda + alasan, command + hasil (PASS/FAIL), dan apa yang tidak bisa dicek + kenapa.

## Confirmation Gate

- Audit (`--audit`) boleh jalan langsung — read-only.
- Upgrade (`--upgrade` atau eksekusi grup) wajib ada persetujuan grup eksplisit dari user. Permintaan "upgrade deps" saja bukan persetujuan grup — tetap tunjukkan proposal dulu.
- Rollback lockfile/manifest boleh otomatis bila grup yang baru dijalankan merusak build, tapi laporkan rollback-nya. Selain itu, setiap git write (`commit`, `push`, `tag`) dikerjakan user, bukan skill ini.

## Integrasi Skill Lain

| Kondisi | Teruskan ke |
| --- | --- |
| Perlu bukti test tiap grup | `idncraft-test` — pakai matriks unit/integration per stack |
| Perlu review sebelum push | `idncraft-review` — lockfile diff ikut di-review |
| Perlu putuskan bump versi rilis | `idncraft-release` — skill ini tidak sentuh version files |
| Temuan membuka peluang fitur/migrasi besar | `.feature-radar/` via `feature-radar-scan` |
| Bug muncul setelah bump | `superpowers-systematic-debugging` dulu — jangan bump lagi di atas bump rusak |

## Quality Bar

- Tidak ada bump tanpa tipe (`major`/`minor`/`patch`) yang diketahui.
- Tidak ada klaim CVE tanpa ID + severity dari output tool.
- Tidak ada `upgrade all` / `npm update` tanpa argumen package di grup `major` — selalu eksplisit per package.
- Tidak ada secret/token di proposal, log audit, atau file sementara.
- Lockfile selalu ikut berubah bersama manifest — manifest tanpa lockfile = temuan, bukan hasil.
