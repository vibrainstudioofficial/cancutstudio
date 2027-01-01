<p align="center">
  <img src="./cancut-logo.png" alt="CanCut Studio" width="110" />
</p>

<h1 align="center">CanCut Studio v1.1.12</h1>

<p align="center">
  <strong>Ringan, Modern, Cross-Platform Video Editor oleh Vibrain (Windows &amp; Android)</strong><br/>
  Soft Blush Light Mode &amp; Soft Matte Dark Mode — 100% lokal &amp; tanpa watermark.<br/>
  🌐 <a href="https://cancut.vibrain.id">cancut.vibrain.id</a> · 📋 <a href="./CHANGELOG.md">Changelog</a> · 📦 <a href="../../releases/latest">Download v1.1.12</a>
</p>


> [!NOTE]
> **Catatan nama dan independensi proyek**
>
> Saat ini terdapat dua proyek perangkat lunak berbeda yang menggunakan nama **CanCut**:
> - **CanCut Studio** — dikembangkan dan diterbitkan oleh **Vibrain**, melalui repository ini: [vibrainstudioofficial/cancutstudio](https://github.com/vibrainstudioofficial/cancutstudio).
> - **CanCut** — proyek terpisah yang dikembangkan oleh **thumanggors** dan mencantumkan **© 2026 Vexana Digital** pada repository resminya: [thumanggors/cancut](https://github.com/thumanggors/cancut).
>
> **CanCut Studio by Vibrain bukan bagian dari, tidak dikembangkan bersama, tidak berafiliasi, dan tidak mewakili proyek CanCut milik thumanggors / Vexana Digital.** Keduanya merupakan proyek independen dengan pengembang, repository, implementasi, dan arah pengembangan masing-masing.
>
> Kesamaan nama bukan berarti kedua proyek memiliki hubungan atau kepemilikan yang sama. Untuk menghindari kekeliruan, pastikan Anda mengunduh CanCut Studio melalui [cancut.vibrain.id](https://cancut.vibrain.id) atau halaman [GitHub Releases resmi Vibrain](https://github.com/vibrainstudioofficial/cancutstudio/releases/latest).

---

## Unduh CanCut Studio v1.1.12

Pilih paket sesuai perangkatmu di halaman **[Releases](../../releases/latest)**:

| Platform | Jenis Paket | File | Ukuran | Keterangan |
| :--- | :--- | :--- | :--- | :--- |
| **Windows (64-bit)** | **Installer** | `CanCut_1.1.12_x64-setup.exe` | 5,79 MB | Instalasi otomatis + shortcut Start Menu &amp; Desktop |
| **Windows (64-bit)** | **Portable** | `CanCut_1.1.12_Windows_Portable.zip` | 7,67 MB | Ekstrak lalu langsung jalankan `CanCut.exe` tanpa install |
| **Android (ARM64)** | **APK** | `CanCut_1.1.12_arm64.apk` | 16,55 MB | Untuk tablet &amp; HP Android 8.0+ (safe area, Overlay &amp; Teleprompter) |

---

## Fitur Utama
- **6 Bahasa Offline (Paritas 100% — 493 Key)**: **Bahasa Indonesia (`ID`)**, **English (`EN`)**, **Español (`ES`)**, **Français (`FR`)**, **Basa Jawa (`JV`)**, dan **Basa Sunda (`SU`)** + auto-detect sistem &amp; switcher instan.
- **Perbaikan Video *Blink* Saat Playback**: Guard seek-storm `<video>`, `projectRef` loop stabil, dan cache frame terakhir (`lastVideoFrameMap`).
- **55 Thumbnail Ilustrasi Sinematik WebP &amp; Animasi Hover Live 60fps**: Pratinjau visual baru untuk **35 Effects**, **16 Transitions** (*Scene A → Scene B* loop `1.35s` saat hover), fallback **20 Filters**, dan **12 Splice / Blend Mode** (total cuma `418,6 KB`, `loading="lazy"`, `prefers-reduced-motion`).
- **Text-to-Voice + Kamus Fonetik Indo (`45.270+` kata)**: Edge Neural TTS dengan auto-split kalimat (~280 karakter), auto-retry 3×, sanitasi SSML penuh, kamus fonetik Indo–Inggris (`CMUDict` difilter kata Indonesia + 270+ entri kurasi + imbuhan tanpa strip), preview teks penuh, &amp; **Custom Kamus** tersinkron otomatis.
- **UI Visual `Splice / Blend Mode` Ala CapCut**: 12 kartu thumbnail live (*Normal, Darken, Lighten, Filter/Screen, Overlay, Hard, Soft, Multiply, Dodge, Burn, Diff, Excl*) + slider **Intensitas / Opasitas**.
- **Tombol `Overlay` Ala CapCut &amp; `Hapus Media`**: Dock Mobile &amp; toolbar Timeline Desktop, klik kanan *Pindah ke Layer Overlay / Utama*, dan tombol `Trash` hapus media di Library (aman + proteksi layer Locked + `Ctrl+Z`).
- **Clean (RNNoise) &amp; 15 Efek Voice Changer DSP (Pure-Rust)**: Adaptasi VoiceRust (MIT) dengan `nnnoiseless` 48 kHz + 14 efek DSP — terkunci di klip Video (tombol 1-klik **Pisahkan Audio**) dan aktif khusus di layer Audio terpisah.
- **Teleprompter (Mode Audio &amp; Video Kamera)**: Tombol `Prompter` di toolbar Timeline dengan teks otomatis dari Timeline, countdown 3-2-1, multi-webcam (1 aktif), streaming rekaman ke MP4, dan RAM Guard otomatis.
- **Auto Caption Offline &amp; Sinkronisasi Karaoke**: Transkripsi Whisper offline, editor teks tanpa loncat kursor, auto-flush sebelum Save/Export, dan otomatis menyinkronkan kata karaoke `text.words`.
- **Dual Mode Estetik**: **Soft Blush Pink-White (Light)** &amp; **Soft Matte (Dark)** dengan 1 klik.

---

## Cara Install
- **Windows Installer**: Jalankan `CanCut_1.1.12_x64-setup.exe` dan ikuti petunjuk di layar.
- **Windows Portable**: Ekstrak `CanCut_1.1.12_Windows_Portable.zip` ke satu folder, lalu klik ganda `CanCut.exe` *(pastikan `WebView2Loader.dll` tetap berada di folder yang sama)*.
- **Android**: Unduh `CanCut_1.1.12_arm64.apk` di perangkat Android, aktifkan *"Izinkan dari sumber ini"* jika diminta, lalu install.

> Lihat riwayat perubahan lengkap di [CHANGELOG.md](./CHANGELOG.md).

---

<p align="center">Dibuat dengan ♥ oleh <strong>Vibrain</strong> · <a href="https://cancut.vibrain.id">cancut.vibrain.id</a></p>
