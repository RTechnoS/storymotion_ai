# Story Studio (`storymotion_ai`)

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

Repo ini menggunakan format standar **Agent Skills** (`SKILL.md` dengan YAML frontmatter `name: story-studio`), sehingga dapat langsung dipakai di berbagai AI Agent.

### Cara Cepat (CLI `skills.sh`)

```bash
npx skills add RTechnoS/storymotion_ai
```

### Pasang Manual (`git clone`)

Clone repo ini ke folder `skills/story-studio` milik agent yang dipakai:

| AI Agent | Global (semua proyek) | Lokal (per proyek) |
| :--- | :--- | :--- |
| **Universal (Antigravity, Cursor, Codex, dll.)** | — | `.agents/skills/story-studio` |
| **Antigravity** | `~/.gemini/config/skills/story-studio` | `.agents/skills/story-studio` |
| **Claude Code** | `~/.claude/skills/story-studio` | `.claude/skills/story-studio` |
| **Codex (OpenAI)** | `~/.codex/skills/story-studio` | `.codex/skills/story-studio` |
| **Cursor** | `~/.cursor/skills/story-studio` | `.cursor/skills/story-studio` |
| **Gemini CLI** | `~/.gemini/skills/story-studio` | `.gemini/skills/story-studio` |
| **GitHub Copilot** | — | `.github/skills/story-studio` |

Contoh pemasangan global (ganti path sesuai tabel di atas):

```bash
git clone https://github.com/RTechnoS/storymotion_ai.git ~/.gemini/config/skills/story-studio
```

Contoh pemasangan lokal di dalam proyek (bisa langsung terbaca oleh banyak agent sekaligus):

```bash
git clone https://github.com/RTechnoS/storymotion_ai.git .agents/skills/story-studio
```

> **Windows (PowerShell):** ganti `~` dengan `$HOME`, misalnya `git clone https://github.com/RTechnoS/storymotion_ai.git "$HOME\.claude\skills\story-studio"`.

> **Untuk web chat (ChatGPT / Claude / Gemini web):** unggah `SKILL.md`, file gaya di `styles/`, dan file kontrak di `shared/` ke Project / Custom GPT / Gem.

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

## Menambah Gaya Baru

1. Salin `templates/_style-template.md` menjadi `styles/<nama_gaya>.md` dan isi aturannya.
2. Tambahkan 1 baris gaya baru pada tabel **Katalog Gaya Tersedia** di `SKILL.md`.
