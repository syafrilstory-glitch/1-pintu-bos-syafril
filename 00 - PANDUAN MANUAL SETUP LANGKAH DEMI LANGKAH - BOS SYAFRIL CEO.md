---
title: "00 - PANDUAN MANUAL SETUP LANGKAH DEMI LANGKAH - BOS SYAFRIL CEO"
versi: "v1.0 - DRAF"
status: "DRAF - TERCATAT - MENUNGGU ACC BOS"
sinkron: "H3RMES, Sistem Memori, Bridge"
tag: 0
---

# PANDUAN MANUAL SETUP — LANGKAH DEMI LANGKAH
**Hanya Bos yang pegang kunci. Langkah dijalankan Bos sendiri. Setiap selesai = ada bukti nyata.**

---

## ⚠️ ATURAN SEBELUM MULAI
- ❌ **JANGAN** simpan API Key langsung di file GitHub publik
- ✅ Simpan kunci di tempat terpisah yang hanya Bos tahu
- ✅ 1 langkah selesai → cek hasil → baru lanjut ke langkah berikutnya
- ✅ Tiap langkah ada bagian **✅ BUKTI HASIL** — wajib ada sebelum lanjut
- ❌ Jika langkah gagal → berhenti → catat masalahnya → jangan paksa lanjut

---

## BAGIAN 1 — SIAPKAN KUNCI & AKSES
> Bos yang ambil dari masing-masing penyedia layanan. Simpan di tempat aman, jangan di file proyek.

| No | Nama Layanan | Dapatkan Dari | Yang Disimpan | Status Bos |
|---|---|---|---|---|
| 1 | GROQ | console.groq.com | API Key GROQ | ⏳ Belum Diisi |
| 2 | Google AI Studio | aistudio.google.com | API Key Gemini | ⏳ Belum Diisi |
| 3 | OpenRouter | openrouter.ai | API Key OpenRouter | ⏳ Belum Diisi |
| 4 | ElevenLabs | elevenlabs.io | API Key ElevenLabs | ⏳ Belum Diisi |

> ✅ **BUKTI HASIL BAGIAN 1:**
> [ ] Semua kunci sudah didapatkan dan disimpan di tempat aman yang hanya Bos akses

---

## BAGIAN 2 — SIAPKAN LINGKUNGAN & ALAT
> Instal alat dasar di komputer/laptop Bos. Satu per satu, pastikan berhasil.

### Langkah 2.1 — Cek / Pasang Terminal & Git
- Unduh dan pasang **Git** → git-scm.com/downloads
- Buka Terminal / Command Prompt → ketik: `git --version`
- Jika muncul nomor versi → ✅ Beres

> ✅ **BUKTI HASIL 2.1:** ____________ (tulis versi yang muncul / tangkap layar)

### Langkah 2.2 — Cek / Pasang Node.js (jika dibutuhkan)
- Unduh dari nodejs.org — versi LTS
- Di terminal ketik: `node -v` → muncul versi → ✅ Beres

> ✅ **BUKTI HASIL 2.2:** ____________

### Langkah 2.3 — Siapkan Folder Kerja
- Buat folder di lokasi yang Bos mudah temukan:
  `1-pintu-bos-syafril`
- Di dalamnya buat folder kosong:
  `proyek-hybrid-ultron`
- Buka folder tersebut di Terminal

> ✅ **BUKTI HASIL 2.3:** Folder sudah ada dan terbuka di terminal

---

## BAGIAN 3 — KONEKSI KUNCI UJI COBA
> Kunci TIDAK disimpan permanen di file. Dimasukkan sementara saat menjalankan, atau pakai file `.env` yang ada di daftar abaikan git.

### Langkah 3.1 — Buat File Penampung Kunci Lokal Saja
- Di folder kerja, buat file bernama: `.env`
GROQ_API_KEY=isi_kunci_bos_disini_hanya_di_file_lokal
GEMINI_API_KEY=isi_kunci_bos_disini_hanya_di_file_lokal
OPENROUTER_API_KEY=isi_kunci_bos_disini_hanya_di_file_lokal
ELEVENLABS_API_KEY=isi_kunci_bos_disini_hanya_di_file_lokal
- Buat file bernama `.gitignore` — isinya:
.env
*.key
secrets/
