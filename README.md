# Game Top-Up Platform

## 📋 Deskripsi Proyek

Platform website game top-up yang terdiri dari Frontend dan Backend untuk memproses transaksi top-up game secara otomatis dan manual. Platform ini dirancang untuk aman, efisien, dan mampu menangani transaksi dalam jumlah besar.

## 🎯 Tujuan Utama

Membangun platform top-up game yang:
- Aman dan terproteksi dari berbagai serangan siber
- Efisien dalam memproses transaksi besar
- Otomatis dalam proses order dan pembayaran
- Skalabel untuk 100-500 transaksi concurrently

## 🛠 Tech Stack

### Frontend
- **Framework**: ReactJS
- **Styling**: [CSS Framework yang dipilih]
- **State Management**: [Ditentukan kemudian]
- **Build Tool**: Vite / Webpack

### Backend
- **Runtime**: Node.js
- **Framework**: Express.js / Fastify
- **Language**: TypeScript / JavaScript
- **Authentication**: JWT (JSON Web Token)

### Database & Cache
- **Primary Database**: PostgreSQL
- **Cache**: Redis
- **ORM**: Prisma / TypeORM

### Payment Gateway
- DUITKU
- MIDTRANS
- TRIPAY
- Metode pembayaran: QRIS, E-Wallet, Transfer Bank

### Vendor API Integration
- Digiflazz
- JollyMax
- Itemku
- Lainnya

## 📁 Struktur Direktori

```
game/
├── docs/                    # Dokumentasi teknis
│   ├── ARCHITECTURE.md      # Arsitektur sistem
│   ├── API_SPEC.md          # Spesifikasi API
│   ├── DATABASE_SCHEMA.md   # Skema database
│   ├── FEATURES.md          # Detail fitur
│   └── DEPLOYMENT.md        # Panduan deployment
├── frontend/                # Frontend application
│   ├── src/
│   ├── public/
│   ├── package.json
│   └── README.md
├── backend/                 # Backend application
│   ├── src/
│   ├── prisma/              # Database schema
│   ├── package.json
│   └── README.md
├── docker-compose.yml       # Docker configuration
└── README.md               # File ini
```

## 🚀 Fitur Utama

Lihat detail lengkap di [docs/FEATURES.md](docs/FEATURES.md)

### Transaksi & Pembayaran
- ✅ Transaksi Otomatis & Manual
- ✅ Deposit Member
- ✅ Pembayaran Otomatis
- ✅ Cek Mutasi Rekening iBanking (BCA, Mandiri)
- ✅ Notifikasi via WhatsApp & Email

### Produk & Vendor
- ✅ Auto Cek ID Game
- ✅ Integrasi API Vendor
- ✅ Auto Sync Produk Vendor
- ✅ Import Masal Produk
- ✅ Stok Voucher Instan

### Laporan & Keanggotaan
- ✅ Laporan Harian/Bulanan/Tahunan
- ✅ Keanggotaan Multi Level
- ✅ Akun Tim
- ✅ Ekspor Data

### Marketing & Promo
- ✅ Flash Sale
- ✅ Ulasan Pembelian
- ✅ Voucher Diskon
- ✅ SEO Settings
- ✅ Google Ads Support

### Admin & Pengaturan
- ✅ Ubah Kode Massal
- ✅ Setting Margin Harga
- ✅ Ganti Warna Website
- ✅ Ganti Banner Website

## 🔒 Keamanan

- Proteksi dari SQL Injection
- Proteksi dari XSS (Cross-Site Scripting)
- Proteksi dari CSRF (Cross-Site Request Forgery)
- Proteksi dari DDOS Attack
- Enkripsi data sensitif
- Rate limiting
- Input validation

## 📊 Performa Target

- 100-500 transaksi concurrently
- Response time < 500ms untuk API utama
- 99.9% uptime
- Auto-scaling capability

## 🔄 Workflow Development

### Untuk AI Agent / Developer:

1. **Mulai sesi kerja**: Baca `README.md` dan `docs/ARCHITECTURE.md`
2. **Implementasi fitur**: Referensi `docs/FEATURES.md` dan `docs/API_SPEC.md`
4. **Modifikasi database**: Update `docs/DATABASE_SCHEMA.md`
5. **Testing**: Run test suite sebelum commit
6. **Dokumentasi**: Update dokumentasi jika ada perubahan arsitektur

## 📝 Checklist Pengembangan

- [ ] Setup Frontend (ReactJS)
- [ ] Setup Backend (Node.js + Express/Fastify)
- [ ] Setup Database (PostgreSQL)
- [ ] Setup Redis Cache
- [ ] Implementasi Authentication & Authorization
- [ ] Implementasi Payment Gateway Integration
- [ ] Implementasi Vendor API Integration
- [ ] Implementasi Transaksi Otomatis
- [ ] Implementasi Notifikasi (WA & Email)
- [ ] Implementasi Auto Cek Mutasi
- [ ] Implementasi Laporan & Analytics
- [ ] Implementasi Multi Level Membership
- [ ] Implementasi SEO & Marketing Tools
- [ ] Security Hardening
- [ ] Performance Optimization
- [ ] Load Testing & Stress Testing
- [ ] Deployment & Monitoring

## 🤝 Kontribusi

Setiap AI agent atau developer yang melanjutkan proyek ini WAJIB:

1. Membaca semua dokumentasi di folder `docs/`
2. Memahami arsitektur dan struktur project
3. Update dokumentasi jika ada perubahan
4. Follow coding standards yang ditetapkan
5. Test setiap perubahan sebelum commit

## 📞 Kontak & Support

- Project Owner: [Nama]
- Documentation Version: 1.0.0
- Last Updated: 2025-01-15

---

**PENTING**: Jangan memulai pengembangan tanpa membaca seluruh dokumentasi di folder `docs/` terlebih dahulu.
