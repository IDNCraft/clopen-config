---
name: superpowers-verification-before-completion
description: Use when verifying a task before claiming completion, a bug fix, passing checks, or merge readiness; require fresh executable evidence.
---

# Verifikasi Sebelum Completion

## Iron Law

Jangan ada klaim completion tanpa evidence verifikasi yang fresh.

## Gate

Sebelum melaporkan sukses:

1. Identifikasi perintah yang membuktikan klaim.
2. Jalankan fresh setelah edit terakhir.
3. Baca hasil lengkap dan exit code-nya.
4. Konfirmasi hasil cocok dengan klaim persis.
5. Laporkan failures, warnings, atau cek yang hilang secara jujur.

## Cocokkan Evidence dengan Klaim

- Klaim build -> jalankan build.
- Klaim test -> jalankan perintah test yang relevan.
- Klaim lint -> jalankan linter.
- Bug fixed -> jalankan ulang reproducer awal atau regression test.
- Requirement terpenuhi -> cek setiap requirement secara eksplisit.

Run sebelumnya, inspeksi visual, laporan agent, atau confidence bukan bukti. Jika tidak ada validasi executable, nyatakan keterbatasan dan gunakan cek terkuat yang tersedia seperti typecheck, static analysis, atau diff review yang fokus.
