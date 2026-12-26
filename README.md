# WiFiDrop — Berbagi File & Teks Instan via Wi-Fi

Aplikasi web ringan berbasis **WebRTC Peer-to-Peer (P2P)** untuk mengirim file dan teks langsung antar-perangkat (HP, tablet, laptop) melalui jaringan Wi-Fi lokal tanpa server penyimpanan awan (*cloud*) dan tanpa batas ukuran file.

## Fitur Utama
- **Langsung ke Inti (Kirim / Terima):** Cukup pilih mode **Kirim** untuk membuat QR Code & 4-digit PIN, atau pilih **Terima** untuk memindai QR Code maupun mengetik PIN.
- **100% Peer-to-Peer & Lossless:** File dikirim langsung antar-perangkat melalui Wi-Fi lokal tanpa kompresi dan tanpa diunggah ke server mana pun.
- **Pemindai QR Bawaan:** Pindai kode QR langsung dari kamera di dalam halaman web.
- **Auto-ZIP Cerdas:** Otomatis membungkus banyak file ringan (< 500 MB) menjadi satu file `.zip` secara lokal di RAM penerima, serta mengunduh satuan untuk file berukuran besar.
- **Indikator Kecepatan Real-Time & Wake Lock:** Menampilkan kecepatan transfer (`KB/s` – `MB/s`) dan mencegah layar HP mati otomatis selama proses pengiriman.
- **Dukungan PWA (Progressive Web App):** Dapat diinstal langsung ke layar utama Android, iOS, Windows, maupun macOS.

## Struktur File
```text
├── index.html      # Halaman utama aplikasi & logika transfer P2P
├── manifest.json   # Konfigurasi aplikasi PWA & ikon
├── sw.js           # Service Worker untuk caching aset
└── README.md       # Dokumentasi proyek
```

## Cara Menjalankan di GitHub Pages
1. Unggah seluruh file (`index.html`, `manifest.json`, `sw.js`, dan `README.md`) ke repositori GitHub Anda.
2. Buka menu **Settings** > **Pages** di repositori tersebut.
3. Pada bagian **Build and deployment** > **Branch**, pilih `main` (folder `/root`), lalu klik **Save**.
4. Tunggu beberapa saat hingga tautan situs (`https://username.github.io/nama-repo/`) aktif.

## Cara Penggunaan
1. Pastikan kedua perangkat terhubung ke jaringan Wi-Fi atau *hotspot* yang sama.
2. Buka tautan situs di perangkat pengirim, lalu tekan **Kirim (Send)**.
3. Buka tautan yang sama di perangkat penerima, tekan **Terima (Receive)**, lalu pindai QR Code atau masukkan 4-digit PIN yang muncul.
4. Setelah terhubung, pilih file atau kirim pesan teks secara dua arah.

## Instalasi sebagai Aplikasi (PWA)
- **Android (Chrome):** Ketuk ikon titik tiga di pojok kanan atas browser > pilih **Tambahkan ke layar utama / Install app**.
- **iPhone / iPad (Safari):** Ketuk ikon **Bagikan (Share)** > pilih **Tambah ke Layar Utama (Add to Home Screen)**.
- **Laptop / PC (Chrome / Edge):** Klik ikon **Instal** di sisi kanan bilah alamat URL.
