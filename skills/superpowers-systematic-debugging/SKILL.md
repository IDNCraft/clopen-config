---
name: superpowers-systematic-debugging
description: Use when encountering a bug, test failure, build failure, regression, performance issue, or unexpected behavior before proposing a fix
---

# Systematic Debugging

## Iron Law

Jangan buat fix sebelum investigasi root-cause.

## Empat Phase

### 1. Reproduksi dan Kumpulkan Evidence

- Baca error lengkap dan warning yang relevan.
- Reproduksi dengan perintah atau langkah terkecil yang reliabel.
- Cek perubahan terbaru, konfigurasi, input, dan environment.
- Trace nilai yang salah mundur ke originnya.

### 2. Bandingkan Pattern

- Temukan contoh nearby yang working.
- Bandingkan path yang working dan yang failing baris per baris.
- Identifikasi perbedaan bermakna pertama.

### 3. Uji Satu Hipotesis

Nyatakan satu hipotesis: "Saya kira X menyebabkan Y karena Z." Jalankan cek termurah yang bisa membantahnya. Ubah satu variabel dalam satu waktu.

### 4. Implementasi dan Verifikasi

- Tambahkan regression test yang fokus bila praktis.
- Buat fix root-cause yang terkecil.
- Jalankan ulang reproducer yang sama.
- Jalankan validasi adjacent dan cek regression.

Jika dua fix gagal, kembali ke evidence. Setelah tiga fix gagal, pertanyakan arsitektur sebelum mencoba patch lain.

## Sinyal Berhenti

Jangan menebak, membundel fix yang tidak terkait, melewatkan reproduksi, atau mengklaim resolution hanya dari inspeksi.
