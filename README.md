# 📊 E-Laporan - Sistem Pelaporan Elektronik

Sistem manajemen laporan elektronik berbasis web untuk mengelola pelaporan divisi dengan fitur verifikasi dan monitoring.

## 🚀 Fitur Utama

### 👑 Super Admin
- ✅ Kelola Admin Verifikator
- ✅ Kelola User PIC Divisi
- ✅ Kelola Master Divisi
- ✅ Kelola Periode Laporan
- ✅ Activity Logs
- ✅ Pengaturan Sistem

### 👨‍💼 Admin Verifikator
- ✅ Monitoring Laporan Real-time
- ✅ Verifikasi Laporan (Approve/Reject/Request Revisi)
- ✅ Komentar pada Laporan
- ✅ Rekap Laporan
- ✅ Export PDF & Excel

### 📋 PIC Divisi
- ✅ Upload Laporan dengan File Attachment
- ✅ Edit & Hapus Laporan (Status Draft)
- ✅ Submit Laporan untuk Verifikasi
- ✅ Upload Revisi berdasarkan Feedback Admin
- ✅ Tracking Status Laporan

## 🛠️ Tech Stack

- **Framework:** Laravel 11
- **Database:** MySQL
- **Frontend:** Tailwind CSS + Alpine.js
- **Charts:** Chart.js
- **Icons:** Font Awesome
- **Alerts:** SweetAlert2

## 📋 Persyaratan Sistem

- PHP >= 8.2
- Composer
- Node.js & NPM
- MySQL >= 5.7
- Laragon (Recommended) atau XAMPP

## 🔧 Instalasi

### 1. Clone Repository
```bash
git clone <repository-url>
cd Web-E-Lapor
```

### 2. Install Dependencies
```bash
composer install
npm install
```

### 3. Setup Environment
```bash
cp .env.example .env
php artisan key:generate
```

### 4. Konfigurasi Database
Edit file `.env`:
```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=web_e_lapor
DB_USERNAME=root
DB_PASSWORD=
```

### 5. Migrasi & Seeder
```bash
php artisan migrate:fresh --seed
```

### 6. Build Assets
```bash
npm run build
```

### 7. Jalankan Server
```bash
php artisan serve
```

Atau jika menggunakan Laragon, akses melalui: `http://localhost:8000`

## 🔐 Akun Default

Semua akun menggunakan password: **`password`**

### Super Admin
- Email: `superadmin@elapor.com`
- Role: Super Admin

### Admin Verifikator
- Email: `admin@elapor.com`
- Role: Admin

### PIC Divisi
- Email: `pic.it@elapor.com` (IT)
- Email: `pic.keuangan@elapor.com` (Keuangan)
- Email: `pic.hrd@elapor.com` (HRD)
- Role: PIC Divisi

**Lihat file [DAFTAR-AKUN.md](DAFTAR-AKUN.md) untuk detail lengkap**

## 📝 Registrasi User Baru

User PIC Divisi baru dapat mendaftar melalui:
1. Buka: http://localhost:8000/register
2. Isi form registrasi
3. Pilih divisi yang sesuai
4. Akun otomatis dibuat dengan role **PIC Divisi**

## 🗂️ Struktur Database

### Tabel Utama
- `users` - Data user (Super Admin, Admin, PIC)
- `divisis` - Master divisi organisasi
- `periodes` - Master periode laporan
- `laporans` - Data laporan dari PIC
- `komentars` - Komentar dari Admin
- `activity_logs` - Log aktivitas sistem

## 🎨 Kustomisasi

### Mengubah Warna Tema
Edit file `tailwind.config.js`:
```javascript
colors: {
    primary: {
        500: '#3b82f6',  // Biru default
        600: '#2563EB',
        // ...
    }
}
```

### Mengubah Logo
Ganti file di: `resources/views/components/application-logo.blade.php`

## 🐛 Troubleshooting

### CSS Tidak Muncul
```bash
npm run build
php artisan optimize:clear
```

### Error Permission
```bash
chmod -R 775 storage bootstrap/cache
```

### Route Not Found
```bash
php artisan route:clear
php artisan cache:clear
```

## 📚 Dokumentasi

### Alur Sistem Pelaporan

1. **PIC Upload Laporan**
   - PIC login dan masuk dashboard
   - Klik "Tambah Laporan"
   - Isi form dan upload file
   - Submit untuk verifikasi

2. **Admin Verifikasi**
   - Admin melihat laporan masuk
   - Review laporan & file
   - Approve / Reject / Request Revisi

3. **PIC Revisi (Jika diperlukan)**
   - PIC melihat feedback admin
   - Upload file revisi
   - Submit ulang

4. **Monitoring & Rekap**
   - Admin dapat monitoring semua laporan
   - Export rekap dalam PDF/Excel

## 🔒 Keamanan

- ✅ Password hashing menggunakan bcrypt
- ✅ CSRF Protection
- ✅ Role-based Access Control
- ✅ Input validation & sanitization
- ✅ Activity logging

## 👥 Tim Pengembang

Dikembangkan dengan ❤️ untuk meningkatkan efisiensi pelaporan organisasi.

## 📄 Lisensi

Project ini menggunakan lisensi MIT.

---

**Versi:** 1.0.0  
**Tanggal Rilis:** 26 Juli 2026  
**Framework:** Laravel 11
