# Pipeline Produksi

## Tahap 1 — Development cerita

Input: ide, genre, target penonton, durasi, format.
Output: logline, premis, sinopsis, struktur cerita, naskah, dialog, dan daftar karakter.

## Tahap 2 — Character & world design

Output: Character Bible, variasi ekspresi/pose, kostum, palet warna, lokasi, properti, dan panduan kontinuitas.

## Tahap 3 — Storyboard

Output: daftar scene berurutan, komposisi kamera, aksi, dialog, durasi, transisi, dan kebutuhan aset.

## Tahap 4 — Asset generation

Buat ilustrasi karakter, background, props, dan keyframe. Catat model, versi workflow, seed, serta lisensi.

## Tahap 5 — Animation

Ubah keyframe/gambar menjadi klip. Periksa kontinuitas, gerakan, artefak, dan durasi. Render ulang hanya klip yang gagal.

## Tahap 6 — Audio

Buat/rekam dialog dan VO. Susun musik, ambience, dan SFX terpisah. Catat timestamp serta sumber/lisensi audio.

## Tahap 7 — Edit & composite

Gabungkan klip, audio, subtitle, transisi, efek, dan color finishing. Simpan project edit agar bisa direvisi.

## Tahap 8 — Quality control & export

Tonton hasil penuh, periksa sinkronisasi dan audio, lalu export MP4 sesuai preset proyek. Simpan catatan versi final.

## Status tahapan

Setiap tahap harus memiliki status: `not_started`, `in_progress`, `needs_review`, `approved`, atau `blocked`.

## Peta tahap ke template

| Tahap | Template | Lokasi hasil isian |
|---|---|---|
| 1 | `project_brief.md`, `story_outline.md` | `projects/<ID>/` |
| 2 | `character_bible.json`, `location_bible.json` | `projects/<ID>/characters/`, `projects/<ID>/locations/` |
| 3 | `storyboard.json`, `scene_spec.json` | `projects/<ID>/episodes/<EP>/` |
| 4-5 | `scene_spec.json` (bagian `generation`) | `projects/<ID>/episodes/<EP>/scenes/` |
| 6 | `audio_plan.json` | `projects/<ID>/episodes/<EP>/` |
