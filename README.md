# RuangLive

Aplikasi live video berbasis browser dalam Bahasa Indonesia. Hosting halaman statis dilakukan oleh GitHub Pages; panggilan video menggunakan Jitsi Meet.

## Menjalankan

Buka tautan Pages, isi nama, lalu pilih **Mulai siaran** untuk membuat ruang atau **Gabung ruang** untuk bergabung ke ruang yang sudah ada. Bagikan tautan halaman yang dihasilkan agar peserta lain bisa masuk. Browser akan meminta izin kamera dan mikrofon.

## Deploy GitHub Pages

Workflow di `.github/workflows/pages.yml` otomatis menerbitkan situs setiap ada perubahan ke branch `main`. Setelah workflow pertama berhasil, buka **Settings → Pages** untuk melihat URL situs (umumnya `https://oteseman66-web.github.io/live-streaming-app/`).

## Batasan dan privasi

GitHub Pages hanya meng-host frontend statis. Audio/video dan pensinyalan disediakan oleh layanan publik Jitsi Meet (`meet.jit.si`), sehingga koneksi, ketersediaan, dan batas kapasitas mengikuti layanan tersebut. Aplikasi ini berupa ruang konferensi video langsung; bukan platform siaran berskala besar. Ruang tidak dikunci dengan kata sandi—siapa pun yang mengetahui nama ruang dapat mencoba bergabung. Jangan gunakan nama ruang yang mudah ditebak untuk percakapan privat dan jangan bagikan informasi sensitif.
