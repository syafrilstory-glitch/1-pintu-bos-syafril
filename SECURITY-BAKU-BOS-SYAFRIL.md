# SECURITY - BAKU - BOS SYAFRIL CEO - v1.0 - 25 Des 2026

## STATUS
- Versi: v1.0 FINAL BERES - LOCK - 25 Des 2026
- Status: BAKU - LOCK FINAL - WAJIB DIBACA SEBELUM GAS APAPUN
- Prinsip: JANGAN PERNAH KIRIM RAHASIA KE CHAT / KE GITHUB / KE AGEN

## 1. YANG HARAM DIKIRIM - JANGAN PERNAH
- HARAM: API Key, Token, Password, PIN, OTP
- HARAM: .env, .ssh, *.key, *.pem, token*.txt
- HARAM: Foto KTP, Foto KK, Foto SIM, Foto Passport, Foto Kartu Bank
- HARAM: Foto pribadi / foto keluarga / foto Bos tanpa ACC
- HARAM: Tempel key di WhatsApp, di GitHub, di file .md, di screenshot
- Aturan Key: Key HANYA via opencode auth login / hf auth login, di Termux langsung, JANGAN via chat.
- Kalau Bos tidak sengaja kirim key di chat: ANGGAP KEY BOCOR. Ganti key itu langsung di providernya. Jangan pakai lagi.

## 2. GITHUB - JAGA
- .gitignore SUDAH ADA: .env, *.key, *.pem, token*, cadangan-duplikat/, audit-bos-out/, *-BACKUP-*/
- JANGAN PERNAH git push --force
- JANGAN PERNAH git add . sembarangan. Add HANYA file yang Bos ACC.
- Sebelum push, cek: git status --short. Kalau ada file .env / key / token, STOP, jangan push.
- Repo 1-pintu-bos-syafril = PUBLIC atau PRIVATE? Cek di GitHub. Kalau PUBLIC, jangan taruh rahasia apapun. Kalau bisa, ubah ke PRIVATE.
- 2FA GitHub WAJIB ON. Kalau belum ON, besok GAS Keamanan 1: Nyalakan 2FA.

## 3. TERMUX - JAGA
- Termux = Fondasi 1 Pintu. Jangan kasih HP ke orang lain dalam keadaan Termux kebuka.
- Jangan install clone-clone sembarangan. Install HANYA dari resmi: npm resmi, pkg resmi, repo resmi.
- Jangan curl | bash dari link yang Bos tidak kenal. Cek link dulu ke Bridge.
- Baterai <20% = Mode HEMAT, jangan GAS berat.
- Kunci layar HP WAJIB ON: PIN / Fingerprint. Jangan HP tanpa kunci.

## 4. ROUTER - JAGA
- R4 Privacy Router: STOP kalau ada .env / token / foto privat di perintah.
- R9 Guard Router: STOP kalau ada perintah mau push --force / mau git add . / mau hapus BAKU.
- Uncensored Slot 2 = WAJIB ACC Bos tiap 1x. Tanpa ACC = HARAM.
- Bayar apapun = WAJIB ACC Bos dulu. Tanpa ACC = HARAM.
- Auto Switch HANYA boleh ke Slot 3 / Local. TIDAK BOLEH auto ke Uncensored / Bayar.

## 5. ALARM SECURITY - FORMAT
- [ALARM R4 - PRIVACY STOP] Terdeteksi .env / token / foto privat. STOP. Tidak dijalankan.
- [ALARM R9 - GUARD STOP] Perintah mau push --force / mau hapus BAKU. STOP. Tanya Bos.
- [ALARM SEC - KEY BOCOR] Key terdeteksi di chat / file / screenshot. Ganti key langsung. Jangan pakai lagi.
- [ALARM SEC - AKUN ANEH] Login aneh / OTP masuk padahal Bos tidak login. Ganti password + cek 2FA langsung.

## 6. KALAU KENAPA-NAPA - PROTOKOL DARURAT
- Langkah 1: STOP GAS. Jangan panik, jangan push lagi.
- Langkah 2: Foto layar, kirim ke Bridge di WA ini.
- Langkah 3: Kalau key bocor: Ganti key di providernya, revoke key lama.
- Langkah 4: Kalau akun GitHub aneh: Ganti password GitHub + cek 2FA + cek repo masih punya Bos atau tidak.
- Langkah 5: Kalau HP hilang: Dari HP lain / laptop, ganti password GitHub + Google + revoke token HF / OpenRouter / Gemini. Jangan tunggu besok.
- Langkah 6: Catat kejadian di INBOX.md + SECURITY ini, commit + push, biar ada jejak.

## 7. CEK RUTIN - TIAP MINGGU - SABTU
- Cek git status, ada file rahasia ke-push atau tidak.
- Cek GitHub repo, masih PRIVATE / PUBLIC, 2FA masih ON atau tidak.
- Cek key yang Bos pakai, masih aktif / sudah expired / sudah bocor atau tidak.
- Cek Termux, ada aplikasi aneh ke-install atau tidak.

## KOSONG
- [DATA BELUM TERSEDIA] untuk status repo GitHub Bos PUBLIC / PRIVATE saat ini. Cek besok di GitHub.
- [DATA BELUM TERSEDIA] untuk status 2FA GitHub Bos ON / OFF saat ini. Cek besok.
