00 - SOP AMAN GITHUB WRITE API - TOKEN TERBATAS DAN VERIFIKASI NYATA - BOS SYAFRIL CEO
ID: DOLA-SOP-GH-WRITE-API-20261218-01
Tanggal: 18 Des 2026
Status: VERSI LENGKAP PENGGANTI — menggantikan versi ringkas 2.601 bytes yang sudah ter-commit; token belum dibuat dan belum dipakai
Repo: syafrilstory-glitch/1-pintu-bos-syafril
Branch: main
Commit pengganti: EDIT - lengkapi sop aman github write api sesuai pilihan B - 18 Des 2026
Blob lama yang diganti: 1a1abf443f77ac134f683cb81a1905409e262e30
Pemilik ACC: Bos Syafril CEO
Pengolah draf: Dola Observer, 0% ACC
1. Tujuan
SOP ini mengatur cara aman bila sistem mulai menulis file ke GitHub lewat API, bukan hanya menyiapkan draf di chat.

Tujuan utama:

Menjaga akun dan repo tetap terkendali oleh Bos.
Membatasi kredensial hanya pada repo dan permission yang benar-benar diperlukan.
Memastikan 1 ACC = 1 aksi tulis.
Menghindari token, password, OTP, cookie, dan data sensitif masuk ke file publik.
Membuktikan hasil secara nyata melalui path file, ukuran blob, SHA blob, commit SHA, dan URL raw.
SOP ini bukan perintah langsung untuk memakai token. Token baru dibuat dan dipakai setelah Bos memberikan ACC terpisah.

2. Pihak dan Tugas
Pihak	Boleh melakukan	Tidak boleh melakukan
Bos Syafril CEO	Memegang akun, membuat/menghapus token, memberi ACC, memutuskan aksi tulis	Tidak menaruh token di file publik
Dola	Menyiapkan isi file, memeriksa rahasia, menyusun draf request, memverifikasi hasil API	Menulis GH tanpa ACC, menyimpan token, mengambil keputusan aksi
Bridge/Executor	Menjalankan satu aksi yang sudah ACC memakai kredensial aman	Membuat rencana baru, menambah file lain, menghapus file, atau mengubah scope sendiri
OpenJarvis	Menyimpan riwayat keputusan dan pelajaran	Tidak menulis token ke repo
JEV	Menyaring kelayakan dan keselarasan sebelum eksekusi	Bukan pemilik ACC, bukan penulis GH
Hermes Agent	Menjadi sumber pola audit bila dipelajari	Belum aktif menulis repo ini
3. Prinsip Keamanan
Token GitHub diperlakukan seperti password.
Token tidak pernah ditulis ke file .md, .html, .json, .env, chat, screenshot, atau commit publik.
Token hanya disimpan di environment variable, credential manager, atau penyimpanan aman milik Bos.
Gunakan fine-grained token, bukan token klasik penuh, bila memungkinkan.
Batasi token ke repo 1-pintu-bos-syafril saja.
Permission minimum: Contents: Read and write.
Jangan berikan admin, workflow, delete, packages, atau permission repo lain pada token tahap awal.
Beri masa berlaku pendek, misalnya 7–30 hari, lalu perbarui/cabut bila selesai.
Satu aksi tulis adalah satu ACC.
Hasil laporan hanya berisi data tidak sensitif.
Tanda data yang dilarang masuk repo
Token GitHub: contoh awalan ghp_, github_pat_, gho_, ghu_, ghs_, ghr_
API key Gemini, Groq, OpenRouter, atau layanan lain
Password, kata sandi aplikasi, recovery code
OTP/kode 2FA
Cookie, session, refresh token
Nomor rekening, kunci pribadi, dan data pembayaran
4. Permission Token yang Disarankan
Token yang diizinkan untuk tahap pertama
Pengaturan	Nilai aman
Tipe	Fine-grained personal access token
Resource owner	Akun Bos
Repository access	Only selected repository
Selected repository	1-pintu-bos-syafril
Repository permission	Contents: Read and write
Expiration	Pendek, misalnya 7–30 hari
Workflows	Tidak diperlukan
Admin	Tidak diperbolehkan
Delete policy	Jangan diaktifkan sebelum SOP hapus terpisah
Yang belum dipakai
Token klasik dengan scope repo penuh.
Token yang membuka semua repo.
Token dengan permission admin, billing, packages, environment, atau workflows.
Token tanpa masa kedaluwarsa untuk tahap awal.
5. Jenis Aksi
5.1 Aksi yang boleh di bawah SOP ini
Kode aksi	Arti	Syarat
READ_PUBLIC_CHECK	Baca repo publik tanpa token	Selalu boleh untuk verifikasi
DRY_VALIDATE	Cek nama, isi, duplikat, dan pola rahasia tanpa menulis	Tanpa token, tidak mengubah GH
GH_CREATE_FILE	Buat file baru di main	ACC eksplisit, path belum ada, isi aman
GH_UPDATE_FILE	Ubah file yang sudah ada	ACC eksplisit, path lama, sha blob lama diambil lebih dulu
GH_VERIFY_RESULT	Cek commit, tree, blob, dan raw file	Boleh setelah aksi tulis
5.2 Aksi yang butuh SOP dan ACC terpisah
Aksi	Alasan
Hapus file	Dapat menghilangkan bukti; harus tercatat terpisah
Rename/pindah file	Mengubah struktur dan bisa membuat tautan lama mati
Ubah branch selain main	Butuh alur review/PR tersendiri
Ubah Pages, HTML publik, atau pengaturan repo	Berdampak pada pintu publik
Push banyak file sekaligus	Sulit diverifikasi dan mudah keluar dari 1 ACC
Install dependency atau menjalankan skrip eksternal	Berbeda dari tulis file markdown
Otomatis terjadwal tanpa pengawasan	Butuh SOP cron dan audit terpisah
6. Alur Tulisan File Baru
Langkah 1 — ACC Bos
Perintah boleh berbentuk:

ACC GH API CREATE FILE
Judul: <judul file>
Path: <folder/nama-file.md>
Overwrite: tidak
Sumber isi: <draf lokal yang sudah disetujui>
Langkah 2 — Validasi Dola sebelum menulis
Sebelum request API, Dola memeriksa:

Path file benar dan tidak ada duplikat kecuali Bos explicitly mengizinkan update.
Nama file mengikuti konvensi repo dan tidak memuat label mentah seperti Name, Isi file, atau Name Commit Change.
Isi tidak memuat token, password, OTP, cookie, atau kunci.
Ukuran aman untuk Contents API; file markdown kecil diutamakan.
Subject commit dan body extended description sudah terpisah.
Target branch adalah main.
Tipe file adalah markdown/teks yang sesuai repo.
Langkah 3 — Baca isi dan ubah ke Base64
Konten dikirim sebagai content dalam Base64. Isi tetap markdown asli; Base64 hanya format transport API, bukan isi file di GitHub.

Langkah 4 — Request Create
Endpoint:

PUT https://api.github.com/repos/syafrilstory-glitch/1-pintu-bos-syafril/contents/<path-file>
Bentuk request aman dengan token dari environment:

{
  "message": "NEW FILE - <judul pendek>\n\nExtended description: <penjelasan singkat>",
  "content": "<base64 isi file>",
  "branch": "main"
}
Catatan:

Baris pertama message adalah subject commit.
Setelah baris kosong, bagian berikut adalah body/extended description.
Token dikirim pada header Authorization, bukan di JSON body.
Langkah 5 — Verifikasi nyata
Setelah API mengembalikan respons, verifikasi:

Commit SHA tersedia.
Path muncul di recursive tree.
size blob cocok dengan ukuran file lokal.
Raw file dapat dibuka.
Awal dan akhir isi file cocok dengan draf.
Commit terbaru memuat subject dan body yang benar.
HTML URL file dapat dibuka Bos.
Langkah 6 — Laporan aman ke Bos
Laporan hanya memuat:

Aksi yang dijalankan
Path file
Commit SHA
Blob SHA
Ukuran file
URL HTML dan raw
Status verifikasi
Error bila ada
Laporan tidak memuat token atau kredensial.

7. Alur Update File Lama
Bos memberi ACC khusus update, bukan create.
Dola membaca isi lama melalui Contents API atau raw file.
Dola mengambil sha blob lama.
Dola menyiapkan isi baru dan membandingkan perubahan.
Request PUT ke path yang sama dengan menambahkan:
{
  "message": "EDIT - <judul perubahan>",
  "content": "<base64 isi baru>",
  "sha": "<sha blob lama>",
  "branch": "main"
}
Bila respons 409 conflict, jangan mengulang asal-asalan; ambil sha terbaru, cek apakah ada commit baru, lalu lapor ke Bos.
Verifikasi ukuran, blob SHA, commit SHA, dan raw file setelah update.
8. Format Commit
Subject commit
Gaya singkat:

NEW FILE - audit sumber hermes dan hf - 18 Des 2026
EDIT - perbarui tabel izin token gh write - 18 Des 2026
Body / extended description
Diletakkan setelah baris kosong di pesan commit:

Tujuan file: indeks audit sumber dan batas lisensi.
Lingkup: hanya catatan tautan dan keputusan audit.
Bukan: bobot model, token, atau instalasi otomatis.
Aturan:

Nama file boleh panjang dan deskriptif.
Subject commit lebih pendek.
Isi file dan pesan commit tidak harus sama persis.
Jangan menempelkan field label mentah dari form mobile ke dalam isi file.
9. Ukuran dan Batas Teknis
Contents API nyaman untuk file kecil/menengah; dokumentasi GitHub menyatakan file sampai 1 MB mendukung semua fitur endpoint contents.
File 1–100 MB hanya terbatas pada jalur raw/object tertentu.
File di atas 100 MB tidak boleh dipaksa lewat endpoint ini.
Untuk proyek ini, prioritas adalah file markdown kecil, catatan arsitektur, dan audit.
Bobot model, video, arsip besar, dan dependency berat tidak dimasukkan ke repo dengan SOP ini.
10. Penanganan Error
Respons/error	Arti	Tindakan aman
401 Unauthorized	Token salah, kedaluwarsa, atau tidak terbaca	Hentikan; Bos periksa token di tempat aman; jangan ulang dengan menempel token di chat
403 Forbidden	Permission kurang atau repo tidak diizinkan	Cek scope/permission dan selected repository; tambah izin hanya bila perlu
404 Not Found	Path/repo/branch salah atau token tidak melihat repo	Periksa owner, repo, branch, dan path; jangan menebak path
409 Conflict	Ada perubahan baru di file/branch	Ambil SHA terbaru, bandingkan, lalu lapor sebelum menulis ulang
422 Validation failed	Path, isi, atau format tidak valid	Perbaiki validasi lokal; jangan paksa request
Berhasil tetapi verifikasi tidak cocok	Respons API belum berarti isi benar	Tandai sebagai cek ulang; bandingkan ukuran, hash, head, dan tail
11. Contoh Laporan Aman
Aksi: GH_CREATE_FILE
Status: Berhasil
Path: 00 - CONTOH FILE.md
Branch: main
Commit SHA: <40 karakter SHA>
Blob SHA: <40 karakter SHA>
Size: <bytes>
HTML URL: https://github.com/syafrilstory-glitch/1-pintu-bos-syafril/blob/main/<path>
Raw URL: https://raw.githubusercontent.com/syafrilstory-glitch/1-pintu-bos-syafril/main/<encoded-path>
Verifikasi: path ada, size cocok, head cocok, tail cocok, commit terbaru cocok.
Kredensial: tidak ditampilkan dan tidak disimpan di file.
12. Rencana Uji Bertahap
Uji 0 — Read-only tanpa token
Ambil recursive tree publik.
Cek commit terbaru.
Buka raw file yang sudah ada.
Tidak melakukan tulisan apa pun.
Uji 1 — Dry validation
Siapkan satu file contoh.
Cek nama, ukuran, pola rahasia, dan duplikat.
Tidak memanggil endpoint tulis.
Uji 2 — Create satu file contoh
Butuh ACC Bos dan token aman.
Tulis satu file markdown kecil.
Verifikasi commit, blob, size, raw, dan HTML URL.
Uji 3 — Update satu file contoh
Butuh ACC baru untuk edit.
Ambil SHA lama.
Ubah satu bagian kecil.
Verifikasi SHA baru dan isi akhir.
Uji 4 — Pencabutan/rotasi token
Setelah uji dianggap cukup, Bos mencabut atau memperbarui token.
Catat bahwa token tidak pernah disimpan di repo.
Simpan pelajaran ke memori internal.
13. Larangan Eksplisit
Jangan memulai tulisan API sebelum SOP ini di-ACC.
Jangan memakai token klasik penuh jika fine-grained masih bisa dipakai.
Jangan menulis token ke environment repo atau file publik.
Jangan mencampur create, update, dan delete dalam satu perintah.
Jangan menghapus file lama tanpa ACC terpisah.
Jangan mengubah Pages atau file HTML publik dalam aksi markdown biasa.
Jangan mengunduh bobot model atau dependency besar lewat repo ini.
Jangan menyimpan OTP/kode verifikasi Gmail ke file GH.
Jangan menganggap sukses hanya dari respons API; wajib ada verifikasi path, blob, dan raw.
Jangan memberikan akses token ke agen lain tanpa batas dan pencatatan.
14. Rujukan Teknis
GitHub REST Contents API: create/update file memakai PUT ke endpoint contents; update memerlukan sha blob lama.
GitHub token security: token diperlakukan seperti password; fine-grained token dapat dibatasi ke repo dan permission tertentu.
Verifikasi tetap memakai recursive tree, raw file, dan commit history publik.
Mantra SOP
Satu ACC untuk satu aksi; token tinggal di tempat aman; isi file bersih; hasil dibuktikan oleh path, blob, commit, dan raw URL.

Mengandung konten yang dihasilkan oleh AI dari Doubao.
