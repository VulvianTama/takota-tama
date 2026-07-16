# Takota — Frontend

React web app untuk sistem presensi dan absensi.

## Tech Stack

- **React 18** + Vite
- **HeroUI** + Gravity UI (komponen)
- **Tailwind CSS** (styling)
- **Sonner** (toast notifications)

## Struktur Folder

```
frontend/
├── src/
│   ├── admin/                  # Halaman & komponen admin
│   │   ├── components/         # UI komponen (modal, tabel, dll)
│   │   ├── lib/
│   │   │   ├── api.js          # API client admin
│   │   │   ├── normalize.js    # Normalizer response
│   │   │   └── session.js      # Token management
│   │   └── pages/              # Halaman admin
│   │       ├── AdminDashboard.jsx
│   │       ├── AdminUsers.jsx
│   │       ├── AdminAttendance.jsx
│   │       ├── AdminAbsence.jsx
│   │       └── AdminReports.jsx
│   ├── components/             # Komponen shared (user)
│   ├── lib/                    # Utilities user
│   │   └── api.js              # API client user
│   └── pages/                  # Halaman user
│       ├── Login.jsx
│       ├── Main.jsx
│       ├── Attendance.jsx
│       ├── Absence.jsx
│       ├── Photos.jsx
│       └── ChangePassword.jsx
├── index.html
├── package.json
└── vite.config.js
```

## Setup

```bash
npm install
npm run dev
```

Dev server berjalan di `http://localhost:5173`

Secara default frontend menghubungi backend di `http://localhost:8080`.
URL ini bisa diubah lewat halaman **Settings** di admin dashboard.

## Build Production

```bash
npm run build
# Output di: dist/
```

## Halaman Utama

### User
| Path | Deskripsi |
|------|-----------|
| `/` | Login |
| `/main` | Dashboard (status hari ini + riwayat izin) |
| `/attendance` | Submit presensi (GPS + foto) |
| `/absence` | Ajukan izin/sakit |
| `/photos` | Galeri foto presensi |
| `/change-password` | Ganti password |

### Admin
| Path | Deskripsi |
|------|-----------|
| `/admin/dashboard` | Dashboard statistik |
| `/admin/users` | Kelola user (CRUD) |
| `/admin/attendance` | List & hapus presensi |
| `/admin/absence` | Setujui/tolak/hapus izin |
| `/admin/reports` | Rekap & export (CSV/XLSX/PDF) |
