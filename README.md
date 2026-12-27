# Storymotion (`storymotion_ai`)

Skill lintas AI Agent untuk membuat cerita pendek lintas genre dengan banyak gaya alur yang independen (default: `balik_kasta`). Bekerja bertahap agar hasil tetap terkontrol:

1. **Tahap 1 — Output 1 (Alur Cerita Lengkap):** Review & ACC konsep cerita terlebih dahulu (tanpa tag TTS atau jargon video).
2. **Tahap 2 — Output 2 & 3 (Setelah ACC):**
   - **Output 2:** Naskah Voice Over bersih tanpa timestamp, bertag **ElevenLabs** atau **Google TTS**.
   - **Output 3:** Alur cerita & konsep visual tanpa teks VO (*style-agnostic*) untuk langsung diumpankan ke skill animasi/motion lain.

## Struktur Repo

```text
.
├── SKILL.md                     # Instruksi utama & katalog gaya (standar Agent Skills)
├── styles/
│   └── balik_kasta.md           # Definisi gaya alur balik_kasta
├── shared/
│   ├── bahasa-dan-durasi.md     # Parameter umum bahasa & estimasi kata/durasi
│   ├── output-vo-tts.md         # Kontrak format Output 2 (ElevenLabs / Google TTS)
│   └── output-visual-no-vo.md   # Kontrak format Output 3 (visual tanpa VO)
└── templates/
    └── _style-template.md       # Template untuk menambah gaya cerita baru
```

## Cara Pasang di Berbagai AI Agent

Repo ini menggunakan format standar **Agent Skills** (`SKILL.md` dengan YAML frontmatter `name: storymotion`), sehingga dapat langsung dipakai di berbagai AI Agent.

### Cara Cepat (CLI `skills.sh`)

```bash
npx skills add RTechnoS/storymotion_ai
```

### Pasang Manual (`git clone`)

Clone repo ini ke folder `skills/storymotion` milik agent yang dipakai:

| AI Agent | Global (semua proyek) | Lokal (per proyek) |
| :--- | :--- | :--- |
| **Universal (Antigravity, Cursor, Codex, dll.)** | — | `.agents/skills/storymotion` |
| **Antigravity** | `~/.gemini/config/skills/storymotion` | `.agents/skills/storymotion` |
| **Claude Code** | `~/.claude/skills/storymotion` | `.claude/skills/storymotion` |
| **Codex (OpenAI)** | `~/.codex/skills/storymotion` | `.codex/skills/storymotion` |
| **Cursor** | `~/.cursor/skills/storymotion` | `.cursor/skills/storymotion` |
| **Gemini CLI** | `~/.gemini/skills/storymotion` | `.gemini/skills/storymotion` |
| **GitHub Copilot** | — | `.github/skills/storymotion` |

Contoh pemasangan global (ganti path sesuai tabel di atas):

```bash
git clone https://github.com/RTechnoS/storymotion_ai.git ~/.gemini/config/skills/storymotion
```

Contoh pemasangan lokal di dalam proyek (bisa langsung terbaca oleh banyak agent sekaligus):

```bash
git clone https://github.com/RTechnoS/storymotion_ai.git .agents/skills/storymotion
```

> **Windows (PowerShell):** ganti `~` dengan `$HOME`, misalnya `git clone https://github.com/RTechnoS/storymotion_ai.git "$HOME\.claude\skills\storymotion"`.

> **Untuk web chat (ChatGPT / Claude / Gemini web):** unggah `SKILL.md`, file gaya di `styles/`, dan file kontrak di `shared/` ke Project / Custom GPT / Gem.

### Cara Panggil di Tiap AI Agent

| AI Agent | Contoh Pemanggilan |
| :--- | :--- |
| **Antigravity** | `/storymotion` atau sebut `storymotion` |
| **Claude Code** | `/storymotion <ide cerita>` |
| **Cursor** | `/storymotion <ide cerita>` (atau otomatis dari `description`) |
| **Codex (OpenAI)** | `$storymotion <ide cerita>` |
| **Gemini CLI** | `@storymotion <ide cerita>` (atau otomatis dari `description`) |
| **GitHub Copilot** | Otomatis terdeteksi dari `description` (bisa juga disebut `storymotion`) |

## Cara Menggunakan

1. **Mulai dari ide baru (Tahap 1 — Review Konsep):**
   > Buat cerita gaya `balik_kasta` tentang tukang tambal ban yang diremehkan mekanik bengkel resmi, durasi 90 detik, ending ironi.
2. **Revisi (opsional):**
   > Revisi bagian twist akhirnya supaya lebih mengejutkan.
3. **ACC & Produksi Aset (Tahap 2 — Output 2 & 3):**
   > ACC, pakai ElevenLabs. *(atau `Google TTS`)*
4. **Mode Pintas (lewati review):**
   > Langsung semua: buat cerita gaya `balik_kasta` tentang ..., pakai Google TTS.

## Gaya Tersedia

| Gaya / Alias | File | Ringkasan |
| :--- | :--- | :--- |
| `balik_kasta` / `balik-kasta` | `styles/balik_kasta.md` | Cerita underdog lintas genre dengan aturan hierarki instan, benih kejanggalan, panggung publik, pembalikan logika, dan twist penutup. |
| `petualangan_absurd` / `petualangan-absurd` | `styles/petualangan_absurd.md` | Cerita petualangan imajinatif berlatar unik (kapal selam, kota tersembunyi, bunker) dengan tur dunia epik × receh, humor *deadpan*, ekspedisi anomali, dan twist apes/ironis. |

## Menambah Gaya Baru

1. Salin `templates/_style-template.md` menjadi `styles/<nama_gaya>.md` dan isi aturannya.
2. Tambahkan 1 baris gaya baru pada tabel **Katalog Gaya Tersedia** di `SKILL.md`.
