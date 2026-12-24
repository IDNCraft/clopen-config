---
name: plannotator-annotate
description: Use when annotating a Markdown or plain-text config file, HTML file, URL, or folder in Plannotator's annotation UI and responding to returned annotations.
disable-model-invocation: true
---

# Plannotator Annotate

Gunakan skill ini bila user ingin menganotasi dokumen di Plannotator alih-alih me-review inline di chat.

Jalankan:

```bash
plannotator annotate <path-or-url>
```

Perilaku:

1. Luncurkan command dengan Bash.
2. Tunggu browser review selesai.
3. Bila annotations dikembalikan, tanggapi langsung.
4. Bila session ditutup tanpa feedback, katakan singkat dan lanjutkan.
5. Approval masih bisa membawa notes — hasil `"decision": "approved"` dengan field
   `"feedback"`. Baca notes itu dan bawa ke pekerjaan berikutnya, tetapi
   jangan revisi dokumen karenanya: itu guidance, bukan change request.

Jangan minta user menempel shell command ke chat. Jalankan command sendiri.
