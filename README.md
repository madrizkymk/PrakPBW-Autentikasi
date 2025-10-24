Praktikum PBW B-Autentifikasi 17 Oktober 2025
#  LaraPress — Instalasi & Konfigurasi Laravel Breeze

Proyek ini menggunakan Laravel Breeze sebagai sistem autentikasi dasar dengan dukungan Blade dan Tailwind CSS.  
Dokumen ini memandu Anda melalui proses instalasi, konfigurasi, serta pemahaman struktur yang dihasilkan oleh Breeze.

---

## ⚙ Bagian 1: Instalasi Laravel Breeze

### 1️⃣ Masuk ke Direktori Proyek
Buka terminal dan masuk ke folder proyek LaraPress.

### 2️⃣ Instal Breeze via Composer
Lakukan instalasi paket Laravel Breeze untuk menambahkan fitur autentikasi dasar.

<img width="1350" height="694" alt="Cuplikan layar 2025-10-24 192948" src="https://github.com/user-attachments/assets/9c381fa6-a346-4d42-ad6b-8f619237b338" />

### 3️⃣ Jalankan Perintah Instalasi Breeze
Setelah instalasi selesai, jalankan proses publikasi file Breeze agar semua komponen (controller, view, dan route) ditambahkan ke dalam proyek.  
Saat proses ini berjalan, pilih opsi berikut:
- Pilih Blade with Alpine (opsi nomor 0)  
- Pilih No untuk Dark Mode support  
- Pilih Pest (opsi nomor 0) sebagai testing framework

<img width="1355" height="922" alt="Cuplikan layar 2025-10-24 200454" src="https://github.com/user-attachments/assets/595d7590-1e59-41a8-97d6-c1673d459cf8" />


### 4️⃣ Instalasi Dependensi Frontend
Breeze menggunakan Tailwind CSS, sehingga perlu menginstal dependensi JavaScript agar tampilan dapat dikompilasi dengan benar.

<img width="363" height="193" alt="Cuplikan layar 2025-10-24 200859" src="https://github.com/user-attachments/assets/e602bd4c-6cfa-469f-9323-3e4f3c7b121d" />


### 5️⃣ Kompilasi Aset Frontend
Lakukan proses kompilasi untuk menyiapkan file CSS dan JavaScript yang akan digunakan di browser.
<img width="358" height="330" alt="Cuplikan layar 2025-10-24 200954" src="https://github.com/user-attachments/assets/10c9b9d5-08f4-48d0-8ae1-c219ff30b9a3" />


### 6️⃣ Jalankan Migrasi Database
Migrasi ini menambahkan kolom remember_token pada tabel users dan membuat tabel password_reset_tokens yang dibutuhkan untuk autentikasi.

<img width="1348" height="178" alt="Cuplikan layar 2025-10-24 201416" src="https://github.com/user-attachments/assets/410d16aa-90a5-4078-b2a4-16a9307ce441" />

### 7️⃣ Jalankan Aplikasi
Setelah semua langkah selesai, jalankan server Laravel dan buka proyek di browser.  
Jika berhasil, akan muncul tautan “Log in” dan “Register” di pojok kanan atas.  
Cobalah membuat akun baru dan login untuk memastikan sistem autentikasi berfungsi.

<img width="1920" height="1080" alt="Screenshot (37)" src="https://github.com/user-attachments/assets/cc705d68-d57e-4d73-81ae-547c4236074e" />

<img width="1920" height="1080" alt="Screenshot (38)" src="https://github.com/user-attachments/assets/8d434b2d-b3e1-4d65-85a7-a8d57a25a342" />

<img width="1920" height="1080" alt="Screenshot (39)" src="https://github.com/user-attachments/assets/5d907bdd-a139-471e-84e5-d9ca8e6c14f7" />

<img width="1920" height="1080" alt="Screenshot (40)" src="https://github.com/user-attachments/assets/73c33227-7c7c-4728-a907-d12bff96c803" />


---

## 🧩 Bagian 2: Membedah Hasil Instalasi Breeze

Bagian ini bertujuan agar Anda memahami apa saja yang telah ditambahkan oleh Breeze ke dalam proyek.

### 🔹 Rute Baru
Buka file routes/web.php dan perhatikan baris pemanggilan require _DIR_.'/auth.php';.  
File routes/auth.php berisi semua rute yang berhubungan dengan autentikasi seperti login, register, logout, dan reset password.

### 🔹 Controller Baru
Masuk ke folder app/Http/Controllers/Auth/.  
Di sini terdapat beberapa controller baru, seperti:
- AuthenticatedSessionController untuk menangani proses login dan logout.  
- RegisteredUserController untuk registrasi pengguna baru.  
- PasswordResetLinkController untuk fitur lupa kata sandi.

Pelajari isi tiap file untuk memahami logika alur autentikasi di Laravel.

### 🔹 View Baru
Lihat folder resources/views/auth/.  
Folder ini berisi semua tampilan form autentikasi, termasuk halaman login, register, dan reset password.

---

## 🔐 Bagian 3: Mengamankan Rute CRUD

Gunakan sistem autentikasi Breeze untuk melindungi fitur-fitur CRUD postingan yang sudah dibuat.

1. Buka file routes/web.php.  
2. Temukan semua rute yang berkaitan dengan pembuatan, penyimpanan, pengeditan, pembaruan, dan penghapusan postingan.  
3. Bungkus semua rute tersebut di dalam route group yang menggunakan middleware('auth').  
   Dengan cara ini, hanya pengguna yang sudah login yang dapat mengakses halaman CRUD.  
4. Setelah itu, logout dari aplikasi lalu coba akses halaman pembuatan postingan secara langsung.  
   Laravel akan otomatis mengarahkan Anda ke halaman login, menandakan proteksi berhasil.


<img width="1011" height="553" alt="Cuplikan layar 2025-10-24 192505" src="https://github.com/user-attachments/assets/6c123040-a25a-4084-a0ba-107adfb74759" />


---
