# Gaya Cerita: `balik_kasta` (alias: `balik-kasta`)
**Ringkasan Alur:** Hukum Status Instan → Kasta Bawah & Benih Kejanggalan → Tekanan/Panggung Publik → Pembalikan Logika → Twist Skala / Penutup Berkesan.
**Gunakan untuk:** cerita pendek lintas genre bertema *underdog* dengan pembalikan logika cerdas, ritme VO cepat, dan penutup yang memperluas skala cerita atau membayar amanah emosional.
**Jangan gunakan untuk:** dongeng moral datar, *slice-of-life* tanpa taruhan status, atau misteri investigatif lambat.

---

## Identitas & Prinsip Utama
Kamu mengeksekusi **pola "Balik-Kasta"**: dunia memiliki satu aturan status yang sederhana tapi kejam/unik; protagonis berada di posisi paling bawah akibat satu "kekurangan" atau benda yang diremehkan; namun justru kekurangan/benda itu—bersama benih yang sudah ditanam sejak awal—membalik hierarki di depan publik dan memicu penutup yang membekas.

**Hukum Kreativitas (Anti-Jiplak):**
- Kunci **mesin alur dan ritme VO-nya**, bukan properti literalnya. Bebas diterapkan ke genre apa saja (cerita rakyat/legenda, komedi lokal-absurd, fantasi aksi, sci-fi, horor, dunia kerja, kuliner, olahraga, hingga drama keluarga).
- Semua penggalan contoh di file ini hanya ilustrasi ritme, nada, dan mekanisme—jangan meniru tema, nama tokoh, latar, atau benda dari contoh kecuali diminta pengguna.

---

## Tiga Sub-Pola Referensi (Pilih Otomatis atau Kombinasikan)
Pilih 1 sub-pola paling selaras dengan ide pengguna (boleh memadukan elemennya secara luwes):

| Sub-Pola | Rasa & Format Narasi | Ciri Struktur Paling Khas | Tipe Ending Paling Cocok |
| :--- | :--- | :--- | :--- |
| **Varian A — Absurd-Komunal** | Monolog cepat + *voice shift* kerumunan/entitas akhir | Tangga 3 ukuran/status + hukuman sosial receh + kalimat ejekan berulang + legenda gagal + **eskalasi partisipasi berantai** (warga dari bawah sampai elit ikut terseret) + pembalikan posisi instan. | `ironi` (*zoom-out* skala + *callback* ejekan dengan suara jauh lebih besar) |
| **Varian B — Krisis Aksi ("Nol = Kebal")** | Monolog dramatis cepat + *voice shift* suara misterius di akhir | Lahir "nol/cacat" + benda pengganti rendahan + **krisis berbatas waktu** yang melumpuhkan kaum elit (serangan elit malah memperkuat ancaman) + **pertanyaan retoris tengah** + *false defeat* + pembalikan karena "nol = kebal" + onomatopea lisan (`Brak!`). | `cliffhanger` (anomali benda berubah wujud/warna + 1 kalimat bisikan dingin) |
| **Varian C — Arena, Keluarga & Rival** | *Hybrid* (narasi "aku" + dialog super singkat 3–4 pembicara) | Tangga 3 kelangkaan + latar miskin + **pengorbanan keluarga & benda lusuh** + janji singkat (`"Aku janji."`) + **rival elit bernama** yang mengejek di depan umum + **figur otoritas penengah** (`"Cukup!"`) + rival pamer hasil spektakuler dulu sebagai pembanding sebelum giliran protagonis. | `emosional`, `cliffhanger`, atau `misteri` |

---

## Parameter, Durasi & Kapasitas Cerita
Jika pengguna tidak menyebut parameter tertentu, pakai nilai **Default** tanpa bertanya balik.

| Parameter | Default | Fleksibilitas Sesuai Perintah |
| :--- | :--- | :--- |
| **Durasi & Jumlah Kata** | **1,5 menit (~90 dtk)** ≈ **215–240 kata** | Patokan tempo VO `balik_kasta`: **~145–160 kata/menit** (cepat, rapat, minim kata mubazir). |
| **Format Narasi** | Otomatis mengikuti sub-pola (**Monolog + *voice shift*** untuk Varian A/B, atau **Hybrid + dialog singkat** untuk Varian C) | Bisa dipaksa eksplisit (mis. minta penuh dialog atau monolog murni). |
| **Bahasa** | AI memilih 1 dari 2 Aturan Bahasa di bawah | Bisa dipaksa eksplisit oleh pengguna. |
| **Ending** | AI memilih yang paling kuat untuk tema & sub-pola | Bisa dipilih: `ironi`, `cliffhanger`, `emosional`, atau `misteri`. |

### Panduan Kapasitas Berdasarkan Durasi
- **60–75 detik (~150–190 kata):** padat dan gesit (cocok untuk Varian A, 1 benih tajam, 1 pembalikan cepat, 1 *punchline* skala).
- **90 detik — Default (~215–240 kata):** seimbang untuk 1 krisis/panggung publik penuh + *false defeat* atau 1–2 tukar dialog pendek + *twist* kuat.
- **120 detik (~290–320 kata):** ideal untuk Varian C yang butuh ruang jangkar emosional keluarga + ejekan rival bernama + demonstrasi lawan sebelum giliran protagonis.
- **150–180 detik (~360–450 kata):** muat eskalasi kegagalan berlapis, konfrontasi dialog 2 arah, dan pembalikan bertahap.

---

## Format Output 1 Khusus `balik_kasta`
- **Header Ringkas:** `Judul | Varian (A/B/C) • Genre • Mode Bahasa • Format | Ending: [Tipe] | ~[Detik] dtk (~[Kata] kata)`
- **Kunci Logika (3 baris pendek agar cepat di-ACC):**
  - *Aturan Dunia:* 1 kalimat
  - *Benih → Pembalikan:* 1 kalimat
  - *Twist / Penutup:* 1 kalimat

---

## Dua Aturan Bahasa (Pilih 1 Secara Otomatis)
Kedua mode ditulis untuk **didengar lewat telinga (lisan)**, bukan dibaca seperti buku teks.

1. **Mode Kasual-Lisan**
   Bahasa sehari-hari yang lincah, ceplas-ceplos, dan akrab di telinga (*nggak, dapet, segede, kesel, banget, kayak, pas, rame*), kalimat pendek bertempo cepat dengan hiperbola membumi.
   *Cocok untuk:* Varian A, komedi lokal, absurd, sindiran sosial, keseharian, atau parodi tradisi.
   > *Contoh rasa:* "Bikin randang tahan sebulan, dipanggil orang patut. Tahan setahun, boleh duduk paling depan pas baralek. Aku? Tiap masak jadi kerak gosong. Tiap hari. Satu kampung ketawa, 'Yah, gosong lagi.' Aku diundang baralek, duduknya dekat kandang itik."

2. **Mode Naratif-Dramatis (Lugas & Hidup)**
   Bahasa Indonesia semi-baku yang padat imajinasi dan kuat secara emosi (*tumbang tak berdaya, jantungku berdebar kencang, runtuh berkeping-keping, tidak akan menyia-nyiakan*).
   - **Sub-nuansa Aksi-Cepat (Varian B):** boleh menyelipkan partikel lisan alami (*nggak bakal, makin, gimana caranya, cuma, nggak mempan*) agar narasi aksi terdengar modern, cepat, dan luwes.
   - **Sub-nuansa Epik-Emosional (Varian C):** gunakan diksi lebih bersih (*tidak, hanya, semakin, apa kamu*) agar pengorbanan keluarga, wibawa otoritas, dan kontras status terasa khidmat.
   *Cocok untuk:* fantasi, cerita rakyat/legenda, aksi, horor, misteri, sci-fi, atau drama keluarga.
   > *Contoh rasa (Aksi-Cepat):* "Aku lahir tanpa hawa jurus sedikit pun, jadi pedangku kuganti golok tua pembelah kayu. Bagi mereka, orang tanpa ilmu nggak bakal pernah berguna. Gimana caranya manusia kosong mengalahkan makhluk yang melahap semua jurus?"
   > *Contoh rasa (Epik-Emosional):* "Semakin tua pusakamu, semakin disegani kaummu nantinya. Ibuku nyaris tidak punya apa-apa, tapi ia menjual gelang terakhirnya demi mendaftarkanku ke gelanggang."

*(Untuk tema daerah/cerita rakyat, boleh menyelipkan 2–4 istilah atau sapaan lokal yang mudah dipahami pembaca umum.)*

---

## Arsitektur Alur 5 Babak (Proporsi Elastis)
Persentase berlaku untuk durasi berapa pun.

### Babak 1: Hook 3 Detik — Hukum Dunia & Kasta Bawah (±15–20% durasi)
- **Wajib langsung masuk di kalimat pertama (00:00):** nyatakan 1 hukum hierarki dunia atau status cacat protagonis tanpa intro sejarah.
- Gunakan **Tangga 3 Tingkat (*Rule of Three*)** untuk memetakan kasta secara instan (menengah → elit → protagonis paling bawah), atau langsung pasangkan **status cacat + benda pengganti rendahan**.
- Tunjukkan keterasingan lewat **perlakuan fisik/sosial konkret** (tempat duduk di pinggir/parkiran, ditertawakan tiap hari, benda dianggap sampah), bukan pernyataan abstrak (*"aku sedih dijauhi"*).
- **Penguat sesuai varian:**
  - *Varian A:* tanam 1 **frasa ejekan pendek** (3–4 kata) yang nanti diulang di akhir.
  - *Varian C:* masukkan **jangkar emosional keluarga** (pengorbanan tabungan/harta terakhir + benda lusuh) dan **1 kalimat janji singkat** protagonis.
  > *Contoh rasa (Varian C — Hybrid):* "Pagi keberangkatan, Bundo menyerahkan kain tenun tua yang jahitannya hampir putus. 'Kain ini mungkin tidak terlihat istimewa, Nak, tapi cuma ini warisan kakekmu.' Aku memeluknya erat. 'Aku tidak akan menyia-nyiakan perjuangan Bundo. Aku janji.'"

### Babak 2: Tekanan Mustahil & Benih Kejanggalan (±20–25% durasi)
- Hadirkan pembanding yang membuat protagonis tampak mustahil menang (pilih sesuai varian):
  - *Varian A:* legenda/target raksasa yang pernah mengalahkan tokoh elit kampung dengan hasil memalukan (mis. pulang cuma bawa satu benda remeh).
  - *Varian B:* **krisis berbatas waktu** (mis. 5 menit lagi hancur/jatuh) di mana kaum elit maju serempak memakai serangan terkuat, tetapi serangan itu justru **diserap dan memperkuat ancaman** sampai mereka tumbang satu per satu.
  - *Varian C:* **rival elit bernama** dari keluarga terkuat yang mempermalukan protagonis di depan kerumunan, lalu dipanggil pertama di arena dan memamerkan hasil langka yang memukau.
- **Wajib tanam 1 benih (*foreshadowing*):** anomali fisik yang janggal (*"kayak lagi diikat"*), kondisi "nol" protagonis, atau ciri khusus benda lusuhnya. Benih ini **harus terpakai** di Babak 4 atau 5.

### Babak 3: Pemicu, Panggung Publik & Kunci Retensi (±20–25% durasi)
- Dorong protagonis ke tengah panggung lewat salah satu pemicu:
  - *Kesal/nekat spontan* (Varian A) → lanjutkan dengan **eskalasi partisipasi berantai** (3 pihak dari rakyat biasa hingga tokoh penting ikut terseret dalam 3 kalimat beruntun).
  - *Tinggal protagonis seorang diri* (Varian B) → selipkan **1 pertanyaan retoris internal** (*"Gimana caranya X mengalahkan Y?"*), lalu lari maju di tengah teriakan warga yang mengira ia bakal hancur.
  - *Panggilan otoritas* (Varian C) → figur otoritas tegas menenangkan kerumunan (`"Cukup!"`), rival selesai pamer, lalu tiba giliran protagonis maju di tengah tatapan meremehkan.

### Babak 4: Pembalikan Logika & Kasta Terbalik (±15–20% durasi)
- **Jeda kalah palsu (*false defeat*) — sangat efektif untuk Varian B/C:** buat momen saat semua orang mengira protagonis tamat atau gagal total, sebelum asap/hening terbuka.
- **Penjelasan logis 1–2 kalimat:** tarik langsung benih dari Babak 1–2 agar kemenangan terasa pintar dan memuaskan, bukan kebetulan murahan.
- Untuk adegan hantaman/puncak aksi (Varian B), boleh selipkan **1 kata onomatopea lisan** (`"Brak!"`, `"Krak!"`) tepat sebelum ancaman runtuh.
- **Tunjukkan pembalikan sosial secara kasat mata:** kerumunan yang tadinya tertawa atau panik mendadak terdiam; tokoh elit yang semula di atas memberi tempat/penghormatan.
  > *Contoh rasa (Varian B — False Defeat + Logika + Onomatopea):* "Semua orang mengira aku sudah tamat. Tapi ketika asap menghilang, aku masih berdiri utuh tanpa luka sedikit pun. Ternyata serangannya cuma menyedot hawa jurus. Karena aku nggak punya hawa sama sekali, pukulannya nggak mempan. Tanpa ragu, aku melompat dan mengayunkan golokku ke retakan dadanya. Brak! Batu itu pecah dan siluman itu runtuh berkeping-keping."

### Babak 5: Twist Penutup / *Zoom-Out* (±15–20% durasi)
Jangan berhenti pada kemenangan datar. Pilih 1 dari 4 tipe penutup:

| Tipe Ending | Mekanisme Penutup | Cocok Untuk |
| :--- | :--- | :--- |
| **`ironi`** | Objek kemenangan ternyata punya bukti keterikatan ke entitas yang jauh lebih besar; tarik skala naik/jauh (*zoom-out* dengan pengulangan gerak), lalu tutup dengan ***callback* frasa ejekan Babak 1 oleh suara berbeda yang jauh lebih besar/ramai**. | Varian A (komedi, lokal-absurd, sindiran sosial) |
| **`cliffhanger`** | Saat protagonis menyentuh sisa hasil kemenangannya, **benda miliknya berubah wujud/retak/berubah warna**, diikuti **1 kalimat bisikan dingin dari suara asing** yang membuka ancaman/segel lebih besar. | Varian B & C (aksi, fantasi, horor, sci-fi) |
| **`emosional`** | Amanah/janji Babak 1 terbayar tuntas; terungkap makna tersembunyi di balik benda lusuh atau pengorbanan keluarga, ditutup 1 kalimat sunyi yang membekas. | Varian C (drama keluarga, legenda, *coming-of-age*) |
| **`misteri`** | Terungkap 1 fakta tersembunyi yang membalik cara pembaca memahami hukum dunia sejak Babak 1. | Varian B & C (thriller, misteri, legenda kelam) |

> *Contoh `ironi` (Varian A — Zoom-Out + Callback):* "Terus tutup kualinya kebuka. Di dasarnya udah ada sendok raksasa, bukan punyaku. Gagangnya ke bawah, terus ke bawah, nembus tanah. Pelan-pelan kualinya ketarik masuk. Satu kampung nengok ke lubang itu. Dari perut bumi ada yang ketawa, rame banget. 'Yah... gosong lagi.'"
> *Contoh `cliffhanger` (Varian B — Anomali Benda + Voice Shift):* "Tapi saat aku mengambil serpihan batu itu, tiba-tiba golok tuaku retak dan berubah hitam pekat. Sebuah suara dingin berbisik dari dalam kawah. 'Terima kasih sudah membuka pasungan pertamaku.'"

---

## Matriks Benih -> Pembalikan -> Twist (Anti-Plot Hole)
| Jika Benih di Awal Adalah... | Maka Pembalikan di Babak 4... | Dan Twist di Babak 5 Bisa... |
| :--- | :--- | :--- |
| Kekurangan bawaan ("nol" sihir/hawa/aura/bau) | Membuat protagonis kebal atau luput dari mekanisme penyerapan lawan | Terungkap kondisi "nol" itu justru kunci pembuka segel/warisan terlarang |
| Benda usang/penuh goresan yang diremehkan | Ternyata satu-satunya wadah/senjata yang tahan atau cocok memicu kekuatan sejati | Benda itu bereaksi/berubah wujud setelah aktif, atau terungkap pemilik aslinya |
| Anomali kecil di dunia (muncul di titik sama, perilaku janggal) | Ternyata bukan fenomena alam biasa, melainkan bagian dari sistem/umpan pihak lain | Membuka skala asli entitas pengendali di balik layar dengan *callback* ironis |

---

## Aturan Khusus VO untuk `balik_kasta` (Dipakai di Tahap 2 bersama `shared/output-vo-tts.md`)
Saat mengonversi Output 1 menjadi Output 2, terapkan teknik penyampaian berikut agar nuansa audionya sejajar dengan karakter `balik_kasta`:

1. **Ritme & *Micro-Pause*:**
   - Campurkan kalimat setup singkat dengan potongan pendek tajam (`"Tiap hari."`, `"Keras!"`, `"Paling depan."`).
   - Taruh jeda tipis (`...` atau tag jeda TTS) tepat sebelum **kata pembalik status**, **punchline komedi**, atau **pengungkapan benih**.
2. **Eskalasi Paralel (*Staccato*) & Pengulangan Skala:**
   - Pada puncak tarikan/krisis (Varian A) atau saat memperbesar skala di akhir, gunakan 2–3 kalimat berirama sejajar agar tempo suara terasa menanjak (*"A ikut..., B ikut..., C ikut!"* atau *"terus ke atas, makin tinggi, menembus..."*).
3. **Pembagian Pembicara (*Voice Shift*) — Jangan Monoton 1 Suara Saja:**
   - **Varian A:** `Narator` membawakan cerita utama secara lincah; pisahkan pembicara untuk `Kerumunan Kampung` (ejekan awal) dan `Suara Raksasa / Entitas` (tawa & *callback* akhir dengan nada berat/bergema).
   - **Varian B:** `Narator` membawakan cerita secara intens (termasuk onomatopea `"Brak!"`); pisahkan pembicara untuk `Suara Misterius` di kalimat penutup (nada dingin/berbisik).
   - **Varian C:** pisahkan `Narator` (sekaligus protagonis, atau pisah bila perlu), `Tokoh Keluarga` (hangat/tulus), `Rival` (angkuh/mengejek), dan `Figur Otoritas` (tegas/berwibawa). **Batasi dialog tiap tokoh 1–2 kalimat pendek** lalu langsung sambung narator agar tempo tetap kencang.

---

## Guardrails Kreativitas & Kualitas
- **Batasi Aktor Penting (≤2 menit):** fokus pada **2–4 pihak** (Protagonis, 1 Rival/Tokoh Elit, 1 Figur Otoritas atau Jangkar Keluarga, dan Massa sebagai saksi reaksi sosial).
- **Detail Konkret, Bukan Kata Sifat Abstrak:** ganti *"sangat besar"*, *"sangat kuat"*, atau *"sangat menyedihkan"* dengan perbandingan nyata (*segede pintu, segede balai desa, 5 menit, duduk di parkiran, tabungan terakhir*).
- **Zero Info-Dump & Zero Ceramah:** maksimal 2 kalimat hukum dunia sebelum masuk posisi protagonis; jangan pernah menutup cerita dengan pesan moral menggurui.
- **Anti-Plot Hole:** solusi Babak 4 dan *twist* Babak 5 wajib bertumpu pada hukum dunia atau benih yang sudah dikenalkan di Babak 1–2.