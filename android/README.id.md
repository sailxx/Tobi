[English](README.md) · [العربية](README.ar.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [Čeština](README.cs.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Ελληνικά](README.el.md) · **Bahasa Indonesia** · [Gaeilge](README.ga.md) · [Italiano](README.it.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Polski](README.pl.md) · [Română](README.ro.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Українська](README.uk.md) · [اردو](README.ur.md) · [ئۇيغۇرچە](README.ug.md) · [Tiếng Việt](README.vi.md)

# Tobi untuk Android

Sisi telepon [Tobi](https://github.com/sailxx/Tobi): agen pengkodean Anda sebagai Tobi di ponsel Anda. Menyetujui atau menolak mereka
permintaan izin (Izinkan memerlukan sidik jari atau kunci layar Anda), jawab pertanyaan mereka, ngobrol melalui AI komputer Anda
penyedia layanan, dan simpan sepuluh widget Layar Utama. Gelap secara default dengan warna biru Tobi; terang dan warna ponsel masuk
Pengaturan &gt; Tampilan. Gratis: tanpa iklan, tanpa penagihan, tanpa analisis, tanpa akun.

Berdasarkan [Coucou untuk Android](https://github.com/Louis-CFM/coucou/tree/main/android) oleh Rhytam Biswas (MIT), yang merupakan bagian dari
Coucou oleh Louis Raillé. Karakter, nama, ikon, dan suara Tobi adalah milik Tobi; Coucou tidak digunakan di sini.

## Memasang

1. Unduh `Tobi-Android-<version>.apk` dari [Rilis](https://github.com/sailxx/Tobi/releases) halaman (Android 11 atau lebih baru).
2. Di komputer, Tobi 0.2.0 atau lebih baru: Pengaturan &gt; ponsel Android &gt; nyalakan *Tautan telepon*, Kemudian *Tampilkan kode penyandingan*.
3. Pindai dengan aplikasi (atau tempelkan `tobi://pair` link). Telepon dan komputer pada Wi-Fi yang sama; jauh dari rumah melalui relay Anda sendiri (opsional).

## Widget

Sepuluh untuk dipilih di layar beranda, semuanya dalam satu kartu gelap dengan warna negara yang bersinar: Ringkasan agen, sekilas Tobi,
Semua agen Anda, Tobi, besar, Status satu baris, Persetujuan menunggu, Penggunaan rencana, Selesai hari ini, suasana hati Tobi dan tim Anda. Mereka menunjukkan
nama agen dan kata-kata negara saja; permintaan selalu diputuskan di aplikasi, di balik sidik jari Anda.

## Bangun dan uji

JDK 17 atau 21 dan Android SDK (platform 35). Dari folder ini:

```bash
./gradlew testDebugUnitTest assembleDebug lint
node scripts/gen-strings.mjs --check      # res/values/strings.xml is generated from i18n/app-strings.json
```

`./gradlew assembleRelease` tanda dengan `TOBI_KEYSTORE_FILE`, `TOBI_KEYSTORE_PASSWORD`, `TOBI_KEY_ALIAS` (Dan `TOBI_KEY_PASSWORD`);
tanpa mereka, rilis APK tidak ditandatangani. Kunci tidak pernah ada di repositori. Tanpa komputer: *Coba demonya* di aplikasi, atau
`node tools/dev-desktop.mjs --host <LAN IP>` (komputer palsu).

Sisi desktop adalah `src-tauri/src/phone_link`; protokolnya adalah [dokumen/ ANDROID_LINK.md](../docs/ANDROID_LINK.md), opsional
menyampaikan [dokumen/ RELAY_LINK.md](../docs/RELAY_LINK.md).

## Bahasa

Inggris, Prancis, Spanyol, Portugis Brasil, Cina Sederhana, Hindi, Bengali, Rusia, Indonesia, dan Arab. Bahasa Inggris
sumbernya adalah `i18n/app-strings.json`; `node scripts/gen-strings.mjs` menulis sumber daya.
