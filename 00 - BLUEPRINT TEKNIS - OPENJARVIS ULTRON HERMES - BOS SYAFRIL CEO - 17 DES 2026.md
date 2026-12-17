# 00 - BLUEPRINT TEKNIS - OPENJARVIS ULTRON HERMES - BOS SYAFRIL CEO

- **ID:** DOLA-BLUEPRINT-WADAH-20261217-07
- **Tanggal:** 17 Des 2026
- **Status:** DIACC BOS untuk disusun — LOCK mengikuti alur Bos
- **Pengolah:** Dola Observer (0% ACC) · **Pemilik ACC:** Bos Syafril CEO
- **Hubungan:** turungan dari `DOKUMEN-WADAH-BARU-ULTRON-OPENJARVIS-HERMES-VERSI-001.md`; **melengkapi, bukan mengganti**
- **Free 0:** sumber terbuka/gratis, tanpa token di file, tanpa paket berbayar

---

## 1. Tujuan

Peta teknis wadah: otak dan memori di OpenJarvis, tampilan di Ultron, skill di Hermes/REA, penyimpanan di GitHub dan Obsidian. Blueprint ini menjawab "bagaimana bagian-bagian berdiri", bukan menyalin ulang prinsip dasar.

## 2. Peta Lapisan

| Lapisan | Komponen | Peran utama | Sumber dasar | Status nyata |
|---|---|---|---|---|
| Otak + Memori | OpenJarvis | Proses, ingatan episodik/pengetahuan/pembelajaran, pengelola konteks | Open source, local-first | BAHAN SIAP DIAUDIT — belum dipasang |
| Tampilan luar | Ultron / OpenUltron | HUD layar penuh, suara, interaksi visual | Open source, di atas fondasi OpenJarvis | BAHAN — belum aktif |
| Pustaka skill | Hermes / REA | Kemampuan tugas: riset, kode, dokumen, konten | Repo skill dibaca dan diaudit dulu | ANTREAN AUDIT |
| Mesin pemroses | Qwen, Gemini, DeepSeek, ChatGPT, Claude | Dipanggil sesuai tugas, tidak menguasai memori | Model sesuai ketersediaan free | ROLLING — diatur OpenJarvis |
| Penyimpanan luar | GitHub publik + Obsidian | Arsip, pintu web, sumber aturan | Repo `1-pintu-bos-syafril`, vault Bos | GH AKTIF publik; Obsidian tempat Bos |
| Pintu publik | GitHub Pages | Menampilkan halaman utama | branch `main` / root | AKTIF 200, isi pintu belum diganti |

## 3. Alur Kerja Wadah (Workflow)

1. **Baca penuh** aturan, berkas GH, Obsidian, dan masukan terbaru Bos.
2. **Pahami konteks** posisi, timing, dan arah Bos sebelum olah.
3. **Pilih alat/model** yang paling cocok dari yang sudah tersedia.
4. **Proses** di mesin yang dipilih; hasil tidak langsung dianggap final.
5. **Audit internal**: selaras aturan? valid? relevan sekarang? tidak menambah rahasia?
6. **Hasil dicatat** ke GH/Obsidian; bukti disimpan.
7. **Pelajaran** masuk memori pembelajaran; putaran berikutnya lebih baik.

## 4. Loop dan Rolling Model

- **Loop:** hasil belum selaras → kembali ke langkah baca/proses; ada ketidaksinkronan → cocokkan kembali ke perintah Bos.
- **Rolling dikendalikan OpenJarvis, bukan acak:**
  - Logika/struktur berat → Qwen
  - Multimodal/dokumen panjang → Gemini
  - Kode dan teknis → DeepSeek
  - Umum dan narasi → ChatGPT
  - Analisis panjang dan logika mendalam → Claude
- Tidak ada model yang menggantikan memori dan keputusan Bos.

## 5. Titik Integrasi (tidak menabrak yang sudah jalan)

- **GitHub:** baca penuh berkas; commit melalui jalur Bos atau konektor teraudit nanti.
- **Obsidian:** sumber aturan dan berkas inti; tidak ditimpa oleh wadah baru.
- **GitHub Pages:** pintu tampilan; isi utama menunggu keputusan tukar ke dashboard terbaru.
- **Konektor GH untuk agen:** ditunda sampai token disimpan aman dan diaudit; 1 ACC = 1 aksi.

## 6. Batas Keamanan (Free 0 / Haram ringkas)

- Tidak ada token, API key, password di file atau chat.
- Tidak menyentuh setting perangkat, tidak reset, tidak update paksa.
- Tidak ada paket berbayar; model berbayar ditunda.
- Skill luar wajib audit sebelum jalan; tidak ditelan mentah.
- File inti yang terkunci di Obsidian tidak diganti.

## 7. Tahapan Bangun (satu aksi satu ACC)

| Tahap | Isi | Bukti selesai |
|---|---|---|
| A | Berkas prinsip + blueprint + audit skill tersusun | Masuk GH, isi bersih |
| B | Repo publik terbaca penuh; daftar skill teraudit | Tabel audit terisi sebagian nyata |
| C | Keputusan pemasangan OpenJarvis di perangkat Bos | Keputusan Bos + catatan perangkat |
| D | Ultron sebagai tampilan di atas fondasi terpasang | Tampilan terbuka, tidak menggantikan otak |
| E | Satu output nyata wadah untuk kebutuhan PT | Hasil keluar, bukan sekadar sistem rapi |

## 8. Yang Belum Dikerjakan (jangan diklaim selesai)

- Instalasi OpenJarvis belum dilakukan.
- Ultron belum aktif.
- Konektor token GH belum terpasang.
- Skill Hermes/REA belum teraudit dan belum dipakai.
- Pintu Pages masih memakai `index.html` lama; perubahan menunggu ACC.

**Slogan:** 1 pintu dari web, arah Bos pegang, eksekusi mengalir.
**Mantra:** DILARANG MENGGANTI. DILARANG MENGHAPUS. HANYA MENUTUP CELAH MEMPERKOKOH.
