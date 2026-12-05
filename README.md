# A2OS — Mini Operating System

A2OS adalah mini operating system berbasis kernel 32-bit yang dikembangkan menggunakan C++ dan Assembly. A2OS dirancang untuk dijalankan pada lingkungan emulasi QEMU dan menyediakan antarmuka konsol internal (shell) serta asisten diagnosis awal untuk membantu teknisi mengelompokkan keluhan pada handphone dan laptop.

Proyek ini dibuat untuk memenuhi materi dan ketentuan Tugas Besar Mini OS, meliputi proses dan thread, penjadwalan CPU, sinkronisasi, deadlock, manajemen memori, sistem berkas, serta proteksi hak akses.

## Fitur

### 1. Booting dan antarmuka konsol
- Kernel 32-bit dengan proses boot melalui bootloader.
- Menampilkan logo ASCII A2OS.
- Login sebelum pengguna masuk ke menu utama.
- Menu utama menyediakan diagnosis perangkat, terminal A2OS, informasi sistem, dan opsi mematikan sistem.
- Shell internal menerima input keyboard dan menyediakan perintah buatan A2OS.

### 2. Asisten diagnosis perangkat
- Pengguna dapat memilih perangkat: handphone atau laptop.
- Pengguna memilih kategori kendala: baterai/pengisian daya, layar/komponen input, atau performa/sistem operasi.
- Sistem memberikan tiga pertanyaan berdasarkan kategori dan perangkat.
- Hasil analisis awal menampilkan tingkat kendala (ringan, sedang, atau berat), kemungkinan masalah, dan saran penanganan awal.
- Pengguna dapat memilih untuk menyimpan hasil diagnosis ke RAMDisk.

> Hasil diagnosis merupakan analisis awal berdasarkan jawaban yang dipilih, bukan pengganti pemeriksaan teknis langsung.

### 3. Pengelolaan thread dan penjadwalan CPU
- Menyediakan pembuatan dan penghentian thread.
- Menampilkan informasi thread, termasuk ID, nama, status, penggunaan tick CPU, dan jumlah penjadwalan.
- Menyediakan demonstrasi penjadwalan Round Robin preemptive.
- Menyediakan perintah untuk membuat thread latar belakang dan mengamati statusnya.

### 4. Sinkronisasi dan race condition
- Mengimplementasikan mutex untuk melindungi data bersama.
- Mengimplementasikan semaphore pada demonstrasi produsen-konsumen.
- Menyediakan demonstrasi shared counter tanpa pengunci dan dengan mutex untuk membandingkan hasil race condition.

### 5. Deadlock
- Menyediakan demonstrasi dua thread yang mengambil mutex dengan urutan berlawanan.
- Menyediakan pemeriksaan siklus tunggu untuk mendeteksi deadlock.
- Menyediakan demonstrasi pencegahan dengan menyamakan urutan pengambilan mutex.
- Menyediakan mekanisme pemulihan dengan menghentikan salah satu thread yang terlibat dan melepaskan mutex miliknya.

### 6. Alokator memori dinamis
- Menyediakan alokasi dan pelepasan memori kernel melalui `kmalloc()` dan `kfree()`.
- Menampilkan statistik heap, blok memori, kapasitas terpakai, dan kapasitas bebas.
- Menyediakan pilihan kebijakan alokasi first-fit dan best-fit.
- Menyediakan demonstrasi fragmentasi dan penggabungan blok memori (*coalescing*).

### 7. Virtual File System (VFS) sederhana
- Menggunakan RAMDisk berbasis array di memori.
- Menyediakan maksimal 8 slot file.
- Setiap file menyimpan nama, isi, dan informasi pemilik.
- Mendukung operasi Create, Read, Update, dan Delete melalui shell.
- Data RAMDisk bersifat sementara dan hilang ketika A2OS dimatikan atau di-restart.

### 8. Proteksi dan hak akses
- Menyediakan dua akun demo, yaitu Admin dan User.
- Admin dapat mengakses seluruh file pada RAMDisk.
- User hanya dapat mengakses file yang dibuat oleh akun User.
- Laporan hasil diagnosis disimpan dengan kepemilikan Admin sehingga tidak dapat diakses oleh akun User melalui pemeriksaan hak akses VFS.

## Akun demo

| Peran | Username | Password |
|---|---|---|
| Admin | `admin` | `admin123` |
| User | `user` | `user123` |

Akun tersebut merupakan akun demonstrasi yang ditanamkan pada source code, bukan sistem autentikasi produksi.

## Perintah shell

| Perintah | Fungsi |
|---|---|
| `help` | Menampilkan daftar perintah |
| `about` | Menampilkan informasi A2OS |
| `diagnosis` | Membuka asisten diagnosis |
| `threads` atau `ps` | Menampilkan daftar thread |
| `spawn` | Membuat thread latar belakang |
| `kill <id>` | Menghentikan thread berdasarkan ID |
| `menu` | Kembali ke menu utama |
| `sched` | Menjalankan demonstrasi Round Robin |
| `race` | Demonstrasi race condition tanpa mutex |
| `race lock` | Demonstrasi shared counter dengan mutex |
| `prodcons` | Demonstrasi semaphore produsen-konsumen |
| `deadlock` | Demonstrasi skenario deadlock |
| `deadlock order` | Demonstrasi pencegahan deadlock dengan urutan mutex |
| `deadlock check` | Memeriksa deadlock |
| `deadlock recover` | Mencoba memulihkan deadlock |
| `mem` | Menampilkan statistik heap |
| `memmap` | Menampilkan peta blok heap |
| `alloc <ukuran>` | Mengalokasikan memori dalam byte |
| `free <id>` | Melepaskan alokasi berdasarkan ID |
| `memtest` | Demonstrasi fragmentasi dan coalescing |
| `mempolicy first` | Menggunakan kebijakan first-fit |
| `mempolicy best` | Menggunakan kebijakan best-fit |
| `ls` | Menampilkan daftar file yang dapat diakses |
| `create` | Membuat file teks |
| `read` | Membaca file teks |
| `write` | Memperbarui isi file teks |
| `del` | Menghapus file teks |
| `whoami` | Menampilkan akun yang sedang aktif |
| `logout` | Keluar dan kembali ke halaman login |
| `clear` | Membersihkan tampilan terminal |
| `echo <teks>` | Menampilkan teks |
| `shutdown` atau `exit` | Mematikan A2OS |

## Kebutuhan perangkat lunak

Lingkungan pengembangan dan pengujian yang digunakan:
- WSL2 pada Windows/Linux environment yang mendukung toolchain terkait.
- GNU Make.
- GCC/G++ dengan dukungan kompilasi 32-bit.
- NASM.
- GRUB tools dan utilitas pembuat ISO yang digunakan oleh konfigurasi proyek.
- QEMU untuk menjalankan dan menguji kernel.
- Visual Studio Code (opsional) sebagai editor kode.

## Build dan menjalankan A2OS

Jalankan perintah berikut dari direktori utama repository:

```bash
make clean
make
make run
```

Perintah `make clean` membersihkan hasil build sebelumnya, `make` membangun sistem, dan `make run` menjalankan A2OS melalui QEMU. Target perintah mengikuti konfigurasi Makefile repository.

## Pengujian yang disarankan

1. Jalankan A2OS di QEMU dan pastikan logo, halaman login, serta menu utama tampil.
2. Masuk ke terminal dan jalankan beberapa perintah shell, misalnya `help`, `about`, dan `diagnosis`.
3. Jalankan `threads`, `spawn`, dan `sched` untuk mengamati pengelolaan thread serta penjadwalan.
4. Jalankan `race` dan `race lock` untuk membandingkan operasi shared counter tanpa dan dengan mutex.
5. Jalankan `prodcons` untuk mengamati sinkronisasi semaphore.
6. Jalankan `deadlock`, `deadlock check`, `deadlock recover`, dan `deadlock order` untuk menguji skenario, deteksi, pemulihan, dan pencegahan deadlock.
7. Jalankan `mem`, `alloc 128`, `mem`, `free <id>`, dan `memtest` untuk menguji alokator memori. Gunakan ID alokasi yang ditampilkan oleh perintah `alloc`.
8. Masuk sebagai User, buat file, lalu uji operasi baca, ubah, dan hapus. Masuk sebagai Admin untuk memeriksa akses terhadap file milik User.
9. Lakukan diagnosis dan pilih penyimpanan hasil. Pastikan file laporan tersimpan sebagai file milik Admin dan tidak dapat dibaca oleh User.

Catat hasil aktual setiap pengujian dan sertakan screenshot atau log pada laporan tugas besar. Jangan menyatakan pengujian berhasil sebelum dijalankan dan diamati.

## Batasan yang diketahui

- RAMDisk menggunakan kapasitas tetap: maksimal 8 file, nama file maksimal 23 karakter, dan isi file maksimal 159 karakter (di luar karakter terminator string).
- Isi RAMDisk tidak persisten dan hilang setelah sistem dimatikan atau di-restart.
- Akun Admin dan User merupakan akun demonstrasi dengan kredensial tetap pada source code.
- Diagnosis menggunakan pertanyaan dan aturan yang telah ditentukan sebelumnya, sehingga hasilnya merupakan analisis awal.
- Proteksi file menggunakan pemeriksaan hak akses pada kernel; implementasi ini bukan pemisahan privilege user mode dan kernel mode.
- Status thread yang ditampilkan pada source kernel saat ini adalah READY, RUNNING, BLOCKED, dan DEAD. Status New belum ditampilkan sebagai status terpisah.

## Dokumentasi tugas besar

Laporan akhir perlu menjelaskan arsitektur, struktur data, algoritma, proses implementasi, skenario pengujian, hasil pengujian, keterbatasan, dan rekomendasi pengembangan. Lampiran perlu memuat tautan repository, petunjuk build/run, dokumentasi penggunaan Generative AI atau kode pihak ketiga (jika digunakan), serta pembagian tugas setiap anggota kelompok.

### Pembagian tugas kelompok

| Anggota | Tanggung jawab |
|---|---|
| [Nama anggota 1] | [Komponen yang dikerjakan] |
| [Nama anggota 2] | [Komponen yang dikerjakan] |
| [Nama anggota 3] | [Komponen yang dikerjakan] |
| [Nama anggota 4] | [Komponen yang dikerjakan] |

### Dokumentasi penggunaan Generative AI

Cantumkan alat Generative AI yang digunakan, bagian pekerjaan yang dibantu, serta bentuk bantuan atau perubahan yang dilakukan. Pastikan dokumentasi ini sesuai dengan penggunaan sebenarnya oleh kelompok.
