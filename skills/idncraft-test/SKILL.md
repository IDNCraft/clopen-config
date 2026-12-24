---
name: idncraft-test
description: Use when adding features, fixing bugs, refactoring, or producing review evidence through focused Next.js, Go, or Flutter tests and validation commands.
argument-hint: "[scope: file atau fitur yang dites] [tipe: unit|integration|e2e]"
user-invocable: true
---

# IDNCraft Test

Tulis test yang minimal tapi membuktikan perilaku. Bukan coverage demi angka. Satu test tajam lebih baik dari lima test basa-basi.

## Kapan Dipakai

- Fitur baru, bug fix, refactor, atau perubahan logic berisiko.
- `idncraft-review` menemukan "missing focused test".
- `superpowers-verification-before-completion` butuh bukti executable.
- `superpowers-systematic-debugging` butuh reproducer/regression test.
- User bilang "tulisin test buat X" atau "kok nggak ada testnya".

Bukan untuk: trivial one-liner (ikuti `ponytail.md` — one-liner trivial tidak butuh test), perubahan docs-only, rename-only.

## Prinsip

1. Ikuti `~/.agents/rules/ponytail.md`: pahami masalah dulu, reuse helper yang ada, tulis diff terkecil. Test = satu file kecil yang gagal kalau logic rusak.
2. Ikuti `antigravity-protocol`: jangan dump ratusan baris ke chat. Buat/edit file test via tool, tutup dengan ringkasan 1 kalimat.
3. Hubungan dengan superpowers (jangan duplikasi, lengkapi):
   - `systematic-debugging` = tentukan hipotesis + reproducer. Skill ini = wujudkan reproducer jadi regression test.
   - `verification-before-completion` = wajib run fresh setelah edit terakhir. Skill ini = sediakan command-nya.
   - `requesting-code-review` = cek "tests and maintainability". Skill ini = penuhi checklist itu.
4. Jangan bikin file temp di project root (`fix_*.py`, `test_*.sh`, dsb). Kalau butuh helper sementara, taruh di `/tmp/`, hapus setelah dipakai.
5. Prefix semua command shell dengan `rtk` (hemat token), misal `rtk go test ./...`.

## Matriks: Jenis Test Apa yang Dibutuhkan

| Situasi | Jenis | Alasan |
| --- | --- | --- |
| Pure function, validator, formatter, mapper, util | Unit | Cepat, deterministik, tanpa I/O |
| Bug fix logic | Unit regression | Reproduksi input pemicu bug, kunci agar tidak kambuh |
| API handler, repository/query, middleware | Integration | Kontrak DB/HTTP ikut diuji, mock hanya di batas luar |
| Alur lintas halaman/layar, auth flow, checkout flow | E2E | Unit tidak bisa menangkap wiring antar komponen |
| Refactor tanpa ubah perilaku | Golden/snapshot atau integration existing | Bukti perilaku tidak berubah |
| Perubahan styling-only, copy-only, rename-only | Tanpa test | Nyatakan eksplisit "tanpa test karena ..." |

Aturan effort (jujur, jangan oversell):
- **Low** (< 1 hari): 1-3 file unit test.
- **Medium** (1-3 hari): unit + 1 integration atau 1 e2e kritis.
- **High** (1+ minggu): matrix penuh + e2e multi-skenario. Pecah task bila melebihi ini.

## Minimal Coverage per Tipe Task

- **Bug fix**: 1 regression test dari reproducer. Wajib gagal sebelum fix, pass sesudah fix. Sebutkan command reproducer-nya.
- **Feature**: happy path + 1 edge case (input kosong, unauthorized, timeout, data tidak ada).
- **Refactor**: test existing harus tetap pass. Bila belum ada, tulis 1 golden test yang mengunci output/perilaku sebelum refactor.
- **Security fix**: test sisi negatif (payload jahat ditolak, akses tanpa auth ditolak). Jangan print secret/PII di test atau log.
- **Perf fix**: benchmark/sebelum-sesudah secukupnya (Go `Benchmark`, Flutter `benchmarkWidgets` bila relevan, Next ukur dengan Lighthouse bila UI). Jangan klaim "lebih cepat" tanpa angka.

## Prosedur

1. Deteksi stack dari file yang disentuh (`package.json`, `go.mod`, `pubspec.yaml`). Satu skill per stack family, hanya yang disentuh diff.
2. Baca file sumber + caller-nya (grep semua caller fungsi yang disentuh). Tentukan 1-3 kasus yang paling berisiko, bukan semua kombinasi.
3. Tulis test di lokasi konvensi stack (lihat bawah). Reuse helper/fixture yang sudah ada di repo — jangan bikin framework mini sendiri.
4. Run command tersempit dulu, lalu melebar bila pass. Semua run fresh setelah edit terakhir.
5. Laporkan: file test apa, kasus apa, command + hasil (PASS/FAIL), atau apa yang tidak bisa di-run dan kenapa.

## Per Stack

### Next.js (App Router / Pages)

- **Unit**: Vitest (atau Jest bila repo sudah pakai Jest — jangan migrasi framework dalam task test). Lokasi: colocated `*.test.ts(x)` atau `__tests__/`.
- **E2E**: Playwright. Lokasi: `e2e/` atau `tests/e2e/`.
- Template unit (Vitest):

```ts
import { describe, expect, it } from "vitest";
import { parseTotal } from "./cart";

describe("parseTotal", () => {
  it("menjumlahkan item valid", () => {
    expect(parseTotal([{ price: 100, qty: 2 }])).toBe(200);
  });

  it("menolak qty negatif", () => {
    expect(() => parseTotal([{ price: 100, qty: -1 }])).toThrow();
  });
});
```

- Command:

```bash
rtk npx vitest run src/cart/cart.test.ts
rtk npx tsc --noEmit
rtk npx playwright test e2e/checkout.spec.ts
```

### Go

- **Unit + integration**: `testing` standar + `testify` bila repo sudah pakai. HTTP handler: `httptest`. DB integration: pakai DB dev port 3306, JANGAN sentuh MySQL port 3307 (local production) tanpa approval eksplisit.
- Lokasi: `*_test.go` satu paket dengan sumber (`package foo` atau `package foo_test` mengikuti konvensi repo).
- Template:

```go
func TestParseTotal(t *testing.T) {
  got, err := ParseTotal([]Item{{Price: 100, Qty: 2}})
  require.NoError(t, err)
  require.Equal(t, 200, got)
}

func TestParseTotal_NegativeQty(t *testing.T) {
  _, err := ParseTotal([]Item{{Price: 100, Qty: -1}})
  require.Error(t, err)
}
```

- Command:

```bash
rtk go test ./cart/... -run TestParseTotal -v
rtk go test ./...
rtk go vet ./...
```

### Flutter / Dart

- **Unit/widget**: `flutter_test` (`test/`). **Integration**: `integration_test/` + `flutter test integration_test`.
- Template widget:

```dart
testWidgets("tombol bayar disabled saat cart kosong", (tester) async {
  await tester.pumpWidget(const App(cart: []));
  expect(find.text("Bayar"), findsOneWidget);
  final btn = tester.widget<ElevatedButton>(find.byType(ElevatedButton));
  expect(btn.enabled, isFalse);
});
```

- Command:

```bash
rtk flutter test test/cart_test.dart
rtk flutter analyze
rtk flutter test integration_test/checkout_test.dart
```

## Output

Tulis/edit file test via tool, lalu jawab singkat di chat:

```
Test: + path/to/file_test.go (2 kasus: happy path + qty negatif)
Validasi: rtk go test ./cart/... → PASS
Tanpa test: e2e checkout (butuh DB seed, di luar scope task ini)
```

Wajib sebutkan bila ada kasus yang sengaja tidak dites + alasannya. Jangan klaim PASS tanpa bukti run fresh.

## Integrasi Skill Lain

| Kondisi | Teruskan ke |
| --- | --- |
| Perlu review sebelum push | `idncraft-review` — test baru ikut di-review |
| Butuh rencana implementasi besar | `superpowers-writing-plans` — tiap task cantumkan command test dari skill ini |
| Bug belum jelas root cause | `superpowers-systematic-debugging` dulu — jangan tulis test sebelum hipotesis tunggal |
| Test membuka peluang fitur baru | `.feature-radar/` via `feature-radar-scan` |

## Quality Bar

- Satu test tajam > lima test basa-basi.
- Tidak ada test yang tergantung urutan run, waktu sistem, atau path absolut mesin lokal.
- Tidak ada secret/token/PII di file test, fixture, atau output log.
- Test flaky = bug. Tandai `skip` sementara dengan alasan + kondisi aktifasi ulang, jangan biarkan merah diam-diam.
