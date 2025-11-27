# 🧺 Laundry Track — Modular CodeIgniter 4 Application

Laundry Track adalah aplikasi manajemen laundry berbasis web menggunakan **CodeIgniter 4** dengan arsitektur **modular HMVC**.  
Aplikasi ini membantu usaha laundry dalam mengelola order, pelanggan, layanan, pembayaran, dan status cucian secara efisien.

---

## 🚀 Fitur Utama
- Login & Register menggunakan **CodeIgniter Shield**
- Manajemen Pelanggan
- Manajemen Order & Detail Order
- Status Pengerjaan (Received → Washing → Ironing → Ready → Delivered)
- Manajemen Pembayaran & Invoice
- Dashboard Ringkasan Pendapatan & Status Order
- Log Aktivitas (Opsional)
- Support AJAX API

---

## 📁 Struktur Proyek (Modular)
app/
└── Modules/
├── Auth/
├── Dashboard/
├── Customers/
├── Orders/
├── Services/
├── Payments/
└── Profile/
public/
writable/
vendor/

---

Setiap module berisi:
Config/
Controllers/
Models/
Views/

---

## 🛠️ Teknologi yang Digunakan
| Komponen | Versi / Teknologi |
|---------|-------------------|
| Backend | CodeIgniter 4 |
| Autentikasi | CodeIgniter Shield |
| Database | MySQL/MariaDB |
| UI | AdminLTE-4.0.0-rc4 |
| Response | MVC + AJAX/JSON |

---

## 📦 Instalasi & Setup

### 1️⃣ Clone Repository
```bash
git clone https://github.com/aligea/laundry-track.git
cd laundry-track
```

### 2️⃣ Install Dependencies
```bash
composer install
```

### 3️⃣ Copy File ENV
```bash
cp env .env
```

### 4️⃣ Konfigurasi .env
Sesuaikan database & app URL:
```bash
CI_ENVIRONMENT = development

app.baseURL = 'http://localhost:8080'

database.default.hostname = localhost
database.default.database = laundrytrack
database.default.username = root
database.default.password = 
database.default.DBDriver = MySQLi
```

## 🗄️ Migrasi Database

1️⃣ Jalankan migrasi Shield
```
php spark migrate --all
```

2️⃣ Jalankan seeder Shield untuk admin
```
php spark db:seed AuthSeeder
```

## ▶️ Menjalankan Aplikasi
```
php spark serve
```
Buka di browser:
```
http://localhost:8080
```

## 📌 TODO (Roadmap)
	•	Notifikasi WhatsApp ke pelanggan
	•	Multi-Outlet Laundry
	•	Export laporan ke Excel/PDF
	•	Mobile App API

## 👨‍💻 Kontribusi

Pull Request dipersilakan.
Standar commit:
```
feat: tambah fitur pembayaran
fix: perbaikan validasi email
refactor: pemisahan layer repository
```

📝 Lisensi

MIT License — silakan gunakan dan modifikasi sesuai kebutuhan.

⸻

💙 Terima kasih telah menggunakan Laundry Track

Jika proyek ini bermanfaat, jangan lupa ⭐ di GitHub!