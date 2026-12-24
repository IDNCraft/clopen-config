---
name: idncraft-release-notes
description: "Use when drafting, creating, or updating project release notes from commits, tags, diffs, or user-provided changes; invoke /idncraft-release-notes for user-facing release documentation without publishing a release."
---

# IDNCraft Release Notes

Susun catatan rilis untuk pengguna akhir berdasarkan perubahan yang terbukti. Skill ini hanya mengelola catatan rilis: jangan bump versi, membuat commit atau tag, push, deploy, menjalankan migrasi, atau mempublikasikan rilis kecuali diminta dan diizinkan terpisah.

## Prosedur

1. Tentukan repository dan cakupan dari permintaan: diff, commit terakhir, rentang commit, tag, atau teks yang diberikan. Pada workspace multi-repo, jangan mencampur perubahan antar repository. Jika cakupan tidak jelas, tanyakan secara singkat.
2. Baca instruksi repository serta file release notes yang sudah ada, termasuk perubahan pengguna yang belum di-commit. Ikuti nama file, bahasa, urutan, heading, gaya, dan konvensi tanggal/versi yang sudah berlaku. Jangan menimpa riwayat atau perubahan pengguna.
3. Periksa perubahan aktual, bukan hanya nama file atau judul commit. Untuk merge, periksa diff terhadap first parent serta commit yang masuk. Pisahkan perubahan terverifikasi dari asumsi; jangan tulis fitur yang belum selesai seolah sudah berfungsi.
4. Tentukan versi dan tanggal dari permintaan, metadata release, tag, atau version file proyek. Gunakan tanggal rilis aktual bila terverifikasi; jangan mengarang tanggal atau nomor versi. Jika rilis belum ditetapkan, ikuti bagian unreleased proyek atau buat heading `Belum Dirilis`. Jika sumber versi bertentangan, tanyakan.
5. Tulis ringkasan singkat dan butir yang relevan bagi pengguna. Kelompokkan sesuai file yang ada; jangan sertakan kategori kosong. Jelaskan dampak dan batasan penting, bukan detail implementasi atau rahasia. Bila pembaruan memerlukan migrasi, sebut sebagai catatan deployment dan jangan mengklaim sudah dijalankan tanpa bukti.
6. Jika file yang sesuai belum ada, buat `RELEASE_NOTES.md` di root repository, menggunakan format default di bawah dan bahasa Indonesia kecuali konvensi proyek menyatakan lain. Jangan membuat file baru bila sudah ada file release notes yang sesuai.
7. Periksa format dan diff, pastikan tidak ada duplikasi versi atau hilangnya riwayat. Laporkan file yang diperbarui dan hal yang belum bisa diverifikasi. Jangan jalankan git write.

## Format Default

```markdown
# Catatan Rilis Aplikasi <Nama Aplikasi>

## Versi <versi> — <tanggal rilis>

**Ringkasan:** <ringkasan perubahan>.

### Yang Baru

- **<Fitur>:** <manfaat dan perubahan>.

### Peningkatan

- <Peningkatan yang terlihat oleh pengguna>.

### Perbaikan

- <Masalah yang diperbaiki>.
```

Hilangkan bagian kosong. Bila versi atau tanggal belum diketahui, jangan mengisi placeholder sebagai fakta; gunakan heading unreleased sesuai konteks.
