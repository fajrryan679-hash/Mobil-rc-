PANDUAN MEMASANG "KENDALI MOBIL RC" DI LAYAR UTAMA
==================================================

Isi paket ini:
- index.html             : Halaman utama aplikasi (PWA)
- manifest.webmanifest   : Konfigurasi nama, ikon, & mode layar penuh
- sw.js                  : Service Worker (agar bisa dibuka offline setelah dipasang)
- icon-192.png           : Ikon aplikasi untuk Android / Desktop
- icon-512.png           : Ikon aplikasi resolusi tinggi
- apple-touch-icon.png   : Ikon aplikasi untuk iPhone / iPad

KENAPA PERLU DI-HOSTING (HTTPS)?
--------------------------------
Browser (terutama Chrome di Android) MEWAJIBKAN alamat HTTPS (atau localhost) untuk:
1. Memasang aplikasi PWA ke layar utama dengan ikon & mode layar penuh (standalone).
2. Mengaktifkan fitur Web Bluetooth (navigator.bluetooth).

Jika file hanya dibuka sebagai file lokal (file://), ikon aplikasi tidak bisa dipasang penuh dan Bluetooth BLE akan diblokir oleh Chrome.

CARA TERMDAH HOSTING GRATIS (1-2 MENIT)
--------------------------------------
Opsi A — GitHub Pages (paling umum):
1. Buat repositori baru di github.com (misalnya: mobil-rc).
2. Unggah semua file di dalam folder ini ke repositori tersebut.
3. Buka Settings -> Pages -> Source: "Deploy from a branch", pilih branch "main" / folder "/ (root)" -> Save.
4. Tunggu 1 menit, lalu buka alamat HTTPS yang diberikan GitHub di Chrome HP Anda.

Opsi B — Netlify Drop (tanpa akun GitHub):
1. Buka app.netlify.com/drop di browser komputer.
2. Tarik (drag & drop) folder ini ke area unggah.
3. Anda langsung mendapat tautan HTTPS untuk dibuka di HP.

CARA MEMASANG KE LAYAR UTAMA
----------------------------
Di Android (Google Chrome):
1. Buka tautan HTTPS aplikasi di Chrome.
2. Ketuk tombol "Pasang Aplikasi" yang muncul di dalam halaman, ATAU ketuk menu titik tiga (⋮) di kanan atas -> "Instal aplikasi" / "Tambahkan ke layar utama".
3. Aplikasi "Mobil RC" akan muncul di layar utama dan bisa dibuka layar penuh tanpa bilah browser (serta tetap bisa dibuka saat offline).

Di iPhone / iPad (Safari):
Catatan: Safari di iOS tidak mendukung Web Bluetooth secara bawaan. Jika hanya ingin memasang tampilan ke layar utama:
1. Buka tautan HTTPS di Safari.
2. Ketuk tombol Bagikan (Share) -> "Tambahkan ke Layar Utama" (Add to Home Screen).
(Untuk kontrol Bluetooth BLE di iPhone, gunakan browser khusus Web Bluetooth seperti Bluefy.)
