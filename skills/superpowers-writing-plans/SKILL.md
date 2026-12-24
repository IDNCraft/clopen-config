---
name: superpowers-writing-plans
description: Use when creating an implementation plan after scope or design approval for a feature, refactor, migration, or other multi-step software task.
---

# Menulis Plan

Gunakan setelah `superpowers-brainstorming` atau spesifikasi yang sudah disetujui. Lewati untuk fix trivial satu file.

## Isi Plan

Buat plan yang berisi:

- Goal dan non-goals
- File yang dibuat atau dimodifikasi
- Interface dan data flow
- Task implementasi yang bite-sized
- Perintah test atau validasi yang fokus setelah setiap task berisiko
- Cek build, lint, dan review final
- Constraint yang diketahui dan pertimbangan rollback

Setiap task harus menyebut file persis, behavior yang diharapkan, dan verifikasinya. Hindari placeholder seperti TBD, TODO, atau "handle edge cases".

## Self-Review

Sebelum eksekusi:

1. Petakan setiap requirement ke task.
2. Cek path file dan nama symbol terhadap repository.
3. Buang refactor yang tidak terkait.
4. Konfirmasi urutan task dan coverage test.
5. Tandai asumsi dan blocker secara jelas.

## Handoff Eksekusi

Jaga satu task in progress dalam satu waktu. Setelah setiap edit substantif, jalankan validasi tersempit yang tersedia sebelum memperluas scope. Update plan seiring pemahaman berubah.
