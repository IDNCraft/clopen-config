---
name: idncraft-flutter-security
description: Use when reviewing Flutter/Dart security, including secure storage, encryption, TLS pinning, deep links, mounted/context gaps, privacy, secret leaks, logging, obfuscation, jailbreak/root signals, or release hardening.
---

# Keamanan Flutter

## Kapan Dipakai
Flutter/Dart -> penyimpanan token/password/PIN, cache terenkripsi, transport API, TLS/pinning, gap async `BuildContext`, deep link, redirect, flow biometrik, snapshot privasi, log, obfuscation, security review. Feature normal -> `flutter-pro`.

## Aturan Keamanan
### Storage + Crypto
- Password/JWT/refresh token/key/PIN -> `flutter_secure_storage` + Keychain/Keystore platform; jangan pernah prefs/DB mentah.
- Cache/DB offline -> enkripsi; key -> secure storage; jangan pernah hardcode.
- Crypto/random/token -> lib platform yang direview + CSPRNG; tanpa crypto custom/nilai terprediksi.
- Logout/expiry session -> hapus/revoke data secure; tanpa clipboard, URL, analitik, screenshot sensitif.
- Keamanan storage client != authz server; server pemilik kebenaran izin.
### Network + TLS
- API produksi -> HTTPS; tanpa fallback cleartext/endpoint debug di release.
- TLS pinning -> impl yang direview, rencana rotasi, perilaku failure, separasi env test.
- API client -> timeout, batas ukuran respons, policy sertifikat, error aman, tanpa log body sensitif.
- Pinning = defense-in-depth; jangan pernah bypass validasi atau rilis cfg trust-all.
### Context Async + Lifecycle
- Setelah `await`, sebelum Navigator/dialog/snackbar/theme/media/context -> `mounted`/`context.mounted`.
- Controller, focus node, stream, timer, listener, observer, platform channel -> dispose/cancel/remove.
- Pembatalan -> tangani; blok mutasi UI basi/pasca-dispose; tanpa catch kosong.
### Deep Link + Input
- Scheme/host/path/query/action -> allowlist ketat, validasi tipe/panjang, kanonikalisasi, fallback aman.
- Deep link -> tanpa aksi destruktif/auth-sensitif langsung; scope terautentikasi + konfirmasi/kredensial sekunder.
- Redirect eksternal -> same-origin/allowlist; jangan pernah percaya raw target URL.
- File, QR, notifikasi, clipboard, callback platform -> untrusted; validasi sebelum nav/mutasi API.
### Log + Release
- `print`/`debugPrint` -> tanpa token, private state, log server, payment/PII; hanya debug + redaksi.
- Release -> flag debug off, policy obfuscation/split debug info, proteksi simbol, endpoint/cfg aman.
- Jangan pernah commit signing key, `key.properties`, cred, private key sertifikat, secret layanan.
- Dependency/plugin -> lock + audit; review permission/komponen exported.
### Privasi + Abuse
- Layar sensitif -> mask/snapshot aman di background/task switcher; pulihkan saat foreground.
- Hasil biometrik -> gate lokal, bukan authz server; aksi sensitif -> session terautentikasi fresh.
- Rate/size/timeout/retry -> kontrak backend; kontrol client != limit DoS/rate server.
- Deteksi root/jailbreak -> hanya sinyal risiko; jangan pernah kontrol tunggal.

## Alur Audit
1. Petakan data sensitif, trust boundary, storage, API, nav, lifecycle, release.
2. Uji akses storage, penanganan key, logout/expiry, log, screenshot.
3. Abuse-test link malformed, redirect, callback, gap async, aksi duplikat.
4. Inspect TLS/pinning, cfg debug/release, permission, obfuscation, dep, file signing.
5. Verifikasi authz server, limit timeout/size, error aman, tanpa kebocoran secret.
6. Jalankan test terfokus, `dart format`, `flutter analyze`, cek cfg release.

## Output
- Finding per severity.
- Jalur exploit + trust boundary terdampak.
- Fix minimal + residual risk.
- Bukti validasi.
