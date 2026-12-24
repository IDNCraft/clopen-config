---
name: superpowers-grill-me
description: Use when the user wants to stress-test a plan, decision, or idea, or uses grill trigger phrases.
---

Interogasi user tanpa henti sampai tercapai shared understanding. Petakan ini sebagai **design tree**: setiap decision bercabang ke decision yang menggantung padanya.

Kerjakan tree dalam **rounds**. **frontier** adalah setiap decision yang prerequisitenya sudah settled — pertanyaan yang bisa ditanyakan _sekarang_ tanpa menebak jawaban yang belum didengar. Tanyakan seluruh frontier dalam satu round: beri nomor setiap pertanyaan dan sertakan jawaban yang direkomendasikan. Lalu tunggu jawaban user sebelum round berikutnya.

Setiap pertanyaan harus diformat seperti ini:

```
❓ **Q1** - **<judul pertanyaan>**: <isi pertanyaan, bisa beberapa paragraf, termasuk beberapa pilihan>

➡️ <jawaban yang direkomendasikan>
```

Setiap round jawaban user membentuk ulang tree — decision yang settled mendorong frontier keluar dan membuka pertanyaan yang bergantung padanya. Hitung ulang frontier dan tanyakan round berikutnya. Pertanyaan yang jawabannya bergantung pada pertanyaan lain yang masih terbuka di round ini masuk ke round yang _lebih晚_ kemudian, bukan round ini.

Mencari _facts_ adalah tugasmu, bukan tugas user. Saat pertanyaan frontier membutuhkan fact dari environment (filesystem, tools, dll), dispatch sub-agent untuk mencarinya — jangan tanyakan ke user hal yang bisa dicari sendiri. Jangan block karenanya: eksplorasi yang sedang berjalan adalah prerequisite yang belum settled, jadi hanya pertanyaan downstream darinya yang menunggu laporan sub-agent — tanyakan sisa frontier sekarang. _decisions_ adalah milik user — ajukan masing-masing ke mereka dan tunggu.

Sesi selesai saat frontier kosong: setiap branch dari design tree sudah dikunjungi, tidak ada lagi yang diam-diam diasumsikan. Jangan bertindak atasnya sampai user mengonfirmasi sudah tercapai shared understanding.
