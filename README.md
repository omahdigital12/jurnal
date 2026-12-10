# Jurnal Mengajar (PWA)

Aplikasi Jurnal Mengajar & Presensi Kelas berbasis Progressive Web App (PWA) yang dapat digunakan oleh sekolah mana saja dan di-host gratis di GitHub Pages.

## Struktur File
- `index.html` — Aplikasi utama (Login Guru/Kepsek/Waka/Admin, Presensi Siswa, Cetak PDF, Ekspor CSV, dan Banner Install PWA).
- `manifest.json` — Konfigurasi identitas aplikasi, warna tema, dan ikon layar utama.
- `sw.js` — Service Worker untuk dukungan offline dan pembaruan otomatis (*Network-First*).
- `icon-192.png` & `icon-512.png` — Ikon resmi aplikasi di layar HP.

## Cara Menggunakan untuk Sekolah Baru
1. Fork atau unduh repositori ini ke akun GitHub sekolah Anda.
2. Buat proyek baru di [Firebase Console](https://console.firebase.google.com/) dan aktifkan **Realtime Database**.
3. Buka `index.html`, lalu isi `firebaseConfig` dengan konfigurasi Firebase milik sekolah Anda.
4. Aktifkan **GitHub Pages** pada menu *Settings > Pages*.
5. Buka aplikasi, masuk ke tab **Admin / Ops** (password default: `admin123`), lalu lengkapi Identitas Sekolah, Logo Kop, Daftar Guru, dan Daftar Siswa.
