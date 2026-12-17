# 00 - SPESIFIKASI B1 - BOTROOM INTERNAL - OPENJARVIS ULTRON HERMES - BOS SYAFRIL CEO

- **ID:** DOLA-B1-BOTROOM-20261218-01
- **Tanggal:** 18 Des 2026
- **ACC:** Bos Syafril CEO untuk spesifikasi B1; Dola tetap observer 0% ACC
- **Status:** SPESIFIKASI B1 ACC — bukan instalasi, bukan aktivasi agent, bukan bot publik
- **Tujuan:** ruang kerja internal satu tugas pada satu waktu, memisahkan memori OpenJarvis, tampilan Ultron, dan pustaka skill Hermes yang sudah/akan diaudit
- **Free 0:** tanpa paket berbayar, tanpa token/API/password di berkas, tanpa model berat dipaksakan ke HP

---

## 1. Arti B1

**B1 Botroom Internal** adalah ruang kerja tertutup untuk Bos, bukan bot publik dan bukan komunitas. Tujuannya membuktikan satu alur sederhana dari permintaan menjadi output bernilai, sebelum avatar, suara, atau halaman komunitas dibuat.

| Istilah | Arti di B1 | Bukan |
|---|---|---|
| Botroom | Folder dan alur kerja internal yang rapi | Bot otomatis yang langsung menyambar tugas |
| OpenJarvis | Memori, keputusan, konteks, pelajaran | Model besar yang dipasang sekarang |
| Ultron | Tampilan fokus/desktop nanti | Avatar berbicara di tahap ini |
| Hermes | Daftar skill yang harus lolos audit | Semua skill langsung aktif |
| Output | Draf, tabel, naskah, atau hasil uji yang bisa diperiksa Bos | Publikasi otomatis ke media |

**Pemakaian tahap ini:** spesifikasi teks + struktur berkas + alur manual. Belum ada kewajiban instalasi Python, Node, model GPU, voice agent, atau API eksternal.

## 2. Pemisahan Sistem

### 2.1 Mode Fokus Ultron–OpenJarvis (B1 ini)

- Memori dan aturan berada di kelompok OpenJarvis.
- Tampilan nanti dibangun di atas fondasi ini sebagai Ultron.
- Fokus pada satu tugas kerja Bos, bukan kumpulan banyak ruangan.
- Berkas diberi penanda `FOKUS`.

### 2.2 Mode Kumpul AGEN OS (TUNDA)

- AGEN OS adalah dashboard lanjutan dengan banyak kartu/ruangan.
- B1 tidak membangun AGEN OS.
- AGEN OS hanya boleh membuka ruang fokus, bukan mencampur kode dan memori inti.
- Berkas AGEN OS diberi penanda `KUMPUL` saat tahap lanjutan.

### 2.3 Larangan Pencampuran

1. Jangan menaruh logikaan agent, tampilan HUD, dan dashboard komunitas dalam satu berkas campur aduk.
2. Jangan menjadikan folder B1 sebagai tempat penyimpanan kunci, akun, atau pembayaran.
3. Jangan mengaktifkan skill Hermes hanya karena ada di pustaka; audit tiga saringan berlaku.
4. Jangan mengganti keputusan Bos; model/tools hanya membantu, Bukti tetap milik Bos.

## 3. Peta Komponen B1

| Lapisan | Komponen | Fungsi B1 | Alat yang dipakai sekarang | Status |
|---|---|---|---|---|
| Pintu masuk | `00-inbox` | Menerima permintaan, ide, atau hasil salin dari playground | Catatan teks/markdown | Siapa disusun |
| Memori | `01-memory` | Profil, keputusan terkunci, pelajaran gagal, konteks tugas | Berkas teks/Obsidian/GH | Fondasi |
| Antrean tugas | `02-tasks` | Satu tugas aktif; sisanya menunggu | Tabel markdown | Siapa disusun |
| Pemilih skill | `03-skills` | Mencocokkan tugas dengan skill berstatus PAKAI | Audit File 2 / Hermes | Belum ada skill PAKAI eksternal |
| Pekerja | OpenJarvis rolling engine | Memproses teks, merangkum, menyusun draf; model dipilih sesuai tugas | Manual + mesin gratis seperlunya; tanpa kunci di berkas | TUNDA instalasi berat |
| Hasil kerja | `05-outputs` | Draf yang siap dibaca Bos sebelum publik | Markdown/HTML sederhana | Siapa disusun |
| Bukti | `06-evidence` | Tanggal, versi, screenshot, log, hasil uji | Berkas bukti dan commit GH | Wajib |
| Catatan jalan | `07-logs` | Status SELESAI/GAGAL/TUNDA dan pelajaran satu baris | Log markdown | Wajib |
| Tampilan | Ultron HUD | Antarmuka fokus setelah fondasi memori jalan | HTML/CSS/terminal nanti | TUNDA B1 |
| Publik nanti | Pages/YouTube/Threads | Distribusi N-01 setelah output terbukti | Sesuai keputusan Bos | TUNDA sebelum output |

## 4. Struktur Folder Usulan

Saat sistem fisik dipasang nanti, struktur ini dipakai terpisah dari folder AGEN OS:

```text
ultron-openjarvis/
  00-inbox/
    masuk.md
  01-memory/
    profile-bos.md
    decisions-lock.md
    lessons-failed.md
    current-context.md
  02-tasks/
    queue.md
    active-one-task.md
    done.md
  03-skills/
    audit-index.md
    selected-skill.md
    hold-audit.md
  04-working/
  05-outputs/
  06-evidence/
  07-logs/
    run-log.md
  99-rahasia-jangan-isi/
```

Catatan:

- Folder `99-rahasia-jangan-isi` hanya penanda larangan; tidak boleh diisi token, password, atau kunci.
- Rahasia nyata disimpan di tempat aman terpisah yang tidak diunggah ke GitHub publik.
- Nama folder dapat disesuaikan Bos sebelum pemasangan; prinsip pemisahan tetap.

## 5. Alur Satu Tugas B1

```text
Permintaan masuk
  -> cek antrean
  -> pilih SATU tugas aktif
  -> baca memori dan aturan
  -> pilih satu skill PAKAI bila ada
  -> jika belum ada skill: kerjakan manual / playground gratis seperlunya
  -> bukti hasil dibawa pulang ke working/output
  -> Bos baca dan ACC/TOLAK/REVISI
  -> output dipublikasi hanya setelah ACC
  -> gagal dicatat sebagai satu baris pelajaran
```

### Aturan alur

1. **Satu aktif:** hanya satu task ID yang berjalan pada satu waktu.
2. **Satu skill:** jika butuh skill, pilih satu yang statusnya PAKAI; sisanya tetap arsip/TUNDA.
3. **Tanpa kunci:** mesin gratis boleh dipakai seperlunya, tetapi hasil disalin ke berkas lokal; token tidak pernah masuk repo.
4. **Bukti bukan klaim:** hasil model dianggap draf; screenshot, tanggal, versi alat, dan hasil Bos adalah bukti.
5. **Human fallback:** jika output salah, berbahaya, atau tidak yakin, tugas berhenti ke kondisi TUNDA dan menunggu Bos.
6. **Tidak auto-publish:** B1 tidak memposting ke YouTube, Threads, atau komunitas tanpa ACC.

## 6. Isi Minimum Setiap Memori

### 6.1 `profile-bos.md`

- Identitas kerja: ONE PERSON PT.
- Slogan: SAYA ADALAH SOLUSI MEREKA.
- Bahasa utama, kecepatan kerja, dan aturan anti-AI-look bila berhubungan visual.
- Tujuan utama B1: membuktikan alur internal, bukan membangun citra palsu.

### 6.2 `decisions-lock.md`

Contoh kolom:

| Tanggal | Keputusan | Status | Dasar | Bukti |
|---|---|---|---|---|
| 18 Des 2026 | N-01 Free AI Workflow for One-Person Operators | LOCK | ACC Bos | File 4 bagian 10.7 |
| 18 Des 2026 | Threads sebagai saluran pendukung | ACC | File 4 bagian 10.8 | Tabel row 8 |
| 18 Des 2026 | B0 audit pola botroom | ACC | File 4 bagian 10.9.1 | Tabel 8 referensi |

### 6.3 `lessons-failed.md`

Setiap kegagalan cukup dicatat tiga bagian:

- Yang gagal:
- Satu sebab singkat:
- Perbaikan berikutnya:

Jangan menambal kegagalan dengan klaim "sudah berhasil" tanpa bukti.

### 6.4 `queue.md`

Kolom:

| Task ID | Permintaan | Masukan | Skill | Output target | Status | Next step | Owner | Bukti |
|---|---|---|---|---|---|---|---|---|

Aturan: antrean kosong boleh ditandai TUNDA AUDIT; tidak dibuat palsu.

## 7. Pilihan Skill pada B1

| Sumber | Keputusan B1 | Alasan |
|---|---|---|
| Markdown/file manual | Boleh menjadi alat dasar | Tanpa biaya, mudah diaudit, sesuai output File 4 |
| OpenCode | TUNDA AUDIT | Belum lolos audit File 2; jangan dipasang hanya karena referensi |
| Claude Code | TUNDA / TOLAK untuk tahap Free 0 | Berbayar atau akun terkendala; tanpa kunci di berkas |
| Playground gratis luar | Boleh dipakai seperlunya, hasil dibawa pulang | Rumah sistem tetap berkas lokal/GH, bukan situs luar |
| Voice avatar/lip-sync | TUNDA ke B2/R1–R5 | Butuh persetujuan, lisensi, GPU, dan aturan visual anti-AI-look |
| Bot auto-post Threads | TUNDA | Menunggu bukti N1–N3 dan audit API/kebijakan |

Keputusan ini menyambung File 2 (`00 - AUDIT SKILL - HERMES DAN REA`) dan tidak menggantikannya.

## 8. Tugas Contoh Pertama B1

**Task ID:** `T-B1-001`

- **Masukan:** ACC B1 + tabel B0 di File 4 bagian 10.9.1.
- **Tujuan:** menghasilkan spesifikasi B1 ini dan memperbarui status row B1 di File 4.
- **Skill:** penyusunan berkas manual; tidak ada skill eksternal yang diaktifkan.
- **Output target:**
  1. Spesifikasi B1.
  2. Satu baris status B1 di File 4.
  3. Daftar gerbang menuju B2.
- **Bukti:** nama berkas, ukuran/baris, pesan commit setelah Bos commit manual, dan tidak adanya token/key di isi.
- **Status awal:** JALAN.
- **Kriteria selesai:** berkas terbaca, File 4 menunjuk ke spesifikasi ini, dan tidak ada isi rahasia.

## 9. Template Log Jalan

| Tanggal | Task ID | Masukan | Skill/alat | Output | Bukti | Status | Pelajaran/next step |
|---|---|---|---|---|---|---|---|
| 18 Des 2026 | T-B1-001 | ACC B1 + B0 | Manual markdown | Spesifikasi B1 | Berkas lokal sebelum commit Bos | SELESAI setelah File 4 diperbarui | Tunggu ACC B2 atau pilih Video 1 |

Status resmi:

- **SELESAI:** output dan bukti ada; Bos boleh lanjut.
- **JALAN:** sedang dikerjakan; belum diklaim selesai.
- **TUNDA:** butuh audit, perangkat, biaya, atau ACC; ditulis next step.
- **GAGAL:** jalan terhenti; satu sebab dan perbaikan dicatat.

## 10. Keamanan dan Free 0

1. Tidak ada API key, token, cookie, password, OTP, atau nomor rekening di GitHub, chat, atau gambar kerja.
2. Tidak ada paket berbayar yang dipasang karena saran alat.
3. Tidak mengubah setting sistem, reset aplikasi, atau memperbarui paksa perangkat.
4. Model berat tidak dipaksakan ke HP ber-RAM rendah; PC2 diaudit dulu bila memakai GPU.
5. Data orang lain hanya dipakai dengan izin atau sumber berlisensi jelas.
6. Konten AI realistis diberi label bila platform mewajibkan.
7. Setiap aksi publik menunggu 1 ACC Bos.

## 11. Gerbang Keluar dari B1 ke B2

B2 (profil AI/fallback manusia) hanya dibuka jika semua gerbang berikut terpenuhi:

| Gerbang | Bukti yang diminta |
|---|---|
| G-B1-1 | Minimal tiga putaran tugas manual tercatat di `run-log` |
| G-B1-2 | Minimal dua output benar-benar berguna untuk N-01 atau sistem Bos |
| G-B1-3 | Satu kegagalan pernah dicatat dan diperbaiki |
| G-B1-4 | Memori profil, keputusan lock, dan pelajaran memiliki isi nyata, bukan sel kosong |
| G-B1-5 | Aturan wajah/suara Bos dari Bagian 11 File 4 siap dipakai |
| G-B1-6 | Tidak ada kebutuhan berlangganan berbayar untuk uji minimum |
| G-B1-7 | Bos memilih rute visual R1, R2, atau R3 dan memberi ACC |

B3 (pilot privat) menunggu B2 dan bukti permintaan nyata; B4 publik ringan menunggu B3; B5 komunitas/produk berbayar menunggu bukti kebutuhan berulang.

## 12. Definition of Done Spesifikasi B1

Spesifikasi ini selesai pada tingkat dokumen bila:

- [x] Struktur lapisan memisahkan OpenJarvis, Ultron, dan Hermes.
- [x] Alur satu tugas jelas dari masuk ke output.
- [x] Skill yang belum aman ditandai TUNDA, bukan diklaim aktif.
- [x] Folder dan template log siap dipakai pada salinan lokal; pemasangan ke perangkat Bos menunggu ACC.
- [x] Tidak ada instruksi menyimpan rahasia.
- [x] File 4 menunjuk status B1 sebagai spesifikasi ACC, bukan instalasi.
- [x] Gerbang B2 terukur dan tidak mengandalkan janji penghasilan.

## 13. Hubungan Berkas

- Induk tujuan: `00 - PETA GOAL ONE PERSON PT - KERANGKA BOS - 17 DES 2026.md` bagian 10.9.
- Audit alat: `00 - AUDIT SKILL - HERMES DAN REA - BOS SYAFRIL CEO - 17 DES 2026.md`.
- Arsitektur lapisan: `00 - BLUEPRINT TEKNIS - OPENJARVIS ULTRON HERMES - BOS SYAFRIL CEO - 17 DES 2026.md`.
- Audit pola referensi: `00 - AUDIT REFERENSI VISUAL CLONE - YOUTUBE BENANG MERAH - BOS SYAFRIL CEO - 18 DES 2026.md`.
- Aturan visual anti-AI-look: File 4 bagian 11.

## 14. Kerangka Folder Template (ACC Bos 18 Des 2026)

Kerangka lokal `b1-kerangka-botroom-openjarvis/` dibuat tanpa instalasi paket:

| Folder | Berkas template utama |
|---|---|
| `00-inbox` | `masuk.md` |
| `01-memory` | `profile-bos.md`, `decisions-lock.md`, `lessons-failed.md`, `current-context.md` |
| `02-tasks` | `queue.md`, `active-one-task.md`, `done.md` |
| `03-skills` | `audit-index.md`, `selected-skill.md`, `hold-audit.md` |
| `04-working` | `README.md` draf kerja |
| `05-outputs` | `README.md` daftar output siap baca |
| `06-evidence` | `README.md` daftar bukti |
| `07-logs` | `run-log.md` |
| `99-rahasia-jangan-isi` | `JANGAN-ISI-RAHASIA.md` |

Status: template siap disalin ke Obsidian/folder lokal Bos; belum menjadi instalasi agent di PC2/HP, dan belum di-push ke GitHub oleh Dola.

**Mantra:** sistem dibuktikan lewat tugas nyata; ruang internal dulu, publik menyusul; Bos memegang ACC; hasil dibawa pulang.
