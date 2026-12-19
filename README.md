<div align="center">

# Hands-On Lab 2: Authentication System & RBAC

### ShopEase – Online Store

**Sistem autentikasi dan Role-Based Access Control menggunakan CodeIgniter 4**

![PHP](https://img.shields.io/badge/PHP-8%2B-777BB4?logo=php&logoColor=white)
![CodeIgniter](https://img.shields.io/badge/CodeIgniter-4-EF4223?logo=codeigniter&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-MariaDB-4479A1?logo=mysql&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-5.3.3-7952B3?logo=bootstrap&logoColor=white)

</div>

---

## Tentang Proyek

| | |
|---|---|
| **Judul Proyek** | Hands-On Lab 2 – Authentication System & Role-Based Access Control (RBAC) |
| **Aplikasi** | ShopEase – Online Store (melanjutkan fondasi dari HOL 1) |
| **Tech Stack** | PHP 8+, CodeIgniter 4 (MVC), MySQL / MariaDB (`db_shopease`), Bootstrap 5.3.3 (CDN) |

Pada proyek ini ditambahkan modul autentikasi ke aplikasi ShopEase: **registrasi, login, logout**, serta **pembatasan akses halaman berdasarkan role** (`admin`, `operator`, `customer`) menggunakan filter CodeIgniter 4.

**Alur autentikasi:**

```
Register ─► Login ─► Session dibuat ─► Redirect sesuai role ─► AuthFilter memeriksa tiap request ─► Logout
```

| Role | Halaman tujuan setelah login |
|---|---|
| `admin` | `/admin` |
| `operator` | `/operator` |
| `customer` | `/` (halaman utama) |

---

### Peran tiap komponen

| Komponen | Tanggung jawab |
|---|---|
| `AuthController` | `register()` & `store()` untuk registrasi, `login()` & `authenticate()` untuk login, `logout()` untuk keluar |
| `UserModel` | Akses tabel `users`, timestamp otomatis, dan `findByEmail()` untuk mencari user berdasarkan email |
| `AuthFilter` | Mengecek session `isLoggedIn`, lalu mencocokkan `role` dengan argumen filter (`auth:admin`, `auth:operator`) |
| `Filters.php` | Mendaftarkan alias `'auth' => \App\Filters\AuthFilter::class` dan mengaktifkan filter `csrf` secara global |
| `Routes.php` | Mendefinisikan rute `register`, `login`, `logout`, dan route group yang dilindungi filter |

### Contoh proteksi route

```php
// Hanya role admin
$routes->group('admin', ['filter' => 'auth:admin'], static function ($routes) {
    $routes->get('/', 'Admin\Dashboard::index');
});

// Hanya role operator
$routes->group('operator', ['filter' => 'auth:operator'], static function ($routes) {
    $routes->get('/', 'Operator\Dashboard::index');
});
```

---

## Skema Database

Database: **`db_shopease`** · Tabel: **`users`**

| Kolom | Tipe | Keterangan |
|---|---|---|
| `id` *(atau `id_user`)* | INT, AUTO_INCREMENT, PRIMARY KEY | Identitas unik user. Dipakai sebagai `user_id` pada session |
| `name` | VARCHAR(100), NOT NULL | Nama lengkap user |
| `email` | VARCHAR(100), NOT NULL, UNIQUE | Email untuk login (harus unik) |
| `password` | VARCHAR(255), NOT NULL | Hash password (`password_hash`), **bukan** teks asli |
| `role` | ENUM('customer','admin','operator'), DEFAULT 'customer' | Hak akses user |
| `phone` | VARCHAR(20), NULL | Nomor telepon *(ditambahkan di HOL 2)* |
| `address` | TEXT, NULL | Alamat user *(ditambahkan di HOL 2)* |
| `created_at` | DATETIME, NULL | Waktu akun dibuat (diisi otomatis) |
| `updated_at` | DATETIME, NULL | Waktu akun terakhir diubah *(ditambahkan di HOL 2)* |

### Integrasi dengan tabel `users` dari HOL 1

Database dan data user HOL 1 **tidak dibuat ulang**. Cukup tambahkan kolom yang kurang:

```sql
USE `db_shopease`;

ALTER TABLE `users`
  ADD COLUMN `phone`      VARCHAR(20) NULL AFTER `role`,
  ADD COLUMN `address`    TEXT        NULL AFTER `phone`,
  ADD COLUMN `updated_at` DATETIME    NULL AFTER `created_at`;
```

Pastikan kolom `password` bertipe `VARCHAR(255)` agar hash tidak terpotong:

```sql
ALTER TABLE `users` MODIFY `password` VARCHAR(255) NOT NULL;
```
---

## Fitur Autentikasi & Keamanan

| Fitur | Implementasi |
|---|---|
| **Registrasi & validasi** | Validasi server-side: nama 3–100 karakter, email valid dan unik (`is_unique[users.email]`), password minimal 8 karakter, konfirmasi password harus sama (`matches[password]`). Pesan error dalam Bahasa Indonesia. |
| **Enkripsi password** | Disimpan dengan `password_hash($password, PASSWORD_DEFAULT)` dan diverifikasi dengan `password_verify()`. Password asli tidak pernah disimpan. |
| **Manajemen session** | `session()->regenerate(true)` saat login untuk mencegah *session fixation*. `session()->destroy()` saat logout. |
| **Data session** | `isLoggedIn`, `user_id`, `name`, `email`, `role` |
| **RBAC** | Redirect otomatis sesuai role setelah login. `AuthFilter` membatasi akses URL: pengguna belum login diarahkan ke `/login`, role yang tidak sesuai dikembalikan ke halamannya sendiri dengan pesan akses ditolak. |
| **Proteksi CSRF** | Filter `csrf` aktif global dan `<?= csrf_field() ?>` pada seluruh form POST (register, login, logout). |
| **Pencegahan XSS** | Seluruh output view (flashdata, nilai `old()`, data session) disanitasi dengan `esc()`. |
| **Logout aman** | Logout memakai metode `POST` (bukan link `GET`) sehingga terlindungi CSRF. |

---

## Akun Uji Coba

Role `admin` dan `operator` diatur lewat query `UPDATE` (lihat bagian [Skema Database](#-skema-database)).

| Role | Email | Password | Halaman Tujuan |
|---|---|---|---|
| **Admin** | `admin@shopease.test` | `Admin123!` | `/admin` |
| **Operator** | `operator@shopease.test` | `Operator123!` | `/operator` |
| **Customer** | `ujicoba@gmail.com` | `pasword123!` | `/` |

---

## Screenshot

### Halaman Register
<img width="1901" height="912" alt="image" src="https://github.com/user-attachments/assets/1604cce2-70df-4864-a655-d4b38669a596" />

### Halaman Login
<img width="1897" height="911" alt="image" src="https://github.com/user-attachments/assets/7cca0e51-2256-471c-b463-3eb3f115dd40" />

### Validasi Error Registrasi 
<img width="1901" height="912" alt="image" src="https://github.com/user-attachments/assets/370e332c-3189-4eaa-8a62-7002e9a42d21" />

### Validasi Error Login 
<img width="1901" height="901" alt="image" src="https://github.com/user-attachments/assets/6ad0cfad-9135-430e-8c30-5c4aceabe5af" />

### Halaman Dashboard setelah Login
<img width="1901" height="912" alt="image" src="https://github.com/user-attachments/assets/5913a1fe-ef7c-4511-9123-74ea8e95819c" />

---

<div align="center">

Dibuat untuk **Hands-On Lab 2 – Authentication System** · Web Framework

</div>
