# Sistem Seleksi Beasiswa (Mini Project 2)

Program CLI berbasis bahasa C untuk mengelola data pendaftaran dan proses seleksi beasiswa mahasiswa. Dibuat sebagai pengembangan dari Mini Project 1 untuk memenuhi tugas mata kuliah Pemrograman (Kelas TKC 2026 - PENS).

## Anggota Kelompok 5
- Mahasiswa 1: Muhammad Arsya Arthareza
- Mahasiswa 2: Habib Al Habsy Harahap
- Mahasiswa 3: Glen Victory Sihombing

## Fitur Program
- **Manajemen Data (CRUD):** Tambah, tampilkan (urut input atau IPK tertinggi), cari berdasarkan NRP/nama, ubah, dan hapus data mahasiswa.
- **Proses Seleksi:** Evaluasi otomatis kelayakan beasiswa berdasarkan syarat minimum IPK, semester, dan batas maksimal penghasilan orang tua. Kriteria seleksi juga dapat disesuaikan.
- **Penyimpanan File:** Simpan dan muat ulang data pendaftaran (`data_mahasiswa.txt`) serta status kelulusan (`hasil_seleksi.txt`). Jika file belum tersedia saat program dijalankan, 10 data simulasi akan dimuat otomatis ke memori.
- **Laporan & Log:** Cetak rekapitulasi statistik seleksi ke layar maupun file (`laporan_seleksi.txt`), serta pencatatan riwayat aktivitas (`log_aktivitas.txt`).

## Kompilasi dan Menjalankan Program

Pastikan compiler GCC sudah terpasang, lalu jalankan perintah berikut di terminal/CMD:

```bash
gcc -Wall -Wextra -o beasiswa beasiswa.c
./beasiswa
```

*(Untuk pengguna Windows CMD, jalankan dengan mengetik `beasiswa` setelah proses kompilasi selesai).*

## Struktur File
- `beasiswa.c` : Source code utama program.
- `data_mahasiswa.txt` : Penyimpanan data identitas dan akademik pendaftar.
- `hasil_seleksi.txt` : Penyimpanan parameter kriteria dan status hasil seleksi.
- `laporan_seleksi.txt` : Output laporan rekapitulasi seleksi.
- `log_aktivitas.txt` : Catatan waktu aktivitas pengguna selama program berjalan.

*`i made all of this myself hehe`*
