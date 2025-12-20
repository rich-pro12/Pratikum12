# Richie Pranata
# 312410451
# TI.24.A.5
# Praktikum 12 – Autentikasi dan Session

## Tujuan
Praktikum ini bertujuan untuk memahami konsep autentikasi (login) dan session pada PHP serta mengimplementasikannya dalam aplikasi web sederhana berbasis PHP OOP dan MySQL.

---

## Deskripsi Praktikum
Pada praktikum ini dibuat sistem login sederhana yang menggunakan database untuk menyimpan data user dan session untuk mengatur hak akses halaman. Pengguna yang belum login tidak dapat mengakses halaman tertentu seperti halaman artikel.

---

## Langkah Pengerjaan

### 1. Pembuatan Database
Membuat tabel `users` untuk menyimpan data pengguna yang terdiri dari username, password, dan nama. Password disimpan dalam bentuk hash menggunakan `password_hash()` untuk menjaga keamanan data.

---

### 2. Konfigurasi Session
Menambahkan `session_start()` pada file `index.php` dan membuat logika pengecekan session. Jika user belum login dan mencoba mengakses halaman tertentu, maka sistem akan mengarahkan ke halaman login.

---

### 3. Modul Login
Membuat file `login.php` yang berisi form login dan proses autentikasi. Sistem memverifikasi password menggunakan `password_verify()` dan menyimpan status login ke dalam session jika berhasil.

---

### 4. Modul Logout
Membuat file `logout.php` untuk menghapus session menggunakan `session_destroy()` dan mengarahkan user kembali ke halaman login.

---

### 5. Penyesuaian Menu
Mengubah tampilan header agar menu menyesuaikan status login user. Menu Login tampil saat belum login, sedangkan menu Artikel dan Logout tampil saat sudah login.

---

## Pengujian
1. Mengakses halaman artikel tanpa login → diarahkan ke halaman login  
2. Login menggunakan akun admin → berhasil masuk  
3. Logout → session terhapus dan kembali ke halaman login  

---

## Kesimpulan
Sistem autentikasi dan session berhasil diterapkan. Session digunakan untuk membatasi akses halaman, sedangkan enkripsi password meningkatkan keamanan aplikasi web.


