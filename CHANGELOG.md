# Changelog — CanCut Studio

Semua perubahan penting pada **CanCut Studio** (dikembangkan oleh **Vibrain**) dicatat di file ini mengikuti standar [Semantic Versioning](https://semver.org/): `MAJOR.MINOR.PATCH`.

---

## [1.1.12] — 2027-01-01

### Fitur Baru & Perbaikan
- **Export Hardware Android `Media3 / MediaCodec` (Tahap 1 & 2)**:
  - Pipeline export native baru berbasis Jetpack `Media3 Transformer 1.6.1` di Android (`CanCutMedia3Exporter.kt`) yang memanfaatkan VPU hardware (mis. Snapdragon 7s Gen 4 / Redmi Pad 2 Pro) agar export jauh lebih cepat dan dingin.
  - **Tahap 1:** Multi-klip video/gambar berurutan, trim, resize/fit, rotate/flip, mixing track Audio terpisah dengan `GainAudioProcessor`, dan encoding hardware H.264/AAC dengan bitrate eksplisit.
  - **Tahap 2:** Render **teks & subtitle via GPU `BitmapOverlay` + `OverlayEffect`** dengan cache frame statis.
  - Otomatis fallback ke FFmpeg apabila proyek memakai overlay PIP, efek atmosfer prosedural `.mov`, blend mode, chroma key, mask, perubahan kecepatan, atau bila terjadi error codec perangkat.
- **Perbaikan Total Text-to-Voice (Edge TTS)**:
  - Mengganti `msedge-tts` dengan klien WebSocket pure-Rust baru (`cap-ai/src/edge_tts.rs`) yang memprioritaskan **IPv4** (mengatasi koneksi IPv6 putus `WinError 64`), mengirim `Cookie: muid=...` + timestamp UTC format JS, koreksi *clock skew* otomatis pada HTTP `403`, chunking `750` karakter, idle read timeout `20s`, serta memangkas ukuran binary ~`800 KB` (melepas `msedge-tts`, `ureq`, `reqwest 0.13`, `aws-lc-sys`).
- **Audio Meter Stereo Real-Time (L/R dBFS)**:
  - Bar VU meter vertikal di samping preview player (`-60 dB` s/d `0 dB`, gradasi hijau → kuning → merah, *peak hold*, indikator *clip* merah klik-untuk-reset) untuk Windows & Android.
- **6 Bahasa UI Offline (100% Paritas)**:
  - Indonesia (`ID`), English (`EN`), Español (`ES`), Français (`FR`), Jawa (`JV`), & Sunda (`SU`) dengan deteksi otomatis bahasa sistem + switcher di TopBar, Mobile Header, & Settings.
- **Anti-Blink Playback & Perbaikan Audit**:
  - Guard seek video (`readyState >= 1 && !seeking`), toleransi drift playback `0.6s`, dan cache frame terakhir (`lastVideoFrameMap`) agar preview tidak berkedip saat diedit/diputar.
  - **Fade-in / fade-out audio** pada track utama (`Main`) kini ikut di-export, plus bitrate eksplisit (`-b:v`, `-maxrate`, `-bufsize`) untuk seluruh encoder hardware FFmpeg.
  - Pencegahan *cache poisoning* pada TTS (`len() > 256` + cek fallback `.mp3`) & built-in SFX (`len() > 44`).
  - `ai_generate_tts` mencari/membuat track `TrackKind::Audio` otomatis (tidak hardcode `"track_audio"`), `ai_preview_tts` mengompres WAV `> 2 MB` ke MP3 `64k`, dan `SKIP_TAGS` SVG di `domTranslator.ts` memakai `tagName.toUpperCase()`.

### Paket Distribusi
- Windows Installer (`CanCut_1.1.12_x64-setup.exe` — 5.59 MB)
- Windows Portable (`CanCut_1.1.12_Windows_Portable.zip` — 7.43 MB)
- Android ARM64 APK (`CanCut_1.1.12_arm64.apk` — 16.29 MB)

---

## [1.1.11] — 2026-12-31

### Fitur Baru
- **55 Thumbnail Ilustrasi Sinematik WebP (`418,6 KB`)**:
  - **35 Effects**: Pratinjau visual langsung untuk kabut, hujan, petir, salju, bara api, *old film*, *vintage projector*, VHS, *scanline*, *RGB glitch*, *neon edges*, *halftone*, *pixelate*, *ripple*, *sinewave*, sampai *mirror split*.
  - **16 Transitions**: Pratinjau transisi *Scene A* (danau pegunungan senja) → *Scene B* (cityscape neon malam di tepi air) sesuai pola tiap transisi.
  - **Fallback 20 Filters & 12 Splice / Blend Mode**: Tab **Filters** memakai ilustrasi `base_filter.webp` saat project belum punya media (tetap memakai frame video/gambar user jika ada). Kartu **Splice / Blend Mode** memakai `splice_base.webp` + `splice_overlay.webp` dengan `mix-blend-mode` live.
- **Animasi Hover Live 60fps (`0 KB` Tambahan)**:
  - Hover kartu **Transitions** memutar animasi *Scene A → Scene B* loop `1.35s` (`crossfade`, `fade_black`, `fade_white`, `slide_*`, `wipe_left`, `flare_wipe`, `circle_open`, `comic_cut`, `cross_zoom`, `zoom_blur`, `glitch_cut`, `mosaic_wipe`, `lens_distort`, `brush_cut`).
  - Hover kartu **Effects** memutar preview gerak GPU CSS untuk hujan, salju, bara api, kabut mengalir, kilat/flash, VHS/scanline, *camera shake*, *RGB glitch*, *old film flicker*, gelombang, *blur*, *vignette*, dan *neon glow*.
  - Hemat sumber daya (`loading="lazy"`, diam saat tidak di-hover), fallback ikon otomatis, & menghormati `prefers-reduced-motion`.

### Paket Distribusi
- Windows Installer (`CanCut_1.1.11_x64-setup.exe`)
- Windows Portable (`CanCut_1.1.11_Windows_Portable.zip`)
- Android ARM64 APK (`CanCut_1.1.11_arm64.apk`)

---

## [1.1.10] — 2026-12-31

### Fitur Baru
- **Kamus Fonetik Indo (`45.270+` kata) untuk Text-to-Voice Bahasa Indonesia**:
  - Digenerate dari **CMUDict** + filter proteksi homograf & kata asli Indonesia (`id_50k`) sehingga kata seperti `air`, `ban`, `cat`, `data`, `area`, `media`, `video`, `kain`, `baik`, dan `hotel` tetap utuh.
  - Dilengkapi **270+ entri kurasi** (`CanCut → kenkat`, `AI → ei ai`, `update → apdeit`, `download → daunlod`, `preview → priviu`, `dashboard → desybord`, `workflow → werkflou`, dll.) + dukungan **imbuhan tanpa strip** (`diupdate`, `didownload`, `diupload`, `mengupload`, `terdownload`).
  - Engine `O(tokens)` single-pass tokenizer (`OnceLock<HashMap>`) + preview teks penuh yang dibacakan ke TTS + toggle ON/OFF + **Custom Kamus** (`Kata = ejaan`) yang otomatis tersinkron & tersimpan saat **Preview** / **Tambah ke Timeline**.
- **UI Visual `Splice / Blend Mode` Ala CapCut**:
  - Dropdown lama di *Inspector → Video* diganti **12 kartu thumbnail preview live** (*Normal, Darken, Lighten, Filter/Screen, Overlay, Hard, Soft, Multiply, Dodge, Burn, Diff, Excl*) lengkap dengan slider **Intensitas / Opasitas (`0–100%`)** di bawahnya.
- **Tombol `Overlay` Ala CapCut (Mobile & Desktop)**:
  - Tombol **`Overlay`** langsung di dock bawah Mobile (`Add · Edit · Audio · Text · Overlay · Effects · AI`), tombol **`Overlay`** di toolbar Timeline Desktop (aman di Android via WebView picker + guard >200 MB), klik kanan **`Pindah ke Layer Overlay / Utama`**, dan label **`Overlay`** yang selalu terlihat di layar sentuh.
- **Fitur `Hapus Media` (Media Library)**:
  - Tombol **`Trash`** pada setiap kartu media di *Media → Lokal* dengan konfirmasi bila masih dipakai di Timeline, proteksi layer **Locked**, file asli tetap aman di komputer, dan 1× `Ctrl+Z` mengembalikan media beserta klipnya.

### Perbaikan Bug
- **Edge TTS Anti-Gagal**: Auto-split per kalimat (maks ~280 karakter/potongan) yang digabung mulus lewat FFmpeg `concat`, auto-retry **3×** (`450ms → 1100ms`) + fallback bitrate `96k → 48k`, serta sanitasi & escape SSML penuh (tanda kutip, curly quotes, em-dash, zero-width char, BOM, karakter kontrol).
- **Sinkronisasi `Custom Kamus` TTS**: Perubahan di *Custom Kamus* otomatis disimpan saat klik **Preview** atau **Tambah ke Timeline**.
- **Tombol `Overlay` Kartu Media & Android**: Otomatis membuat track `Overlay` bila sempat dihapus & memakai WebView picker aman di Android.
- **Preview VoiceFX**: Audio preview 6 detik otomatis berhenti saat berpindah klip.
- **Auto-flush Draft Auto Caption**: Event `cancut:flush-drafts` menyimpan ketikan `< 280 ms` terakhir sebelum `Ctrl+S` / `Save As` / `Export`.
- **Pembersihan Compiler Warning**: Workspace Rust kini **0 warning**.

### Paket Distribusi
- Windows Installer (`CanCut_1.1.10_x64-setup.exe`)
- Windows Portable (`CanCut_1.1.10_Windows_Portable.zip`)
- Android ARM64 APK (`CanCut_1.1.10_arm64.apk`)

---

## [1.1.9] — 2026-12-31

### Fitur Baru
- **Clean (RNNoise) & 15 Efek Voice Changer DSP (Pure-Rust / Adaptasi VoiceRust)**:
  - Crate baru `cap-audio-fx` menggunakan `nnnoiseless` (RNNoise 48 kHz) + 14 efek DSP (*Clean, Natural, Bass/Berat, Monster/Gaib, Whisper/Bisik, Cave/Gua, Echo/Gema, Radio Tua, Robot, Cyborg, Alien, Helium, Chipmunk, Underwater, Distortion*), 100% lokal tanpa upload internet (dan tanpa butuh FFmpeg untuk file WAV 48 kHz).
  - Terkunci otomatis pada klip Video (dilengkapi tombol 1-klik **Pisahkan Audio ke Layer Audio** agar file video asli tetap aman) dan aktif hanya pada layer Audio terpisah.
  - Dilengkapi 4 slider parameter dinamis per preset, **Preview (6 dtk)**, dan **Terapkan ke Klip** (`Ctrl+Z` untuk batal).
  - Kartu *Reduce Noise Klasik (FFmpeg)* tetap tersedia sebagai opsi tambahan.

### Perbaikan Bug
- **Perbaikan `Pisahkan Audio` (Audio Video Masih Bunyi)**: Klip video asli kini otomatis dibisukan (`audio.muted = true`) baik di **Preview** maupun **Export**, posisi potong (`source_in_ticks`, `duration_ticks`), `speed`, `volume`, dan `fade` ikut sinkron dengan klip video, dan ikon **Mute** merah dipindah ke sebelah kiri nama file di Timeline agar selalu terlihat di klip panjang.
- **Perbaikan Kursor Lompat di Editor Auto Caption & Teks**: Menambahkan komponen `DraftTextField` (local draft state + debounce 280 ms + auto-flush saat `blur`/`Enter`/ganti klip) di **Inline Auto Caption Editor** dan **Inspector → Tab Teks**.
- **Sinkronisasi Kata Karaoke Auto Caption (`text.words`)**: `cap-doc::UpdateTextData` kini otomatis memperbarui array `words` saat teks diedit — mempertahankan timestamp asli Whisper bila jumlah kata sama, atau mendistribusikan ulang secara proporsional bila jumlah kata berubah — sehingga **Preview Canvas & Export MP4** selalu sinkron.

### Paket Distribusi
- Windows Installer (`CanCut_1.1.9_x64-setup.exe`)
- Windows Portable (`CanCut_1.1.9_Windows_Portable.zip`)
- Android ARM64 APK (`CanCut_1.1.9_arm64.apk`)

---

## [1.1.8] — 2026-12-31

### Fitur Baru & Perbaikan
- **Teleprompter (Mode Audio & Video Kamera)**:
  - Tombol **`Prompter`** di toolbar Timeline (di kanan **`Rekam`**) membuka panel mengambang di atas Preview yang bisa di-drag, lengkap dengan tombol **`Timeline`** (otomatis memuat semua klip teks), **`Edit`**, slider **Kecepatan**, **Ukuran Font**, **Transparansi Latar**, **Mirror**, dan **Countdown 3-2-1**.
  - **Mode Video + Audio (Kamera):** Mendukung pemilihan webcam saat tersedia lebih dari 1 kamera dengan jaminan **hanya 1 webcam aktif** pada satu waktu, preview mirror terpisah dari file rekaman, pilihan mikrofon, serta streaming chunk ke disk (otomatis konversi `.webm` → `.mp4` via FFmpeg).
  - **RAM Guard Otomatis:** Mendeteksi RAM perangkat (`GlobalMemoryStatusEx` di Windows min. 4 GB, `/proc/meminfo` di Android min. 8 GB) dan menonaktifkan mode Video secara aman bila RAM tidak mencukupi agar aplikasi tidak crash.
- **Reduce Noise (Peredam Bising)**:
  - Mengaktifkan `noiseSuppression`, `echoCancellation`, dan `autoGainControl` otomatis saat merekam Voice-Over maupun kamera.
  - Menambahkan kontrol **Reduce Noise** (`0%`–`100%`, `highpass=f=80` + `FFmpeg afftdn`) di **Inspector → tab Audio** untuk Export MP4, plus tombol **`Terapkan ke File (Preview & Export)`** untuk membakar salinan 48 kHz WAV bersih (bisa di-`Ctrl+Z`).
- **Perbaikan Pixabay Stock & API Keys**:
  - Validasi HTTP status error (`400`/`401`/`403`/`429`) di `search_pixabay_stock` dengan pesan error Bahasa Indonesia yang jelas di dalam panel Stock.
  - Menambahkan tombol **`+ Import`** pada setiap kartu hasil Pixabay untuk mengunduh langsung ke Media Library.
  - Memperbaiki tombol **`Simpan`** di Settings agar input kosong tidak menghapus API key diam-diam, serta menambahkan tombol **`Hapus`** terpisah.
- **Guard Ukuran File Android**:
  - Menambahkan batas peringatan untuk import WebView >200 MB di Android agar terhindar dari crash `NotReadableError`.

### Paket Distribusi
- Windows Installer (`CanCut_1.1.8_x64-setup.exe`)
- Windows Portable (`CanCut_1.1.8_Windows_Portable.zip`)
- Android ARM64 APK (`CanCut_1.1.8_arm64.apk`)

---

## [1.1.7] — 2026-12-30

### Perbaikan
- **Perbaikan Tampilan Full-Frame / Safe Area di Android (15/16/17+)**:
  - Menambahkan `ViewCompat.setOnApplyWindowInsetsListener` di `MainActivity.kt` untuk `WindowInsetsCompat.Type.systemBars() | displayCutout()` sehingga WebView tidak lagi tertutup status bar atas, camera cutout/poni, maupun navigation/gesture bar bawah.
  - Menambahkan `viewport-fit=cover` pada `index.html`.
  - Seluruh tombol atas (Menu, Save, Export) dan bawah (dock/timeline) kini aman diklik di HP maupun tablet Android.
- **Rilis Terpadu Windows & Android v1.1.7**:
  - Windows Installer & Portable disamakan ke versi `1.1.7` (memuat seluruh peningkatan `v1.1.6`: TTS 48 kHz WAV + 6 preset tone & Pitch/Gema, auto-detect FFmpeg untuk *Pisahkan Audio*, serta scrollbar horizontal timeline 11px).

### Paket Distribusi
- Windows Installer (`CanCut_1.1.7_x64-setup.exe`)
- Windows Portable (`CanCut_1.1.7_Windows_Portable.zip`)
- Android ARM64 APK (`CanCut_1.1.7_arm64.apk`)

---

## [1.1.6] — 2026-12-30

### Fitur Baru & Perbaikan
- **Perbaikan Text to Voice Kepotong di Timeline**:
  - Output Edge Neural TTS ditingkatkan ke **96 kbps MP3**, lalu dikonversi otomatis ke **48 kHz mono PCM WAV** via FFmpeg sehingga durasi akurat per-sampel dan bebas glitch seek di WebView2.
  - Sinkronisasi audio di `PlayerViewport` diperbaiki (`readyState >= 2`, cek `!seeking`, toleransi drift `0.55s`) agar suku kata tidak terpotong saat buffering singkat.
- **Kontrol Tone Suara TTS (Pitch Neural + EQ/Echo FFmpeg)**:
  - Menambahkan 6 preset tone suara di tab **Text → Text to Voice** dan **Inspector Klip Teks**: `Normal`, `Berat / Dalang`, `Lembut / Haru`, `Bisikan Horor`, `Gaib / Hantu`, dan `Arsip / Radio`.
  - Menambahkan slider manual **Pitch (`-40 Hz` s.d. `+40 Hz`)** dan **Gema / Echo (`0%`–`100%`)** di panel Text to Voice.
- **Perbaikan Fitur Pisahkan Audio (`FFmpeg program not found`)**:
  - `resolve_binary()` kini otomatis memindai folder sidecar, `PATH`, WinGet Links/Packages (`Gyan.FFmpeg`), Scoop, Chocolatey, dan folder standar (`C:\ffmpeg\bin`, dll.), disertai pesan error Bahasa Indonesia yang jelas bila FFmpeg belum terpasang.
- **Scrollbar Horizontal Timeline Lebih Jelas**:
  - Menambahkan horizontal scrollbar 11px yang selalu terlihat & mudah digeser pada area timeline (terdukung di Dark & Light mode), plus dukungan scroll horizontal otomatis memakai mouse wheel saat tidak ada overflow vertikal atau dengan `Shift+Scroll`.

### Paket Distribusi
- Windows Installer (`CanCut_1.1.6_x64-setup.exe`)
- Windows Portable (`CanCut_1.1.6_Windows_Portable.zip`)

---

## [1.1.5] — 2026-12-30

### Fitur Baru & Peningkatan
- **Text to Voice (Edge Neural TTS — Gratis)**:
  - Tambahkan voiceover & narasi otomatis langsung dari tab **Teks → Text to Voice** maupun dari **Inspector Klip Teks** (`Buat Suara ke Timeline`).
  - Mendukung suara neural Indonesia (`Gadis`, `Ardi`), English, Melayu, Arabic, Japanese, dan Korean, lengkap dengan pengatur kecepatan bicara (`0.70x`–`1.50x`) serta tombol **Preview** sebelum dimasukkan ke timeline.
- **Perbaikan Stabilitas File Besar (>2 GB)**:
  - Streaming HTTP Range pada `capmedia://` (maksimal 4 MB/chunk, asinkron), streaming waveform 64 KB, dan percepatan filmstrip (`-skip_frame nokey`) untuk mencegah crash OOM saat membuka video >2 GB.

### Paket Distribusi
- Windows Installer (`CanCut_1.1.5_x64-setup.exe`)
- Windows Portable (`CanCut_1.1.5_Windows_Portable.zip`)
- Android ARM64 APK (`CanCut_1.1.5_arm64.apk`)

---

## [1.1.4] — 2026-12-29

### Perbaikan & Peningkatan
- **Perbaikan Crash saat Membuka File Media Besar (>2 GB)**:
  - Membatasi ukuran chunk HTTP Range pada custom protocol `capmedia://` (maksimal 4 MB per respons) agar permintaan range besar tidak mengalokasikan memori berlebih (OOM crash).
  - Memperbaiki parsing suffix byte-range (`bytes=-N`), menangani offset di luar batas dengan `416 Range Not Satisfiable`, serta menangani `HEAD` dan `OPTIONS` tanpa membaca isi file.
  - Mengubah handler `capmedia://` menjadi asinkron (`register_asynchronous_uri_scheme_protocol`) agar I/O disk tidak memblokir thread UI.
  - Mengubah `generate_waveform_peaks` ke mode streaming chunk 64 KB sehingga penggunaan RAM tetap rendah untuk video panjang, serta mempercepat `generate_filmstrip` dengan `-skip_frame nokey` untuk video >30 detik.

### Paket Distribusi
- Windows Installer (`CanCut_1.1.4_x64-setup.exe`)
- Windows Portable (`CanCut_1.1.4_Windows_Portable.zip`)
- Android ARM64 APK (`CanCut_1.1.4_arm64.apk`)

---

## [1.1.3] — 2026-12-05

### Perbaikan & Peningkatan
- **Perbaikan Export MP4 untuk Teks & Animasi Auto Caption**:
  - Export MP4 kini mempertahankan **font family, font weight, background box (`rgba`/`hex`), shadow & efek glow `neon`, serta transform klip teks (scale, rotasi, opasitas)**.
  - **Highlight kata-per-kata Auto Caption (`active_word_color`)** beserta animasi **`pop`**, **`karaoke`**, **`wordBox`**, **`neon`**, **`typewriter`**, **`fade`**, **`slideUp`**, **`bounce`**, serta animasi In/Out klip teks kini ikut terekam mulus di hasil MP4.
- **Perbaikan Lokasi & Nama File Save Project (`.cut`)**:
  - Proyek yang belum tersimpan ke disk kini selalu mengikuti **Folder Proyek Default terbaru di Settings** serta **Nama Proyek terbaru di TopBar** saat tekan `Ctrl+S` / **Simpan Proyek** (tidak lagi nyasar ke folder lama atau terkunci sebagai `Untitled_Project.cut`).
- **Perbaikan Efek `rgb_glitch` / `rgb_shift` saat Export**:
  - Menambahkan konversi `format=rgba` sebelum `rgbashift` agar export tidak gagal di build FFmpeg tertentu.

### Paket Distribusi
- Windows Installer (`CanCut_1.1.3_x64-setup.exe`)
- Windows Portable (`CanCut_1.1.3_Windows_Portable.zip`)
- Android ARM64 APK (`CanCut_1.1.3_arm64.apk`)

---

## [1.1.2] — 2026-12-04

### Perbaikan & Peningkatan
- **Format File Proyek Tunggal `.cut`**:
  - Proyek kini disimpan sebagai 1 file tunggal (`.cut`, contoh `Vlog_Liburan.cut`) agar mudah dicari, dicopy, dan dibuka langsung di Windows Explorer maupun tab **Buka Proyek**.
  - **Simpan Sebagai (`Ctrl+Shift+S`)** memakai dialog *Save File* `.cut` standar Windows; **Buka Proyek (`Ctrl+O`)** otomatis mengarah ke folder penyimpanan sebenarnya dan memindai semua file `.cut` & folder `.capproj` lama (100% kompatibel mundur).
- **Upscale Export 1080p & 4K Lebih Tajam (`Lanczos`)**:
  - Pipeline scaling FFmpeg ditingkatkan ke `flags=lanczos` agar hasil export 720p → 1080p maupun 4K lebih jernih dan detail.

### Paket Distribusi
- Windows Installer (`CanCut_1.1.2_x64-setup.exe`)
- Windows Portable (`CanCut_1.1.2_Windows_Portable.zip`)
- Android ARM64 APK (`CanCut_1.1.2_arm64.apk`)

---

## [1.1.1] — 2026-12-04

### Fitur Baru
- **In-App Auto-Update & Silent Auto-Install**:
  - **Windows**: Download installer langsung di dalam CanCut dengan progress bar real-time, auto-save proyek aktif, tutup otomatis, silent install (`/S`), lalu **CanCut versi baru terbuka kembali secara otomatis** tanpa perlu buka browser.
  - **Android**: Download APK langsung di dalam aplikasi dengan progress bar, lalu langsung memunculkan popup native **Android Package Installer** (`REQUEST_INSTALL_PACKAGES` + `FileProvider`) tanpa keluar ke browser.

### Paket Distribusi
- Windows Installer (`CanCut_1.1.1_x64-setup.exe`)
- Windows Portable (`CanCut_1.1.1_Windows_Portable.zip`)
- Android ARM64 APK (`CanCut_1.1.1_arm64.apk`)

---

## [1.1.0] — 2026-12-04

### Fitur Baru
- **My Template (Template Global Lintas Proyek untuk Video, Audio & Overlay Logo/Watermark/Stiker)**:
  - Potong/trim klip **Video** atau **Audio** di Timeline, lalu klik **Simpan ke My Template** (di panel Inspector atau klik kanan klip) untuk menyimpannya sebagai file fisik mandiri di folder global CanCut — bisa langsung dipakai di proyek lain tanpa perlu import atau potong ulang.
  - Mendukung penyimpanan **Overlay Logo, Watermark & Stiker (PNG/JPG/WebP)** lengkap dengan posisi, skala, rotasi, dan opasitas terakhirnya.
  - Sub-tab **`My Template`** baru di **Library → Media** dengan filter (`Semua`, `Video`, `Audio`, `Overlay/Logo`), pencarian, rename, hapus, drag-and-drop ke Timeline, serta tombol **Buka Folder Template**.
- **Deteksi Auto-Update Otomatis**:
  - Aplikasi memeriksa pembaruan otomatis di latar belakang setiap kali dibuka (dilewati diam-diam jika sedang offline).
  - Notifikasi halus **`Update vX.Y.Z`** di TopBar serta kartu **Pembaruan Aplikasi** & tombol **Cek Update** manual di **Pengaturan → Tentang** dengan link download langsung sesuai OS (Windows / Android).

### Perbaikan & Peningkatan
- **Perbaikan Lokasi Simpan Proyek (`Ctrl+S`)**: Proyek yang masih berada di folder bawaan kini otomatis disimpan ke **Folder Proyek Default** yang diatur di Settings saat disimpan manual; notifikasi simpan menampilkan path lengkap file, serta tersedia tombol **Buka Folder Proyek** di `Menu ▾` dan di *Settings*.
- **Zoom Timeline Adaptif hingga 60+ Menit**:
  - Rentang zoom diperluas hingga `0.2 px/detik` (mampu menampilkan seluruh video berdurasi **60+ menit** dalam 1 layar) dengan slider & tombol `-` / `+` / `Ctrl+Scroll` berskala logaritmik yang halus.
  - Ditambahkan tombol **Pas Layar (`Shift+Z`)** untuk menyesuaikan seluruh timeline agar pas terlihat penuh di layar dalam 1 klik.
  - Skala angka ruler adaptif otomatis (`1s` s.d. `15:00`) agar tidak pernah bertumpuk saat zoom-out jauh.

### Paket Distribusi
- Windows Installer (`CanCut_1.1.0_x64-setup.exe`)
- Windows Portable (`CanCut_1.1.0_Windows_Portable.zip`)
- Android ARM64 APK (`CanCut_1.1.0_arm64.apk`)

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
