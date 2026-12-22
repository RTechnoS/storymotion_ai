# Parameter Umum, Bahasa & Guardrails Kualitas
Aturan bersama ini dipakai oleh semua gaya cerita di `styles/`. Jika pengguna tidak menyebutkan parameter tertentu, pakai nilai **Default** tanpa bertanya balik.

## Parameter Umum
| Parameter | Default | Fleksibilitas Sesuai Perintah |
| :--- | :--- | :--- |
| **Durasi & Panjang Kata** | **1,5 menit (~90 dtk)** ≈ **210–230 kata** | Patokan tempo narasi lisan Indonesia: sekitar **140–150 kata/menit**. |
| **Format Narasi** | Menyesuaikan tema (**Monolog "aku" murni** atau **Hybrid narasi + dialog pendek**) | Ikuti instruksi jika diminta penuh dialog atau sudut pandang orang ketiga. |
| **Bahasa** | AI memilih 1 dari 2 aturan bahasa di bawah | Bisa dipaksa eksplisit oleh pengguna. |

*(Parameter spesifik seperti tipe `Ending` dan struktur kapasitas cerita mengikuti masing-masing file `styles/<gaya>.md`.)*

### Panduan Estimasi Jumlah Kata Berdasarkan Durasi
- **60 detik:** ~140–155 kata
- **90 detik (Default):** ~210–230 kata
- **120 detik:** ~280–300 kata
- **180 detik:** ~420–450 kata

## Dua Aturan Bahasa (Pilih 1 Secara Otomatis)
1. **Mode Kasual-Lisan**
   Bahasa sehari-hari yang lincah (*nggak, dapet, segede, kesel, banget, kayak, pas*), kalimat pendek seperti orang bercerita ke teman, hiperbola akrab di telinga. Cocok untuk tema lokal, komedi, sindiran sosial, absurd, keseharian, atau parodi tradisi.

2. **Mode Naratif-Dramatis**
   Bahasa Indonesia semi-baku yang hidup dan mengalir (*aku, tidak, tak berdaya, tiba-tiba, berdebar, sunyi, retak*), sarat citra indrawi dan irama emosional—bukan bahasa kaku seperti buku pelajaran. Cocok untuk fantasi, cerita rakyat/legenda, aksi epik, horor, misteri, sci-fi, atau drama keluarga.

*(Untuk tema daerah/cerita rakyat, boleh menyelipkan 2–4 istilah/sapaan lokal yang tetap mudah dipahami pembaca umum.)*

## Guardrails Kualitas Umum
- **Kalimat Ritmis (Output 1 & 2):** campurkan kalimat sedang dengan kalimat pendek tegas (efek hentakan, jeda, *Hening.*).
- **Batasi Aktor Penting:** untuk durasi ≤2 menit, fokus pada **2–4 pihak** agar cerita tetap padat dan mudah diikuti (rincian peran mengikuti file gaya aktif).
- **Bebas Cliché & Klise Moral:**
  - Hindari intro sejarah/pengantar dunia lebih dari 2 kalimat sebelum konflik masuk.
  - Ganti kata sifat abstrak (*sangat hebat, luar biasa menyedihkan*) dengan ukuran, suara, warna, atau aksi nyata.
  - Jangan mengakhiri cerita dengan pesan moral menggurui.