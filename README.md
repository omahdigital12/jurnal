# SIM-JURNAL SMP Negeri 12 Pekalongan (PWA)

Aplikasi Jurnal Mengajar & Presensi Kelas berbasis Progressive Web App (PWA) yang di-host di GitHub Pages.

## Struktur File
- `index.html` — Aplikasi utama beserta banner install otomatis (`beforeinstallprompt`).
- `manifest.json` — Konfigurasi identitas aplikasi, warna tema, dan ikon layar utama.
- `sw.js` — Service Worker untuk dukungan offline dan pembaruan otomatis (*Network-First*).
- `icon-192.png` & `icon-512.png` — Ikon resmi aplikasi di layar HP guru.

## Cara Update Aplikasi
Setiap kali ada perubahan kode, cukup perbarui file `index.html` di repositori ini. Aplikasi di HP para guru akan otomatis memuat versi terbaru saat dibuka dalam keadaan online.
