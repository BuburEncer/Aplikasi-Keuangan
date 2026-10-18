# Aplikasi Keuangan (Indo Currency)

Aplikasi pencatatan keuangan pribadi berbasis **mobile (React Native / Expo)** dengan **backend REST API (Node.js / Express + MySQL)**. Mampu mencatat pemasukan & pengeluaran, mengelola rekening/akun, serta menampilkan laporan dan statistik transaksi.

## Fitur

- **Autentikasi** — Registrasi, login, dan profil pengguna (JWT, password di-hash bcrypt)
- **Manajemen akun** — Tambah, edit, hapus akun (Tunai, Bank, E-Wallet, dll)
- **Transaksi** — Catat pemasukan (`income`) & pengeluaran (`expense`), saldo akun otomatis ter-update
- **Riwayat & filter** — Filter transaksi by tanggal, tipe, kategori, dan akun
- **Laporan & statistik** — Total pemasukan/pengeluaran, breakdown per kategori
- **Auto-detect API URL** — Frontend otomatis mendeteksi IP Expo dev server

## Teknologi

**Frontend (`myApp/`)**
- React Native 0.81 + Expo 54
- React Navigation (native stack)
- Redux Toolkit + React Redux
- Axios, AsyncStorage
- TypeScript

**Backend (`Backend/`)**
- Node.js + Express 4
- MySQL (mysql2, pooling)
- JWT (`jsonwebtoken`), bcrypt
- CORS, dotenv

## Struktur Proyek

```
Aplikasi-Keuangan/
├── Backend/
│   └── src/
│       ├── config/          # database.js (MySQL pool)
│       ├── controllers/     # auth, account, transaction
│       ├── middleware/      # auth.middleware.js (JWT)
│       ├── routes/          # /api/auth, /api/accounts, /api/transactions
│       └── index.js         # entry point Express
└── myApp/                   # Frontend React Native (Expo)
    ├── App.tsx              # Navigasi utama
    ├── components/          # header, footer
    ├── pages/               # login, register, home, history, addTransaction, report, accounts
    ├── services/
    │   └── api.ts           # Axios instance + auto-detect API URL
    └── package.json
```

## Prasyarat

- Node.js (≥ 18)
- MySQL server
- Expo CLI (`npm install -g expo-cli`) atau pakai `npx expo`
- Emulator Android / perangkat fisik dengan app Expo Go

## Instalasi & Menjalankan

### 1. Backend

```bash
cd Backend
npm install
```

Buat file `.env` di folder `Backend/` (contoh):

```env
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=
DB_NAME=indo_currency
JWT_SECRET=your-secret-key
PORT=3000
```

Jalankan server (auto-reload via nodemon):

```bash
npm run dev
```

Server berjalan di `http://0.0.0.0:3000`. Cek kesehatan API:

```
http://localhost:3000/api/health
```

### 2. Database

Buat database `indo_currency` lalu jalankan tabel berikut (atau sesuaikan nama tabel di code):

```sql
CREATE TABLE users (
  id INT AUTO_INCREMENT PRIMARY KEY,
  name VARCHAR(100) NOT NULL,
  email VARCHAR(255) NOT NULL UNIQUE,
  password VARCHAR(255) NOT NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE accounts (
  id INT AUTO_INCREMENT PRIMARY KEY,
  user_id INT NOT NULL,
  account_name VARCHAR(100) NOT NULL,
  account_type VARCHAR(50) NOT NULL,
  balance DECIMAL(15,2) DEFAULT 0,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE
);

CREATE TABLE transactions (
  id INT AUTO_INCREMENT PRIMARY KEY,
  user_id INT NOT NULL,
  account_id INT NOT NULL,
  type ENUM('income','expense') NOT NULL,
  amount DECIMAL(15,2) NOT NULL,
  category VARCHAR(100) NOT NULL,
  note VARCHAR(255),
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
  FOREIGN KEY (account_id) REFERENCES accounts(id) ON DELETE CASCADE
);
```

### 3. Frontend

```bash
cd myApp
npm install
npm start        # Expo dev server
```

Buka app di emulator (Android: `npm run android`) atau scan QR dengan Expo Go.

Frontend otomatis mendeteksi IP backend dari Expo dev server. Jika gagal, ubah fallback URL di `myApp/services/api.ts`:

```ts
return "http://192.168.18.11:3000/api";  // ganti dengan IP komputer Anda
```

## API Endpoint

Base URL: `http://<host>:3000/api`

| Method | Endpoint                | Deskripsi                          | Auth |
|--------|-------------------------|------------------------------------|------|
| POST   | `/auth/register`        | Registrasi pengguna baru           | ❌   |
| POST   | `/auth/login`           | Login, return JWT token            | ❌   |
| GET    | `/auth/profile`         | Ambil profil pengguna              | ✅   |
| GET    | `/accounts`             | Semua akun milik user              | ✅   |
| POST   | `/accounts`             | Buat akun baru                     | ✅   |
| PUT    | `/accounts/:id`         | Update akun                        | ✅   |
| DELETE | `/accounts/:id`         | Hapus akun                         | ✅   |
| GET    | `/transactions`         | Semua transaksi (support filter)   | ✅   |
| GET    | `/transactions/stats`   | Statistik income/expense/kategori  | ✅   |
| POST   | `/transactions`         | Buat transaksi, update saldo       | ✅   |
| PUT    | `/transactions/:id`     | Update transaksi, koreksi saldo    | ✅   |
| DELETE | `/transactions/:id`     | Hapus transaksi, koreksi saldo     | ✅   |
| GET    | `/health`               | Health check server                | ❌   |

> ✅ = butuh header `Authorization: Bearer <token>`

Contoh request:

```bash
# Login
curl -X POST http://localhost:3000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"user@mail.com","password":"123456"}'
```

## Catatan

- Saldo akun diupdate otomatis saat transaksi dibuat/diubah/dihapus (dalam transaction).
- Filter transaksi via query params: `startDate`, `endDate`, `type`, `category`, `accountId`.
- Backend listen di `0.0.0.0` agar bisa diakses emulator Android (`10.0.2.2`) dan device fisik.
