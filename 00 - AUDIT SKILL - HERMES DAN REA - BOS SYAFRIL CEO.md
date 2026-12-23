# 00 - AUDIT SKILL - HERMES DAN REA - BOS SYAFRIL CEO

- **ID:** DOLA-AUDIT-SKILL-20261217-08
- **Versi:** v1.1 FINAL BERES - PERBAIKI ARSIP JADI PAKAI + UPGRADE SLOGAN PLAN - 24 Des 2026
- **Tanggal:** 17 Des 2026 - Perbaiki 24 Des 2026
- **Status:** DIACC BOS untuk disusun — LOCK mengikuti alur Bos - Perbaikan v1.1 DIACC Bos 24 Des 2026
- **Pengolah:** Dola Observer (0% ACC) · **Pemilik ACC:** Bos Syafril CEO
- **Tujuan:** setiap skill dari Hermes, REA, atau sumber lain diperiksa dulu sebelum dipakai; tidak ditelan mentah
- **ACC:** 1 ACC = 1 Plan Pekerjaan Selesai - Diam bukan ACC - Auto Eksternal HARAM tanpa ACC - Otomatisasi hanya tersedia, bukan otomatis berjalan, TIDAK BOLEH add / commit / push otomatis tanpa ACC Bos
- **Sinkron:** Plan Otomatisasi Langkah v1.0 LOCK AKTIF - Dalam 1 Plan, Bridge boleh jalan langkah-langkah tanpa minta ACC per aksi kecil, selama dalam lingkup disepakati - Jika ubah arah / isi / kendala, STOP, lapor Bos, tunggu ACC baru
- **Sinkron Versi:** CLI-ANYTHING v1.5 PAKAI + FIND-SKILLS v1.3 PAKAI + AUTO SETUP v1.3 PAKAI + SCULTA v1.1 PAKAI + RANGKUMAN v1.1 + HIBRID v1.1 + Plan v1.0

---

## 1. Aturan Audit Wajib

Sebuah skill boleh dipakai hanya jika menjawab YA untuk tiga saringan:

1. **Selaras** dengan prinsip, hukum, dan tujuan one-person PT?
2. **Valid** sumbernya jelas dan tidak meminta rahasia?
3. **Relevan sekarang** dengan output yang sedang dibutuhkan?

Jika satu gagal: status **ARSIP** atau **TOLAK**, lengkap dengan satu alasan. Tidak ada skill yang otomatis jalan karena terkenal.

## 2. Kolom Isi Tabel

| Kolom | Arti |
|---|---|
| No | Urut pemeriksaan |
| Skill / sumber | Nama dan asalnya |
| Fungsi yang diklaim | Kegunaan menurut sumber |
| Selaras? | Ya / Perlu ubah / Tidak |
| Status | PAKAI / ARSIP / TUNDA AUDIT / TOLAK |
| Alasan singkat | Dasar keputusan |
| Bukti sumber | Tautan atau berkas GH tempat ditemukan |

## 3. Daftar Permulaan (isi final menunggu pemeriksaan nyata)

| No | Skill / sumber | Fungsi yang diklaim | Selaras? | Status | Alasan singkat | Bukti sumber |
|---|---|---|---|---|---|---|
| 1 | Skill riset Hermes (contoh: arxiv/research) | Mengumpulkan sumber dan menyusun laporan | Perlu cek | TUNDA AUDIT | Belum dibaca penuh perilakunya | Sumber Hermes, menuju audit |
| 2 | Skill browser/automation Hermes | Membuka halaman dan mengambil data | Perlu cek | TUNDA AUDIT | Cek batas keamanan dan izin | Sumber Hermes |
| 3 | Skill pengelolaan file Hermes | Baca-tulis berkas lokal | Perlu cek | TUNDA AUDIT | Pastikan tidak menyentuh berkas terkunci | Sumber Hermes |
| 4 | REA (jika masuk) | Asisten/kemampuan tambahan | Belum dinilai | TUNDA AUDIT | Data sumber belum masuk | Menunggu Bos arahkan |
| 5 | `00 - SKILL - CLI-ANYTHING` di GH v1.5 | Mengubah software menjadi agen | Ya | PAKAI | Sudah ACC Bos, sudah audit, sudah sinkron Plan v1.0, sudah LOCK FINAL v1.5 | Repo `1-pintu-bos-syafril` - GH 24 Des 2026 |
| 6 | `00 - SKILL - FIND-SKILLS` di GH v1.3 | Mencari skill yang dibutuhkan | Ya | PAKAI | Sudah ACC Bos, sudah audit, sudah sinkron Plan v1.0, sudah LOCK FINAL v1.3 | Repo `1-pintu-bos-syafril` - GH 24 Des 2026 |
| 7 | `00 - SKILL - AUTO SETUP` di GH v1.3 | Setup agen eksekusi | Ya | PAKAI | Sudah ACC Bos, sudah audit, sudah sinkron Plan v1.0, sudah LOCK FINAL v1.3 | Repo `1-pintu-bos-syafril` - GH 24 Des 2026 |
| 8 | `00 - FASILITAS - SCULTA` di GH v1.1 | 3D modeling headless untuk agen | Ya | PAKAI | Sudah ACC Bos, sudah audit, sudah sinkron Plan v1.0, sudah LOCK FINAL v1.1 | Repo `1-pintu-bos-syafril` - GH 24 Des 2026 |
| 9 | `skill-daily-brief.json` | Ringkasan harian | Perlu cek | ARSIP SEMENTARA | Cek output dan sumber data | Repo `1-pintu-bos-syafril` |
| 10 | `skill-competitor-watch.json` | Pantau kompetitor | Perlu cek | ARSIP SEMENTARA | Berguna nanti saat produk jalan | Repo `1-pintu-bos-syafril` |
| 11 | `skill-keyword-research.json` | Riset kata/topik | Perlu cek | ARSIP SEMENTARA | Relevan untuk konten pemasaran | Repo `1-pintu-bos-syafril` |
| 12 | `skill-video-to-content.json` | Ubah video menjadi konten | Perlu cek | ARSIP SEMENTARA | Cocok jika output video/konten jalan | Repo `1-pintu-bos-syafril` |

## 4. Aturan Keputusan

- **PAKAI:** selaras, valid, relevan, dan tidak meminta rahasia; dicatat dengan versi dan sumber.
- **ARSIP:** bagus tapi belum saatnya; tetap tersimpan, tidak dihapus.
- **TUNDA AUDIT:** belum dibaca penuh; jangan diklaim layak.
- **TOLAK:** melanggar hukum, meminta data sensitif, atau melawan arah tujuan; satu baris alasan ditulis.

## 5. Larangan

- Menggunakan skill yang minta token/API key untuk ditempel.
- Menjalankan skill sebelum tiga saringan.
- Menghapus berkas skill lama tanpa keputusan Bos.
- Menyebut sebuah skill "aktif" hanya karena ada di daftar.
- Add / commit / push otomatis tanpa ACC Bos. HARAM.
- Telan mentah-mentah skill luar tanpa audit. HARAM.

## 6. Langkah Berikut

1. Bos tunjukkan sumber skill yang ingin didahulukan.
2. Dola baca sumber, isi kolom keputusan secara jujur.
3. Yang PAKAI diarahkan ke tugas output; sisanya tetap arsip atau audit.
4. Dalam 1 Plan, Bridge boleh jalan langkah-langkah tanpa minta ACC per aksi kecil, selama dalam lingkup disepakati. Jika ubah arah, STOP, lapor, tunggu ACC baru.

## 7. VERSI - RIWAYAT

- v1.0 - 17 Des 2026 - File awal Audit, Bos. Basis rangkuman Dola 17 Des 2026, Bos. DIACC Bos untuk disusun, Bos.
- v1.1 FINAL BERES - PERBAIKI ARSIP JADI PAKAI + UPGRADE SLOGAN PLAN - 24 Des 2026 - LOCK FINAL - File ini, Bos. Perbaikan: CLI-ANYTHING v1.5 + FIND-SKILLS v1.3 + AUTO SETUP v1.3 + SCULTA v1.1 dari ARSIP SEMENTARA jadi PAKAI, karena sudah ACC Bos + sudah audit + sudah LOCK FINAL 24 Des 2026, Bos. Tambah ACC 1 ACC = 1 Plan Pekerjaan Selesai + Sinkron Plan v1.0 + Larang add / commit / push otomatis, Bos. Ganti Isi, Bukan New File, Bos. Lengkap + seragam + bersih, Bos. Jangan upgrade lagi kecuali ada yang benar-benar bagus / Optimal / canggih / progres meningkat, dan sudah ACC Bos. Naik versi hanya via ACC, Bos

**Mantra:** yang bagus dipakai, yang belum dibaca ditunda, yang melanggar ditolak — semua atas ACC Bos.
