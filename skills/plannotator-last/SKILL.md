---
name: plannotator-last
description: Use when annotating or revising the latest rendered assistant response in Plannotator.
disable-model-invocation: true
---

# Plannotator Last

Gunakan skill ini bila user ingin menganotasi latest assistant response di Plannotator.

Jangan kirim commentary/status message sebelum menjalankan command. Command
menarget latest rendered assistant response, jadi preamble bisa keliru menjadi
thing yang dianotasi.

Jalankan:

```bash
plannotator last
```

Perilaku:

1. Luncurkan command dengan Bash.
2. Tunggu annotation session selesai.
3. Bila feedback dikembalikan, masukkan ke follow-up response.
4. Bila session ditutup tanpa feedback, sebut singkat dan lanjutkan.
5. Approval masih bisa membawa notes — hasil `"decision": "approved"` dengan field
   `"feedback"`. Baca notes itu dan bawa ke pekerjaan berikutnya, tetapi
   jangan kerjakan ulang message karenanya: itu guidance, bukan change request.

Jalankan command sendiri daripada menyuruh user invoke shell syntax manual.
