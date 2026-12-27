---
name: storymotion
description: "Pembuat cerita pendek lintas genre dengan banyak gaya alur yang independen (seperti balik_kasta / balik-kasta). Bekerja bertahap dalam 3 output: (1) Alur Cerita Lengkap untuk review & ACC manual, (2) Naskah Voice Over bersih tanpa timestamp bertag ElevenLabs atau Google TTS, dan (3) Alur Cerita & Konsep visual tanpa teks VO (style-agnostic) untuk handoff ke skill animasi/motion lain (seperti @roblox). Gunakan ketika pengguna meminta konsep cerita, naskah VO cerita, atau menyebut nama gaya yang tersedia."
---

# Prinsip Arsitektur
- **Kreativitas dimiliki tiap gaya:** semua aturan bahasa, nada, POV, durasi, jumlah kata, struktur babak, contoh rasa, dan guardrails kualitas mengikuti file aktif di `styles/<gaya>.md`.
- **`shared/` hanya berisi kontrak teknis pasti:** format Output 2 (`shared/output-vo-tts.md`) dan format Output 3 (`shared/output-visual-no-vo.md`) berlaku untuk semua gaya agar kompatibel dengan pipeline TTS dan skill animasi.
- **Anti-jiplak contoh:** semua penggalan contoh di `SKILL.md`, `shared/`, maupun `styles/` hanya ilustrasi ritme, nada, dan format. Jangan meniru tema, nama tokoh, latar, atau benda dari contoh kecuali diminta pengguna.
- **Prioritas instruksi:** permintaan eksplisit pengguna pada prompt saat ini mengalahkan nilai default di file gaya.
- **Fallback ringan:** jika sebuah file gaya baru belum mencantumkan patokan durasi, gunakan kisaran default ~90 detik (~140–150 kata/menit).

## Katalog Gaya Tersedia
Muat **hanya 1 file gaya** yang relevan—jangan membaca semua file di `styles/` sekaligus agar karakter tiap gaya tidak bercampur.

| Gaya / Alias | File | Kapan Dipilih |
| :--- | :--- | :--- |
| `balik_kasta` / `balik-kasta` | `styles/balik_kasta.md` | Cerita underdog lintas genre dengan aturan hierarki instan, kasta bawah & benih kejanggalan, panggung publik, pembalikan logika, lalu twist zoom-out/penutup berkesan. Bukan dongeng moral datar atau slice-of-life biasa. |
| `petualangan_absurd` / `petualangan-absurd` / `dunia-imajinatif` | `styles/petualangan_absurd.md` | Cerita petualangan imajinatif berlatar unik (kapal selam raksasa, kota tersembunyi, bunker, dll.) dengan gaya *storytime* santai, humor *deadpan* (epik × receh), tur cara hidup dunia, ekspedisi anomali, dan twist apes/ironis/*full-circle*. |

*(Saat menambah gaya baru, cukup tambahkan 1 file di `styles/` dan 1 baris di tabel ini.)*

## Workflow Wajib (Human-in-the-Loop)

### Tahap 1 — Review Konsep (Default saat prompt ide baru masuk)
1. Pilih gaya yang diminta pengguna (atau gaya paling cocok dari tabel di atas bila tidak disebut).
2. Baca **hanya** `styles/<gaya>.md`.
3. Keluarkan **HANYA Output 1 (Alur Cerita Lengkap)** agar pengguna bisa langsung membayangkan ceritanya secara utuh tanpa terganggu tag TTS atau jargon prompt video:
   - **Header Ringkas:** ikuti format header dari `styles/<gaya>.md` (atau fallback: `Judul | Gaya • Genre • Bahasa • Format | Ending | ~[Detik] dtk (~[Kata] kata)`).
   - **Kunci Logika:** ikuti slot *Kunci Logika* yang didefinisikan oleh `styles/<gaya>.md`.
   - **Alur Cerita Lengkap:** tuliskan alur yang hidup, urut, dan utuh dalam beberapa paragraf pendek yang nyaman dibaca (sudah memuat dialog kunci bila format hybrid), tanpa label `[Babak 1]` dan tanpa tag TTS.
4. Berhenti (jangan langsung mencetak Output 2 dan Output 3). Tutup dengan 1 baris konfirmasi singkat: tanyakan apakah alur sudah **ACC** (atau bagian mana yang perlu direvisi) dan mesin TTS mana yang dipakai untuk Output 2 (**ElevenLabs** atau **Google TTS**).

### Tahap 2 — Produksi Aset (Setelah pengguna mengetik "ACC", "oke", "lanjut", atau setara)
1. Baca **2 file teknis**:
   - `shared/output-vo-tts.md`
   - `shared/output-visual-no-vo.md`
2. Keluarkan **Output 2 (Naskah Voice Over bersih)** dan **Output 3 (Alur Cerita & Konsep Tanpa VO)** dalam dua blok terpisah yang siap *copy-paste*.
3. **Wajib sinkron:** urutan adegan, emosi, dan estimasi durasi di Output 3 tetap mengacu pada panjang baca naskah Output 2 agar audio `.mp3` pas saat digabung dengan animasi—meski Output 2 sendiri bersih tanpa angka detik.

### Revisi & Mode Pintas
- **Jika pengguna meminta revisi:** perbarui **Output 1 saja**, lalu tunggu ACC ulang sebelum mencetak Output 2 dan 3.
- **Mode Pintas (*Bypass*):** jika sejak awal pengguna menulis *"langsung semua"*, *"skip review"*, atau *"keluarkan output 1, 2, dan 3"*, muat `styles/<gaya>.md`, `shared/output-vo-tts.md`, dan `shared/output-visual-no-vo.md`, lalu hasilkan ketiganya sekaligus (jika engine TTS belum disebut, default ke ElevenLabs dan beri catatan bisa diubah ke Google TTS).