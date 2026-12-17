# LUMORA Studio — Laravel Web Application

**LUMORA (Stories, in Focus)** adalah platform manajemen proyek studio fotografi & videografi bernuansa *Botanical Editorial* yang kini telah dikonversi sepenuhnya ke **Laravel Framework**.

## Struktur Utama

- `app/Http/Controllers/` — Controller utama (`HomeController`, `AuthController`, `ProjectController`, `PaymentController`, `ChatController`, `ConsultationController`, `AdminController`)
- `app/Http/Middleware/EnsureAdmin.php` — Middleware proteksi rute panel Administrator
- `app/Models/` — Eloquent Models (`User`, `Package`, `Project`, `ProjectUpdate`, `Message`, `Consultation`, `Payment`, `Deliverable`, `Portfolio`, `Testimonial`)
- `app/Support/LumoraHelper.php` — Helper bisnis untuk perhitungan slot kru harian, deteksi bentrok konsultasi, penomoran Invoice/Kwitansi, dan verifikasi pembayaran otomatis
- `database/migrations/` & `database/seeders/` — Skema migrasi database dan data awal (Seeder)
- `resources/views/` — Tampilan berbasis Blade Templates dengan pembaruan tipografi editorial (`Instrument Serif` + `Plus Jakarta Sans`)
- `public/assets/` & `public/uploads/` — File CSS, JavaScript, dan penyimpanan bukti pembayaran / foto portofolio
- `backup_php_native/` — Backup lengkap seluruh kode PHP Native sebelumnya

## Cara Menjalankan

### 1. Melalui Laragon (Apache / Nginx)
Aplikasi dapat langsung diakses melalui:
- `http://localhost/LUMORA_Full_Web_App/`
- Atau Virtual Host Laragon: `http://lumora_full_web_app.test/`

### 2. Melalui Artisan Development Server
```bash
php artisan serve
```
Lalu buka `http://127.0.0.1:8000`.

### 3. Migrasi & Seeder Database
Konfigurasi database diatur pada file `.env` (`DB_DATABASE=lumora_app_db`).
```bash
php artisan migrate --seed
```

## Akun Demo

- **Administrator**: `admin@lumora.test` / `Admin123!`
- **Pelanggan**: `user@lumora.test` / `User123!`
