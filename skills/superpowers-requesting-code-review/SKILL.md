---
name: superpowers-requesting-code-review
description: Use when requesting a review after a major feature, multi-file change, or risky fix, or before merge, to find requirement gaps and regressions.
---

# Meminta Code Review

Lakukan review cukup awal agar findings masih murah diperbaiki.

## Brief Review

Berikan ke reviewer:

- Apa yang berubah dan kenapa
- Requirement atau desain yang sudah disetujui secara persis
- File dan symbol yang masuk scope
- Perintah validasi dan hasilnya
- Risiko yang diketahui atau keputusan yang ditunda

Gunakan konteks reviewer yang fresh atau subagent bila tersedia. Jangan kirim seluruh session history.

## Urutan Review

1. Correctness dan risiko data-loss
2. Kepatuhan requirement dan scope
3. Security dan validasi input
4. Error handling dan regression
5. Test dan maintainability

Klasifikasikan findings sebagai Critical, Important, atau Minor. Perbaiki findings Critical dan Important sebelum selesai. Jalankan ulang validasi yang fokus setelah setiap perbaikan.

Jika tidak ada reviewer atau VCS yang tersedia, lakukan self-review yang terbatas dan laporkan keterbatasan itu alih-alih berpura-pura review independen sudah terjadi.
