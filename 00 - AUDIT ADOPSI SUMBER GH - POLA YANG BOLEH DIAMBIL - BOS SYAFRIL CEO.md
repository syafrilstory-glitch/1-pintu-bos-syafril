---
title: "00 - AUDIT ADOPSI SUMBER GH - POLA YANG BOLEH DIAMBIL - BOS SYAFRIL CEO"
versi: "v1.0 - DRAF"
status: "DRAF - TERCATAT - MENUNGGU ACC BOS UNTUK SIMPAN RESMI"
sinkron: "Seluruh file BAKU sistem UAM"
tag: 0
---

# AUDIT ADOPSI SUMBER GH — POLA YANG BOLEH DIAMBIL

## Tujuan
File ini dibuat untuk mencatat hasil penelaahan berbagai sumber dari GitHub milik orang lain, memisahkan mana pola yang cocok untuk diadopsi, mana yang harus ditunda untuk audit lebih lanjut, dan mana yang harus ditolak. **Yang diambil hanyalah POLANYA, bukan disalin mentah-mentah.** Semua harus dibangun ulang menjadi versi sendiri yang selaras dengan sistem UAM.

## 📋 DAFTAR AUDIT

| NO | SUMBER GH | POLA YANG DITELAAH | STATUS |
|---:|---|---|---|
| 1 | `OthmanAdi/planning-with-files` | Tiga berkas markdown: rencana, temuan, progres/last check; bisa lanjut setelah konteks hilang; tugas paralel dipisah | ✅ PAKAI POLA |
| 2 | `obsidianmd/obsidian-skills` | Format skill berbasis Markdown, vault, JSON Canvas, catatan terstruktur | ✅ PAKAI POLA |
| 3 | `conorbronsdon/avoid-ai-writing` | Deteksi tulisan yang terlalu kaku/AI; bantu naskah lebih natural | ✅ PAKAI POLA |
| 4 | `Siddhu-6/Synapse` | Goal → rencana → eksekusi → verifikasi → minta ACC sebelum tindakan berisiko → simpan ke vault | ⏳ TUNDA AUDIT |
| 5 | `borki28/business-assistant-hq` | Shared memory + papan tugas + peran ringan untuk “digital company” | ⏳ TUNDA AUDIT |
| 6 | `Ethereal-Lemons/LimeBot-OS` | Local-first, memori persisten, dashboard, alur event sederhana | ✅ PAKAI POLA |
| 7 | `MemTensor/MemOS` | Memori persisten, retrieval, pemakaian ulang skill | ⏳ TUNDA AUDIT |
| 8 | `outsourc-e/hermes-workspace` | Command center: chat, berkas, memori, skill, terminal dalam satu tampilan | ⏳ TUNDA AUDIT |
| 9 | `RetroVentures-Hayden/Jarvis` | Ollama lokal + HUD + integrasi opsional + catatan bahwa kunci disimpan lokal | ⏳ TUNDA AUDIT |
| 10 | `ansh44233/jarvis-assistant` | Catatan, tugas, pengingat, dashboard, penyimpanan lokal | ✅ PAKAI POLA |

## ❌ YANG DILARANG DIAMBIL
- Nama sistem, karakter, logo, thumbnail, dan gaya visual orang lain
- Angka stars, review, harga, klaim ROI, dan funnel komunitas berbayar
- Kode repo tanpa lisensi jelas — hanya dibaca sebagai konsep
- Auto-channel, wake word, voice agent, kontrol PC, GPU training, MCP OAuth, dan deploy eksternal
- Perintah install, token, API key, atau akun baru tanpa ACC Bos

## 🧠 PRINSIP ADOPSI
1. **Belakang layar = Bebas** → boleh menelaah, merancang, membuat draf versi sendiri
2. **Depan layar = Bos pegang penuh** → semua yang akan dimasukkan ke sistem resmi tetap menunggu ACC Bos
3. **1 ACC = 1 Aksi** tetap BAKU
4. **Hanya ambil POLANYA, lalu bangun VERSI SENDIRI!**

## Status
> **DRAF — TERCATAT — MENUNGGU BOS UNTUK DISIMPAN KE GH**
