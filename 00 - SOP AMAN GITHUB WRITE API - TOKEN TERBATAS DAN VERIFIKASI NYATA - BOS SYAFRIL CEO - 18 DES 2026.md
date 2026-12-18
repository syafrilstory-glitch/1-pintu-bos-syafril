---
title: "00 - SOP AMAN GITHUB WRITE API - TOKEN TERBATAS DAN VERIFIKASI NYATA - BOS SYAFRIL CEO - 18 DES 2026"
versi: "v1.0 - DRAF"
status: "DRAF - TERCATAT - MENUNGGU COMMIT MANUAL BOS"
sinkron: "Seluruh file BAKU sistem UAM"
tag: 0
---

# SOP AMAN GITHUB WRITE API
## Tujuan
SOP ini dibuat sebagai panduan resmi sebelum mengaktifkan penulisan file ke GitHub melalui API. Semua aturan ini wajib dipatuhi agar tetap aman, tidak mendowngrade sistem yang sudah aktif, dan setiap hasil dapat diverifikasi secara nyata.

## 📌 1. ATURAN TOKEN
1. Gunakan **Fine‑grained Personal Access Token**
2. Token hanya diizinkan untuk **SATU REPO SAJA**
3. Permission yang diberikan hanya: **Contents: Read and write**
4. **TIDAK BOLEH** diberikan permission Admin, Delete, Workflow, atau akses repo lain pada tahap awal
5. Masa berlaku token dibuat **pendek**
6. **TOKEN TIDAK BOLEH DITULISKAN KE DALAM FILE PUBLIK GH, CHAT, MAUPUN OBSIDIAN.** Token disimpan terpisah di tempat aman milik Bos.

## 📌 2. PRINSIP ACC TETAP BAKU
1. **1 ACC = 1 Aksi**
2. **Create, Update, dan Delete adalah aksi yang TERSEPARAT** dan **TIDAK BOLEH** digabung dalam satu perintah
3. **Delete TIDAK diaktifkan pada token awal.** Delete membutuhkan SOP dan ACC tersendiri yang terpisah.

## 📌 3. ALUR CREATE FILE
1. Validasi isi file: tidak mengandung token, password, OTP, cookie, atau data sensitif
2. Cek duplikat path file
3. Isi dikonversi ke format Base64
4. Kirim permintaan ke GitHub API
5. **WAJIB VERIFIKASI NYATA:**
    - Path file muncul di repo
    - Ukuran blob sesuai
    - Blob SHA
    - Commit SHA
    - Raw URL dapat dibuka
    - Bagian awal dan akhir isi file cocok

## 📌 4. ALUR UPDATE FILE
1. **WAJIB membaca SHA blob file lama terlebih dahulu** sebelum melakukan update
2. Jika terjadi konflik, aksi dihentikan dan dilaporkan ke Bos. **TIDAK BOLEH** memaksa update secara asal‑asalan.
3. Setelah update, lakukan kembali verifikasi nyata sama seperti create file.

## 📌 5. YANG DILARANG KERAS
- ❌ Menuliskan token, password, OTP, cookie, kode pemulihan ke dalam file publik
- ❌ Mengunggah bobot model yang berukuran besar ke repo GitHub
- ❌ Menjalankan banyak aksi sekaligus dalam satu perintah
- ❌ Menggantikan ACC Bos
- ❌ Melakukan delete file tanpa SOP dan ACC terpisah

## 📌 6. VERIFIKASI ADALAH WAJIB
> **Bukan dianggap selesai hanya karena permintaan API berhasil dikirim.**
> File dinyatakan benar‑benar selesai hanya setelah **Bos dapat membuka dan melihat file tersebut secara langsung di situs GitHub.**

## Status
> **DRAF — TERCATAT — MENUNGGU COMMIT MANUAL BOS** 
