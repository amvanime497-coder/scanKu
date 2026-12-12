Pindai PWA - paket siap di-hosting

Isi:
- index.html: aplikasi Pindai dengan link manifest dan pendaftaran service worker
- manifest.webmanifest: nama aplikasi, mode standalone, warna, dan ikon
- sw.js: cache dasar agar aplikasi shell bisa dibuka offline setelah pernah dimuat
- icons/: ikon PNG 192x192, 512x512, dan maskable

PENTING:
PWABuilder biasanya memerlukan URL website yang sudah online melalui HTTPS, bukan hanya file HTML lokal.
1. Upload isi folder ini ke hosting statis (misalnya GitHub Pages, Netlify, atau hosting Anda).
2. Pastikan index.html berada di root website dan URL menggunakan HTTPS.
3. Buka https://www.pwabuilder.com/ lalu masukkan URL website tersebut.
4. Periksa manifest dan hasil analisis sebelum membuat paket Android/iOS/Windows.

Catatan aplikasi saat ini:
- Login dan dokumen disimpan di localStorage pada browser/perangkat tersebut; akun tidak tersinkron ke server.
- Ekspor PDF memakai jsPDF dari CDN dan membutuhkan koneksi saat pustaka belum tersimpan di cache.
- Kamera langsung membutuhkan HTTPS atau localhost serta izin kamera.
