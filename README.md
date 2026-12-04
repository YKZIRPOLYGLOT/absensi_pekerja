# Aplikasi Saya — Login UI v0.2

- Antarmuka berbahasa Indonesia.
- Floating label diperbaiki dengan selector `:has()` dan susunan label/input yang konsisten.
- Tahap email → sandi, tombol tampilkan sandi, dan layout responsif.
- Google Apps Script menerima log aktivitas berupa event, email, dan timestamp saja.

## Menjalankan
Ekstrak ZIP lalu buka `index.html` di browser. Koneksi internet diperlukan untuk memuat font Roboto dari Google Fonts; fallback Arial tersedia.

## Catatan keamanan
Ini adalah prototipe UI, bukan sistem autentikasi. Password tidak dikirim, dicatat, atau disimpan. Jangan mengumpulkan password Google atau menyamarkan aplikasi ini sebagai layanan resmi Google. Untuk autentikasi produksi, gunakan backend/identity provider tepercaya dan simpan hanya hash password yang dibuat dengan algoritma password-hashing yang sesuai.
