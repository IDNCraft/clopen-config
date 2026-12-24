---
name: marketingskills
description: Use when the user explicitly invokes /marketingskills to install the marketingskills repository into the current project.
argument-hint: 'Clone and install marketing skills into the current project'
user-invocable: true
disable-model-invocation: true
metadata:
  version: 1.0.0
---

# /marketingskills

Instal semua skill dari `coreyhaines31/marketingskills` ke direktori `.agents/skills/` project saat ini.

## Aturan Invokasi

Jalankan workflow ini hanya setelah user secara eksplisit memanggil `/marketingskills`.

Jangan menjalankannya hanya karena user menyebut marketing, copywriting, landing pages, CTAs, atau kata terkait marketing lainnya. Pekerjaan marketing biasa tidak boleh melakukan clone repository atau menginstal file.

## Prosedur

1. Pastikan workspace/project terbuka dan gunakan root-nya sebagai working directory.
2. Buat direktori clone sementara di luar project.
3. Clone repository:

   `git clone --depth 1 https://github.com/coreyhaines31/marketingskills.git <temporary-directory>/marketingskills`

4. Buat direktori skill project jika diperlukan:

   `mkdir -p .agents/skills`

5. Salin setiap skill dari repository:

   `cp -r <temporary-directory>/marketingskills/skills/* .agents/skills/`

6. Hapus clone sementara setelah penyalinan berhasil.
7. Verifikasi bahwa `.agents/skills/` berisi folder-folder skill yang terinstal dan laporkan hasilnya.

## Keamanan

- Wajib ada invokasi `/marketingskills` yang eksplisit sebelum menjalankan perintah apa pun.
- Jangan pernah menginstal ke `~/.agents/skills/`; destinasi adalah `.agents/skills/` milik project saat ini.
- Jangan modifikasi file project bila clone gagal.
- Jika akses network, Git, atau workspace yang terbuka tidak tersedia, laporkan penghambatnya alih-alih menebak destinasi.
