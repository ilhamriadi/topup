# Fitur Platform - Game Top-Up

## 📋 Tabel Fitur

| No | Fitur | Prioritas | Status | Dependency |
|----|-------|-----------|--------|------------|
| 1 | Transaksi Otomatis | P0 | ⏳ Pending | Vendor API |
| 2 | Transaksi Manual | P0 | ⏳ Pending | - |
| 3 | Deposit Member | P0 | ⏳ Pending | Payment Gateway |
| 4 | Pembayaran Otomatis | P0 | ⏳ Pending | Payment Gateway |
| 5 | Cek Mutasi iBanking | P0 | ⏳ Pending | Bank API |
| 6 | Notifikasi WA & Email | P1 | ⏳ Pending | WA API, SMTP |
| 7 | Auto Cek ID Game | P1 | ⏳ Pending | Game API |
| 8 | Integrasi API Vendor | P0 | ⏳ Pending | Vendor API |
| 9 | Auto Sync Produk | P1 | ⏳ Pending | Vendor API |
| 10 | Import Masal Produk | P1 | ⏳ Pending | - |
| 11 | Laporan Penjualan | P1 | ⏳ Pending | - |
| 12 | Keanggotaan Multi Level | P2 | ⏳ Pending | - |
| 13 | Akun Untuk Tim | P1 | ⏳ Pending | - |
| 14 | Ubah Masal Produk | P1 | ⏳ Pending | - |
| 15 | Ekspor Data Website | P2 | ⏳ Pending | - |
| 16 | Flash Sale | P2 | ⏳ Pending | - |
| 17 | Ulasan Pembelian | P2 | ⏳ Pending | - |
| 18 | Stok Voucher Instan | P1 | ⏳ Pending | - |
| 19 | SEO Settings | P2 | ⏳ Pending | - |
| 20 | Google Ads Support | P2 | ⏳ Pending | - |
| 21 | Fitur Voucher | P1 | ⏳ Pending | - |
| 22 | Proteksi DDOS | P0 | ⏳ Pending | Cloudflare |
| 23. | Custom Warna Website | P2 | ⏳ Pending | - |
| 24 | Custom Banner | P2 | ⏳ Pending | - |
| 25 | Margin Harga | P1 | ⏳ Pending | - |

**Prioritas**: P0 (Critical), P1 (High), P2 (Medium)

---

## 1. Transaksi Otomatis

### Deskripsi
Sistem otomatis memproses transaksi top-up game tanpa campur tangan admin. Order yang sudah dibayar akan langsung dikirim ke vendor untuk diproses.

### Alur Kerja

```
1. User pilih produk & input ID game
2. User pilih metode pembayaran
3. User bayar → Payment Gateway
4. Payment callback → Status order: PAID
5. Background job process order
6. Call Vendor API untuk top-up
7. Vendor callback → Status order: SUCCESS/FAILED
8. Notifikasi ke user (WA & Email)
```

### API Endpoints
- `POST /api/orders` - Create order
- `POST /api/orders/:id/pay` - Initiate payment
- `POST /api/orders/callback` - Payment gateway callback
- `POST /api/orders/vendor-callback` - Vendor callback

### Fitur Spesifik
- Auto retry jika vendor gagal (max 3x)
- Timeout handling (cancel order jika timeout)
- Status tracking real-time
- Logging setiap langkah transaksi

### Tech Stack
- Queue: Bull / BullMQ (Redis-based)
- Worker: Node.js Background Process
- Vendor SDK: Custom HTTP client

---

## 2. Transaksi Manual

### Deskripsi
Admin dapat memproses transaksi secara manual. Fitur ini berguna untuk vendor yang tidak support API atau ada masalah pada sistem otomatis.

### Alur Kerja

```
1. User buat order
2. Admin dapat notifikasi order baru
3. Admin proses order manual (via website vendor)
4. Admin update status order
5. Notifikasi ke user
```

### API Endpoints
- `GET /api/admin/orders/pending` - List pending orders
- `PUT /api/admin/orders/:id/process` - Process manual order
- `PUT /api/admin/orders/:id/status` - Update order status

### UI Components
- Admin dashboard - Order list
- Order detail modal
- Bulk action toolbar
- Filter & search orders

---

## 3. Deposit Member

### Deskripsi
User dapat mengisi saldo (deposit) ke akun mereka untuk digunakan membeli produk.

### Alur Kerja

```
1. User request deposit via form
2. User pilih nominal & metode pembayaran
3. User bayar → Payment Gateway
4. Payment callback → Saldo bertambah
5. Notifikasi ke user
6. User dapat menggunakan saldo untuk transaksi
```

### API Endpoints
- `POST /api/deposit/request` - Request deposit
- `GET /api/deposit/history` - Deposit history
- `GET /api/wallet/balance` - Check balance
- `POST /api/wallet/withdraw` - Request withdrawal (optional)

### Features
- Minimal deposit: Rp 10.000
- Maximal deposit: Rp 10.000.000
- Bonus deposit untuk nominal tertentu
- Auto verification dari payment gateway
- Deposit otomatis dari mutasi rekening

---

## 4. Pembayaran Otomatis

### Deskripsi
Sistem pembayaran terintegrasi dengan multiple payment gateway. Pembayaran otomatis diverifikasi dan order diproses.

### Payment Gateway Integration

#### DUITKU
```javascript
// Methods: QRIS, VA (BCA, Mandiri, BNI, BRI), E-Wallet (OVO, Dana, Gopay)
// Fee calculation: Flat / Percentage
```

#### MIDTRANS
```javascript
// Methods: GoPay, OVO, ShopeePay, QRIS, Card Payment
// Features: Recurring payment, Installment
```

#### TRIPAY
```javascript
// Methods: QRIS, VA, E-Wallet, Outlet (Indomaret, Alfamart)
// Features: Payment page customization
```

### API Endpoints
- `POST /api/payment/create` - Create payment
- `POST /api/payment/callback/:gateway` - Payment callback
- `GET /api/payment/methods` - List available methods
- `POST /api/payment/check-status` - Check payment status

### Fee Configuration
```
Flat fee: Rp 2.500 per transaction
Percentage fee: 2.5% from transaction amount
Fee ditanggung: Customer / Merchant (configurable)
```

---

## 5. Cek Mutasi Rekening iBanking

### Deskripsi
Sistem otomatis mengecek mutasi rekening bank (BCA, Mandiri) secara berkala dan memproses deposit/pembayaran secara otomatis.

### Alur Kerja

```
Cron Job (1-5 minutes)
    ↓
Connect to Bank API (BCA API / Mandiri API)
    ↓
Fetch mutations
    ↓
Parse & match with pending payments/orders
    ↓
If match found → Process automatically
    ↓
Update payment status
    ↓
Trigger order processing (if applicable)
```

### Bank Integration

#### BCA API
```javascript
// Endpoint: /banking/v3/corporates/{corp_id}/accounts/{acct_no}/statements
// Auth: OAuth 2.0
// Rate Limit: 20 req/min
```

#### Mandiri API
```javascript
// Endpoint: /api/v1/account/statement
// Auth: Client Credentials
```

### Features
- Auto match by unique code
- Handle multiple transfers in one transaction
- Unmatched mutation alert to admin
- Transaction ID generation with unique code

### API Endpoints
- `GET /api/mutation/fetch` - Fetch latest mutations (cron)
- `POST /api/mutation/match` - Match mutation with payment
- `GET /api/mutation/unmatched` - List unmatched mutations

---

## 6. Notifikasi via WhatsApp & Email

### Deskripsi
Sistem mengirimkan notifikasi otomatis ke user melalui WhatsApp dan Email untuk berbagai event.

### Trigger Events

#### WhatsApp Notification
1. Order created
2. Payment received
3. Order processed
4. Order completed
5. Order failed
6. Deposit successful
7. Password reset

#### Email Notification
1. Order confirmation
2. Payment receipt
3. Order completed receipt
4. Monthly statement
5. Promotion emails

### Integration

#### WhatsApp (Gateway: Wablas / Twilio / Fonnte)
```javascript
const sendWhatsApp = (phone, message) => {
  // Format phone: 628xxxxxxxxxx
  // Message template with order details
}
```

#### Email (SMTP: Gmail / SendGrid / AWS SES)
```javascript
const sendEmail = (to, subject, html) => {
  // HTML email template
  // Attach receipt PDF if needed
}
```

### Template Management
- Admin can customize WA template
- Admin can customize email template
- Multi-language support (ID/EN)
- Dynamic data injection

---

## 7. Auto Cek ID Game

### Deskripsi
Sistem otomatis mengecek validitas ID game dan menampilkan nickname/username game sebelum user melakukan pembelian.

### Supported Games

| Game | API | Check ID |
|------|-----|----------|
| Mobile Legends | Official ML API | ✅ |
| Free Fire | Unknown | ❌ |
| PUBG Mobile | Unknown | ❌ |
| Genshin Impact | Official API | ✅ |
| Valorant | Riot API | ✅ |
| Wild Rift | Riot API | ✅ |

### API Endpoints
- `POST /api/games/check-id` - Check game ID
- `GET /api/games/:gameId/info` - Get game info

### Response Example
```json
{
  "valid": true,
  "username": "ProGamer123",
  "level": 45,
  "server": "ID12345"
}
```

### Implementation
- Real-time validation before order
- Show username on UI
- Cache result (Redis, TTL: 1 hour)

---

## 8. Integrasi API Vendor

### Deskripsi
Sistem terintegrasi dengan multiple vendor untuk memproses transaksi top-up game.

### Vendor List

#### Digiflazz
```javascript
// Base URL: https://api.digiflazz.com/v1
// Features: Game top-up, Pulsa, PPOB
// Check saldo, products, transaction
```

**API Endpoints**:
- `POST /cek-saldo` - Check balance
- `POST /daftar-harga` - Get product list
- `POST /top-up` - Process transaction
- Webhook callback

#### JollyMax
```javascript
// Base URL: https://api.jollymax.com
// Features: Game top-up, Voucher
```

#### Itemku
```javascript
// Web scraping or API if available
// Features: Game top-up, Voucher
```

### Integration Pattern
```javascript
// Vendor Interface
interface Vendor {
  name: string;
  checkBalance(): Promise<number>;
  getProducts(): Promise<Product[]>;
  createOrder(orderData): Promise<OrderResult>;
  checkOrderStatus(orderId): Promise<OrderStatus>;
}

// Factory Pattern
class VendorFactory {
  create(vendorName: string): Vendor { ... }
}
```

### Features
- Auto switch vendor if failover
- Price comparison across vendors
- Stock checking
- Transaction history sync

---

## 9. Auto Sync Produk Vendor

### Deskripsi
Sistem otomatis menyinkronkan produk dari vendor ke database sistem secara berkala.

### Sync Strategy

```
Cron Job (Every 6 hours)
    ↓
Fetch products from all vendors
    ↓
Parse & normalize product data
    ↓
Update or Insert to database
    ↓
Update product status (active/inactive)
    ↓
Log sync result
```

### API Endpoints
- `POST /api/admin/products/sync` - Manual sync trigger
- `GET /api/admin/products/sync-history` - Sync history

### Sync Logic
```javascript
// Product Normalization
{
  vendorId: "DIGIFLAZZ",
  vendorSku: "ML86",
  ourSku: "ML86",
  name: "Mobile Legends 86 Diamonds",
  category: "GAME",
  game: "MOBILE_LEGENDS",
  priceVendor: 20000,
  priceSell: 23000,
  status: "ACTIVE",
  stock: 9999
}
```

### Features
- Incremental sync (only update changed products)
- Price change alert
- New product notification
- Disable out-of-stock products

---

## 10. Import Masal Produk Vendor

### Deskripsi
Admin dapat mengimpor banyak produk sekaligus dari file CSV/Excel.

### File Format (CSV)
```csv
vendor_sku,name,category,game,price_vendor,price_sell,stock
ML86,ML 86 Diamonds,GAME,Mobile Legends,20000,23000,9999
ML172,ML 172 Diamonds,GAME,Mobile Legends,40000,45000,9999
```

### API Endpoints
- `POST /api/admin/products/import` - Upload & process file
- `GET /api/admin/products/import-template` - Download template

### Features
- Validate file format
- Bulk insert/update products
- Progress bar for large file
- Error report per row
- Support up to 10,000 products

---

## 11. Laporan Penjualan

### Deskripsi
Sistem menyediakan laporan penjualan harian, bulanan, dan tahunan lengkap dengan grafik dan ekspor data.

### Dashboard Metrics
- Total revenue (today, month, year)
- Total transactions (success, failed, pending)
- Top selling products
- Top customers
- Payment method distribution
- Vendor performance

### API Endpoints
- `GET /api/reports/daily` - Daily report
- `GET /api/reports/monthly` - Monthly report
- `GET /api/reports/yearly` - Yearly report
- `GET /api/reports/export` - Export report (PDF/Excel)
- `GET /api/reports/transactions` - Transaction list

### Report Features
- Filter by date range
- Filter by product, vendor, payment method
- Group by hour/day/week/month
- Comparison (MoM, YoY)
- Visual charts (Chart.js / Recharts)

### Export Format
- PDF (with logo & branding)
- Excel (XLSX with multiple sheets)
- CSV (for data analysis)

---

## 12. Keanggotaan Multi Level

### Deskripsi
Sistem membership dengan level dan benefit berbeda. User bisa naik level berdasarkan akumulasi transaksi.

### Level Structure

| Level | Min Transaksi | Cashback | Discount | Priority Support |
|-------|---------------|----------|----------|------------------|
| Bronze | Rp 0 | 0% | 0% | ❌ |
| Silver | Rp 500.000 | 1% | 2% | ❌ |
| Gold | Rp 2.000.000 | 2% | 3% | ✅ |
| Platinum | Rp 5.000.000 | 3% | 5% | ✅ |
| Diamond | Rp 10.000.000 | 5% | 7% | ✅ |

### API Endpoints
- `GET /api/membership/level` - Get current level
- `GET /api/membership/benefits` - Get benefits
- `GET /api/membership/history` - Level history

### Features
- Auto level up/down
- Special price for members
- Exclusive promos
- Birthday bonus
- Referral bonus

---

## 13. Akun Untuk Tim

### Deskripsi
Sistem support multiple akun tim/staf dengan role dan permission berbeda.

### Role Hierarchy

```
Super Admin
├── Full access
├── Manage staff
└── System settings

Admin
├── Manage orders
├── Manage products
├── View reports
└── Cannot delete data

Staff
├── Process manual orders
├── View assigned orders
└── Limited access

Customer Service
├── View customer data
├── Handle complaints
└── Process refund (with approval)
```

### API Endpoints
- `GET /api/admin/staff` - List staff
- `POST /api/admin/staff` - Create staff
- `PUT /api/admin/staff/:id` - Update staff
- `DELETE /api/admin/staff/:id` - Delete staff
- `GET /api/admin/permissions` - List permissions

### Permission Matrix
```javascript
const permissions = {
  orders: { read: true, create: true, update: true, delete: false },
  products: { read: true, create: true, update: true, delete: false },
  users: { read: true, create: false, update: false, delete: false },
  reports: { read: true, export: true },
  settings: { read: true, update: false }
};
```

---

## 14. Ubah Masal Produk

### Deskripsi
Admin dapat mengubah banyak produk sekaligus (bulk edit).

### Bulk Operations
- Update price (add/percentage)
- Update margin
- Change status (active/inactive)
- Update category
- Update stock

### API Endpoints
- `POST /api/admin/products/bulk-update` - Bulk update
- `POST /api/admin/products/bulk-delete` - Bulk delete
- `POST /api/admin/products/bulk-activate` - Bulk activate

### UI Features
- Select multiple products
- Filter then select all
- Preview changes before apply
- Undo bulk operation (log based)

---

## 15. Ekspor Data Website

### Deskripsi
Admin dapat mengekspor berbagai data dari sistem untuk backup atau analisis.

### Exportable Data
- Products
- Orders & transactions
- Users & customers
- Deposits
- Reports
- Settings

### API Endpoints
- `POST /api/admin/export/products` - Export products
- `POST /api/admin/export/orders` - Export orders
- `POST /api/admin/export/users` - Export users
- `POST /api/admin/export/deposits` - Export deposits

### Export Format
- CSV
- Excel (XLSX)
- JSON
- PDF (for reports)

### Features
- Filter by date range
- Filter by status
- Select specific columns
- Scheduled export (email automatically)

---

## 16. Flash Sale

### Deskripsi
Sistem flash sale untuk promo dengan diskon besar dalam waktu terbatas.

### Flash Sale Features
- Set start & end time
- Set discount (percentage or fixed)
- Set max quantity per user
- Set max total quantity
- Countdown timer
- Stock management

### API Endpoints
- `GET /api/flash-sale/active` - Get active flash sale
- `POST /api/admin/flash-sale` - Create flash sale
- `PUT /api/admin/flash-sale/:id` - Update flash sale
- `DELETE /api/admin/flash-sale/:id` - Delete flash sale

### Implementation
```javascript
{
  id: 1,
  name: "Flash Sale Mobile Legends",
  products: ["ML86", "ML172"],
  discountType: "PERCENTAGE", // or FIXED
  discountValue: 20, // 20% or Rp 20.000
  startTime: "2025-01-20T10:00:00Z",
  endTime: "2025-01-20T12:00:00Z",
  maxPerUser: 3,
  maxTotal: 1000,
  sold: 450,
  status: "ACTIVE"
}
```

---

## 17. Ulasan Pembelian

### Deskripsi
User dapat memberikan ulasan setelah membeli produk.

### Review Features
- Star rating (1-5)
- Text review
- Upload screenshot (optional)
- Reply from admin
- Report inappropriate review

### API Endpoints
- `GET /api/products/:id/reviews` - Get product reviews
- `POST /api/reviews` - Create review
- `PUT /api/reviews/:id` - Update review
- `DELETE /api/reviews/:id` - Delete review
- `POST /api/reviews/:id/report` - Report review

### Display
- Average rating
- Rating distribution
- Sort by: newest, highest, lowest
- Filter by rating
- Photo reviews only

---

## 18. Stok Voucher Instan

### Deskripsi
Sistem mengelola stok voucher instan (kode voucher yang sudah disediakan).

### Voucher Type
1. **Physical Voucher**: Kode voucher fisik
2. **E-Voucher**: Kode digital dari vendor
3. **Instant Stock**: Auto-generate code

### API Endpoints
- `GET /api/admin/vouchers` - List vouchers
- `POST /api/admin/vouchers` - Create voucher
- `POST /api/admin/vouchers/import` - Import bulk codes
- `DELETE /api/admin/vouchers/:id` - Delete voucher

### Stock Management
```javascript
{
  productId: "ML86",
  totalStock: 1000,
  availableStock: 850,
  reservedStock: 50, // Locked in pending orders
  sold: 100,
  status: "IN_STOCK" // or LOW_STOCK, OUT_OF_STOCK
}
```

### Features
- Low stock alert
- Auto disable if out of stock
- Reserve stock on order creation
- Release stock if order cancelled

---

## 19. SEO Settings

### Deskripsi
Admin dapat mengatur SEO untuk website agar mudah ditemukan di search engine.

### SEO Features
- Meta title & description
- Meta keywords
- Open Graph (OG) tags
- Twitter Card tags
- Sitemap.xml
- Robots.txt
- Canonical URL
- Structured data (JSON-LD)

### API Endpoints
- `GET /api/seo/settings` - Get SEO settings
- `PUT /api/seo/settings` - Update SEO settings
- `GET /sitemap.xml` - Generate sitemap
- `GET /robots.txt` - Generate robots.txt

### Per-Page SEO
```javascript
{
  page: "home",
  title: "Top Up Game Termurah & Terpercaya",
  description: "Top up Mobile Legends, Free Fire, dan game lainnya...",
  keywords: "top up game, diamond ML, pulsa",
  ogImage: "/og-image.jpg"
}
```

---

## 20. Google Ads Support

### Deskripsi
Website sudah dilengkapi dengan integrasi untuk Google Ads tracking.

### Integration Points
- Google Analytics 4 (GA4)
- Google Ads Conversion Tracking
- Google Tag Manager (GTM)
- Dynamic Remarketing Tag

### Events to Track
- Page view
- Search product
- View product
- Add to cart
- Begin checkout
- Purchase
- Sign up
- Deposit

### Implementation
```html
<!-- GTM Container -->
<script>(function(w,d,s,l,i){...})(window,document,'script','dataLayer','GTM-XXXXXX');</script>

<!-- GA4 -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-XXXXXX"></script>
```

### API Endpoints
- `GET /api/admin/analytics` - Get analytics data
- `POST /api/admin/conversion` - Log conversion

---

## 21. Fitur Voucher

### Deskripsi
Sistem voucher diskon yang dapat digunakan user saat checkout.

### Voucher Type
1. **Fixed**: Potongan harga tetap (Rp 10.000)
2. **Percentage**: Potongan persen (10%)
3. **Free Shipping**: Gratis ongkir (jika ada fisik)

### Voucher Configuration
```javascript
{
  code: "HEMAT10",
  type: "PERCENTAGE",
  value: 10,
  minPurchase: 50000,
  maxDiscount: 20000,
  usageLimit: 1000,
  usedCount: 250,
  validFrom: "2025-01-01",
  validTo: "2025-01-31",
  applicableProducts: ["ML86", "ML172"], // or all
  userLimit: 3, // Max usage per user
  status: "ACTIVE"
}
```

### API Endpoints
- `POST /api/vouchers/validate` - Validate voucher
- `POST /api/vouchers/apply` - Apply voucher to cart
- `GET /api/vouchers` - List available vouchers
- `POST /api/admin/vouchers` - Create voucher

---

## 22. Proteksi DDOS

### Deskripsi
Melindungi website dari serangan DDOS dengan Cloudflare atau sejenisnya.

### Protection Layers

#### 1. Cloudflare
- CDN & DDoS protection
- Rate limiting
- Bot fight mode
- Under attack mode

#### 2. Application Level
- Rate limiting per IP
- Request validation
- CAPTCHA (hCaptcha / reCAPTCHA)
- IP ban for suspicious activity

### API Endpoints
- `GET /api/admin/security` - Security dashboard
- `POST /api/admin/security/ban-ip` - Ban IP
- `GET /api/admin/security/logs` - Security logs

### Implementation
```javascript
// Rate Limiting
const rateLimiter = rateLimit({
  windowMs: 15 * 60 * 1000, // 15 minutes
  max: 100, // limit each IP to 100 requests per windowMs
  message: "Too many requests"
});

// CAPTCHA on sensitive endpoints
if (await validateCAPTCHA(req.body.captcha)) {
  // Proceed
}
```

---

## 23. Custom Warna Website

### Deskripsi
Admin dapat mengubah warna tampilan website tanpa coding.

### Customizable Colors
- Primary color
- Secondary color
- Accent color
- Background color
- Text color
- Button color
- Link color

### API Endpoints
- `GET /api/settings/theme` - Get theme settings
- `PUT /api/settings/theme` - Update theme

### Implementation
```javascript
// Store in database
{
  primaryColor: "#FF6B00",
  secondaryColor: "#1E3A8A",
  accentColor: "#10B981",
  // ...
}

// Apply via CSS variables
:root {
  --primary: #FF6B00;
  --secondary: #1E3A8A;
  --accent: #10B981;
}
```

### Preset Themes
- Default Theme
- Dark Theme
- Light Theme
- Custom Theme (user can create)

---

## 24. Custom Banner

### Deskripsi
Admin dapat mengubah banner website kapan saja.

### Banner Types
1. **Main Banner** (Hero section)
2. **Promo Banner** (Promotion section)
3. **Game Banner** (Per game category)
4. **Popup Banner** (Modal popup)

### API Endpoints
- `GET /api/banners` - Get all banners
- `GET /api/banners/:id` - Get specific banner
- `POST /api/admin/banners` - Create banner
- `PUT /api/admin/banners/:id` - Update banner
- `DELETE /api/admin/banners/:id` - Delete banner

### Banner Configuration
```javascript
{
  id: 1,
  type: "MAIN", // MAIN, PROMO, GAME, POPUP
  title: "Promo Awal Tahun",
  image: "/banners/promo-jan.jpg",
  link: "/products?promo=newyear",
  startDate: "2025-01-01",
  endDate: "2025-01-31",
  order: 1,
  status: "ACTIVE",
  devices: ["desktop", "mobile"]
}
```

### Features
- Image upload (max 2MB)
- Schedule banner display
- Device specific banner
- A/B testing banner

---

## 25. Margin Harga

### Deskripsi
Admin dapat mengatur margin harga jual dari harga beli vendor.

### Margin Configuration

#### Global Margin
```javascript
{
  type: "PERCENTAGE", // or FIXED
  value: 15, // 15% or Rp 2.500
  applyToAll: true
}
```

#### Per Category Margin
```javascript
{
  category: "MOBILE_LEGENDS",
  type: "PERCENTAGE",
  value: 10
}
```

#### Per Product Margin
```javascript
{
  productSku: "ML86",
  type: "PERCENTAGE",
  value: 5
}
```

### Calculation Logic
```
Price Sell = Price Vendor + Margin

Example:
Vendor Price: Rp 20.000
Margin: 15%
Price Sell: 20.000 + (20.000 × 15%) = Rp 23.000
```

### API Endpoints
- `GET /api/admin/margin/settings` - Get margin settings
- `PUT /api/admin/margin/settings` - Update margin
- `POST /api/admin/products/recalculate` - Recalculate all prices

### Features
- Margin rounding (to nearest hundred/thousand)
- Minimum margin enforcement
- Bulk price update
- Price history

---

## 🔗 Dependencies Antar Fitur

```
Core Features (Foundation):
├── Authentication & Authorization
├── User Management
└── Product Management

Dependent Features:
├── Transaksi Otomatis → Vendor API, Payment Gateway
├── Deposit Member → Payment Gateway, Wallet System
├── Cek Mutasi → Bank API
├── Notifikasi → WA API, SMTP
├── Auto Sync Produk → Vendor API
└── Laporan → All transactions

Independent Features:
├── SEO Settings
├── Custom Warna
├── Custom Banner
├── Google Ads
└── Proteksi DDOS
```

---

## 📅 Roadmap Pengembangan

### Phase 1: Foundation (Week 1-2)
- [ ] Setup project structure
- [ ] Authentication & Authorization
- [ ] User management
- [ ] Product management
- [ ] Basic order system

### Phase 2: Payment Integration (Week 3-4)
- [ ] Payment gateway integration
- [ ] Manual transaction
- [ ] Deposit member
- [ ] Email notification

### Phase 3: Automation (Week 5-6)
- [ ] Auto transaction
- [ ] Vendor API integration
- [ ] Auto sync produk
- [ ] WhatsApp notification
- [ ] Cek mutasi bank

### Phase 4: Advanced Features (Week 7-8)
- [ ] Multi level membership
- [ ] Flash sale
- [ ] Voucher system
- [ ] Reviews
- [ ] Reports & analytics

### Phase 5: Polish & Security (Week 9-10)
- [ ] SEO optimization
- [ ] DDOS protection
- [ ] Custom theme
- [ ] Banner management
- [ ] Performance optimization
- [ ] Load testing

---

**Note**: Prioritas dapat berubah sesuai kebutuhan bisnis.
