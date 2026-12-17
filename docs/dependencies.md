# Studi Kasus 1 — Dependency Hell

## 1. Tujuan
Menentukan strategi pengelolaan dependensi yang memiliki konflik versi pada beberapa service.

## 2. Identifikasi Masalah
Service A membutuhkan libX versi 1.x, sedangkan Service B membutuhkan libX versi 2.x yang memiliki breaking change. Kedua service harus berjalan pada satu server.

Identifikasi versi dependensi dapat dilakukan dengan perintah `npm ls libX` pada masing-masing proyek.

## 3. Strategi Penyelesaian
Strategi yang dipilih adalah isolasi menggunakan Docker container. Setiap service memiliki package.json, package-lock.json, Dockerfile, dan lingkungan runtime masing-masing.

Service A menggunakan libX versi 1.x, sedangkan Service B menggunakan libX versi 2.x. Instalasi dependensi dilakukan menggunakan npm ci pada masing-masing container.

## 4. Rancangan Konfigurasi
- Container A: Service A, libX 1.x, port 3001.
- Container B: Service B, libX 2.x, port 3002.
- Kedua container berjalan secara terpisah pada satu Docker Engine.

## 5. Analisis Trade-off

Kelebihan:
- Menghindari konflik versi dependensi.
- Mempermudah pemeliharaan masing-masing service.
- Menjaga konsistensi lingkungan runtime.
- Mendukung deployment secara independen.

Kekurangan:
- Membutuhkan sumber daya tambahan.
- Menambah kompleksitas pengelolaan container.
- Membutuhkan konfigurasi jaringan dan deployment.

## 6. Bukti Pendukung
Dockerfile multi-stage dan hasil pengujian Docker melalui GitHub Actions pada proyek latihan digunakan sebagai bukti penerapan konsep isolasi container.

Studi kasus libX merupakan rancangan solusi. Pengujian dua service libX secara langsung belum dilakukan.

## 7. Kesimpulan
Isolasi container merupakan strategi yang sesuai untuk menangani dependency hell karena setiap service dapat menggunakan versi dependensi berbeda tanpa saling mengganggu.