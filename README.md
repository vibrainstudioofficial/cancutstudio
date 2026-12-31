<p align="center">
  <img src="./cancut-logo.png" alt="CanCut Studio" width="110" />
</p>

<h1 align="center">CanCut Studio v1.1.9</h1>

<p align="center">
  <strong>Ringan, Modern, Cross-Platform Video Editor oleh Vibrain (Windows &amp; Android)</strong><br/>
  Soft Blush Light Mode &amp; Soft Matte Dark Mode — 100% lokal &amp; tanpa watermark.<br/>
  🌐 <a href="https://cancut.vibrain.id">cancut.vibrain.id</a> · 📋 <a href="./CHANGELOG.md">Changelog</a> · 📦 <a href="../../releases/latest">Download v1.1.9</a>
</p>

---

## Unduh CanCut Studio v1.1.9

Pilih paket sesuai perangkatmu di halaman **[Releases](../../releases/latest)**:

| Platform | Jenis Paket | File | Ukuran | Keterangan |
| :--- | :--- | :--- | :--- | :--- |
| **Windows (64-bit)** | **Installer** | `CanCut_1.1.9_x64-setup.exe` | 5,10 MB | Instalasi otomatis + shortcut Start Menu &amp; Desktop |
| **Windows (64-bit)** | **Portable** | `CanCut_1.1.9_Windows_Portable.zip` | 6,93 MB | Ekstrak lalu langsung jalankan `CanCut.exe` tanpa install |
| **Android (ARM64)** | **APK** | `CanCut_1.1.9_arm64.apk` | 15,3 MB | Untuk tablet &amp; HP Android 8.0+ (safe area &amp; Teleprompter) |

---

## Fitur Utama
- **Clean (RNNoise) &amp; 15 Efek Voice Changer DSP (Pure-Rust)**: Adaptasi VoiceRust (MIT) dengan `nnnoiseless` 48 kHz + 14 efek DSP (*Natural, Bass, Monster/Gaib, Whisper, Cave, Echo, Radio, Robot, Cyborg, Alien, Helium, Chipmunk, Underwater, Distortion*). Khusus aktif di layer Audio terpisah (terkunci di klip Video dengan tombol 1-klik **Pisahkan Audio**), lengkap dengan **Preview (6 dtk)** &amp; `Ctrl+Z`.
- **Teleprompter (Mode Audio &amp; Video Kamera)**: Tombol `Prompter` di toolbar Timeline dengan teks otomatis dari Timeline, countdown 3-2-1, dukungan multi-webcam (1 webcam aktif sekaligus), streaming rekaman ke MP4, dan RAM Guard otomatis (min. 8 GB di Android / 4 GB di Windows).
- **Text to Voice (Edge Neural TTS) &amp; Kontrol Tone**: 6 preset karakter (*Normal, Dalang, Lembut, Bisikan Horor, Gaib, Arsip*) + slider Pitch &amp; Gema, langsung terkonversi ke 48 kHz WAV jernih.
- **Auto Caption Offline &amp; Sinkronisasi Karaoke**: Transkripsi Whisper offline, editor teks tanpa loncat kursor, dan otomatis menyinkronkan kata karaoke `text.words` di Preview &amp; Export saat diedit.
- **Multi-Layer Timeline**: Tambah layer Video/Overlay, Teks, Efek, dan Audio sesuka hati, lengkap dengan scrollbar horizontal 11px, grouping klip (`Ctrl+G`), &amp; dukungan file besar (&gt;2 GB) via streaming lokal `capmedia://`.
- **Dual Mode Estetik**: **Soft Blush Pink-White (Light)** &amp; **Soft Matte (Dark)** dengan 1 klik.

---

## Cara Install
- **Windows Installer**: Jalankan `CanCut_1.1.9_x64-setup.exe` dan ikuti petunjuk di layar.
- **Windows Portable**: Ekstrak `CanCut_1.1.9_Windows_Portable.zip` ke satu folder, lalu klik ganda `CanCut.exe` *(pastikan `WebView2Loader.dll` tetap berada di folder yang sama)*.
- **Android**: Unduh `CanCut_1.1.9_arm64.apk` di perangkat Android, aktifkan *"Izinkan dari sumber ini"* jika diminta, lalu install.

> Lihat riwayat perubahan lengkap di [CHANGELOG.md](./CHANGELOG.md).

---

<p align="center">Dibuat dengan ♥ oleh <strong>Vibrain</strong> · <a href="https://cancut.vibrain.id">cancut.vibrain.id</a></p>
