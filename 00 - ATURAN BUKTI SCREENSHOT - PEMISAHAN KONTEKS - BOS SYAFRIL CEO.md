---
title: "00 - ATURAN BUKTI SCREENSHOT - PEMISAHAN KONTEKS & PEMISAHAN RAHASIA - BOS SYAFRIL CEO"
id: ATURAN-BUKTI-SCREENSHOT-PEMISAHAN-KONTEKS-001
versi: "v1.0"
status: "DRAF - TERCATAT - MENUNGGU ACC BOS"
dibuat: 2026-12-20 WIB
sinkron: "Seluruh file BAKU sistem UAM"
tag: PEMISAHAN · KEAMANAN · LAPORAN
---

# ATURAN BUKTI SCREENSHOT — PEMISAHAN KONTEKS & PEMISAHAN RAHASIA

## TUJUAN
File ini dibuat untuk meluruskan dua hal penting:
1. Memisahkan kapan screenshot wajib dan kapan tidak wajib, agar tidak menjadi repot dan fokus tetap ke hasil, progres, serta peningkatan fungsionalitas sistem.
2. Menetapkan aturan baku pemisahan informasi rahasia dari repositori publik, sehingga API Key, token, dan kredensial TIDAK PERNAH tersimpan di GitHub.

---

## 📌 BAGIAN 1 — PEMISAHAN KONTEKS SCREENSHOT

### KONTEKS 1 — SETUP EKSEKUSI (HAL BARU)
> **WAJIB BUKTI SCREENSHOT**
> Ini adalah hal baru, rencana yang sebelumnya belum pernah ada. Karena itu butuh bukti visual setiap tahap untuk memastikan setiap langkah berjalan dengan benar.

### KONTEKS 2 — PLAN / PETA / INPUT / PERINTAH / PROMPT YANG SUDAH SANGAT JELAS
> **TIDAK WAJIB SCREENSHOT**
> Kalau semua arahan sudah sangat jelas, lengkap, dan sudah dipetakan sebelumnya, fokusnya langsung ke **HASIL OUTPUT, PROGRES, DAN PENINGKATAN FUNGSIONALITAS** — bukan repot membuat screenshot.

---

## 📌 BAGIAN 2 — PEMISAHAN INFORMASI RAHASIA DARI REPO

### ✅ PRINSIP UTAMA
> **File rahasia TIDAK BOLEH masuk ke repositori GitHub, sekecil apa pun.**
> Repo = tempat rencana, peta, aturan, kode — BUKAN tempat menyimpan kunci.

### 📂 NAMA FILE / FOLDER STANDAR PEMISAHAN
Gunakan nama yang umum diakui sistem:
- `.env` / `.env.local`
- `secrets.json` / `secrets.properties`
- `config/secrets/`
- `_secrets/` / `.secrets/`

### ✅ YANG BOLEH MASUK REPO
- File contoh/template: `.env.example`, `config-template.json` — isi hanya penjelasan, TANPA nilai asli
- Aturan, peta, panduan, skrip, kode program

### ❌ YANG DILUAR REPO — WAJIB DIPISAHKAN
- API Key, Token, Kunci Rahasia
- Kredensial akun, kata sandi
- Nilai konfigurasi pribadi

### 🛡️ LANGKAH PEMISAHAN
1. Buat file `.gitignore` di folder utama
2. Daftarkan nama file rahasia ke dalamnya
3. Simpan file rahasia di luar folder repositori, atau di dalam folder tapi selalu terdaftar di `.gitignore`
4. Hasil pemeriksaan 19 Desember 2026: **Repo saat ini AMAN — tidak ada API Key tersimpan**

---

## 🧠 PRINSIP UTAMA YANG TETAP BERLAKU
1. **Belakang layar = Bebas** → Agen boleh eksekusi, siapkan, kembangkan, tingkatkan fungsionalitas
2. **Depan layar = Bos pegang penuh** → Output akhir, hasil, dan pelaporan ke depan tetap harus menunggu ACC Bos
3. **Pisahkan dulu sebelum simpan** → Rahasia keluar dari repo, baru commit
4. **1 ACC = 1 Aksi** tetap BAKU

---

> **Status:** DRAF — TERCATAT — MENUNGGU ACC BOS
> **Aturan:** Tambah Bukan Ganti | Diam Bukan ACC
