# Database Schema - Game Top-Up Platform

## 📋 Overview

Database menggunakan **PostgreSQL** dengan desain relasional yang normalized. Schema ini menggunakan format Prisma untuk definisi model.

## 🗄️ Struktur Database

```
game_topup_db
├── users                  # Data pengguna
├── roles                  # Role & permission
├── products               # Katalog produk
├── categories             # Kategori produk
├── vendors                # Data vendor
├── orders                 # Order/transaksi
├── transactions           # Riwayat pembayaran
├── deposits               # Deposit member
├── wallets                # Dompet user
├── vouchers               # Voucher diskon
├── user_vouchers          # Voucher yang dimiliki user
├── reviews                # Ulasan produk
├── flash_sales            # Data flash sale
├── banners                # Banner website
├── notifications          # Log notifikasi
├── settings               # Pengaturan sistem
├── mutations              # Mutasi rekening
└── audit_logs             # Log aktivitas
```

---

## 📊 Schema Detail

### 1. Users Table

**Purpose**: Menyimpan data pengguna (customer, admin, staff)

```sql
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email VARCHAR(255) UNIQUE NOT NULL,
    phone VARCHAR(20) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    full_name VARCHAR(100),

    -- Profile
    username VARCHAR(50) UNIQUE,
    avatar VARCHAR(255),
    date_of_birth DATE,

    -- Membership
    membership_level VARCHAR(20) DEFAULT 'BRONZE',
    membership_points INTEGER DEFAULT 0,
    total_spent DECIMAL(15,2) DEFAULT 0,

    -- Status
    is_active BOOLEAN DEFAULT true,
    is_verified BOOLEAN DEFAULT false,
    is_admin BOOLEAN DEFAULT false,
    email_verified_at TIMESTAMP,

    -- Timestamps
    last_login_at TIMESTAMP,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,

    -- Foreign Keys
    role_id INTEGER REFERENCES roles(id),

    -- Indexes
    INDEX idx_users_email (email),
    INDEX idx_users_phone (phone),
    INDEX idx_users_membership (membership_level)
);
```

### 2. Roles Table

**Purpose**: Mendefinisikan role dan permission

```sql
CREATE TABLE roles (
    id SERIAL PRIMARY KEY,
    name VARCHAR(50) UNIQUE NOT NULL, -- SUPER_ADMIN, ADMIN, STAFF, CS, USER
    display_name VARCHAR(100),
    description TEXT,

    -- Permissions (JSONB)
    permissions JSONB DEFAULT '{}',

    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Sample permissions structure
-- {
--   "orders": { "read": true, "create": true, "update": true, "delete": false },
--   "products": { "read": true, "create": true, "update": true, "delete": false },
--   "users": { "read": true, "create": false, "update": false, "delete": false },
--   "reports": { "read": true, "export": true },
--   "settings": { "read": true, "update": false }
-- }
```

### 3. Categories Table

**Purpose**: Kategori produk (Game, Pulsa, dll)

```sql
CREATE TABLE categories (
    id SERIAL PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    slug VARCHAR(100) UNIQUE NOT NULL,
    description TEXT,
    icon VARCHAR(255),
    image VARCHAR(255),

    -- SEO
    meta_title VARCHAR(255),
    meta_description TEXT,
    meta_keywords TEXT[],

    -- Display
    display_order INTEGER DEFAULT 0,
    is_active BOOLEAN DEFAULT true,

    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### 4. Vendors Table

**Purpose**: Data vendor top-up

```sql
CREATE TABLE vendors (
    id SERIAL PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    code VARCHAR(20) UNIQUE NOT NULL, -- DIGIFLAZZ, JOLLYMAX

    -- API Configuration
    api_url VARCHAR(255),
    api_key VARCHAR(255),
    api_secret VARCHAR(255),
    webhook_secret VARCHAR(255),

    -- Status
    is_active BOOLEAN DEFAULT true,
    priority INTEGER DEFAULT 0, -- Untuk failover

    -- Balance (cached)
    current_balance DECIMAL(15,2) DEFAULT 0,
    balance_updated_at TIMESTAMP,

    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### 5. Products Table

**Purpose**: Katalog produk top-up

```sql
CREATE TABLE products (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    sku VARCHAR(50) UNIQUE NOT NULL,
    name VARCHAR(255) NOT NULL,
    description TEXT,

    -- Foreign Keys
    category_id INTEGER REFERENCES categories(id),
    vendor_id INTEGER REFERENCES vendors(id),

    -- Vendor Info
    vendor_sku VARCHAR(50),
    vendor_price DECIMAL(10,2),

    -- Pricing
    buy_price DECIMAL(10,2) NOT NULL,
    sell_price DECIMAL(10,2) NOT NULL,
    margin_type VARCHAR(10), -- PERCENTAGE, FIXED
    margin_value DECIMAL(10,2) DEFAULT 0,

    -- Stock
    stock_type VARCHAR(20) DEFAULT 'UNLIMITED', -- UNLIMITED, LIMITED, VOUCHER
    stock_total INTEGER DEFAULT 0,
    stock_available INTEGER DEFAULT 0,
    stock_reserved INTEGER DEFAULT 0, -- Di lock oleh order pending

    -- Game Specific
    game_code VARCHAR(50),
    is_id_check_required BOOLEAN DEFAULT false,

    -- Display
    image VARCHAR(255),
    icon VARCHAR(255),
    is_featured BOOLEAN DEFAULT false,
    is_active BOOLEAN DEFAULT true,
    display_order INTEGER DEFAULT 0,

    -- SEO
    meta_title VARCHAR(255),
    meta_description TEXT,

    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,

    INDEX idx_products_sku (sku),
    INDEX idx_products_category (category_id),
    INDEX idx_products_vendor (vendor_id),
    INDEX idx_products_game (game_code)
);
```

### 6. Product Voucher Codes Table

**Purpose**: Kode voucher untuk produk bertipe voucher

```sql
CREATE TABLE product_vouchers (
    id SERIAL PRIMARY KEY,
    product_id UUID REFERENCES products(id) ON DELETE CASCADE,
    code VARCHAR(100) UNIQUE NOT NULL,

    -- Status
    status VARCHAR(20) DEFAULT 'AVAILABLE', -- AVAILABLE, SOLD, EXPIRED
    reserved_by UUID REFERENCES users(id),
    reserved_until TIMESTAMP,

    -- Metadata
    batch_id VARCHAR(50),
    notes TEXT,

    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    sold_at TIMESTAMP,

    INDEX idx_vouchers_product (product_id),
    INDEX idx_vouchers_status (status)
);
```

### 7. Orders Table

**Purpose**: Data order/transaksi

```sql
CREATE TABLE orders (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    order_number VARCHAR(30) UNIQUE NOT NULL,

    -- Customer Info
    user_id UUID REFERENCES users(id),
    customer_name VARCHAR(100),
    customer_phone VARCHAR(20),
    customer_email VARCHAR(255),

    -- Product Info
    product_id UUID REFERENCES products(id),
    product_name VARCHAR(255),
    product_sku VARCHAR(50),

    -- Game Details
    game_id VARCHAR(100),
    game_zone_id VARCHAR(50),
    game_username VARCHAR(100),

    -- Pricing
    quantity INTEGER DEFAULT 1,
    price_per_unit DECIMAL(10,2) NOT NULL,
    subtotal DECIMAL(10,2) NOT NULL,
    admin_fee DECIMAL(10,2) DEFAULT 0,
    discount DECIMAL(10,2) DEFAULT 0,
    total_amount DECIMAL(10,2) NOT NULL,

    -- Voucher
    voucher_code VARCHAR(50),
    voucher_discount DECIMAL(10,2) DEFAULT 0,

    -- Processing
    vendor_id INTEGER REFERENCES vendors(id),
    vendor_order_id VARCHAR(100),
    vendor_status VARCHAR(50),
    vendor_response JSONB,

    -- Status
    status VARCHAR(20) DEFAULT 'PENDING',
    -- PENDING, PAID, PROCESSING, COMPLETED, FAILED, CANCELLED, REFUNDED

    -- Processing Type
    process_type VARCHAR(10) DEFAULT 'AUTO', -- AUTO, MANUAL

    -- Timestamps
    paid_at TIMESTAMP,
    completed_at TIMESTAMP,
    failed_at TIMESTAMP,
    cancelled_at TIMESTAMP,

    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,

    INDEX idx_orders_user (user_id),
    INDEX idx_orders_status (status),
    INDEX idx_orders_number (order_number),
    INDEX idx_orders_created (created_at DESC)
);
```

### 8. Transactions Table

**Purpose**: Riwayat pembayaran

```sql
CREATE TABLE transactions (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    order_id UUID REFERENCES orders(id),

    -- Payment Info
    payment_method VARCHAR(50) NOT NULL,
    payment_gateway VARCHAR(30), -- DUITKU, MIDTRANS, TRIPAY, MANUAL_TRANSFER
    payment_channel VARCHAR(50), -- BCA, MANDIRI, QRIS, OVO, GOPAY

    -- Amount
    amount DECIMAL(10,2) NOT NULL,
    fee_amount DECIMAL(10,2) DEFAULT 0,
    total_amount DECIMAL(10,2) NOT NULL,

    -- Payment Details
    payment_url VARCHAR(500),
    payment_code VARCHAR(100),
    payment_account VARCHAR(100),
    payment_account_name VARCHAR(100),

    -- Bank Transfer (Manual)
    bank_name VARCHAR(50),
    bank_account_number VARCHAR(50),
    bank_account_name VARCHAR(50),
    transfer_amount DECIMAL(10,2),

    -- Status
    status VARCHAR(20) DEFAULT 'PENDING',
    -- PENDING, PAID, FAILED, EXPIRED, CANCELLED

    -- Gateway Response
    gateway_response JSONB,

    -- Verification
    verified_at TIMESTAMP,
    verified_by VARCHAR(100),

    -- Mutation Matching
    mutation_id VARCHAR(100),

    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    expired_at TIMESTAMP,

    INDEX idx_transactions_order (order_id),
    INDEX idx_transactions_status (status),
    INDEX idx_transactions_gateway (payment_gateway)
);
```

### 9. Wallets Table

**Purpose**: Dompet user untuk deposit

```sql
CREATE TABLE wallets (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID UNIQUE REFERENCES users(id),

    -- Balance
    balance DECIMAL(15,2) DEFAULT 0,
    locked_balance DECIMAL(15,2) DEFAULT 0, -- Uang yang terpending (pending withdrawal, dll)
    total_deposit DECIMAL(15,2) DEFAULT 0,
    total_withdraw DECIMAL(15,2) DEFAULT 0,

    -- Status
    is_active BOOLEAN DEFAULT true,
    is_frozen BOOLEAN DEFAULT false,
    frozen_reason TEXT,

    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,

    INDEX idx_wallets_user (user_id)
);
```

### 10. Wallet Transactions Table

**Purpose**: Riwayat transaksi wallet

```sql
CREATE TABLE wallet_transactions (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    wallet_id UUID REFERENCES wallets(id),
    user_id UUID REFERENCES users(id),

    -- Transaction
    type VARCHAR(20) NOT NULL, -- DEPOSIT, WITHDRAW, PAYMENT, REFUND, BONUS
    amount DECIMAL(15,2) NOT NULL,
    balance_before DECIMAL(15,2) NOT NULL,
    balance_after DECIMAL(15,2) NOT NULL,

    -- Reference
    reference_id UUID, -- Order ID, Deposit ID, dll
    reference_type VARCHAR(50),
    description TEXT,

    -- Status
    status VARCHAR(20) DEFAULT 'SUCCESS', -- SUCCESS, FAILED, PENDING

    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,

    INDEX idx_wallet_trans_wallet (wallet_id),
    INDEX idx_wallet_trans_user (user_id),
    INDEX idx_wallet_trans_type (type)
);
```

### 11. Deposits Table

**Purpose**: Request deposit saldo

```sql
CREATE TABLE deposits (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID REFERENCES users(id),
    deposit_number VARCHAR(30) UNIQUE NOT NULL,

    -- Amount
    amount DECIMAL(15,2) NOT NULL,
    bonus_amount DECIMAL(15,2) DEFAULT 0,
    total_amount DECIMAL(15,2) NOT NULL,

    -- Payment
    payment_method VARCHAR(50),
    payment_gateway VARCHAR(30),

    -- Bank Transfer (Manual)
    bank_name VARCHAR(50),
    bank_account_number VARCHAR(50),
    bank_account_name VARCHAR(50),
    transfer_proof VARCHAR(255), -- Image URL

    -- Auto Deposit from Mutation
    unique_code VARCHAR(10), -- Kode unik untuk matching
    is_auto_verified BOOLEAN DEFAULT false,

    -- Status
    status VARCHAR(20) DEFAULT 'PENDING',
    -- PENDING, VERIFIED, REJECTED, EXPIRED

    -- Verification
    verified_at TIMESTAMP,
    verified_by UUID REFERENCES users(id),
    rejection_reason TEXT,

    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,

    INDEX idx_deposits_user (user_id),
    INDEX idx_deposits_status (status),
    INDEX idx_deposits_unique_code (unique_code)
);
```

### 12. Vouchers Table

**Purpose**: Konfigurasi voucher diskon

```sql
CREATE TABLE vouchers (
    id SERIAL PRIMARY KEY,
    code VARCHAR(50) UNIQUE NOT NULL,
    name VARCHAR(100) NOT NULL,
    description TEXT,

    -- Discount
    type VARCHAR(20) NOT NULL, -- FIXED, PERCENTAGE, FREE_SHIPPING
    value DECIMAL(10,2) NOT NULL,

    -- Constraints
    min_purchase DECIMAL(10,2) DEFAULT 0,
    max_discount DECIMAL(10,2),
    usage_limit INTEGER, -- Total limit
    used_count INTEGER DEFAULT 0,
    user_limit INTEGER DEFAULT 1, -- Max usage per user

    -- Validity
    valid_from TIMESTAMP NOT NULL,
    valid_until TIMESTAMP NOT NULL,

    -- Applicability
    applicable_products TEXT[], -- Product SKUs (empty = all)
    applicable_categories INTEGER[], -- Category IDs
    applicable_users TEXT[], -- User emails (empty = all)

    -- Status
    is_active BOOLEAN DEFAULT true,

    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,

    INDEX idx_vouchers_code (code),
    INDEX idx_vouchers_active (is_active, valid_from, valid_until)
);
```

### 13. User Vouchers Table

**Purpose**: Voucher yang sudah digunakan user

```sql
CREATE TABLE user_vouchers (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID REFERENCES users(id),
    voucher_id INTEGER REFERENCES vouchers(id),
    order_id UUID REFERENCES orders(id),

    -- Usage count
    usage_count INTEGER DEFAULT 1,

    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,

    INDEX idx_user_vouchers_user (user_id),
    INDEX idx_user_vouchers_voucher (voucher_id)
);
```

### 14. Reviews Table

**Purpose**: Ulasan produk

```sql
CREATE TABLE reviews (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID REFERENCES users(id),
    product_id UUID REFERENCES products(id),
    order_id UUID REFERENCES orders(id),

    -- Review
    rating INTEGER CHECK (rating >= 1 AND rating <= 5),
    review TEXT,
    screenshot VARCHAR(255), -- Image URL

    -- Admin Response
    admin_response TEXT,
    admin_response_at TIMESTAMP,
    admin_response_by UUID REFERENCES users(id),

    -- Status
    status VARCHAR(20) DEFAULT 'PUBLISHED', -- PUBLISHED, HIDDEN, FLAGGED

    -- Likes
    helpful_count INTEGER DEFAULT 0,

    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,

    INDEX idx_reviews_product (product_id),
    INDEX idx_reviews_user (user_id),
    INDEX idx_reviews_rating (rating)
);
```

### 15. Flash Sales Table

**Purpose**: Konfigurasi flash sale

```sql
CREATE TABLE flash_sales (
    id SERIAL PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    description TEXT,

    -- Schedule
    start_time TIMESTAMP NOT NULL,
    end_time TIMESTAMP NOT NULL,

    -- Products
    products JSONB NOT NULL, -- Array of product configurations

    -- Limits
    max_per_user INTEGER DEFAULT 3,
    max_total INTEGER,

    -- Status
    is_active BOOLEAN DEFAULT true,

    -- Statistics
    total_sold INTEGER DEFAULT 0,

    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Products structure example:
-- [
--   {
--     "sku": "ML86",
--     "originalPrice": 23000,
--     "discountPrice": 18400,
--     "maxQty": 100,
--     "soldQty": 45
--   }
-- ]
```

### 16. Flash Sale Orders Table

**Purpose**: Tracking flash sale orders per user

```sql
CREATE TABLE flash_sale_orders (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    flash_sale_id INTEGER REFERENCES flash_sales(id),
    user_id UUID REFERENCES users(id),
    order_id UUID REFERENCES orders(id),

    -- Product
    product_sku VARCHAR(50),
    quantity INTEGER DEFAULT 1,

    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,

    INDEX idx_flash_sale_orders_flash (flash_sale_id),
    INDEX idx_flash_sale_orders_user (user_id)
);
```

### 17. Banners Table

**Purpose**: Konfigurasi banner website

```sql
CREATE TABLE banners (
    id SERIAL PRIMARY KEY,
    title VARCHAR(100) NOT NULL,

    -- Image
    image_desktop VARCHAR(255),
    image_mobile VARCHAR(255),

    -- Link
    link_type VARCHAR(20), -- PRODUCT, CATEGORY, EXTERNAL, NONE
    link_url VARCHAR(500),
    open_new_tab BOOLEAN DEFAULT false,

    -- Schedule
    start_date DATE,
    end_date DATE,

    -- Display
    type VARCHAR(20) NOT NULL, -- MAIN, PROMO, GAME, POPUP
    display_order INTEGER DEFAULT 0,
    is_active BOOLEAN DEFAULT true,

    -- Device targeting
    show_on_desktop BOOLEAN DEFAULT true,
    show_on_mobile BOOLEAN DEFAULT true,

    -- Statistics
    impressions INTEGER DEFAULT 0,
    clicks INTEGER DEFAULT 0,

    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,

    INDEX idx_banners_type (type),
    INDEX idx_banners_active (is_active)
);
```

### 18. Notifications Table

**Purpose**: Log notifikasi

```sql
CREATE TABLE notifications (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID REFERENCES users(id),

    -- Content
    type VARCHAR(50) NOT NULL, -- ORDER, PAYMENT, DEPOSIT, PROMO
    title VARCHAR(255) NOT NULL,
    message TEXT NOT NULL,
    data JSONB, -- Additional data

    -- Channels
    sent_via_wa BOOLEAN DEFAULT false,
    sent_via_email BOOLEAN DEFAULT false,
    sent_via_push BOOLEAN DEFAULT false,

    -- Status
    is_read BOOLEAN DEFAULT false,
    read_at TIMESTAMP,

    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,

    INDEX idx_notifications_user (user_id),
    INDEX idx_notifications_read (is_read)
);
```

### 19. Settings Table

**Purpose**: Pengaturan sistem

```sql
CREATE TABLE settings (
    id SERIAL PRIMARY KEY,
    key VARCHAR(100) UNIQUE NOT NULL,
    value JSONB NOT NULL,
    description TEXT,
    category VARCHAR(50), -- GENERAL, PAYMENT, THEME, SEO, NOTIFICATION

    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,

    INDEX idx_settings_key (key),
    INDEX idx_settings_category (category)
);

-- Sample settings:
-- {
--   "site_name": "Game Top-Up",
--   "site_description": "Top up game termurah",
--   "primary_color": "#FF6B00",
--   "secondary_color": "#1E3A8A",
--   "meta_title": "Top Up Game Termurah",
--   "meta_description": "...",
--   "whatsapp_number": "628123456789",
--   "email_address": "support@gametopup.com",
--   "facebook_pixel": "...",
--   "google_analytics": "...",
--   "maintenance_mode": false
-- }
```

### 20. Bank Mutations Table

**Purpose**: Mutasi rekening bank

```sql
CREATE TABLE bank_mutations (
    id SERIAL PRIMARY KEY,
    bank_name VARCHAR(50) NOT NULL,
    account_number VARCHAR(50) NOT NULL,

    -- Transaction Info
    transaction_date TIMESTAMP NOT NULL,
    amount DECIMAL(15,2) NOT NULL,
    type VARCHAR(10) NOT NULL, -- CREDIT, DEBIT
    description TEXT,

    -- Sender Info (if available)
    sender_name VARCHAR(100),
    sender_account VARCHAR(50),

    -- Matching
    is_matched BOOLEAN DEFAULT false,
    matched_with UUID, -- deposit_id or transaction_id
    matched_at TIMESTAMP,

    -- Import
    imported_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,

    INDEX idx_mutations_bank (bank_name, account_number),
    INDEX idx_mutations_date (transaction_date DESC),
    INDEX idx_mutations_matched (is_matched)
);
```

### 21. Audit Logs Table

**Purpose**: Log aktivitas sistem

```sql
CREATE TABLE audit_logs (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID REFERENCES users(id),

    -- Action
    action VARCHAR(50) NOT NULL, -- CREATE, UPDATE, DELETE, LOGIN, LOGOUT
    entity_type VARCHAR(50), -- USER, ORDER, PRODUCT, etc
    entity_id UUID,

    -- Details
    old_values JSONB,
    new_values JSONB,
    changes JSONB, -- Diff

    -- Context
    ip_address INET,
    user_agent TEXT,
    url VARCHAR(500),

    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,

    INDEX idx_audit_logs_user (user_id),
    INDEX idx_audit_logs_entity (entity_type, entity_id),
    INDEX idx_audit_logs_created (created_at DESC)
);
```

### 22. Product Sync History Table

**Purpose**: History sinkronisasi produk

```sql
CREATE TABLE product_sync_history (
    id SERIAL PRIMARY KEY,
    vendor_id INTEGER REFERENCES vendors(id),

    -- Sync Details
    started_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    completed_at TIMESTAMP,
    status VARCHAR(20) DEFAULT 'RUNNING', -- RUNNING, SUCCESS, FAILED

    -- Statistics
    products_fetched INTEGER DEFAULT 0,
    products_created INTEGER DEFAULT 0,
    products_updated INTEGER DEFAULT 0,
    products_failed INTEGER DEFAULT 0,
    error_message TEXT,

    INDEX idx_sync_vendor (vendor_id),
    INDEX idx_sync_status (status)
);
```

---

## 🔗 ER Diagram

```
┌─────────────┐         ┌──────────────┐
│    users    │────1:N──│    orders    │
└─────────────┘         └──────┬───────┘
     │  │                       │
     │  │                       │
     │  └──────1:N───────────────┼────1:N──┌──────────────┐
     │                          │          │ transactions │
     │                          │          └──────────────┘
     │                          │
     │                     1:N──┴──────1:N──┌──────────────┐
     │                                   │   products    │
     │                                   └──────┬───────┘
     │                                          │
     │                                     1:N──┴───1:N──┌──────────────┐
     │                                                │   vendors    │
     │                                                └──────────────┘
     │
     ├─────1:1──┌─────────┐
     │          │ wallets │
     │          └─────────┘
     │
     ├────1:N──┌─────────────┐
     │         │  reviews    │
     │         └─────────────┘
     │
     ├────1:N──┌─────────────┐
     │         │ deposits    │
     │         └─────────────┘
     │
     └────1:N──┌─────────────┐
                │ notifications│
                └─────────────┘
```

---

## 📈 Indexes Strategy

### Primary Indexes
- Semua primary key (id) otomatis terindex
- Foreign keys harus terindex untuk JOIN performance

### Composite Indexes
```sql
-- Untuk query order list berdasarkan user & status
CREATE INDEX idx_orders_user_status ON orders(user_id, status);

-- Untuk query orders berdasarkan tanggal & status
CREATE INDEX idx_orders_date_status ON orders(created_at DESC, status);

-- Untuk mencari produk active berdasarkan category
CREATE INDEX idx_products_category_active ON products(category_id, is_active);

-- Untuk query wallet transactions berdasarkan user & type
CREATE INDEX idx_wallet_trans_user_type ON wallet_transactions(user_id, type DESC);
```

### Full-Text Search
```sql
-- Untuk search produk
CREATE INDEX idx_products_fulltext ON products USING gin(to_tsvector('english', name || ' ' || COALESCE(description, '')));

-- Untuk search user
CREATE INDEX idx_users_fulltext ON users USING gin(to_tsvector('english', full_name || ' ' || email));
```

---

## 🔒 Data Security

### Sensitive Data Encryption
- `password_hash`: Hash dengan bcrypt (salt rounds: 12)
- `api_key`, `api_secret`: Encrypt dengan AES-256
- `bank_account_number`: Mask untuk display (e.g., 123****789)

### Data Retention
- `audit_logs`: Retain 1 year
- `notifications`: Retain 6 months
- `bank_mutations`: Retain 2 years

### Backup Strategy
- Daily full backup (dilakukan jam 2 AM)
- Hourly incremental backup
- 7-day retention untuk backup
- Backup disimpan di cloud storage (S3/GCS)

---

## 📊 Prisma Schema

```prisma
// prisma/schema.prisma

generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

// Model definitions di atas dapat langsung di-convert ke Prisma
// Contoh:
model User {
  id               UUID    @id @default(gen_random_uuid())
  email            String  @unique
  phone            String  @unique
  passwordHash     String  @map("password_hash")
  fullName         String? @map("full_name")
  membershipLevel  String  @default("BRONZE") @map("membership_level")
  isActive         Boolean @default(true) @map("is_active")
  createdAt        DateTime @default(now()) @map("created_at")
  updatedAt        DateTime @updatedAt @map("updated_at")

  orders           Order[]
  wallet           Wallet?
  reviews          Review[]
  notifications    Notification[]

  @@map("users")
}
```

---

## 🔄 Migration Strategy

### Development
```bash
# Create migration
npx prisma migrate dev --name init

# Reset database
npx prisma migrate reset

# Generate Prisma Client
npx prisma generate
```

### Production
```bash
# Apply migration
npx prisma migrate deploy

# Seed data (jika perlu)
npx prisma db seed
```

---

**Catatan**: Schema ini adalah living document. Update jika ada perubahan struktur database. Selalu buat migration baru untuk setiap perubahan schema.
