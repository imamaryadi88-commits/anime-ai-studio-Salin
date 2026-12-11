# Anime AI Production Studio

Kerangka (scaffold) untuk membangun pipeline produksi video anime berbantuan AI, mulai dari ide cerita hingga video final.

> **Status:** starter scaffold. Belum ada model AI, API key, layanan berbayar, atau kode rendering yang dijalankan.

## Struktur folder

```
anime-ai-studio/
├── README.md
├── PROJECT_BIBLE.md        # aturan utama proyek (baca ini dulu)
├── .gitignore
├── docs/
│   ├── PIPELINE.md         # 8 tahap produksi
│   └── TOKEN_BUDGET.md     # panduan hemat token & biaya
├── templates/              # template kosong, salin sebelum diisi
│   ├── project_brief.md
│   ├── story_outline.md
│   ├── character_bible.json
│   ├── location_bible.json
│   ├── storyboard.json
│   ├── scene_spec.json
│   └── audio_plan.json
├── workflows/
│   └── README.md           # registri workflow generasi
├── assets/                 # aset produksi (file besar → penyimpanan terpisah)
│   ├── audio/
│   ├── backgrounds/
│   ├── characters/
│   └── renders/
└── projects/
    └── README.md           # tempat file proyek yang sudah diisi
```

## Alur produksi

Detail setiap tahap ada di [`docs/PIPELINE.md`](docs/PIPELINE.md).

| # | Tahap | Template terkait |
|---|---|---|
| 1 | Development cerita | `project_brief.md`, `story_outline.md` |
| 2 | Character & world design | `character_bible.json`, `location_bible.json` |
| 3 | Storyboard | `storyboard.json`, `scene_spec.json` |
| 4 | Asset generation | `scene_spec.json` |
| 5 | Animation | `scene_spec.json` |
| 6 | Audio | `audio_plan.json` |
| 7 | Edit & composite | - |
| 8 | Quality control & export MP4 | - |

## Cara memulai

1. Baca [`PROJECT_BIBLE.md`](PROJECT_BIBLE.md), lalu [`docs/PIPELINE.md`](docs/PIPELINE.md) dan [`docs/TOKEN_BUDGET.md`](docs/TOKEN_BUDGET.md).
2. Buat folder proyek di `projects/`, misalnya `projects/ANIME_001/` (lihat [`projects/README.md`](projects/README.md)).
3. Salin `templates/project_brief.md` ke folder itu dan isi.
4. Lanjutkan tahap demi tahap. Jangan mengedit file di `templates/`, selalu salin dulu.

## Prinsip proyek

- Utamakan open-source dan opsi gratis.
- Jangan panggil API berbayar, membeli kredit, atau menjalankan generasi cloud tanpa persetujuan pemilik proyek.
- Simpan prompt, storyboard, dan spesifikasi scene dalam file agar bisa digunakan ulang.
- Revisi hanya scene yang bermasalah; hindari membuat ulang seluruh episode tanpa alasan.
- Jangan menyimpan API key, token, password, atau kredensial di repository.
- Catat lisensi model, LoRA, musik, font, dan aset sebelum digunakan untuk publikasi.

## Lisensi

Belum ditentukan. Pilih lisensi untuk repo ini sebelum dipublikasikan.
