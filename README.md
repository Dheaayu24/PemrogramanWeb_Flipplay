# FlipPlay — REST API & Frontend (Demo Modul 6 Pemrograman Web)

## Deskripsi Singkat Proyek

**FlipPlay** adalah aplikasi katalog media hiburan (anime, manga, light novel, movie, dan series) berbasis full-stack yang dikembangkan sebagai lanjutan dari Demo Modul 4 & Modul 5 menjadi **Demo Modul 6 Pemrograman Web**. Aplikasi ini terdiri dari:
- **Backend REST API** (`Laravel 12`) dengan JWT Authentication, middleware & route protection, Role-Based Access Control (RBAC), Creator Studio, file upload gambar cover, dan konfigurasi CORS.
- **Frontend** (`HTML5`, `CSS3`, `Vanilla JavaScript`) di folder `frontend/` yang terintegrasi penuh dengan FlipPlay REST API melalui fungsi terpusat `apiFetch`, penyesuaian UI berdasarkan role, route guard, upload file menggunakan `FormData`, method spoofing `_method=PATCH`, loading state, serta penanganan error validasi per field (`422`), `401`, dan `403`.

## Teknologi yang Digunakan
- **Backend**: PHP >= 8.2, Laravel 12, MySQL, `php-open-source-saver/jwt-auth` (JWT Authentication), Laravel Filesystem (`public` disk)
- **Frontend**: HTML5, CSS3, JavaScript (ES6+, Fetch API, `FormData`, `localStorage`, `sessionStorage`)
- **Testing & Tools**: Postman (`FlipPlay_API_Modul5.postman_collection.json`), PHPUnit, VS Code Live Server / HTTP Server

## Struktur Folder
```text
FlipPlay_Demo_Modul6/
├── app/
│   ├── Http/
│   │   ├── Controllers/       # AuthController, MediaController, UserController
│   │   ├── Middleware/        # CheckRole (RBAC)
│   │   ├── Requests/          # Form Request validation (422)
│   │   └── Resources/         # MediaResource (incl. file_url), UserResource
│   └── Models/                # User, Media
├── config/
│   ├── auth.php               # Guard api (JWT)
│   ├── cors.php               # Konfigurasi CORS
│   └── jwt.php                # Konfigurasi JWT
├── database/
│   ├── migrations/            # Skema users, media, media_user, role, file_path
│   └── seeders/               # DatabaseSeeder, CreatorSeeder
├── frontend/                  # Frontend JavaScript murni (Modul 6)
│   ├── index.html             # Halaman utama katalog FlipPlay (search + pagination)
│   ├── login.html             # Halaman login (simpan token & userRole)
│   ├── register.html          # Halaman registrasi akun baru (role: user)
│   ├── creator-studio.html    # Creator Studio (route guard, CRUD + upload FormData)
│   ├── css/
│   │   └── style.css          # Styling FlipPlay (dark theme, responsif)
│   └── js/
│       ├── config.js          # Konfigurasi terpusat API_BASE_URL
│       ├── api.js             # Fungsi terpusat apiFetch, 401 handler, sanitasi XSS
│       ├── auth.js            # Login, register, logout, renderNavigation, route guard
│       ├── index.js           # Logika katalog halaman utama
│       ├── login.js           # Logika form login
│       ├── register.js        # Logika form register
│       └── creator.js         # Logika CRUD Creator Studio & file upload
├── routes/
│   └── api.php                # Definisi endpoint FlipPlay REST API
├── .env.example               # Template environment variable (tanpa kredensial sensitif)
├── FlipPlay_API_Modul5.postman_collection.json
└── README.md
```

## Cara Instalasi & Menjalankan Backend

1. Pastikan **PHP >= 8.2** (Laragon/XAMPP) dan **MySQL** sudah berjalan.
2. Buat database baru bernama `flipplay_db` di phpMyAdmin / HeidiSQL.
3. Clone repository dan salin file `.env`:
   ```bash
   cp .env.example .env
   composer install
   ```
4. Generate `APP_KEY` dan `JWT_SECRET`:
   ```bash
   php artisan key:generate
   php artisan jwt:secret
   ```
5. Pastikan konfigurasi database pada `.env` sudah sesuai (`DB_DATABASE=flipplay_db`, `DB_USERNAME=root`, `DB_PASSWORD=`).
6. Jalankan migration dan seeder (otomatis menjalankan `CreatorSeeder`):
   ```bash
   php artisan migrate:fresh --seed
   ```
7. Buat symbolic link agar file upload di `storage/app/public` dapat diakses lewat `file_url`:
   ```bash
   php artisan storage:link
   ```
8. Jalankan server backend Laravel:
   ```bash
   php artisan serve
   ```
   Backend akan aktif di `http://127.0.0.1:8000` (API base URL: `http://127.0.0.1:8000/api`).

## Cara Menjalankan Frontend

Base URL API dikonfigurasi secara terpusat di [frontend/js/config.js](frontend/js/config.js):
```js
const API_BASE_URL = window.FLIPPLAY_API_BASE_URL || 'http://127.0.0.1:8000/api';
```

Jalankan folder `frontend/` menggunakan salah satu cara berikut:
- **VS Code Live Server**: klik kanan `frontend/index.html` → **Open with Live Server** (biasanya di `http://127.0.0.1:5500`).
- **PHP Built-in Server**:
  ```bash
  php -S 127.0.0.1:5500 -t frontend
  ```
- **Python HTTP Server**:
  ```bash
  python -m http.server 5500 --directory frontend
  ```

> **Catatan CORS**: File [config/cors.php](config/cors.php) sudah mengizinkan cross-origin request ke `api/*`. Jika Anda mengubah `allowed_origins` untuk domain production, jalankan `php artisan config:clear`.

## Akun Demo

| Role | Email | Password | Keterangan |
| --- | --- | --- | --- |
| `creator` | `creator@flipplay.test` | `password123` | Dapat mengakses Creator Studio (tambah, ubah, hapus, upload cover) |
| `user` | `user@flipplay.test` | `password` | Hanya melihat katalog & mengelola koleksi; menu Creator Studio disembunyikan & akses langsung dialihkan ke login |

> Anda juga dapat mendaftarkan akun baru melalui `frontend/register.html` (otomatis mendapat role `user`).

## Daftar Fitur & Cara Penggunaan

### 1. Katalog Media Publik, Pencarian & Pagination
Menampilkan daftar konten FlipPlay dari `GET /api/media` tanpa perlu login, lengkap dengan gambar cover, indikator loading, pencarian judul, dan pagination.
- **Cara penggunaan**:
  1. Buka `frontend/index.html` di browser.
  2. Seluruh media yang tersimpan di database otomatis tampil dalam bentuk kartu.
  3. Ketik judul pada kolom **Cari judul media...** lalu klik **Cari** untuk memfilter konten (`?title=`). Klik **Reset** untuk menampilkan kembali semua data.
  4. Gunakan tombol navigasi pagination di bagian bawah halaman untuk berpindah halaman (`?page=`).

### 2. Registrasi Akun Baru (`role: user`)
Mendaftarkan akun baru melalui `POST /api/auth/register` dengan validasi otomatis. Untuk keamanan (*prevent privilege escalation*), field `role` tidak masuk `$fillable` sehingga akun baru selalu mendapatkan role `user`.
- **Cara penggunaan**:
  1. Klik tombol **Daftar** di navbar atau buka `frontend/register.html`.
  2. Isi nama, email, dan password (serta konfirmasi password).
  3. Klik tombol daftar. Jika data tidak valid, pesan error validasi `422` tampil langsung di bawah field terkait.
  4. Setelah berhasil, akun siap digunakan untuk login.

### 3. Login & Autentikasi JWT
Mengautentikasi pengguna melalui `POST /api/auth/login`. Token JWT beserta data user & role disimpan di `localStorage` untuk digunakan pada header `Authorization: Bearer <token>` di setiap request protected.
- **Cara penggunaan**:
  1. Klik **Login** di navbar atau buka `frontend/login.html`.
  2. Masukkan email dan password (misalnya akun demo `creator@flipplay.test` / `password123` atau `user@flipplay.test` / `password`).
  3. Setelah berhasil, pengguna diarahkan ke `index.html`, dan navbar menampilkan nama serta badge role (`user` atau `creator`).

### 4. Logout & Token Blacklist
Mengakhiri sesi dengan memanggil `POST /api/auth/logout` sehingga token JWT dimasukkan ke blacklist di backend dan dihapus dari `localStorage`.
- **Cara penggunaan**:
  1. Klik tombol **Logout** di navbar saat sudah login.
  2. Token akan di-invalidasi di server dan dihapus di browser. Request ke endpoint protected menggunakan token lama akan ditolak dengan status `401 Unauthorized`.

### 5. Role-Based Access Control (RBAC) & Route Guard
Membatasi akses fitur berdasarkan role (`user` vs `creator`) baik di sisi backend (middleware `auth:api` dan `role:creator`) maupun frontend (menu dinamis & route guard).
- **Cara penggunaan**:
  - Saat login sebagai **`user`**: menu **Creator Studio** disembunyikan dari navbar. Jika mengakses `creator-studio.html` secara langsung lewat URL, pengguna otomatis diarahkan kembali ke `login.html` beserta pesan peringatan.
  - Saat belum login (**guest**): mengakses `creator-studio.html` langsung akan dialihkan ke `login.html`.
  - Saat login sebagai **`creator`**: menu **Creator Studio** muncul dan seluruh fitur CRUD dapat diakses.

### 6. Creator Studio — CRUD Media & Upload Gambar Cover
Halaman khusus role `creator` (`frontend/creator-studio.html`) untuk menambah, melihat, mengubah, dan menghapus konten media melalui endpoint `/api/creator/media`, termasuk upload file gambar (`jpg`, `jpeg`, `png`, `webp`, maks 10 MB) menggunakan `FormData`.
- **Cara penggunaan**:
  - **Lihat daftar konten**: Setelah masuk ke **Creator Studio**, tabel akan menampilkan seluruh konten beserta thumbnail, tautan **URL File**, kategori, episode/format, dan tombol aksi. Klik **Muat Ulang** untuk menyegarkan data.
  - **Tambah konten baru**: Isi form di panel kiri (**Judul Media**, **Kategori**, **Episode**, **Format**, **Deskripsi**, dan pilih file pada **Cover / Thumbnail**). Preview gambar tampil otomatis sebelum dikirim. Klik **Simpan Konten**.
  - **Edit konten**: Klik tombol **Edit** pada baris media yang ingin diubah. Form akan terisi dengan data media tersebut. Lakukan perubahan (upload gambar baru bersifat opsional), lalu simpan — request dikirim menggunakan method spoofing `POST` + `_method=PATCH`. Klik **Batal Edit** untuk membatalkan.
  - **Hapus konten**: Klik tombol **Hapus** pada baris media lalu konfirmasi dialog penghapusan. File gambar lama di `storage/app/public/media` ikut terhapus otomatis.

### 7. Manajemen Koleksi Media Pengguna (API)
Pengguna yang sudah login (`user` maupun `creator`) dapat mengelola daftar koleksi media favoritnya melalui endpoint API (`/api/users/{id}/collection`).
- **Cara penggunaan (via Postman / HTTP Client)**:
  1. Login terlebih dahulu untuk memperoleh Bearer token.
  2. `GET /api/users/{id}/collection` untuk melihat koleksi pengguna.
  3. `POST /api/users/{id}/collection` dengan body `media_id` untuk menambahkan media (mengembalikan `409 Conflict` jika duplikat).
  4. `DELETE /api/users/{id}/collection/{media_id}` untuk menghapus media dari koleksi.

### 8. Penanganan Error (`422`, `401`, `403`) & Loading State
Seluruh request frontend melewati fungsi terpusat `apiFetch` di [frontend/js/api.js](frontend/js/api.js) yang menangani:
- **Loading state**: Spinner dan status muncul saat data dimuat atau dikirim.
- **Error `422` (Validasi)**: Pesan error tampil spesifik di bawah masing-masing field form.
- **Error `401` (Unauthorized)**: Jika token dihapus/kedaluwarsa lalu pengguna melakukan aksi protected, sesi dibersihkan dan pengguna diarahkan kembali ke `login.html` dengan pesan jelas.
- **Error `403` (Forbidden)**: Menampilkan peringatan akses ditolak jika role tidak memiliki izin.

## Dokumentasi Endpoint API

| Method | Endpoint | Auth | Role | Deskripsi |
| --- | --- | --- | --- | --- |
| `POST` | `/api/auth/register` | Tidak | Public | Mendaftarkan akun pengguna baru (role selalu `user`) |
| `POST` | `/api/auth/login` | Tidak | Public | Login dengan email & password, mengembalikan JWT `token` dan data `user` |
| `GET` | `/api/auth/me` | Ya (Bearer) | `user`, `creator` | Menampilkan profil pengguna yang sedang login |
| `POST` | `/api/auth/logout` | Ya (Bearer) | `user`, `creator` | Mengakhiri sesi login dan mem-blacklist token JWT |
| `GET` | `/api/media` | Tidak | Public | Menampilkan daftar media (mendukung `?page=` dan `?title=`) |
| `GET` | `/api/media/{id}` | Tidak | Public | Menampilkan detail satu media beserta `file_url` |
| `POST` | `/api/media` | Ya (Bearer) | `creator` | Menambahkan media baru (mendukung upload file `file_path`) |
| `PATCH` | `/api/media/{id}` | Ya (Bearer) | `creator` | Mengubah data media (gunakan `POST` + `_method=PATCH` untuk multipart file upload) |
| `DELETE` | `/api/media/{id}` | Ya (Bearer) | `creator` | Menghapus media beserta file gambarnya |
| `GET` | `/api/users` | Ya (Bearer) | `user`, `creator` | Menampilkan daftar pengguna beserta koleksinya |
| `GET` | `/api/users/{id}` | Ya (Bearer) | `user`, `creator` | Menampilkan detail pengguna beserta koleksi media miliknya |
| `GET` | `/api/users/{id}/collection` | Ya (Bearer) | `user`, `creator` | Menampilkan daftar media di koleksi pengguna |
| `POST` | `/api/users/{id}/collection` | Ya (Bearer) | `user`, `creator` | Menambahkan media ke koleksi pengguna (`409` jika duplikat) |
| `DELETE` | `/api/users/{id}/collection/{media_id}` | Ya (Bearer) | `user`, `creator` | Menghapus media dari koleksi pengguna |
| `GET` | `/api/creator/media` | Ya (Bearer) | `creator` | Menampilkan seluruh konten di Creator Studio |
| `POST` | `/api/creator/media` | Ya (Bearer) | `creator` | Menambah konten baru di Creator Studio + upload gambar (`file_path`, maks 10 MB) |
| `GET` | `/api/creator/media/{id}` | Ya (Bearer) | `creator` | Menampilkan detail konten di Creator Studio |
| `PATCH` | `/api/creator/media/{id}` | Ya (Bearer) | `creator` | Mengubah konten di Creator Studio (gunakan `POST` + `_method=PATCH` untuk upload file baru) |
| `DELETE` | `/api/creator/media/{id}` | Ya (Bearer) | `creator` | Menghapus konten beserta file gambar terkait di Creator Studio |

## Pengujian
- **Postman Collection**: Import [FlipPlay_API_Modul5.postman_collection.json](FlipPlay_API_Modul5.postman_collection.json) ke Postman untuk menguji seluruh endpoint (Happy Path & Failure Path).
- **Automated Test**:
  ```bash
  php artisan test
  ```

## Alur Demo yang Didukung
1. Registrasi akun baru (`register.html`) dengan role `user` dan login (`login.html`).
2. Token JWT & role tersimpan di `localStorage`; halaman utama (`index.html`) menampilkan katalog media dari API.
3. Menu **Creator Studio** tidak ditampilkan untuk role `user`.
4. Mengakses `creator-studio.html` langsung sebagai `user` atau guest akan mengalihkan ke `login.html` dengan pesan jelas.
5. Login sebagai `creator` (`creator@flipplay.test` / `password123`) → menu **Creator Studio** muncul.
6. Tambah konten dengan data tidak valid → error validasi `422` tampil per field.
7. Tambah konten + upload cover gambar menggunakan `FormData` → langsung tampil di Creator Studio & halaman utama, file dapat diakses melalui `file_url`.
8. Edit konten (method spoofing `POST` + `_method=PATCH`) dan hapus konten (dengan konfirmasi).
9. Hapus token di DevTools lalu lakukan aksi protected → otomatis diarahkan kembali ke `login.html` dengan pesan sesi berakhir (`401`).
10. Logout → memanggil `POST /api/auth/logout`, menghapus token dari `localStorage`, dan request protected berikutnya ditolak (`401`).
