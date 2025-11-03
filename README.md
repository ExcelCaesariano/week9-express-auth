# 🛡️ Week 9 – Express.js JWT Authentication

## 📌 Deskripsi
Project ini dibuat untuk memenuhi Assignment Week 9 mata kuliah Pemrograman Web Lanjut.
Tujuan project ini adalah untuk memahami dan mengimplementasikan Autentikasi menggunakan **JSON Web Token (JWT)** pada aplikasi berbasis **Express.js** dan **MySQL**.

Dengan JWT, sistem hanya memperbolehkan user yang terdaftar & login untuk mengakses endpoint tertentu.
Password disimpan aman menggunakan bcrypt hashing, dan verifikasi token dilakukan otomatis melalui middleware.

---

## 🧠 Konsep Utama
| Fitur | Penjelasan |
|------------------|--------|
| **Register User** | Menyimpan username & password (dihash dengan bcrypt) ke database. |
| **Login User** | Menghasilkan JWT Token berdasarkan data user yang valid. |
| **JWT Middleware** | Mengecek validitas token dan melindungi endpoint privat. |
| **Profile Endpoint** | Contoh route yang hanya bisa diakses user yang login. |
---

## 📂 Struktur Folder
![Struktur Direktori](screenshots/directory.png)
---

## ⚙️ Konfigurasi .env
    PORT=3000
    DB_HOST=localhost
    DB_USER=root
    DB_PASSWORD=
    DB_NAME=jwt_auth_db
    JWT_SECRET=rahasia-superkuat
---

## 🧰 Instalasi & Menjalankan Project
1. Clone repo / buka folder project
    ```bash
    cd week9-express-auth
2. Install dependencies
    ```bash
    npm install
3. Buat database
    ```bash
    mysql -u root -p < sql/users_table.sql
4. Jalankan server
    ```bash
    npm run dev
---

## 🧪 Pengujian Menggunakan Postman
1. Register User Baru
    ```bash
    {
        "username": "broexcel",
        "password": "12345"
    }
![Register](screenshots/register.png)

2. Login User
    ```bash
    {
        "username": "broexcel",
        "password": "12345"
    }
![Login](screenshots/login.png)

3. Akses Route Terproteksi
    ```bash
    Authorization: Bearer <token_dari_login>
![Profile](screenshots/profile.png)
---

## 🔧 Middleware & Fungsinya
| Middleware | Fungsi |
|------------------|--------|
| **authMiddleware.js** | Mengecek token JWT di header request, menolak akses jika token tidak valid |
| **bodyParser.json()** | Mengonversi body request ke format JSON |
| **bcrypt** | Melakukan hashing & verifikasi password |

---

## 📌 Kesimpulan
Dengan penerapan JSON Web Token (JWT), proses autentikasi di aplikasi berbasis Express.js menjadi lebih aman, efisien, dan terstandarisasi.
Melalui project ini, kita belajar bagaimana:
1. Melindungi endpoint menggunakan middleware JWT.
2. Menyimpan password secara aman dengan bcrypt hashing.
3. Mengelola login & register secara modular menggunakan controller dan route.

Secara keseluruhan, project ini membentuk pondasi penting untuk membangun sistem backend modern yang aman dan scalable, langkah awal menuju pengembangan API profesional di dunia nyata.