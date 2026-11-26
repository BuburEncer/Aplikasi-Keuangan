# Aplikasi Keuangan (Indo Currency)

A personal finance tracker with a mobile app (React Native / Expo) and a REST API backend (Node.js / Express + MySQL). It records income and expenses, manages accounts, and shows transaction reports and statistics.

## Features

- Registration, login, and user profile, using JWT with bcrypt-hashed passwords
- Create, edit, and delete accounts (cash, bank, e-wallet, and others)
- Record income (`income`) and expenses (`expense`); account balances update automatically
- Filter transaction history by date, type, category, and account
- Reports with total income and expenses and a per-category breakdown
- The frontend detects the API URL from the Expo dev server IP

## Tech stack

Frontend (`myApp/`):
- React Native 0.81 + Expo 54
- React Navigation (native stack)
- Redux Toolkit + React Redux
- Axios, AsyncStorage
- TypeScript

Backend (`Backend/`):
- Node.js + Express 4
- MySQL (mysql2, pooling)
- JWT (`jsonwebtoken`), bcrypt
- CORS, dotenv

## Project structure

```
Aplikasi-Keuangan/
├── Backend/
│   └── src/
│       ├── config/          # database.js (MySQL pool)
│       ├── controllers/     # auth, account, transaction
│       ├── middleware/      # auth.middleware.js (JWT)
│       ├── routes/          # /api/auth, /api/accounts, /api/transactions
│       └── index.js         # Express entry point
└── myApp/                   # React Native frontend (Expo)
    ├── App.tsx              # Main navigation
    ├── components/          # header, footer
    ├── pages/               # login, register, home, history, addTransaction, report, accounts
    ├── services/
    │   └── api.ts           # Axios instance + API URL auto-detection
    └── package.json
```

## Requirements

- Node.js 18 or newer
- MySQL server
- Expo CLI (`npm install -g expo-cli`), or use `npx expo`
- An Android emulator, or a physical device with the Expo Go app

## Installation and running

### 1. Backend

```bash
cd Backend
npm install
```

Create a `.env` file in the `Backend/` folder, for example:

```env
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=
DB_NAME=indo_currency
JWT_SECRET=your-secret-key
PORT=3000
```

Start the server (nodemon reloads it on changes):

```bash
npm run dev
```

The server listens on `http://0.0.0.0:3000`. To check that the API is up, open:

```
http://localhost:3000/api/health
```

### 2. Database

Create the `indo_currency` database and run the following table definitions (or adjust the table names in the code):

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

Open the app in an emulator (Android: `npm run android`) or scan the QR code with Expo Go.

The frontend takes the backend IP from the Expo dev server. If that fails, change the fallback URL in `myApp/services/api.ts`:

```ts
return "http://192.168.18.11:3000/api";  // replace with your computer's IP
```

## API endpoints

Base URL: `http://<host>:3000/api`

| Method | Endpoint                | Description                          | Auth |
|--------|-------------------------|--------------------------------------|------|
| POST   | `/auth/register`        | Register a new user                  | No   |
| POST   | `/auth/login`           | Log in, returns a JWT token          | No   |
| GET    | `/auth/profile`         | Get the user profile                 | Yes  |
| GET    | `/accounts`             | List the user's accounts             | Yes  |
| POST   | `/accounts`             | Create an account                    | Yes  |
| PUT    | `/accounts/:id`         | Update an account                    | Yes  |
| DELETE | `/accounts/:id`         | Delete an account                    | Yes  |
| GET    | `/transactions`         | List transactions (supports filters) | Yes  |
| GET    | `/transactions/stats`   | Income/expense/category statistics   | Yes  |
| POST   | `/transactions`         | Create a transaction, update balance | Yes  |
| PUT    | `/transactions/:id`     | Update a transaction, fix balance    | Yes  |
| DELETE | `/transactions/:id`     | Delete a transaction, fix balance    | Yes  |
| GET    | `/health`               | Server health check                  | No   |

Endpoints marked Yes need an `Authorization: Bearer <token>` header.

Example request:

```bash
# Login
curl -X POST http://localhost:3000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"user@mail.com","password":"123456"}'
```

## Notes

- Account balances update automatically, inside a database transaction, when a transaction is created, updated, or deleted.
- Filter transactions with the query params `startDate`, `endDate`, `type`, `category`, and `accountId`.
- The backend listens on `0.0.0.0` so the Android emulator (`10.0.2.2`) and physical devices can reach it.
