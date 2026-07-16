# Takota — Sistem Presensi & Absensi

Aplikasi presensi dan absensi berbasis web, dibangun dengan Go (backend) dan React (frontend).

## Struktur Folder

```
takota-app-main/
├── backend/    # Go API server
└── frontend/   # React web app (Vite)
```

## Cara Menjalankan

### 1. Backend

```bash
cd backend

# Copy environment
copy .env.example .env
# Edit .env sesuai kebutuhan

# Start services (PostgreSQL, Redis, MinIO)
docker compose up -d

# Jalankan API server
go run cmd/api/main.go
```

Backend berjalan di: `http://localhost:8080`

### 2. Frontend

```bash
cd frontend

# Install dependencies
npm install

# Jalankan dev server
npm run dev
```

Frontend berjalan di: `http://localhost:5173`

## Default Login

| Role  | Username | Password  |
|-------|----------|-----------|
| Admin | admin    | admin123  |
| User  | user001  | user123   |

## Tech Stack

- **Backend**: Go, Gin, GORM, PostgreSQL, Redis, MinIO
- **Frontend**: React 18, Vite, HeroUI, Tailwind CSS
