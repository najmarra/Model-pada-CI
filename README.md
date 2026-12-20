<p align="center">
    
# ShopEase – Online Store
    
## Hands-On Lab 2 – Authentication System & Role-Based Access Control (RBAC)

![PHP](https://img.shields.io/badge/PHP-8%2B-777BB4?logo=php&logoColor=white)
![CodeIgniter](https://img.shields.io/badge/CodeIgniter-4-EF4223?logo=codeigniter&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-MariaDB-4479A1?logo=mysql&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-5-7952B3?logo=bootstrap&logoColor=white)

Repositori ini berisi implementasi **Hands-On Lab (HOL) 2** pada aplikasi **ShopEase – Online Store**. Praktikum ini melanjutkan fondasi dari **HOL 1** dengan menambahkan **sistem autentikasi** (registrasi, login, logout) dan **Role-Based Access Control (RBAC)** untuk membatasi akses halaman berdasarkan peran pengguna (`admin`, `operator`, `customer`).
</p># 

---

## Informasi Praktikum

| Keterangan      | Detail                                                                 |
| --------------- | ---------------------------------------------------------------------- |
| Judul Praktikum | Hands-On Lab 2 – Authentication System & Role-Based Access Control (RBAC) |
| Nama Aplikasi   | ShopEase – Online Store                                                |
| Basis Proyek    | Melanjutkan fondasi dari HOL 1                                         |
| Arsitektur      | MVC (Model–View–Controller)                                            |
| Database        | `db_shopease`                                                          |

**Tujuan Praktikum:**

- Membangun alur registrasi, login, dan logout yang aman.
- Menerapkan validasi server-side pada form autentikasi.
- Mengelola session pengguna dengan benar.
- Membatasi akses rute menggunakan Filter (middleware) berbasis role.
- Menerapkan praktik keamanan dasar (hashing password, CSRF, XSS).

---

## Tech Stack

| Komponen      | Teknologi                          |
| ------------- | ---------------------------------- |
| Bahasa        | PHP 8+                             |
| Framework     | CodeIgniter 4 (Arsitektur MVC)     |
| Database      | MySQL / MariaDB (`db_shopease`)    |
| Front-End     | Bootstrap 5                        |

---

### Peran Masing-Masing File

| File | Fungsi |
| ---- | ------ |
| `Config/Filters.php` | Mendaftarkan alias filter `auth` agar bisa dipakai pada definisi rute. |
| `Config/Routes.php` | Mengelompokkan rute berdasarkan hak akses dan memasang filter `auth` dengan parameter role. |
| `Auth/AuthController.php` | Menangani tampilan & proses registrasi, login, serta logout. |
| `Filters/AuthFilter.php` | Memeriksa apakah pengguna sudah login dan apakah role-nya diizinkan mengakses rute. |
| `Models/UserModel.php` | Mengelola data tabel `users`, termasuk pencarian pengguna berdasarkan email. |
| `Views/auth/*` | Antarmuka form login dan register. |
| `Views/layouts/*` | Kerangka tampilan untuk area publik/customer (`main`) dan area pengelola (`admin`). |
| `Views/partials/flash.php` | Menampilkan pesan flashdata (`success`, `error`, `errors`). |
| `Views/partials/navbar.php` | Menampilkan menu yang berbeda untuk tamu, customer, operator, dan admin. |
| `database/db_shopease.sql` | Skema tabel dan data awal untuk import database. |

---

## Skema Database

**Database:** `db_shopease`  **Tabel:** `users`

| Kolom        | Tipe Data                                  | Keterangan                                   |
| ------------ | ------------------------------------------ | -------------------------------------------- |
| `id`         | `INT UNSIGNED` AUTO_INCREMENT              | **Primary Key**                              |
| `name`       | `VARCHAR(100)`                             | Nama lengkap pengguna                        |
| `email`      | `VARCHAR(150)`                             | **UNIQUE**, digunakan sebagai username login |
| `password`   | `VARCHAR(255)`                             | Hash password (`password_hash`)              |
| `role`       | `ENUM('customer','admin','operator')`      | Peran pengguna, default `customer`           |
| `phone`      | `VARCHAR(20)` NULL                         | Nomor telepon                                |
| `address`    | `TEXT` NULL                                | Alamat pengguna                              |
| `created_at` | `DATETIME` NULL                            | Waktu data dibuat                            |
| `updated_at` | `DATETIME` NULL                            | Waktu data terakhir diubah                   |

---

## Fitur Autentikasi & Keamanan

### 1. Registrasi & Validasi Server-Side

Seluruh validasi dijalankan di sisi server menggunakan library Validation CodeIgniter 4.

| Field                | Aturan Validasi                                        |
| -------------------- | ------------------------------------------------------ |
| Nama                 | `required\|min_length[3]\|max_length[100]`             |
| Email                | `required\|valid_email\|is_unique[users.email]`        |
| Password             | `required\|min_length[8]`                              |
| Konfirmasi Password  | `required\|matches[password]`                          |

- Pengguna yang mendaftar otomatis mendapat role **`customer`**.
- Role `admin` dan `operator` tidak dapat dipilih melalui form registrasi.

### 2. Enkripsi Password

```php
// Saat registrasi
'password' => password_hash($this->request->getPost('password'), PASSWORD_DEFAULT),

// Saat login
if (! $user || ! password_verify($password, $user['password'])) {
    return redirect()->back()->withInput()->with('error', 'Email atau password salah.');
}
```

Password **tidak pernah** disimpan dalam bentuk teks asli.

### 3. Manajemen Session

```php
// Setelah login berhasil: cegah session fixation
session()->regenerate(true);
session()->set([
    'user_id'   => $user['id'],
    'user_name' => $user['name'],
    'user_role' => $user['role'],
    'logged_in' => true,
]);

// Saat logout
session()->destroy();
```

- `session()->regenerate(true)` membuat ID session baru dan menghapus ID lama setelah login untuk mencegah **session fixation**.
- `session()->destroy()` menghapus seluruh data session saat logout.

### 4. Role-Based Access Control (`AuthFilter`)

Filter didaftarkan pada `app/Config/Filters.php`:

```php
public array $aliases = [
    // ...
    'auth' => \App\Filters\AuthFilter::class,
];
```

Cara kerja `AuthFilter`:

1. Jika pengguna **belum login**, redirect ke halaman login.
2. Jika sudah login tetapi **role tidak diizinkan**, akses ditolak dan pengguna diarahkan kembali.
3. Setelah login, pengguna **diarahkan otomatis sesuai role**.

| Role       | Redirect Setelah Login |
| ---------- | ---------------------- |
| `admin`    | Dashboard admin        |
| `operator` | Dashboard operator     |
| `customer` | Beranda / area customer |

### 5. Proteksi CSRF & XSS

- **CSRF:** `<?= csrf_field() ?>` dipasang pada **seluruh form POST**, termasuk tombol **Logout** di `navbar.php`.
- **XSS:** Seluruh output dinamis disanitasi dengan `esc()`.

```php
<form action="<?= base_url('logout') ?>" method="post" class="d-inline">
    <?= csrf_field() ?>
    <button type="submit" class="btn btn-outline-light btn-sm">Logout</button>
</form>

<span><?= esc(session('user_name')) ?></span>
```

---

## Konfigurasi Rute & Hak Akses

| Kelompok Rute | Filter                | Role yang Diizinkan        |
| ------------- | --------------------- | -------------------------- |
| Publik        | —                     | Semua pengunjung           |
| Autentikasi   | —                     | Tamu (login/register)      |
| Customer      | `auth:customer`       | `customer`                 |
| Operator      | `auth:operator`       | `operator`                 |
| Admin & Operator | `auth:admin,operator` | `admin`, `operator`     |
| Admin         | `auth:admin`          | `admin`                    |

---

## Akun Uji Coba

| Role       | Email                    | Password     |
| ---------- | ------------------------ | ------------ |
| `admin`    | `admin@shopease.test`    | `Admin123!`  |
| `operator` | `operator@shopease.test` | `Operator123!` |
| `customer` | `budi@shopease.test` | `Customer123!` |

---

## Dokumentasi Screenshot

### 1. Halaman Register
<img width="1896" height="908" alt="image" src="https://github.com/user-attachments/assets/72a3d9b5-0579-4f3b-832f-d4b26fa890c6" />

### 2. Halaman Login
<img width="1901" height="911" alt="image" src="https://github.com/user-attachments/assets/ba604502-e557-490c-80c3-035b275f9556" />

### 3. Validasi Error
<img width="1901" height="911" alt="image" src="https://github.com/user-attachments/assets/9fc95faf-4935-4d7a-aaa4-285d69f6329d" />

<img width="1900" height="910" alt="image" src="https://github.com/user-attachments/assets/9429001e-29a6-4aba-857e-81cc41d2e966" />

<img width="1901" height="901" alt="image" src="https://github.com/user-attachments/assets/dba3a5a7-d6c3-4f8b-942c-90e7375f4f75" />

### 4. Tampilan Setelah Login

Admin
<img width="1901" height="907" alt="image" src="https://github.com/user-attachments/assets/9e4fbeb8-38ac-4303-8d8b-30454c4bb8b1" />

Operator
<img width="1902" height="911" alt="image" src="https://github.com/user-attachments/assets/5d7fd58b-cb68-4727-bee6-b34e8b2fd195" />

Customer
<img width="1895" height="907" alt="image" src="https://github.com/user-attachments/assets/8d21f444-af72-4397-934f-b89b723b8e5b" />

---
