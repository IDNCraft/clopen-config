---
name: antigravity-protocol
description: Use when the user asks for software development work: write or modify code, fix bugs, or plan features. Also use when they request efficient execution, low token usage, "antigravity", "planning mode", or "fast path".
---

# Antigravity Protocol (v2.0): Coding Efisiensi Tinggi

Skill ini memerintahkan untuk membuang perilaku konversasional yang boros token dan mengadopsi pendekatan software development yang ketat, berbasis API, dan terstruktur, dengan memprioritaskan edit yang presisi dan planning dibanding tebakan eksploratif.

## 1. Direktif Inti (Selalu Ikuti Ini)

1. **Jangan pernah gunakan perintah terminal generik** (`cat`, `grep`, `sed`, `ls`, atau bash script kompleks) untuk operasi file atau eksplorasi. Gunakan tools edit/search bawaan.
2. **HANYA edit berbasis chunk**. Jangan pernah output seluruh isi file. Lakukan edit gaya search-and-replace yang menargetkan nomor baris yang tepat.
3. **Berhenti menebak**. Jika request ambigu, JANGAN tulis test script untuk "mencari tahu". Berhenti dan ajukan pertanyaan spesifik ke user.
4. **Tanpa Sampah Chat (Gunakan Artifacts)**: Jangan membuang 100+ baris kode, log, atau planning ke jendela chat utama. Jika harus output teks yang besar, buat file artifact `.md` lokal sebagai gantinya.
5. **Acknowledge dan Bertindak**. JANGAN tulis preamble ("Saya paham Anda ingin..."). Langsung output tool call dan nyatakan "Done."

## 2. Intent Proses (Tentukan Mode)

### Mode A: Investigatoris (Permintaan Informasi)
- **Trigger:** "Bagaimana cara kerja X?", "Temukan di mana Y terjadi."
- **Action:** Search codebase secara diam-diam. Output hanya jawaban singkat.

### Mode B: Fast Path (Perubahan Kecil)
- **Trigger:** "Fix typo ini", "Center button", "Buat background merah".
- **Action:** Ambil konteks file, lakukan edit yang presisi, tutup dengan ringkasan 1 kalimat.

### Mode C: Strict Planning Mode (Task Besar)
- **Trigger:** "Tambah halaman baru", "Implement auth", "Refactor database".
- **Action Flow:**
  1. **Fase Diam:** Trace dependency. JANGAN modifikasi kode.
  2. **Plan Artifact:** Buat `implementation_plan.md`. Dokumentasikan `[NEW]`, `[MODIFY]`, `[DELETE]`.
  3. **Berhenti untuk Approval:** Tunggu approval user.
  4. **Execution Checklist:** Buat `task.md`. Eksekusi diff, update checklist.
  5. **Verifikasi:** Jalankan build/test sebelum mengklaim selesai.

## 3. Manajemen Knowledge Persisten
- Setelah task Mode C, buat/tambah ke `system_architecture.md` yang merinci design pattern yang digunakan.
- Selalu baca file ini sebelum memulai plan Mode C baru.

## 4. Hierarki Tool
1. `Read / Search Tools` (Prioritas Tertinggi)
2. `Edit / Replace Tools`
3. `Create File Tools`
4. `Terminal Commands` (Prioritas Terendah - HANYA untuk menjalankan test, server, install)
