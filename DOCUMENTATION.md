# 📖 Dokumentasi Lengkap Proyek: LUMORA Visual Studio Platform

> **LUMORA — Stories, in Focus.**  
> *Platform web editorial fotografi dan videografi terintegrasi untuk momen personal, wisuda, perayaan intim, serta komersial UMKM dengan sistem kurasi kru, bagi hasil berbasis paket, escrow pembayaran, dan pelacakan progres transparan.*

---

## 📑 Daftar Isi
1. [Ringkasan Eksekutif & Filosofi Brand](#1-ringkasan-eksekutif--filosofi-brand)
2. [Spesifikasi Teknis & Arsitektur Sistem](#2-spesifikasi-teknis--arsitektur-sistem)
3. [Arsitektur Peran Pengguna (Multi-Role System)](#3-arsitektur-peran-pengguna-multi-role-system)
4. [Alur Kerja Utama (End-to-End User Workflows)](#4-alur-kerja-utama-end-to-end-user-workflows)
   - [A. Alur Klien: Dari Pemesanan hingga Hasil Akhir](#a-alur-klien-dari-pemesanan-hingga-hasil-akhir)
   - [B. Alur Mitra Kru: Pendaftaran, Dispatch, & Honor](#b-alur-mitra-kru-pendaftaran-dispatch--honor)
   - [C. Alur Keuangan: Escrow, Dompet Digital, & Penarikan Dana](#c-alur-keuangan-escrow-dompet-digital--penarikan-dana)
5. [Rincian Modul & Fitur Unggulan](#5-rincian-modul--fitur-unggulan)
6. [Struktur Database & Diagram Entitas (ERD)](#6-struktur-database--diagram-entitas-erd)
7. [Keamanan, Validasi, & Integritas Data](#7-keamanan-validasi--integritas-data)
8. [Panduan Operasional & Deployment Produksi](#8-panduan-operasional--deployment-produksi)

---

## 1. Ringkasan Eksekutif & Filosofi Brand

### 🌿 Identitas & Visi Studio
LUMORA lahir sebagai solusi studio dokumentasi modern yang menjembatani kesenjangan antara layanan agensi berbiaya tinggi dan fotografer lepasan (*freelancer*) yang sering kali minim transparansi progres. 

- **Nuansa Desain (Visual Editorial):**  
  Mengusung estetika *warm botanical editorial* yang tenang, hangat, dan berkelas. Mengombinasikan tipografi editorial klasik (*Newsreader Serif*) untuk judul naratif dan *Plus Jakarta Sans* untuk antarmuka fungsional, dibalut aksen warna *deep forest emerald* (`#064e3b`), *antique gold* (`#d97706`), dan latar lembut *cream ivory*.
- **Pemisahan Segmen Kebutuhan:**
  1. **Segmen Personal:** Momen wisuda, sesi potret keluarga, dan pernikahan intim (*intimate wedding*). Pendekatan visual berfokus pada emosi alami dan warna hangat (*warm tone candid*).
  2. **Segmen UMKM & Komersial:** Foto katalog produk, menu kuliner, serta video vertikal (*Shorts / Reels*). Pendekatan visual berfokus pada detail tekstur, pencahayaan komersial, dan daya pikat penjualan.

---

## 2. Spesifikasi Teknis & Arsitektur Sistem

```mermaid
flowchart TD
    Client["Klien (Web Browser)"] <--> WebServer["Nginx Web Server (:80)"]
    Crew["Mitra Kru (Mobile/Web)"] <--> WebServer
    Admin["Admin Studio (Web)"] <--> WebServer
    
    WebServer <--> PHP["PHP 8.3-FPM (Laravel 11 App)"]
    PHP <--> DB[("Database (MySQL / SQLite)")]
    PHP <--> Storage[("Storage (Local / Cloud Uploads)")]
    PHP <--> Gateway["Payment Gateway (Midtrans/Xendit) via Webhook"]
    PHP <--> WA["WhatsApp Gateway (Fonnte / Wablas)"]
    PHP <--> Reverb["WebSockets (Laravel Reverb / Echo)"]
```

### 🛠️ Tech Stack:
- **Backend Framework:** Laravel 11 berjalan di atas **PHP 8.3**.
- **Frontend Layer:** Blade Templating dengan Vanilla CSS modular modern (dimuat instan dari `public/assets/css/style.css`).
- **Database Engine:** MySQL 8.0 (lokal Laragon & produksi cloud Aiven) dengan dukungan portabilitas penuh ke SQLite in-memory untuk automated testing.
- **Real-Time Engine:** Laravel Reverb & Echo untuk siaran pembaruan status proyek dan penugasan kru secara instan.
- **Containerization & CI/CD:** Docker multi-stage build, Nginx reverse proxy, Supervisord process manager, siap di-deploy ke Render.com atau VPS Linux.
- **Test Suite:** **106 Automated Feature & Unit Tests** (100% lulus hijau, 480 assertions) mencakup proteksi konkurensi, keamanan pembayaran, dispatch kru, dan alur pendaftaran.

---

## 3. Arsitektur Peran Pengguna (Multi-Role System)

Aplikasi LUMORA membagi hak akses ke dalam **3 peran pengguna** yang terisolasi dengan middleware keamanan:

```mermaid
graph LR
    User["Aktor Sistem"] --> Client["1. Klien / Customer (role: 'user')"]
    User --> Crew["2. Mitra Kru Kreatif (role: 'crew')"]
    User --> Admin["3. Administrator Studio (role: 'admin')"]
```

### 1. Klien / Pelanggan (`role: 'user'`)
- Mengakses katalog paket dan mengecek kuota tanggal acara secara live.
- Mengajukan pesanan proyek dokumentasi baru dengan penguncian harga (*price snapshotting*).
- Membayar via transfer bank (upload bukti transfer) atau memotong saldo instan dari **Dompet Lumora**.
- Memantau timeline progres proyek dalam 7 tahapan transparan.
- Mengakses galeri digital hasil foto/video dan mengajukan revisi sesuai kuota paket.
- Memberikan ulasan kinerja dan rating bintang (1–5) kepada masing-masing kru yang bertugas.
- Menarik sisa dana refund/saldo melalui fitur Penarikan Dana (*Payout*).

### 2. Mitra Kru Kreatif (`role: 'crew'`)
- Mendaftar mandiri melalui portal publik kemitraan `/join-crew`.
- Menerima tawaran penugasan proyek (*job dispatch invitation*) dengan sistem bagi hasil berbasis nilai paket.
- Mengonfirmasi kesiapan kehadiran (*Call Sheet*) dan lokasi liputan H-1 acara.
- Menyetorkan tautan footage mentah (*RAW Drive URL*) dan catatan lapangan pasca-pemotretan.
- Melihat jadwal agenda pribadi di **Kalender Liputan Kru** (`/crew/calendar`).
- Bertanggung jawab atas inventaris bodi kamera, lensa, dan lighting studio yang dipinjamkan.
- Memantau slip honor dan menarik saldo pendapatan ke rekening bank pribadi.

### 3. Administrator Studio (`role: 'admin'`)
- Memiliki akses penuh ke seluruh modul studio di `/admin`.
- Meninjau, memverifikasi, atau menolak pembayaran klien.
- Mengatur status proyek, kurasi hasil editing, dan menyetujui revisi akhir klien.
- Mengelola **Kalender Master Studio 7-Kolom** untuk memantau kapasitas slot liputan harian.
- Mengurasi berkas pelamar mitra kru baru (menyetujui portofolio, mempromosikan role akun, atau memberikan feedback penolakan).
- Mengelola inventaris peralatan kamera (*gears*) dan pembagian slip honor kru.
- Memvalidasi permohonan penarikan dana (*withdrawal*) klien dan kru ke rekening bank tujuan.
- Memantau log notifikasi WhatsApp otomatis dan webhook payment gateway.

---

## 4. Alur Kerja Utama (End-to-End User Workflows)

### A. Alur Klien: Dari Pemesanan hingga Hasil Akhir

```mermaid
sequenceDiagram
    autonumber
    actor K as Klien
    participant S as Web LUMORA
    participant D as Dispatch Engine
    participant C as Mitra Kru
    participant A as Admin Studio

    K->>S: Pilih Paket & Masukkan Tanggal Acara
    S-->>K: Validasi Kuota Harian (Tersedia / Penuh)
    K->>S: Kirim Form Pemesanan Proyek (Status: submitted)
    K->>S: Lakukan Pembayaran (DP / Lunas / Saldo)
    A->>S: Verifikasi Bukti Pembayaran (Status: in_escrow)
    S->>D: Trigger Automated Crew Matching
    D->>C: Kirim Undangan Job via WhatsApp & Portal Kru
    C->>S: Kru Terima Penugasan (Kuota Terpenuhi)
    S-->>K: Proyek Dikonfirmasi (Status: confirmed)
    Note over C,K: Hari-H: Pelaksanaan Liputan Lapangan
    C->>S: Kru Setor Footage RAW (Status: editing)
    A->>S: Admin Upload Link Galeri Digital (Status: review)
    K->>S: Klien Menyetujui Hasil Akhir (Status: completed)
    K->>S: Klien Beri Rating Bintang (1-5) & Ulasan Kinerja Kru
```

1. **Eksplorasi & Cek Ketersediaan Slot:**  
   Klien memilih paket sesuai kebutuhan. Saat memilih tanggal di form pemesanan, sistem otomatis menghitung jumlah proyek yang sudah terkunci pada tanggal tersebut. Jika kuota harian (maks. 2-3 proyek/hari) telah penuh, sistem mencegah *double booking*.
2. **Penguncian Harga (*Price Snapshotting*):**  
   Saat pesanan dibuat, harga paket saat itu langsung dikunci ke kolom `projects.price`. Perubahan harga katalog di masa depan tidak akan memengaruhi proyek yang sudah diajukan.
3. **Pembayaran Escrow:**  
   Dana yang dibayarkan klien masuk ke rekening penampungan studio (*Escrow*). Dana tidak langsung diserahkan ke kru hingga pekerjaan benar-benar tuntas.
4. **Penyetoran Hasil & Siklus Revisi:**  
   Setelah liputan selesai, kru menyetor footage RAW. Tim editor mengolah karya dan mengirim link galeri digital ke ruang proyek klien. Klien dapat mengajukan catatan revisi (misal: koreksi warna atau urutan klip) sesuai kuota revisi paket sebelum menyelesaikan proyek.

---

### B. Alur Mitra Kru: Pendaftaran, Dispatch, & Honor

#### 1. Pendaftaran & Kurasi Publik
```mermaid
flowchart LR
    A["Calon Kru Isi Form (/join-crew)"] --> B["Akun User Dibuat Otomatis"]
    B --> C["Data Disimpan di 'crew_applications' (pending)"]
    C --> D["Pelamar Cek Status di (/join-crew/status)"]
    D --> E["Admin Kurasi di (/admin/crew-applications)"]
    E -->|Approve| F["Role Di-upgrade jadi 'crew' + Masuk Roster 'crews'"]
    E -->|Reject| G["Status 'rejected' + Alasan Edukatif Kurator"]
```

- **Pendaftaran Bebas Hambatan (*Frictionless*):** Calon fotografer/videografer dapat melamar tanpa harus mendaftar akun terlebih dahulu; sistem otomatis membuatkan akun dan langsung mengautentikasinya.
- **Penilaian Menyeluruh:** Admin memeriksa portofolio online (Google Drive/Behance/Instagram), spesifikasi bodi kamera pribadi (wajib dual slot memori untuk backup), daftar lensa, stabilizer, dan pengalaman kerja.

#### 2. Skema Honor Berbasis Paket Proyek (Package-Based Revenue Share)
LUMORA meninggalkan skema tarif flat kaku (`standard_rate`) dan menerapkan sistem bagi hasil proporsional yang adil terhadap skala proyek:

$$\text{Crew Pool} = \text{Harga Paket} \times (100\% - \text{Komisi Admin Studio})$$

$$\text{Honor Per Kru} = \frac{\text{Crew Pool}}{\max(1, \text{Jumlah Kuota Kru yang Dibutuhkan})}$$

> **Contoh Kasus Riil:**
> - Klien memesan **Paket Signature Story** seharga **Rp 4.000.000**.
> - Komisi platform studio: **20%** ($\text{Crew Pool} = 80\% \times 4.000.000 = \text{Rp } 3.200.000$).
> - Kebutuhan kru: **2 Orang** (1 Fotografer + 1 Videografer).
> - **Honor yang diterima tiap kru:** $\text{Rp } 3.200.000 / 2 = \mathbf{\text{Rp } 1.600.000}$ per penugasan.

---

### C. Alur Keuangan: Escrow, Dompet Digital, & Penarikan Dana

```mermaid
flowchart TD
    P["Pembayaran Klien"] --> E["Rekening Escrow Studio (Dana Ditahan)"]
    E --> ProjDone["Proyek Selesai & Disetujui Klien"]
    
    ProjDone --> CreditCrew["Kredit Otomatis ke Dompet Lumora Kru"]
    ProjDone --> StudioProfit["Komisi Platform (20%) Masuk Kas Studio"]
    
    CreditCrew --> W["Kru Buka Menu Dompet & Slip (/crew/honor)"]
    W --> ReqWithdraw["Ajukan Penarikan Dana (Withdrawal) ke Bank"]
    ReqWithdraw --> AdminVerif["Admin Transfer Bank & Upload Bukti"]
    AdminVerif --> Done["Status 'completed' & Saldo Berhasil Dicairkan"]
```

1. **Dompet Digital Lumora (`wallets`):**  
   Setiap user dan kru memiliki saldo dompet digital di sistem. Klien dapat menggunakannya untuk membayar proyek secara instan, dan kru menggunakannya untuk menampung akumulasi honor penugasan.
2. **Penarikan Dana (Withdrawal / Payout):**  
   Kru dan klien dapat mengajukan penarikan dana ke rekening bank mereka (BCA, Mandiri, BRI, BNI). Admin meninjau permohonan di panel `/admin/withdrawals`, melakukan transfer nyata, dan mengunggah bukti transfer untuk menyelesaikan penarikan.
3. **Webhook Siap Live (Payment Gateway):**  
   Tersedia rute webhook `POST /api/webhooks/payment-gateway` dengan validasi signature HMAC SHA-512 resmi untuk integrasi instan dengan Midtrans/Xendit saat hendak beralih ke mode otomatis penuh.

---

## 5. Rincian Modul & Fitur Unggulan

### 1. Modul Kalender Jadwal Pemotretan (Calendar View)
- **Master Kalender Admin (`/admin/calendar`):** Matriks kalender 7-kolom bulanan dengan kapasitas kuota harian, penanda status warna (*color-coded chips*), dan modal interaktif *Quick Call Sheet* harian.
- **Kalender Personal Kru (`/crew/calendar`):** Kalender khusus yang hanya menampilkan agenda pemotretan kru yang sedang login untuk mencegah jadwal bertabrakan (*double booking*).

### 2. Modul Ulasan Kinerja Kru (Rating & Review)
- Klien yang telah menyelesaikan proyek dapat memberikan rating bintang (1–5) dan ulasan teks kepada masing-masing kru yang bertugas di lapangan.
- Rating rata-rata otomatis dihitung dan ditampilkan di kartu profil kru untuk menjaga standar profesionalitas tim.

### 3. Modul WhatsApp Gateway & Log Notifikasi
- Layanan `WhatsAppService` otomatis mengirim pesan ke klien dan kru untuk:
  - Bukti penerimaan pendaftaran mitra kru baru.
  - Notifikasi persetujuan / penolakan lamaran kru.
  - Tawaran proyek otomatis (*dispatch invitation*).
  - Konfirmasi jadwal liputan dan pengingat H-1.
  - Konfirmasi verifikasi pembayaran dan penarikan dana.
- Dashboard log di `/admin/whatsapp` untuk memantau status pengiriman (`sent`, `failed`, `simulated`).

### 4. Modul Inventaris Peralatan Studio (Gear Management)
- Mencatat seluruh bodi kamera, lensa prime/zoom, lighting Godox, wireless mic, dan drone studio.
- Melacak status peralatan (`available`, `prepared`, `checked_out`, `maintenance`) dan mencatat kru yang bertanggung jawab membawanya ke lapangan.

---

## 6. Struktur Database & Diagram Entitas (ERD)

```mermaid
erDiagram
    USERS ||--o{ PROJECTS : "memesan"
    USERS ||--o| CREWS : "profil kru"
    USERS ||--o| WALLETS : "memiliki saldo"
    USERS ||--o{ CREW_APPLICATIONS : "mengajukan lamaran"
    PACKAGES ||--o{ PROJECTS : "dipilih pada"
    
    PROJECTS ||--o{ PAYMENTS : "memiliki tagihan"
    PROJECTS ||--o{ PROJECT_CREW_ASSIGNMENTS : "menugaskan"
    PROJECTS ||--o{ PROJECT_CREW_INVITATIONS : "menawarkan ke"
    PROJECTS ||--o{ PROJECT_REVISIONS : "memiliki riwayat revisi"
    PROJECTS ||--o{ CREW_REVIEWS : "menerima ulasan"
    
    CREWS ||--o{ PROJECT_CREW_ASSIGNMENTS : "menjalankan tugas"
    CREWS ||--o{ PROJECT_GEAR_ASSIGNMENTS : "meminjam alat"
    GEARS ||--o{ PROJECT_GEAR_ASSIGNMENTS : "dialokasikan"
    
    WALLETS ||--o{ WALLET_TRANSACTIONS : "mutasi saldo"
    WALLETS ||--o{ WITHDRAWALS : "mengajukan pencairan"
```

### Ringkasan Tabel Utama:
1. `users`: Data kredensial pengguna (`role`: `admin`, `user`, `crew`).
2. `packages`: Katalog paket dokumentasi, harga, batas revisi, dan kuota kru.
3. `projects`: Proyek klien, tanggal acara, lokasi, status tahapan, dan snapshot harga.
4. `payments`: Transaksi pembayaran DP/Pelunasan dan verifikasi escrow.
5. `crews`: Profil mitra kru, peran spesialisasi, dan nomor rekening.
6. `crew_applications`: Berkas lamaran mitra kru, tautan portofolio, dan log kurasi admin.
7. `project_crew_assignments`: Penugasan resmi kru ke proyek, nominal honor berbasis paket, dan link footage RAW.
8. `project_crew_invitations`: Log penawaran job otomatis ke kru sebelum dikonfirmasi.
9. `crew_reviews`: Penilaian bintang dan ulasan performa kerja kru oleh klien.
10. `wallets` & `withdrawals`: Saldo digital pengguna dan riwayat pencairan dana ke rekening bank.

---

## 7. Keamanan, Validasi, & Integritas Data

- **Proteksi Penguncian Konkurensi (*Pessimistic Locking*):**  
  Menggunakan `DB::transaction()` dan `lockForUpdate()` pada proses konfirmasi booking tanggal acara, penerimaan job kru, serta mutasi saldo dompet untuk mencegah *race conditions* atau *double booking*.
- **Keamanan Unggahan Berkas Privasi:**  
  Bukti transfer bank dan nota pencairan disimpan di penyimpanan terproteksi (`storage/app/private/`) dan hanya bisa diunduh oleh pemilik akun atau admin melalui route otentikasi khusus.
- **Validasi Signature Webhook:**  
  Webhook payment gateway memverifikasi signature kunci rahasia HMAC SHA-512 sebelum memproses pembaruan status pembayaran untuk mencegah manipulasi data dari pihak luar.
- **Rate Limiting Ketat:**  
  Percobaan login dibatasi maksimal 5x per menit per kombinasi email/IP, pendaftaran dibatasi 5x per jam, dan formulir reset sandi dibatasi 3x per menit untuk menangkal serangan *brute-force*.
- **Standardisasi Kode Bersih:**  
  Seluruh kode PHP telah diformat secara ketat menggunakan **Laravel Pint** mengikuti standar PSR-12.

---

## 8. Panduan Operasional & Deployment Produksi

### ☁️ Menjalankan di Render.com (Gratis & Siap Pakai)
Aplikasi sudah dilengkapi dengan `Dockerfile`, `docker/nginx.conf`, dan `docker/entrypoint.sh`:
1. Buat **Web Service** baru di dashboard [Render.com](https://render.com) dan hubungkan repositori GitHub Anda.
2. Pilih runtime **Docker** dan Region **Singapore**.
3. Masukkan Environment Variables penting:
   - `APP_KEY`: *(Gunakan key aplikasi Anda)*
   - `APP_URL`: `https://nama-service.onrender.com`
   - `DB_CONNECTION`: `sqlite` *(atau `mysql` jika menghubungkan ke Aiven.io)*
   - `RUN_MIGRATIONS`: `true`
   - `SESSION_DRIVER`: `cookie`
4. Deploy akan berjalan otomatis dalam 2–3 menit, menjalankan migrasi tabel, seeder bawaan, dan mengaktifkan HTTPS tanpa perlu konfigurasi server manual.

### 🏢 Akun Bawaan untuk Pengujian Sistem (Demo Credentials):
| Peran | Alamat Email | Kata Sandi | Akses Utama |
| :--- | :--- | :--- | :--- |
| **Administrator** | `admin@lumora.test` | `Admin123!` | `/admin` (Manajemen Proyek, Kurasi, Honor, Kalender) |
| **Klien / Pelanggan** | `user@lumora.test` | `User123!` | `/dashboard` (Pemesanan, Tracking, Dompet, Review) |
| **Mitra Kru** | `dimas.arya@lumora.test` | `Crew123!` | `/crew` (Tugas Liputan, Kalender, Slip Honor) |

---

*(Dokumentasi ini disusun sebagai panduan arsitektur resmi platform LUMORA Visual Studio).*
