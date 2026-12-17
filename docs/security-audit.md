# Studi Kasus 3 — Dependensi Usang dan Rentan

## 1. Tujuan
Menentukan strategi penanganan kerentanan dependensi secara aman dan terkontrol.

## 2. Identifikasi Masalah
Pada skenario studi kasus, npm audit menemukan 12 vulnerability, termasuk 3 critical. Penggunaan npm audit fix --force secara langsung berisiko menyebabkan breaking change.

Pada praktikum aktual, npm audit menemukan 7 vulnerability akibat penggunaan Express versi 4.18.2 beserta dependensi turunannya.

## 3. Klasifikasi Vulnerability Aktual

| Severity | Jumlah Sebelum Perbaikan |
|---|---:|
| Low | 3 |
| Moderate | 1 |
| High | 3 |
| Critical | 0 |
| Total | 7 |

## 4. Strategi Penyelesaian
1. Melakukan audit dan mengidentifikasi tingkat severity.
2. Memprioritaskan vulnerability critical dan high.
3. Memeriksa direct dependency dan transitive dependency.
4. Membuat branch khusus perbaikan keamanan.
5. Menjalankan npm audit fix terlebih dahulu.
6. Memperbarui Express secara terkontrol ke versi perbaikan yang direkomendasikan.
7. Melakukan audit ulang dan pengujian aplikasi.
8. Melakukan commit serta merge setelah perbaikan berhasil.
9. Menjalankan security audit otomatis melalui GitHub Actions.

## 5. Hasil
Aplikasi berhasil dijalankan setelah proses perbaikan. Job Security Audit pada GitHub Actions juga berhasil melewati batas pemeriksaan vulnerability high dan critical.

Jumlah vulnerability setelah perbaikan dicatat berdasarkan hasil npm audit aktual.

## 6. Analisis
Pembaruan dependensi secara terkontrol lebih aman dibandingkan penggunaan npm audit fix --force tanpa analisis. Penggunaan exact version dan lockfile membantu menjaga konsistensi versi dependensi setelah perbaikan.

## 7. Rekomendasi
Menggunakan Dependabot untuk memantau pembaruan dependensi secara berkala, melakukan code review terhadap pembaruan, serta menjalankan pengujian sebelum perubahan digabungkan.

## 8. Kesimpulan
Penanganan vulnerability harus dilakukan secara bertahap berdasarkan tingkat risiko, kompatibilitas versi, dan hasil pengujian aplikasi.