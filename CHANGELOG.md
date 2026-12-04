# Changelog — CanCut Studio

Semua perubahan penting pada **CanCut Studio** (dikembangkan oleh **Vibrain**) dicatat di file ini mengikuti standar [Semantic Versioning](https://semver.org/): `MAJOR.MINOR.PATCH`.

---

## [1.0.0] — 2026-12-04

### Fitur Utama
- **Rebranding ke CanCut Studio**: Nama aplikasi, logo lingkaran terkompresi (`cancut-logo.png`), dan splash screen lingkaran (`cancut-icon.png`) untuk Windows & Android.
- **Dual Theme (Soft Blush Light Mode & Soft Matte Dark Mode)**: Toggle 1-klik di TopBar dan menu Pengaturan (`Tampilan & Umum`), dengan warna dominan soft pink-putih yang nyaman di mata.
- **Timeline Multi-Layer**: Tambah dan hapus layer **Video/Overlay**, **Teks**, **Efek**, dan **Audio** sesuai kebutuhan, dengan urutan render atas-ke-bawah yang konsisten di Preview maupun Export.
- **Select All, Blok Area (`S`) & Clip Grouping (`Ctrl+G` / `Ctrl+Shift+G`)**:
  - Pilih klip lewat drag kotak **Blok**, `Ctrl+Klik`, `Shift+Klik`, klik nama layer, atau `Ctrl+A`.
  - Grup klip agar bisa digeser, diduplikasi, diaktifkan/nonaktifkan, dihapus, serta disamakan posisi & gayanya secara bersamaan.
- **Menu Library Ringan & Estetik (Layout CapCut)**:
  - Tab horizontal atas (`Media`, `Text`, `Effects`, `Transisi`, `Filter`) + sidebar kategori kiri.
  - **Media** menyatukan file Lokal (Video, Foto, Audio), Musik, Stock, dan Favorit dalam 1 menu praktis.
  - **30 Template Teks & Judul** (Title, Aesthetic, Promo, Social, News, Vlog, Retro, Gaming, Horror, Trending) + **Auto Caption Offline (Whisper)**.
  - **Filter** dengan preview langsung menggunakan foto/frame dari media proyek.
- **Dukungan Penuh Tablet Android**:
  - UI Tablet memakai layout Desktop Studio responsif.
  - Penyimpanan proyek & import media native Android (`app_data_dir` + fallback metadata tanpa `ffprobe`).
  - Release APK ringan (~13 MB).
- **Halaman Tentang CanCut & Vibrain**: Informasi versi, fitur, dan kredit pengembang di menu Pengaturan (`Tentang`).
- **Penyederhanaan Menu**: Menghapus SFX, Suara AI (TTS), dan CanCut AI Chat agar aplikasi lebih ringan, fokus, dan mudah dirawat.

### Paket Distribusi
- Windows Installer (`CanCut_1.0.0_x64-setup.exe`)
- Windows Portable (`CanCut_1.0.0_Windows_Portable.zip`)
- Android ARM64 APK (`CanCut_1.0.0_arm64.apk`)
