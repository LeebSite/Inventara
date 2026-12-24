# Berkontribusi ke Inventara

Terima kasih sudah mau membantu. Panduan ini singkat saja, supaya kontribusi pertama tidak terasa ribet.

## Menyiapkan lingkungan

Ikuti langkah "Menjalankan aplikasi secara lokal" di [README](README.md): SQL Server lewat Docker Compose, konfigurasi API lewat User Secrets, lalu frontend dari folder `client/`. Jangan pernah commit file `.env`, connection string asli, kunci JWT, atau password apa pun.

## Sebelum membuka pull request

- Jalankan test .NET dari root repository: `dotnet test Inventara.sln`
- Pastikan frontend bisa dibangun: dari folder `client/`, jalankan `npm run build`
- CI menjalankan kedua pemeriksaan itu pada setiap pull request, dan keduanya harus hijau sebelum merge.

## Gaya commit

Pesan commit memakai pola Conventional Commits berbahasa Indonesia, satu perubahan logis per commit. Contoh: `feat: tambah filter lokasi pada daftar aset`, `fix: perbaiki hitung pinjaman terlambat`, `docs: perbarui langkah menjalankan test`.

## Melaporkan bug dan mengusulkan fitur

Buka issue dengan judul yang jelas. Untuk bug, sertakan langkah memunculkannya, hasil yang diharapkan, dan hasil yang sebenarnya terjadi. Untuk usulan fitur, jelaskan masalah yang ingin diselesaikan, bukan hanya solusinya.

## Hal yang perlu dijaga

- Aturan bisnis tinggal di lapis Domain dan Application, bukan di controller atau komponen React.
- Otorisasi selalu ditegakkan di API, frontend hanya membantu navigasi.
- Perubahan yang menyentuh data penting sebaiknya tercatat di audit log, mengikuti pola yang sudah ada.
