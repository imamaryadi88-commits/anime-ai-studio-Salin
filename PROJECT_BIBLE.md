# PROJECT BIBLE — Anime AI Production Studio

## 1. Tujuan

Membangun sistem produksi anime yang dibantu agen AI. Sistem mengelola proses kreatif dan teknis dari konsep sampai video final, dengan keputusan berbayar tetap memerlukan persetujuan manusia.

## 2. Default produksi

- Bahasa naskah: Bahasa Indonesia (dapat diubah per proyek).
- Format vertikal: 9:16 untuk Shorts/Reels/TikTok.
- Format horizontal: 16:9 untuk YouTube/film pendek.
- Frame rate dan resolusi: ditentukan per proyek setelah engine dipilih.
- Durasi: ditentukan per episode.
- Gaya visual: ditentukan di project brief (`templates/project_brief.md`); jangan mengunci gaya sebelum pengguna memilih.

## 3. Aturan kontinuitas

- Setiap karakter utama memiliki ID stabil dan Character Bible.
- Jangan mengubah ciri wajah, rambut, pakaian, proporsi, warna, atau aksesori karakter tanpa revisi yang disetujui.
- Setiap lokasi memiliki deskripsi visual tetap (`templates/location_bible.json`).
- Setiap scene merujuk ID karakter, lokasi, properti, dan versi desain yang digunakan.
- Catat seed, model, LoRA, workflow, dan parameter jika engine mendukungnya.

## 4. Aturan audio

- Dialog, narasi, musik, ambience, dan SFX dicatat sebagai track terpisah.
- Setiap efek suara memiliki timestamp atau rentang waktu.
- Jangan memakai musik atau efek berhak cipta tanpa izin/lisensi yang sesuai.
- Sisakan ruang untuk dialog; atur musik agar tidak menutupi suara utama.

## 5. Quality gates

Sebelum lanjut ke tahap berikutnya, periksa:
- Cerita dan dialog konsisten.
- Karakter dan kostum konsisten antar-scene.
- Tidak ada frame rusak, flicker berlebihan, atau perubahan bentuk yang tidak diinginkan.
- Dialog sinkron dengan adegan.
- Musik dan SFX tidak clipping dan sesuai suasana.
- Subtitle benar dan terbaca.
- Resolusi, rasio aspek, durasi, dan audio final sesuai target.

## 6. Batasan biaya dan keamanan

- Default: mode analisis/dry-run.
- Tidak menjalankan generasi cloud, API berbayar, pembelian kredit, atau deployment berbayar tanpa persetujuan eksplisit.
- Jangan pernah meminta atau menampilkan API key dalam chat atau commit Git.
- Periksa lisensi dan biaya komputasi setiap model/tool sebelum dipakai.

## 7. Konvensi ID dan status

| Jenis | Format | Contoh |
|---|---|---|
| Proyek | `ANIME_###` | ANIME_001 |
| Episode | `EP_###` | EP_001 |
| Scene | `SC_###` | SC_001 |
| Karakter | `CHAR_###` | CHAR_001 |
| Lokasi | `LOC_###` | LOC_001 |
| Track audio | `VO_###`, `BGM_###`, `SFX_###` | VO_001 |
| Workflow | `WF_###` | WF_001 |

- ID tidak diubah setelah dipakai.
- Nilai `status` yang valid: `not_started`, `in_progress`, `needs_review`, `approved`, `blocked`.
