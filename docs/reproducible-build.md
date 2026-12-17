# Studi Kasus 2 — Build Tidak Reproducible

## 1. Tujuan
Mengidentifikasi penyebab perbedaan hasil build antara lingkungan lokal dan CI/CD.

## 2. Identifikasi Masalah
Build berhasil pada laptop developer, tetapi gagal pada lingkungan CI dengan pesan module not found.

## 3. Langkah Diagnosis

| No. | Pemeriksaan | Solusi |
|---|---|---|
| 1 | Lockfile | Pastikan package-lock.json di-commit |
| 2 | Perintah instalasi | Gunakan npm ci pada CI |
| 3 | Versi Node.js | Gunakan .nvmrc dan node-version-file |
| 4 | Cache | Gunakan cache npm berbasis lockfile |
| 5 | Environment | Periksa variabel environment dan konfigurasi runtime |

## 4. Implementasi Perbaikan
Proyek menggunakan package-lock.json, npm ci, .nvmrc versi 20.11.1, serta konfigurasi cache npm pada GitHub Actions.

Workflow juga melakukan instalasi dependensi sebanyak dua kali dan membandingkan checksum SHA256 seluruh file dalam node_modules.

## 5. Hasil
Job Reproducible Install Check berhasil dijalankan pada GitHub Actions. Hal ini menunjukkan bahwa kedua instalasi menghasilkan checksum yang identik pada lingkungan pengujian tersebut.

## 6. Analisis
Penggunaan npm ci membantu menjaga konsistensi dependensi berdasarkan lockfile. Penetapan versi Node.js melalui .nvmrc mengurangi perbedaan runtime antara lingkungan yang mengikuti konfigurasi tersebut.

Node.js lokal menggunakan versi 24.18.0, sedangkan CI menggunakan versi 20.11.1 sesuai panduan praktikum. Perbedaan tersebut didokumentasikan sebagai keterbatasan lingkungan lokal.

## 7. Kesimpulan
Build yang reproducible membutuhkan lockfile, runtime yang terkontrol, perintah instalasi konsisten, serta konfigurasi CI yang tepat. Hasil pengujian proyek mendukung prinsip tersebut, meskipun skenario module not found tidak direproduksi secara khusus.