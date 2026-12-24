# Inventara

[![CI](https://github.com/LeebSite/Inventara/actions/workflows/ci.yml/badge.svg)](https://github.com/LeebSite/Inventara/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/LeebSite/Inventara)](https://github.com/LeebSite/Inventara/releases/tag/v1.0.0)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

Inventara adalah aplikasi manajemen inventaris untuk mengelola aset, peminjaman, maintenance, pengguna, dan audit aktivitas. Solusi terdiri dari REST API ASP.NET Core dan frontend React.

Masalah yang ingin diselesaikan sederhana: pencatatan aset yang tersebar di spreadsheet membuat status barang, siapa yang meminjam, dan kapan terakhir dirawat sulit dilacak. Inventara memusatkan ketiganya dalam satu aplikasi dengan tiga peran pengguna (Admin, Staff, dan User), delapan tabel di SQL Server, dan audit log untuk setiap perubahan penting. Versi [v1.0.0](https://github.com/LeebSite/Inventara/releases/tag/v1.0.0) adalah rilis stabil pertama, dengan CI yang menjalankan test .NET dan build client pada setiap push.

## Prasyarat

- .NET SDK yang mendukung target framework solution
- Docker Desktop dengan Docker Compose
- Node.js dan npm

## Menjalankan aplikasi secara lokal

### 1. Jalankan SQL Server

Salin `.env.example` menjadi `.env`, lalu isi `MSSQL_SA_PASSWORD` dengan password SQL Server yang kuat. Setelah itu jalankan dari root repository:

```powershell
docker compose up -d
```

### 2. Konfigurasikan dan jalankan API

Konfigurasi lokal disimpan dengan .NET User Secrets, bukan di source control. Jalankan dari root repository:

```powershell
dotnet user-secrets init --project src/Inventara.Api
dotnet user-secrets set "ConnectionStrings:DefaultConnection" "Server=localhost,1433;Database=InventaraDb;User Id=sa;Password=<MSSQL_SA_PASSWORD>;TrustServerCertificate=True" --project src/Inventara.Api
dotnet user-secrets set "Jwt:SigningKey" "<random-secret-minimal-32-byte>" --project src/Inventara.Api
dotnet user-secrets set "SeedAdmin:FullName" "Inventara Admin" --project src/Inventara.Api
dotnet user-secrets set "SeedAdmin:Email" "admin@inventara.local" --project src/Inventara.Api
dotnet user-secrets set "SeedAdmin:Password" "<password-admin-yang-kuat>" --project src/Inventara.Api
```

Gunakan nilai `MSSQL_SA_PASSWORD` yang sama pada connection string dan `.env`. Ganti semua nilai placeholder sebelum menjalankan API. Seeder membuat akun Admin pertama dengan password tersebut dan menyimpan hash BCrypt; kredensial password demo tidak ditanam di repository.

Terapkan migrasi dan jalankan API:

```powershell
dotnet ef database update --project src/Inventara.Infrastructure --startup-project src/Inventara.Api
dotnet run --project src/Inventara.Api --launch-profile http
```

- API: <http://localhost:5090>
- Swagger UI: <http://localhost:5090/swagger>

### 3. Jalankan frontend

```powershell
cd client
npm install
npm run dev
```

Buka <http://localhost:5173>. Frontend menggunakan `http://localhost:5090/api/v1` secara default. Untuk mengubahnya, buat `client/.env.local`:

```dotenv
VITE_API_URL=http://localhost:5090/api/v1
```

API mengizinkan CORS dari `http://localhost:5173`. Token akses disimpan di `localStorage`; route frontend membantu navigasi berdasarkan role, sementara otorisasi tetap ditegakkan API.
Endpoint login membatasi lima percobaan per alamat IP dalam satu menit. Gunakan `POST /api/v1/auth/logout` untuk mencabut token aktif; perubahan password juga mencabut token lama.

## Kredensial demo

Seeder menyediakan akun Admin awal berdasarkan konfigurasi `SeedAdmin` di User Secrets. Gunakan email dan password yang Anda masukkan pada langkah konfigurasi. Tidak ada password demo tetap di repository. Admin dapat mendaftarkan akun Staff/User melalui halaman **Master Data**.

## Fitur

- Dashboard ringkasan aset, distribusi kategori, dan daftar pinjaman terlambat.
- Aset: pencarian, filter, pagination, pengelolaan aset, foto, dan export Excel.
- Detail aset dengan informasi spesifikasi dan riwayat yang diizinkan untuk role pengguna.
- Pengajuan pinjaman, keputusan Admin, pencatatan pengembalian, serta otomatisasi tiket maintenance saat aset dikembalikan dalam kondisi rusak.
- Maintenance: pembuatan tiket, pembaruan status/biaya, dan penyelesaian tiket.
- Master data kategori, lokasi, vendor, dan pengguna.
- Audit log dengan filter entitas, pengguna, dan tanggal.

## Arsitektur

- `src/Inventara.Domain`: entitas, enum, dan aturan inti domain.
- `src/Inventara.Application`: kontrak use case, service, validasi, serta DTO.
- `src/Inventara.Infrastructure`: EF Core, SQL Server, repository, migrasi, penyimpanan file, dan seeder.
- `src/Inventara.Api`: endpoint REST, autentikasi JWT, middleware, dokumentasi OpenAPI, serta logging.
- `client/`: SPA React + TypeScript menggunakan Vite, Tailwind CSS, shadcn/ui, React Router, Axios, dan Recharts.

## Build frontend

Dari folder `client/`:

```powershell
npm run build
```

## Menjalankan test

Dari root repository:

```powershell
dotnet test Inventara.sln
```

CI di GitHub Actions menjalankan test .NET dan build client pada setiap push dan pull request ke `main`.

## Struktur folder

```text
Inventara/
|-- src/
|   |-- Inventara.Domain/          Entitas, enum, aturan inti domain
|   |-- Inventara.Application/     Use case, service, validasi, DTO
|   |-- Inventara.Infrastructure/  EF Core, SQL Server, migrasi, seeder
|   `-- Inventara.Api/             Endpoint REST, JWT, middleware, OpenAPI
|-- tests/
|   `-- Inventara.Tests/           Test .NET
|-- client/                        SPA React + TypeScript (Vite)
|-- docker-compose.yml             SQL Server untuk pengembangan lokal
`-- Inventara.sln
```

## Keputusan teknis

Beberapa pilihan yang diambil dengan sengaja, beserta alasannya:

- **Clean Architecture empat lapis.** Domain tidak bergantung pada framework, Application memegang aturan use case, Infrastructure mengurus EF Core dan file, Api hanya pintu masuk HTTP. Tujuannya supaya aturan bisnis bisa diuji tanpa database dan perubahan di satu lapis tidak merembet ke mana-mana.
- **JWT dengan pencabutan token.** Token akses memang stateless, tetapi logout dan perubahan password mencabut token aktif di sisi server. Tanpa ini, token yang bocor tetap berlaku sampai kedaluwarsa.
- **User Secrets untuk konfigurasi lokal.** Connection string, kunci penandatangan JWT, dan password admin awal tidak pernah masuk source control. Yang ada di repository hanya placeholder.
- **Rate limit pada endpoint login.** Maksimal lima percobaan per alamat IP dalam satu menit, untuk memperlambat tebakan password tanpa mengganggu pemakaian normal.
- **Audit log sebagai fitur, bukan catatan tempelan.** Perubahan entitas tercatat dengan pengguna dan waktunya, dan bisa difilter dari antarmuka. Untuk inventaris, pertanyaan "siapa yang mengubah ini" sama pentingnya dengan datanya sendiri.
- **Seeder admin tanpa password demo.** Akun Admin pertama dibuat dari konfigurasi `SeedAdmin` milik pengembang sendiri dan password-nya disimpan sebagai hash BCrypt. Tidak ada kredensial tetap yang bisa dicoba orang lain.

## Batasan

Yang perlu diketahui sebelum memakai atau menilai proyek ini:

- SQL Server dijalankan lewat Docker Compose untuk pengembangan lokal. Belum ada deployment publik, jadi cara menjalankan yang didukung saat ini adalah lokal seperti langkah di atas.
- Token akses frontend disimpan di `localStorage`. Praktis untuk aplikasi internal, tetapi lebih rentan terhadap XSS dibanding cookie `HttpOnly`. Ini kompromi yang disadari, bukan kelalaian.
- Otorisasi ditegakkan di API. Route frontend hanya membantu navigasi berdasarkan role, bukan pengaman.

## Lisensi

MIT. Lihat [LICENSE](LICENSE).
