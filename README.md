# Backend - Portofolio Mandala Putra Firmansyah (MPF)

API autentikasi (Register/Login) menggunakan Node.js, Express, MongoDB (Mongoose), dan JWT.

## Cara Menjalankan

1. Install dependencies:
   ```bash
   cd backend
   npm install
   ```

2. Buat file `.env` berdasarkan `.env.example`, lalu sesuaikan `MONGO_URI` dan `JWT_SECRET`:
   ```bash
   cp .env.example .env
   ```

3. Jalankan MongoDB lokal, atau gunakan **MongoDB Atlas** (gratis, direkomendasikan untuk deploy):
   - Buat cluster di https://www.mongodb.com/cloud/atlas
   - Copy connection string ke `MONGO_URI` di file `.env`

4. Jalankan server (mode development, auto-restart dengan nodemon):
   ```bash
   npm run dev
   ```

   Server berjalan di `http://localhost:5000`

## Endpoint API

| Method | Endpoint             | Deskripsi                     | Akses   |
|--------|-----------------------|--------------------------------|---------|
| GET    | `/api/health`         | Cek status server              | Public  |
| POST   | `/api/auth/register`  | Daftar user/klien baru         | Public  |
| POST   | `/api/auth/login`     | Login user/klien                | Public  |
| GET    | `/api/auth/me`        | Ambil data user yang login      | Private (butuh Bearer token) |

### Contoh Body Register
```json
{
  "name": "Budi Santoso",
  "email": "budi@example.com",
  "password": "rahasia123"
}
```

### Contoh Body Login
```json
{
  "email": "budi@example.com",
  "password": "rahasia123"
}
```

### Contoh Request ke /me
```
GET /api/auth/me
Authorization: Bearer <token_hasil_login>
```

## Fitur Keamanan yang Sudah Diterapkan
- Password di-hash dengan **bcrypt** (10 salt rounds), tidak pernah disimpan plaintext
- Autentikasi berbasis **JWT** (stateless, expired dalam 7 hari default)
- **Helmet** untuk HTTP security headers
- **Rate limiting** khusus endpoint auth (mencegah brute-force)
- **express-validator** untuk validasi & sanitasi input
- Field password di-exclude otomatis dari hasil query (`select: false`)
