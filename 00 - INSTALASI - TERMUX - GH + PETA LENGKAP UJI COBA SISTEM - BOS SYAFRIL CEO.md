---
title: "00 - INSTALASI TERMUX + PETA LENGKAP UJI COBA SISTEM"
versi: "v1.0 — UNIVERSAL"
status: "DRAF — MENUNGGU BOS SELESAI INSTALASI"
sinkron: "1-pintu-bos-syafril"
tag: 0
---

# 🔹 BAGIAN 1 — INSTALASI TERMUX UNIVERSAL

## 📌 SUMBER RESMI
- Repositori GitHub: https://github.com/termux/termux-app/releases
- Versi: **v0.118.3**
- File yang diunduh: **termux-app_v0.118.3+github-debug_universal.apk**
- ❌ JANGAN ambil dari Play Store — versi di sana tidak diperbarui

## 📲 LANGKAH DOWNLOAD & PASANG
1. Buka link: https://github.com/termux/termux-app/releases/tag/v0.118.3
2. Gulir ke bawah → cari bagian **Assets**
3. Ketuk file: **termux-app_v0.118.3+github-debug_universal.apk**
4. Tunggu sampai unduhan selesai
5. Buka file → HP minta izin "Pasang dari sumber tidak dikenal" → **Izinkan**
6. Ketuk **Pasang / Install**
7. Buka Termux → tunggu sampai muncul tulisan `$`
8. ⏸️ **STOP DI SINI — Lapor ke Bos: SUDAH TERBUKA ✅ — Jangan ketik apa-apa dulu**

---

# 🔹 BAGIAN 2 — PETA LENGKAP: SETELAH TERMUX SIAP

## 📋 URUTAN UJI COBA — TIDAK BOLEH LONCAT

### ✅ LANGKAH 1 — SIAPKAN TERMUX
- [ ] Termux terpasang & terbuka
- [ ] Update paket dasar: `pkg update && pkg upgrade -y`
- [ ] Pasang alat dasar: `pkg install git nodejs-lts -y`
- [ ] ✅ **BUKTI:** ketik `git --version` & `node -v` → muncul nomor versi

### ✅ LANGKAH 2 — AMBIL FILE DARI REPO KE TERMUX
- [ ] Kloning repo Bos:
```bash
git clone https://github.com/syafrilstory-glitch/1-pintu-bos-syafril.git
Masuk folder:  cd 1-pintu-bos-syafril 
Lihat daftar file:  ls 
✅ BUKTI: Semua file terlihat di daftar
 
✅ LANGKAH 3 — JARVIS (FONDASI INTI)
 
Jarvis = yang pertama berjalan, fondasi sistem
 
Buka/pelajari file konfigurasi Jarvis
Baca panduan tahapan Jarvis dari dokumen di repo
Jalankan tes dasar Jarvis → pastikan respons
✅ BUKTI: Jarvis berjalan → LAPOR → ACC Bos → lanjut
 
✅ LANGKAH 4 — ULTRON (LAPISAN VISUAL & SUARA)
 
HANYA jika Jarvis sudah stabil & ada ACC
 
Buka/pelajari file konfigurasi Ultron
Jalankan antarmuka/dashboard Ultron
Cek tampilan & respons suara
✅ BUKTI: Ultron berjalan di atas Jarvis → LAPOR → ACC Bos → lanjut
 
✅ LANGKAH 5 — HERMES (KOORDINATOR)
 
HANYA jika Ultron sudah stabil & ada ACC
 
Buka/pelajari file konfigurasi Hermes
Pastikan Hermes mengenali Jarvis + Ultron
Cek alur perintah: Bos → Hermes → Jarvis/Ultron → Balik ke Bos
✅ BUKTI: Hermes mengkoordinasikan dengan benar → LAPOR → ACC Bos → lanjut
 
✅ LANGKAH 6 — JEV (INTEGRASI TAMBAHAN)
 
HANYA jika Hermes sudah berjalan baik & ada ACC
 
Buka/pelajari panduan Jev
Sambungkan sebagai lapisan tambahan
✅ BUKTI: Semua berjalan terpadu → LAPOR
 
✅ LANGKAH 7 — API ANYTHING (ALAT BANTU WEB)
 
HANYA jika TAHAP 6 selesai & ada ACC — BUKAN DIGUNAKAN SEBELUMNYA
 
Baca peta tahapan API Anything di dokumen
Jika diperlukan: siapkan file  .env  secara manual oleh Bos
Jalankan uji coba koneksi web
✅ BUKTI: API Anything membantu tanpa mengganti fungsi lain
AturanArtinya❌ Tidak boleh loncatSelesai satu langkah → lapor → ACC → baru lanjut❌ Tidak boleh paksaKalau gagal → berhenti → catat masalahnya → jangan paksa lanjut✅ Satu bukti per langkahSetiap langkah ada hasil nyata yang dilaporkan✅ Bos pegang kunciAPI Key hanya ditempel manual oleh Bos di file lokal saat dibutuhkan nanti✅ File di GitHub = panduan sajaBukan program yang berjalan otomatis — dibaca & diikuti manual
