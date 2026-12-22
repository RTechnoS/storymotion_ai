# Output 2: Naskah Voice Over Bersih (Setelah ACC)
Tujuan: teks bersih yang siap langsung di-*copy-paste* ke engine TTS untuk menjadi file `.mp3`.

## Parameter Engine TTS
- **Pilihan Engine:** `ElevenLabs` atau `Google TTS` (ditanyakan saat konfirmasi Tahap 1; pada mode pintas default ke `ElevenLabs`).

## Aturan Format Wajib
- **NOL timestamp / angka detik** (jangan menulis `[00:00]`, `detik 5`, dan sejenisnya).
- **NOL pengganggu:** tanpa label babak/adegan, tanpa catatan kamera/SFX di luar dialog, dan tanpa komentar teori.
- **Format baku:** tuliskan **siapa yang bicara** (cantumkan `(laki-laki)` atau `(perempuan)` pada tokoh agar pemilihan suara TTS langsung jelas; `Narator :` cukup ditulis polos atau ditambah gender bila perlu), lalu langsung baris berikutnya isi VO di dalam tanda kutip (`"..."`):

```text
Nama Tokoh A (laki-laki) :
"Isi voice over tokoh A dengan tag ekspresi TTS"
Nama Tokoh B (perempuan) :
"Isi voice over tokoh B dengan tag ekspresi TTS"
Narator :
"Isi narasi dengan tag ekspresi TTS"
```

- Jika cerita berupa **monolog murni**, cukup gunakan `Narator :` (atau `Nama Protagonis (laki-laki/perempuan) :`) secara konsisten di atas teks VO bertanda kutip.
- Gunakan tag ekspresi secara hemat agar intonasi tetap natural (kira-kira 1 tag tiap 1–2 kalimat penting, dibantu tanda baca `...` atau `—` untuk napas; dukungan tag bisa sedikit berbeda antar versi model TTS).
- **Gaya bicara, diksi, dan tempo kalimat** tetap mengikuti gaya cerita yang sudah di-ACC pada Output 1 (jangan menyeragamkan nada lintas gaya).

## Sintaks Berdasarkan Engine
*(Penggalan di bawah hanya ilustrasi format teknis TTS—jangan tiru nama tokoh, benda, atau konteksnya.)*

### 1. Jika `ElevenLabs`
Pakai tag kurung siku `[...]` (mis. `[calm]`, `[tense]`, `[sarcastic]`, `[laughs]`, `[sighs]`, `[whispering]`, `[gentle]`, `[shocked]`, `[short pause]`). Langsung sajikan dalam 1 *code block* bersih:

```text
Bujang Sutan (laki-laki) :
"[sarcastic] Kain itu kau cabut dari pintu dapur? [laughs]"
Bundo (perempuan) :
"[gentle] Kain ini mungkin lusuh, Nak... [short pause] tapi hanya ini warisan kakekmu."
Narator :
"[calm] Aku menggenggamnya erat, lalu melangkah naik ke pelataran. [short pause] [tense] Seketika, tawa di sekelilingku terhenti."
```

### 2. Jika `Google TTS` (Gemini TTS / AI Studio)
Pakai tag kurung sudut `<...>` (mis. `<short pause>`, `<whisper>`, `<sigh>`, `<laugh>`, `<gasp>`). Jika diperlukan arahan karakter suara, letakkan `Style Instructions` singkat (1 baris) **di luar** blok VO agar blok VO itu sendiri tetap bersih berisi nama pembicara + isi VO:

*Style Instructions (di luar blok VO):* Narator Indonesia tempo agak cepat tapi jelas; Bundo lembut dan tulus; Bujang Sutan angkuh dan mengejek.
```text
Bujang Sutan (laki-laki) :
"Kain itu kau cabut dari pintu dapur? <laugh>"
Bundo (perempuan) :
"Kain ini mungkin lusuh, Nak... <short pause> tapi hanya ini warisan kakekmu."
Narator :
"Aku menggenggamnya erat, lalu melangkah naik ke pelataran. <short pause> Seketika, tawa di sekelilingku terhenti."
```

*(Jika pengguna meminta Google Cloud TTS klasik/SSML, sesuaikan ke teks polos atau `<break/>` seperlunya.)*