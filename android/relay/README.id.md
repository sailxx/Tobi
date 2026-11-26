[English](README.md) · [العربية](README.ar.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [Čeština](README.cs.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Ελληνικά](README.el.md) · **Bahasa Indonesia** · [Gaeilge](README.ga.md) · [Italiano](README.it.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Polski](README.pl.md) · [Română](README.ro.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Українська](README.uk.md) · [اردو](README.ur.md) · [ئۇيغۇرچە](README.ug.md) · [Tiếng Việt](README.vi.md)

# Relai tautan Tobi

Cloudflare Worker kecil tanpa kunci yang memungkinkan *Tobi untuk Android* dan sinkronisasi desktop Tobi melalui internet, dari
jaringan yang berbeda, tanpa VPN dan tanpa Wi-Fi bersama. **Itu terpisah dari milik Louis `relay/`** (yang memegang kunci APN dan
hanya melakukan Aktivitas iPhone Live) dan diterapkan oleh Anda, di akun Cloudflare Anda sendiri.

Kawat ditentukan dalam `docs/RELAY_LINK.md`; alasannya masuk `android/RELAY_PLAN.md`; penerapan langkah demi langkah dan pengujian data telepon-on-seluler telah dilakukan `docs/RELAY_DEPLOY.md`.

## Apa yang bisa dilakukannya, dan apa yang tidak bisa dilakukannya

- Komputer dan telepon terbuka **keluar** WebSockets untuk itu. Ini meneruskan setiap frame biner ke rekan lainnya
  ruangan, apa adanya. Semua yang ada di dalamnya dienkripsi ujung ke ujung oleh kedua aplikasi; **relai tidak pernah melihat kunci konten**.
- Ia tidak menyimpan apa pun (tidak ada KV , tidak ada R2 , tidak ada database, tidak ada panggilan penyimpanan), tidak mencatat apa pun (observabilitas tidak aktif), tidak memiliki akun, dan
  tidak pernah melakukan buffering pada sebuah frame: sebuah frame untuk rekan yang tidak ada akan dibuang.
- Itu berlaku persis **satu rahasia**, kunci akses, yang hanya memungkinkan permintaan membuat atau bergabung dengan ruangan. Tanpa itu relay
  menolak semuanya (gagal ditutup).
- Operator dan Cloudflare dapat melihat alamat IP, adanya pasangan, saat masing-masing pihak online, dan ukuran bingkai empuk serta
  waktu. Mereka tidak dapat membaca sesi, perintah, jalur, persetujuan, atau obrolan.

## Terapkan (sekali)

Anda memerlukan akun Cloudflare gratis dan Node 22 atau lebih baru.

```
cd android/relay
npm install
npx wrangler login
# 1. Make a random access key (43 characters) and keep it for the next step and for the computer's setting:
openssl rand -base64 32 | tr '+/' '-_' | tr -d '='
# 2. Store it as a secret (it prompts for the value; it is never written to a file or to git):
npx wrangler secret put ACCESS_KEY
# 3. Deploy:
npx wrangler deploy
```

`deploy` mencetak URL , seperti `https://tobi-link.<you>.workers.dev`. Periksa itu: `curl https://tobi-link.<you>.workers.dev/`
jawaban `Tobi link relay`. Gunakan `wss://` berupa URL dan kunci akses di pengaturan komputer (tahap selanjutnya).

Wrangler sendiri (alat Cloudflare, bukan relai atau aplikasi ini) dapat mengirimkan statistik penggunaan anonim; matikan itu dengan
`export WRANGLER_SEND_METRICS=false` jika Anda lebih suka.

Tidak ada apa pun di dalamnya `wrangler.toml` adalah rahasia. Jangan tambahkan `ACCESS_KEY` untuk itu, untuk `.dev.vars` di git, atau ke file apa pun yang Anda komit.

## Memutar kunci akses

1. Buat kunci baru (perintah di atas) dan jalankan `npx wrangler secret put ACCESS_KEY` dengan itu.
2. Tempelkan nilai yang sama di pengaturan komputer. Koneksi baru dengan kunci lama ditolak sekaligus; soket yang ada
   sudah terbuka ditutup pada frame berikutnya. Komputer kemudian mengirimkan kunci baru ke ponsel pasangan Anda di dalam
   saluran terenkripsi, sehingga mereka tidak perlu memindai lagi.
3. Jika kunci bocor, putar. Ini melindungi kuota gratis Anda, bukan data Anda (yang dilindungi oleh kunci penyandingan).

## Batasan tingkat gratis dan apa yang terjadi jika batas tersebut habis

Ditulis dari memori batasan Cloudflare yang dipublikasikan; periksa halaman mereka: Pekerja dan Objek Tahan Lama masing-masing mengizinkan sekitar 100,000
permintaan sehari pada paket gratis, pesan WebSocket yang masuk dihitung sekitar 1/20 permintaan, dan biaya ruang kosong hampir sama
tidak ada apa-apa karena hibernasi. Pengaturan satu komputer dan satu telepon menggunakan beberapa ratus "permintaan" setiap hari. Jika kuotanya
habis, Cloudflare menolak permintaan hingga reset harian: aplikasi mengatakan "Relay tidak tersedia" dan terus bekerja di rumah
jaringan; tidak ada yang hilang karena tidak ada yang disimpan. Paket Pekerja berbayar (sekitar $5 per bulan) menghilangkan batasan tersebut.

## Hosting mandiri

`tools/dev-relay.ts` adalah relai yang sama di Node biasa (berbagi `src/protocol.ts` dengan Pekerja dan diperiksa dengan cara yang sama
tes perilaku). Itu berbicara `ws://`, jadi letakkan terminator TLS di depannya di internet.

```
npm install
ACCESS_KEY=<your key> PORT=8787 node tools/dev-relay.ts
```

Tanpa `ACCESS_KEY` itu menolak setiap permintaan kamar.

## Kembangkan dan uji

```
npm install        # .npmrc sets legacy-peer-deps (the Workers test plugin's peer range)
npm run typecheck
npm test           # the behaviour suite in workerd (Miniflare) and against the Node twin, the guards, the vectors
npm run vectors    # test-vectors.json is up to date (shared with the Rust and Kotlin code)
```

`wrangler dev` menjalankan Pekerja secara lokal; mengatur `ACCESS_KEY` untuk itu dengan a `.dev.vars` file (diabaikan git).
