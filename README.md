# Anime AI Production Studio

Kerangka awal untuk membangun pipeline produksi video anime berbantuan AI, mulai dari ide cerita hingga video final.

## Status

Ini adalah **starter scaffold**, bukan aplikasi produksi yang sudah terpasang. Belum ada model AI, API key, layanan berbayar, atau dependensi rendering yang dijalankan.

## Alur produksi

1. Ide cerita dan premis
2. Naskah, dialog, dan pembagian episode
3. Character Bible dan panduan konsistensi visual
4. Storyboard dan spesifikasi setiap scene
5. Generasi gambar karakter dan latar
6. Animasi image-to-video / text-to-video
7. Voice-over dan dialog
8. Musik latar, ambience, dan sound effects
9. Editing, subtitle, compositing, dan color finishing
10. Pemeriksaan kualitas dan export MP4

## Prinsip proyek

- Utamakan open-source dan opsi gratis.
- Jangan panggil API berbayar, membeli kredit, atau menjalankan generasi cloud tanpa persetujuan pemilik proyek.
- Simpan prompt, storyboard, dan spesifikasi scene dalam file agar bisa digunakan ulang.
- Revisi hanya scene yang bermasalah; hindari membuat ulang seluruh episode tanpa alasan.
- Jangan menyimpan API key, token, password, atau kredensial di repository.
- Catat lisensi model, LoRA, musik, font, dan aset sebelum digunakan untuk publikasi.

## Folder

- `docs/`: panduan pipeline dan penghematan token.
- `templates/`: template cerita, karakter, storyboard, scene, dan audio.
- `workflows/`: dokumentasi workflow generasi yang nanti dipilih.
- `assets/`: tempat aset produksi (gunakan penyimpanan terpisah untuk file video/model besar).

## Mulai

Baca `PROJECT_BIBLE.md`, kemudian `docs/PIPELINE.md` dan `docs/TOKEN_BUDGET.md`.
