[English](README.md) · [العربية](README.ar.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [Čeština](README.cs.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Ελληνικά](README.el.md) · **Bahasa Indonesia** · [Gaeilge](README.ga.md) · [Italiano](README.it.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Polski](README.pl.md) · [Română](README.ro.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Українська](README.uk.md) · [اردو](README.ur.md) · [ئۇيغۇرچە](README.ug.md) · [Tiếng Việt](README.vi.md)

<div align="center">

<img src="src-tauri/icons/128x128@2x.png" width="128" alt="Tobi">

# Tobi

**Seorang pembantu kecil yang tinggal di bagian atas layar Anda dan mengawasi agen pengkodean AI Anda, di Windows , Linux dan macOS . Aplikasi Android miliknya menghubungkan ponsel Anda melalui jaringan Anda sendiri.**

Tekan `Ctrl+Alt+N` dan Tobi muncul untuk menunjukkan apa yang dilakukan Claude Code: berpikir, membaca, mengedit file, menjalankan perintah. Izinkan atau tolak permintaan agen dalam satu klik, jatuhkan file padanya, ngobrol dengan Claude, baca Telegram, Gmail, dan email lainnya tanpa meninggalkan aktivitas Anda.

**Tidak ada telemetri, tidak ada akun.** Sumber terbuka, Apache 2.0.

<img src="https://img.shields.io/github/v/release/sailxx/Tobi?label=version&color=%232E9BFF" alt="versi">
<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2E9BFF" alt="Windows 10 | 11">
<img src="https://img.shields.io/badge/macOS-11%2B-2E9BFF" alt="macOS 11+">
<img src="https://img.shields.io/badge/Linux-AppImage%20%7C%20deb%20%7C%20rpm-2E9BFF" alt="Linux AppImage | deb | rpm">
<img src="https://img.shields.io/badge/Android-11%2B-2E9BFF" alt="Android 11+">
<img src="https://img.shields.io/badge/Tauri-2-2E9BFF" alt="Tauri 2">
<img src="https://img.shields.io/badge/code-Apache%202.0-2E9BFF" alt="Apache 2.0">
<img src="https://img.shields.io/github/stars/sailxx/Tobi?style=flat&logo=github&color=%232E9BFF" alt="Bintang">

<br>

<img src="assets/readme/hero-en.svg" width="100%" alt="Tobi : pulau di bagian atas layar dengan permintaan izin agen">

<a href="https://github.com/sailxx/Tobi/releases/latest/download/Tobi-Windows-setup.exe"><img src="assets/readme/btn-windows-en.svg" height="52" alt="Unduh untuk Windows"></a>&nbsp; & nbsp;<a href="https://github.com/sailxx/Tobi/releases/latest/download/Tobi-Linux-x86_64.AppImage"><img src="assets/readme/btn-linux-en.svg" height="52" alt="Unduh untuk Linux"></a>&nbsp; & nbsp;<a href="https://github.com/sailxx/Tobi/releases/latest/download/Tobi-macOS-aarch64.dmg"><img src="assets/readme/btn-macos-en.svg" height="52" alt="Unduh untuk macOS"></a>&nbsp; & nbsp;<a href="https://github.com/sailxx/Tobi/releases/latest"><img src="assets/readme/btn-new-en.svg" height="52" alt="Apa yang baru"></a>

</div>

<br>

<img src="assets/readme/features-en.svg" width="100%" alt="Fitur: agen, izin, terminal dan Kode VS, GitHub, obrolan, karakter">

<details>
<summary><b>Lebih lanjut tentang fiturnya</b></summary>

### 🤖 Agen langsung

Claude Code , Codex , Kursor, Gemini CLI , Antigravitasi, Copilot CLI , OpenCode, Amp, Claude Desktop dan banyak lagi. Setiap langkah sesi ditampilkan di jendela: apa yang dibaca, diedit, dan dijalankan oleh agen. Pengeditan file menunjukkan namanya dengan `+N −M`, dan satu klik membuka seluruh perbedaan. Dari perbedaan, **Kode** membuka file di jendelanya sendiri: langsung, dengan nomor baris, warna dan baris baru agen ditandai, dan mode Edit untuk mengubahnya (Ctrl+S menyimpan; jika agen menulis file sementara itu, tidak ada yang ditimpa). Itu hanya membuka file di dalam folder sesi, tidak pernah membuka rahasia seperti `.env` atau kunci, dan hanya menampilkannya di komputer ini. Ketika tugas selesai, Tobi melakukan lompatan kecil yang menyenangkan.

### ✅ Izin dan pertanyaan

Permintaan izin Claude Code disertakan **Izinkan / Tolak / Selalu**. `AskUserQuestion` petunjuknya menunjukkan pilihan mereka tepat di jendela, hingga 4 pertanyaan sekaligus. Kartu tersebut tetap ada sampai Anda menjawab; lipat dan bawa kembali `Ctrl+Alt+A`.

### 🧑Terminal 💻 dan Kode VS

`Ctrl+Alt+T` membawa jendela sesi ke depan. Satu tombol di diff membuka file yang diedit dalam Kode VS.

### 🔌 GitHub dan layanan

Buka PR, permintaan peninjauan, dan status CI di GitHub, ditambah Vercel, Stripe, n8n, Notion, Kirim Ulang, Cal.com, Spotify, dan YouTube Music (pemutar mini: putar dan jeda, berikutnya, sebelumnya, cari, dan volume), masing-masing dalam pil berwarna tersendiri dengan sedikit Tobi. Kunci ada di keystore sistem: Windows Credential Manager, Secret Service di Linux ( GNOME Keyring, KWallet) atau Keychain di macOS .

### 💬 Obrolan dan file

Ngobrol dengan Claude, OpenAI, Gemini, DeepSeek, Qwen, Moonshot atau model lokal ( Ollama , LM Studio) dengan kunci Anda sendiri. Jatuhkan file di jendela: Tobi berubah menjadi sebuah kotak, menelannya dan menjawab pertanyaan tentangnya.

### ✈️ Telegram, email dan WhatsApp (eksperimental)

Obrolan Anda yang belum dibaca di pulau: buka satu untuk membaca pesan terakhirnya dan membalas (Enter mengirim, Shift+Enter memulai baris baru); klik pesan untuk membukanya di jendela yang dapat Anda ubah ukurannya, dengan semua teksnya dapat dipilih, fotonya ( Telegram ), dan tombol untuk menyalin teks atau foto. Telegram masuk dengan akun Anda sendiri melalui id API Anda sendiri (gratis, dari my.telegram.org), nomor telepon dan kode yang dikirimkan Telegram; Gmail masuk dengan klien Google OAuth Anda sendiri (browser membuka halaman Google), mencantumkan email Anda yang belum dibaca, membuka pesan sebagai teks biasa dan memungkinkan Anda membalas, menulis pesan baru, mengarsipkan atau menghapus ke sampah; Kotak surat lainnya (Yandex, Mail.ru, Yahoo, iCloud, atau server Anda sendiri) berfungsi melalui IMAP dengan kata sandi aplikasi; WhatsApp melewati gateway di komputer ini. Semua dinonaktifkan secara default, simpan pesan hanya di memori dan jangan pernah menulisnya di mana pun: **Pengaturan → Integrasi**.

### 🫥 Sembunyikan saat menganggur

Meskipun Tobi tidak menampilkan apa pun, tidak ada yang tertinggal di bagian atas layar. `Ctrl+Alt+N` dan permintaan agen Anda membawanya keluar. Mematikan **Pengaturan → Sembunyikan saat idle** agar dia mengintip ketika penunjuk menyentuh tepi atas.

### 🎭 Karakter

Tobi berkedip, mengikuti kursor, bersorak, tertidur, mengomel saat ditusuk, dan pusing jika terus berjalan. Seret dia ke desktop, atau klik kanan dia untuk lemari; dia juga berdandan sendiri untuk musimnya. Semua 29 suara disintesis dalam kode.

</details>

<br>

<img src="assets/readme/keys-en.svg" width="100%" alt="Pintasan keyboard: buka Tobi, obrolan, permintaan, terminal, pil, suara">

<br>

<img src="assets/readme/states-en.svg" width="100%" alt="Status Tobi: menganggur, berpikir, bekerja, membutuhkan Anda, selesai, tertidur">

<br>

<img src="assets/readme/numbers-en.svg" width="100%" alt="Berdasarkan angka: 9 MB, tanpa telemetri, 10+ agen, 12 bahasa, 29 suara">

<br>

<img src="assets/readme/roadmap-en.svg" width="100%" alt="Peta Jalan: rilis terbaru, apa yang akan terjadi selanjutnya, dan kesenjangan yang diketahui">

<details>
<summary><b>Memasang</b></summary>

**Windows 10 atau 11.** Unduh [`Tobi-Windows-setup.exe`](https://github.com/sailxx/Tobi/releases/latest/download/Tobi-Windows-setup.exe) atau [`Tobi-Windows.msi`](https://github.com/sailxx/Tobi/releases/latest/download/Tobi-Windows.msi). Pemasangnya belum ditandatangani, jadi SmartScreen memperingatkan Anda: **Info lebih lanjut → Tetap jalankan**.

**Linux (x86_64).** Unduh [`Tobi-Linux-x86_64.AppImage`](https://github.com/sailxx/Tobi/releases/latest/download/Tobi-Linux-x86_64.AppImage), `chmod +x` dan jalankan, atau instal `.deb` / `.rpm` dari [melepaskan](https://github.com/sailxx/Tobi/releases/latest). Pulau ini berada di tepi atas sebagai permukaan lapisan cangkang pada KDE , COSMIC dan kompositor wlroots, dan melalui XWayland atau X11 pada GNOME (lihat [Platform](#platforms)).

**macOS 11 atau lebih baru.** Unduh [`Tobi-macOS-aarch64.dmg`](https://github.com/sailxx/Tobi/releases/latest/download/Tobi-macOS-aarch64.dmg) (silikon apel) atau [`Tobi-macOS-x86_64.dmg`](https://github.com/sailxx/Tobi/releases/latest/download/Tobi-macOS-x86_64.dmg) (Intel) dan seret Tobi ke Aplikasi. Aplikasi ini ditandatangani secara ad-hoc dan **tidak diaktakan** (yang memerlukan akun Pengembang Apple berbayar), jadi macOS menolak peluncuran pertama: klik kanan aplikasi dan pilih **Membuka**, atau lari `xattr -dr com.apple.quarantine /Applications/Tobi.app` sekali.

Kemudian buka Tobi (`Ctrl+Alt+N`) → **Pengaturan → Agen** dan sambungkan Claude Code. Tobi membuat cadangan `~/.claude/settings.json` dan menunjukkan perubahannya sebelum menulisnya. Antarmukanya dalam bahasa Rusia secara default; aktifkan **Pengaturan → Bahasa**.

</details>

<a id="platforms"></a>

<details>
<summary><b>Platform dan batasan yang diketahui</b></summary>

CI membangun dan menguji Tobi pada Windows, Ubuntu dan macOS untuk setiap perubahan, dan rilis tersebut membawa ketiganya. **Windows adalah platform tempat Tobi dikembangkan dan digunakan.** Linux telah dijalankan di desktop nyata oleh penggunanya. **Build macOS belum pernah dijalankan di Mac oleh pembuatnya**: itu dikompilasi dan pengujiannya lulus CI , tidak ada lagi yang diklaim. Silakan buka masalah untuk apa pun yang terlihat salah.

| | Windows | Linux | macOS |
|---|---|---|---|
| Pulau, klik-tayang, mata | jajak pendapat kursor | lapisan-shell ( KDE , COSMIC , wlroots), XWayland pada GNOME , X11 | jajak pendapat kursor (belum diuji pada tampilan takik) |
| Kait agen | bernama pipa | Soket Unix masuk `$XDG_RUNTIME_DIR` | Soket Unix masuk `~/Library/Application Support/Tobi` |
| Rahasia | Manajer Kredensial | Dinas Rahasia | Gantungan kunci |
| Baki | area notifikasi | ikon baki (Indikator Aplikasi) | bilah menu |
| Lompatan terminal/jendela (`Ctrl+Alt+T`) | Ya | KWin, X11, kucing | no: membuka folder dalam Kode VS |
| Dikte aliran (tahan tombol) | Ya | Portal X11 dan Wayland | tidak: hanya tombol pilnya |
| Pencatat | mikrofon dan suara sistem | mikrofon dan suara sistem | hanya mikrofon (tidak ada pengambilan suara sistem) |
| Pil Spotify | Ya | MPRIS | TIDAK |
| Pil YouTube Music | ya (aplikasi atau tab browser) | TIDAK | TIDAK |
| Tautan telepon, Telegram, surat, WhatsApp, obrolan | Ya | Ya | ya (dikompilasi; tidak dijalankan di Mac) |
| Pembaruan dalam aplikasi | instal dari kartu | membuka halaman rilis | membuka halaman rilis |
| Penandatanganan | tidak ditandatangani | tidak ada | ad-hoc, tidak diaktakan |

</details>

<details>
<summary><b>Perkembangan</b></summary>

Tauri 2: Karat masuk `src-tauri/`, Skrip Ketik di `src/`, kait agen masuk `hook/`.

```bash
npm install
npm run tauri dev                       # run with hot reload
npm run pack                            # installers in release/
npm test                                # island tests (Node)
cargo test --release --workspace        # Rust tests
```

Membutuhkan Node 24 dan Rust. Windows : MSVC dan Alat Pembuatan Visual Studio dengan C++. Linux : paket GTK /WebKit yang terdaftar di `.github/workflows/ci.yml`. macOS : Alat baris perintah Xcode. A `vX.Y.Z` rilis tag; CI membangun installer pada ketiga sistem.

Ikonnya adalah logo di `assets/logo.png` (dipotong menjadi `src-tauri/icons/`). Suara dan gambar README dihasilkan; jangan mengeditnya dengan tangan:

```bash
npm run sounds                                     # sounds/
cd tools/readme && npm install && node build.mjs   # assets/readme/
```

Tobi didasarkan pada kode [Coucou untuk Windows](https://github.com/louis-cfm/coucou) (MIT , © Louis Raillé, disimpan di dalam [NOTICE.md](NOTICE.md)). Karakter, ikon, dan suaranya adalah miliknya sendiri. Golos Text dan JetBrains Mono pada gambar README berada di bawah Lisensi Font Terbuka SIL 1.1 .

</details>
