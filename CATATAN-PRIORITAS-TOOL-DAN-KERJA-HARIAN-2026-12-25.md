# CATATAN PRIORITAS TOOL + CARA KERJA HARIAN - BOS SYAFRIL - 25 Des 2026

## TABEL PRIORITAS TOOL - DARI AWAL SAMPAI AKHIR

| Urutan | Tool | Fungsinya Apa | Bantu Di Bagian Mana | Di Termux? | Status |
| --- | --- | --- | --- | --- | --- |
| 1 | HuggingFace Hub CLI | Download / upload model AI + dataset dari HuggingFace | Otak / Model AI - Fondasi | YA - Wajib pasang | BELUM PASANG |
| 2 | Obscura | Browser headless Rust, jalanin JS beneran, tanpa Chrome / Node. fetch, scrape, screenshot, PDF, MCP 38 tool | Riset + Ambil Data Web Umum / scraping | YA - Paling cocok di HP, ringan, ada binary ARM64 | BELUM PASANG |
| 3 | Google Workspace CLI | Kelola Gmail, Drive, Docs, Sheets, Calendar dari terminal | Kerja CEO Harian - Email + Drive + Sheet | YA - Sangat berguna | BELUM PASANG |
| 4 | OpenCLI - jackwener/opencli | Ubah website jadi CLI + AI nyetir Chrome yang sudah login via Browser Bridge + daemon localhost:19825 | Browser Yang Sudah Login - Akun Bos | SETENGAH - Adapter publik bisa, browser full butuh Chrome desktop + extension | Node.js SUDAH ADA v26.15.1, npm 12.2.3 - OpenCLI BELUM PASANG |
| 5 | CLI Anything Hub / HKUDS CLI Anything | Bikin / install CLI buat software GUI biar AI bisa nyetir via teks, bukan klik screenshot. Contoh: GIMP, Blender, LibreOffice, Obsidian | Nyetir Software Desktop | SETENGAH - Hub bisa install, tapi harness butuh aplikasi aslinya | BELUM PASANG |
| 6 | Chrome DevTools MCP | AI kontrol + debug Chrome asli: console, network, trace performa, Lighthouse, screenshot | Debug Website Di Laptop | TIDAK - Butuh Node LTS + Chrome desktop, berat di HP | SKIP DI TERMUX, SIMPAN BUAT LAPTOP |
| - | Academy Vitraga - academy.vitraga.com | BUKAN CLI, tempat belajar gratis: 5 track, 28 chapter, 113 lesson: MCP, Next.js + Supabase, Product Management | Belajar - Terutama track MCP | TIDAK DIPASANG - Dibuka di browser | BUKAN TOOL |

## CATATAN OPENCLI - YANG SUDAH DIKONFIRMASI 25 Des 2026
- OpenCLI yang dimaksud = jackwener/opencli, github.com/jackwener/OpenCLI
- Install: npm install -g @jackwener/opencli, butuh Node.js >= 20.18.1
- Bos sudah punya Node.js v26.15.1 + npm 12.2.3 di Termux, jadi syarat lolos
- Skill: opencli-browser (nyetir browser), opencli-adapter-author (bikin adapter baru), opencli-autofix (benerin adapter rusak), opencli-usage (daftar perintah)
- Contoh: opencli hackernews top --limit 5
- Keamanan: Jalan sebagai Bos di Chrome Bos. Coba dulu yang baca saja: top, list, extract. Jangan suruh posting / kirim DM sembarangan dulu
- Install hanya dari resmi: npm @jackwener/opencli + repo jackwener/OpenCLI. Hati-hati domain palsu mirip-mirip

## CATATAN REVERN v1.2 - SUDAH MASUK GITHUB 25 Des 2026
- File: 00 - FASILITAS - REVERN - LOKASI FOTO UNTUK AGEN - BAKU - BOS SYAFRIL CEO.md
- Bukti: 184 lines, 15.4 KB, commit syafrilstory-glitch
- Yang berubah dari v1.1: Harga WAJIB cek live revern.io/pricing, API jangan klaim plek, tambah tool baru (cek deepfake, metadata extractor, metadata remover), tambah protokol test 1 aksi Free, tambah posisi di rantai tool 2026
- File lama v1.1 sudah dihapus di GitHub, tinggal v1.2 saja
- Catatan: File v1.2 di GitHub belum tentu sudah ada di folder Termux HP. Samakan nanti pakai git pull, jangan upload dobel

## RANTAI KERJA LENGKAP
HF Hub (dapat model) -> Obscura (dapat data web) -> Google Workspace CLI (urus kerja) -> OpenCLI (urus akun login) -> Revern (verifikasi lokasi foto) -> Laporan masuk Obsidian / GitHub

## CARA KERJA HARIAN BOS - SOP 1 PINTU - TANPA SCREENSHOT

### PAGI - CEK + ARAH - 10 MENIT
1. Buka Termux, cd ~/1-pintu-bos-syafril, git pull, git status --short
2. Cek Gmail + Calendar pakai Google Workspace CLI - apa yang masuk semalam, apa agenda hari ini
3. Tulis 1 kalimat di INBOX: Hari ini GAS apa saja, urutan 1-2-3
4. ACC Bos dulu, baru agen jalan. Diam bukan ACC

### SIANG - EKSEKUSI - 1 GAS = 1 AKSI
1. 1 GAS = 1 perintah, 1 hasil, 1 file. Jangan 5 aksi sekaligus
2. Kalau butuh data web umum: pakai Obscura (fetch / scrape)
3. Kalau butuh foto lokasi: pakai Revern, 1 foto saja, 1 aksi Free dulu
4. Kalau butuh email / Drive / Sheet: pakai Google Workspace CLI
5. Setiap hasil: 1 Blok = 1 File, 1 klik copy, plek Obsidian
6. Setiap hasil: screenshot SUKSES sebagai bukti. Tanpa screenshot, bukan SUKSES - KECUALI sudah dicatat di file CATATAN seperti ini, maka file catatan itu jadi bukti

### SORE - RAPIIKAN + SIMPAN
1. Cek duplikat: nama sama, isi beda, versi lama vs baru. Yang lama masuk cadangan-duplikat, jangan hapus langsung
2. Cek git status. Add HANYA file yang memang mau di-push. JANGAN git add . kalau ada folder cadangan / audit / backup
3. Commit 1 kalimat jelas: GAS apa + apa yang berubah
4. Push. Kalau ditolak, JANGAN push --force. Pakai git pull --rebase origin main dulu, baru push lagi

### MALAM - TUTUP + CATAT
1. Buat / update file CATATAN-GAS-...-...md seperti file ini
2. Isi: apa yang sudah BERES, apa yang BELUM, apa PLAN NEXT
3. Commit + push catatan itu juga, biar tidak hilang kalau HP kenapa-napa
4. Cek git log --oneline -2, pastikan HEAD = origin/main, sama plek HP + GitHub
5. TIDUR. Jangan GAS baru jam 2 pagi kalau sudah capek. Besok lanjut GAS 5

## PLAN NEXT - SETELAH CATATAN INI
- GAS 5 - Buat .gitignore: cadangan-duplikat-2026-12-25/ + audit-bos-out/ + *-BACKUP-*/ biar tidak ke-push
- GAS 6 - Pasang prioritas 1: HuggingFace Hub CLI + test hf download 1 model kecil
- GAS 7 - Pasang prioritas 2: Obscura + test obscura fetch 1 web
- GAS 8 - Pasang prioritas 3: Google Workspace CLI + test baca Gmail / Drive 1x
- GAS 9 - OpenCLI di LAPTOP: pasang OpenCLIApp + Browser Bridge + test opencli hackernews top
- GAS 10 - Test Revern v1.2: 1 foto public, 1 Wide search Free, screenshot hasil, isi BAB 14

## ATURAN BAKU YANG TETAP BERLAKU
- 1 ACC = 1 Aksi - Diam bukan ACC - Auto Eksternal HARAM tanpa ACC
- 1 File = 1 Topik - Jangan campur file - Jangan campur wajah
- Jangan tebak Name - Jangan karang data - Kalau belum ada, tulis [DATA BELUM TERSEDIA]
- Obsidian = Truth - GitHub = Tempat Kumpul + Showcase - Web / Index = Pintu Tampil Terakhir
- JANGAN PERNAH git push --force
