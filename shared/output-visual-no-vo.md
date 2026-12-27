# Output 3: Alur Cerita & Konsep Tanpa Voice Over Text (Setelah ACC)
Tujuan: **prompt bersih** untuk langsung diumpankan ke AI Agent skill pembuat animasi/motion (mis. `@roblox <paste Output 3>`).

## Aturan Mutlak
- **NOL teks VO:** dilarang menulis ulang kalimat narasi, dialog dalam tanda kutip (`"..."`), subtitle, atau kata-kata yang diucapkan. Jika ada karakter berbicara/tertawa/berbisik, ubah jadi **aksi fisik & ekspresi** (contoh: *"rival menunjuk kain sambil tertawa mengejek"*).
- **Netral gaya visual (*Style-Agnostic*):** jangan memaksa gaya render tertentu (jangan menulis *anime*, *Roblox blocky*, *Pixar 3D*, *flat 2D*, dll.) agar skill tujuan bebas menerapkan gayanya sendiri.
- **Siap pakai dalam 1 *code block*:** cantumkan **Ringkasan Konsep, Latar & Daftar Aktor/Properti Penting**, **Total Durasi**, lalu **Daftar Adegan Bernomor dengan Estimasi Timestamp** (biasanya 6–10 adegan untuk 90 dtk; sesuaikan proporsional jika durasi berbeda). *(Timestamp hanya dipakai di Output 3 untuk memandu ritme animasi, sejajar dengan panjang baca Output 2.)*
- **Detail imajinatif & kaya di setiap adegan (sesuai konteks):** imajinasikan dunia adegan sebaik mungkin agar tidak terasa kosong atau generik. Untuk **setiap adegan**, deskripsikan secara hidup dan spesifik:
  - **Background & Latar:** elemen ruang depan–tengah–belakang, cuaca/waktu, dan detail lingkungan yang relevan dengan cerita.
  - **Aset & Properti:** benda utama maupun pelengkap, kondisi fisik (usang, retak, basah, berdebu, mengilap), serta tata letaknya.
  - **Orang Tambahan / Figuran:** karakter latar atau kerumunan yang wajar ada di lokasi beserta posisi, aktivitas, dan reaksi mereka terhadap kejadian (tanpa mengaburkan fokus tokoh utama).
  - **Suasana & Pencahayaan:** atmosfer emosional, arah/warna cahaya, bayangan, dan kontras ruang.
  - **Efek Visual & SFX:** partikel lingkungan (asap, debu, percikan, angin, kilatan) serta lapisan bunyi latar dan efek suara.
  Susun per adegan lewat blok terstruktur seperti **Aksi, Ekspresi & Figuran**, **Background & Aset**, **Kamera**, **Suasana & Pencahayaan**, dan **Efek Visual / SFX**.
- **Cek kontinuitas fisik terhadap Output 2:** posisi pegangan/benda, arah gerak, waktu (siang/malam), warna/bahan/kepemilikan properti, dan perpindahan barang dari satu meja/lokasi ke lokasi lain harus selaras penuh dengan naskah VO. Hindari menumpuk lebih dari 2 informasi visual baru secara serentak dalam adegan pendek; munculkan berurutan mengikuti irama VO.

## Contoh Penggalan Format
*(Hanya ilustrasi struktur tanpa VO & netral gaya—jangan tiru tema, tokoh, atau latarnya.)*

```text
Judul Konsep: Pendekar Tanpa Hawa
Durasi Target: ~90 detik (diselaraskan dengan audio VO eksternal)
Latar Utama: Alun-alun nagari berkabut di kaki gunung berapi; kawah berasap tampak di latar jauh.
Aktor & Properti:
- Protagonis: pemuda berpakaian sederhana, membawa golok tua pembelah kayu.
- Ancaman: siluman kabut raksasa berinti batu hitam retak di dada.
- Warga & Tetua: kerumunan di pinggir alun-alun.

[00:55–01:12] Adegan 6 — Pembalikan
- Aksi & Ekspresi: Asap hitam menipis; protagonis tampak berdiri tegak tanpa cedera dengan golok terangkat. Siluman kabut tertegun melihat serangannya tidak memberi efek. Di pinggir arena, warga yang semula menutup mata langsung terdiam terpana.
- Kamera: Dorong pelan (slow push-in) dari tengah asap menuju wajah tenang protagonis, lalu potong cepat ke ekspresi kaget kerumunan.
- Pencahayaan & SFX: Cahaya mereda dari kilatan gelap ke terang keabu-abuan; suara angin surut, dengung rendah terputus mendadak, hening sesaat.

[01:12–01:30] Adegan 7 — Retakan & Twist Penutup
- Aksi & Ekspresi: Protagonis mengayunkan golok menghantam inti batu hitam hingga siluman hancur menjadi abu. Ia berjongkok memungut serpihan batu; bilah goloknya tiba-tiba retak dan berpendar merah bara. Kepala protagonis menoleh tajam ke arah puncak gunung yang mulai memancarkan cahaya redup di kejauhan.
- Kamera: Close-up bilah golok yang memerah, lalu tarik mundur cepat (pull-back) memperlihatkan siluet kecil protagonis menghadap gunung raksasa.
- Pencahayaan & SFX: Kontras gelap dengan pendar merah di wajah protagonis; bunyi batu pecah, desis bara memanas, lalu suara gema dalam dari kejauhan.
```