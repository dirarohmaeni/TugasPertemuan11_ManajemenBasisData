# Tutorial Perancangan Database Akademik

## Deskripsi
Proyek ini merupakan tutorial perancangan dan implementasi database akademik sederhana. Tutorial mencakup proses perancangan tabel dan relasi menggunakan diagrams.net, pembuatan database menggunakan MariaDB melalui CMD pada XAMPP, serta visualisasi relasi database menggunakan phpMyAdmin.

## Tujuan
- Memahami proses perancangan tabel dan relasi database.
- Membuat database dan tabel menggunakan MariaDB.
- Mengimplementasikan Primary Key (PK) dan Foreign Key (FK).
- Memasukkan dan memeriksa data pada tabel.
- Menampilkan visualisasi relasi database melalui phpMyAdmin.

## Tools yang Digunakan
- diagrams.net — Perancangan ERD.
- XAMPP — Menjalankan MariaDB.
- CMD — Pembuatan database dan tabel melalui terminal.
- phpMyAdmin — Visualisasi dan pengelolaan database.
- OBS Studio — Perekaman video tutorial.
- GitHub — Penyimpanan file desain dan dokumentasi.

## Struktur Database

Database yang dibuat bernama `akademik_video11` dan terdiri dari tiga tabel:

| Tabel | Keterangan |
|---|---|
| `mahasiswa` | Menyimpan data mahasiswa. |
| `mata_kuliah` | Menyimpan data mata kuliah. |
| `krs` | Menghubungkan mahasiswa dengan mata kuliah yang diambil. |

### Relasi Antar Tabel
- `mahasiswa` dengan `krs` memiliki relasi One-to-Many (1:N).
- `mata_kuliah` dengan `krs` memiliki relasi One-to-Many (1:N).
- Tabel `krs` menggunakan Foreign Key untuk menghubungkan kedua tabel.

## File Proyek

| File | Keterangan |
|---|---|
| `ERD_Basis_Data_Akademik.drawio` | File rancangan diagram database. |
| `akademik_video11.sql` | File SQL hasil export database. |

## Video Tutorial

Video tutorial proses perancangan hingga visualisasi database dapat diakses melalui Google Drive:

**Link Video:** [https://drive.google.com/drive/folders/16gqkFVcbkWDID-vs0IGdPkqBgGY6ilxh]

## Dokumentasi Desain

File rancangan ERD dan dokumentasi visualisasi database tersedia pada repository GitHub ini.
1. Perancangan ERD di diagrams.net
   ![Desain ERD](pertemuan11/ERD_Basis_Data_Akademik.drawio.png)
2. Visualisasi Relasi di phpMyAdmin
   ![Desain](pertemuan11/design.png)

## Kesimpulan

Melalui tutorial ini, proses perancangan database akademik sederhana telah dilakukan mulai dari perancangan tabel, pembuatan database, implementasi relasi menggunakan Primary Key dan Foreign Key, pengisian data, hingga visualisasi relasi menggunakan phpMyAdmin. Proyek ini diharapkan dapat membantu memahami dasar implementasi database menggunakan MariaDB.
