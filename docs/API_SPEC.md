# API Specification - Game Top-Up Platform

## 📋 Overview

API menggunakan standar **RESTful** dengan format **JSON**. Base URL: `https://api.example.com/api/v1`

## 🔒 Authentication

### JWT Token Based Authentication

#### Request Header
```
Authorization: Bearer <access_token>
```

#### Token Response
```json
{
  "accessToken": "eyJhbGciOiJIUzI1NiIs...",
  "refreshToken": "eyJhbGciOiJIUzI1NiIs...",
  "expiresIn": 900
}
```

**Token Expiry**:
- Access Token: 15 minutes
- Refresh Token: 7 days

---

## 📚 API Endpoints

### 1. Authentication

#### 1.1 Register
```http
POST /api/v1/auth/register
Content-Type: application/json

{
  "email": "user@example.com",
  "phone": "628123456789",
  "password": "SecurePass123!",
  "fullName": "John Doe",
  "username": "johndoe"
}
```

**Response 201**:
```json
{
  "success": true,
  "message": "Registration successful",
  "data": {
    "user": {
      "id": "uuid",
      "email": "user@example.com",
      "phone": "628123456789",
      "fullName": "John Doe",
      "membershipLevel": "BRONZE"
    },
    "tokens": {
      "accessToken": "...",
      "refreshToken": "..."
    }
  }
}
```

#### 1.2 Login
```http
POST /api/v1/auth/login
Content-Type: application/json

{
  "email": "user@example.com",
  "password": "SecurePass123!"
}
```

**Response 200**:
```json
{
  "success": true,
  "message": "Login successful",
  "data": {
    "user": {
      "id": "uuid",
      "email": "user@example.com",
      "fullName": "John Doe",
      "membershipLevel": "SILVER"
    },
    "tokens": {
      "accessToken": "...",
      "refreshToken": "..."
    }
  }
}
```

#### 1.3 Refresh Token
```http
POST /api/v1/auth/refresh
Content-Type: application/json

{
  "refreshToken": "eyJhbGciOiJIUzI1NiIs..."
}
```

#### 1.4 Logout
```http
POST /api/v1/auth/logout
Authorization: Bearer <access_token>
```

#### 1.5 Forgot Password
```http
POST /api/v1/auth/forgot-password
Content-Type: application/json

{
  "email": "user@example.com"
}
```

#### 1.6 Reset Password
```http
POST /api/v1/auth/reset-password
Content-Type: application/json

{
  "token": "reset_token_from_email",
  "password": "NewSecurePass123!"
}
```

---

### 2. Products

#### 2.1 Get Products List
```http
GET /api/v1/products?page=1&limit=20&category=GAME&game=MOBILE_LEGENDS&search=diamond&sort=price_asc
Authorization: Bearer <access_token>
```

**Query Parameters**:
- `page`: Page number (default: 1)
- `limit`: Items per page (default: 20, max: 100)
- `category`: Filter by category (GAME, PULSA, etc)
- `game`: Filter by game code
- `search`: Search keyword
- `sort`: Sort by (price_asc, price_desc, name_asc, name_desc, popular)

**Response 200**:
```json
{
  "success": true,
  "data": {
    "products": [
      {
        "id": "uuid",
        "sku": "ML86",
        "name": "Mobile Legends 86 Diamonds",
        "description": "86 Diamonds",
        "category": {
          "id": 1,
          "name": "Mobile Legends",
          "slug": "mobile-legends"
        },
        "gameCode": "MOBILE_LEGENDS",
        "price": 23000,
        "originalPrice": 25000,
        "discount": 8,
        "image": "/products/ml86.jpg",
        "icon": "/products/ml86-icon.png",
        "stock": 9999,
        "isIdCheckRequired": true,
        "isFeatured": false
      }
    ],
    "pagination": {
      "page": 1,
      "limit": 20,
      "total": 150,
      "totalPages": 8
    }
  }
}
```

#### 2.2 Get Product Detail
```http
GET /api/v1/products/:sku
Authorization: Bearer <access_token>
```

**Response 200**:
```json
{
  "success": true,
  "data": {
    "product": {
      "id": "uuid",
      "sku": "ML86",
      "name": "Mobile Legends 86 Diamonds",
      "description": "...",
      "category": { ... },
      "vendor": {
        "id": 1,
        "name": "Digiflazz"
      },
      "price": 23000,
      "stock": 9999,
      "reviews": {
        "average": 4.5,
        "count": 120
      },
      "isIdCheckRequired": true
    }
  }
}
```

#### 2.3 Check Game ID
```http
POST /api/v1/games/check-id
Authorization: Bearer <access_token>
Content-Type: application/json

{
  "gameCode": "MOBILE_LEGENDS",
  "gameId": "12345678",
  "zoneId": "1234"
}
```

**Response 200**:
```json
{
  "success": true,
  "data": {
    "valid": true,
    "username": "ProGamer123",
    "level": 45,
    "server": "ID12345"
  }
}
```

---

### 3. Orders

#### 3.1 Create Order
```http
POST /api/v1/orders
Authorization: Bearer <access_token>
Content-Type: application/json

{
  "productSku": "ML86",
  "gameId": "12345678",
  "zoneId": "1234",
  "quantity": 1,
  "voucherCode": "HEMAT10"
}
```

**Response 201**:
```json
{
  "success": true,
  "message": "Order created successfully",
  "data": {
    "order": {
      "id": "uuid",
      "orderNumber": "ORD-20250115-12345",
      "product": {
        "sku": "ML86",
        "name": "Mobile Legends 86 Diamonds",
        "price": 23000
      },
      "subtotal": 23000,
      "discount": 2300,
      "totalAmount": 20700,
      "status": "PENDING",
      "expiresAt": "2025-01-15T12:30:00Z"
    }
  }
}
```

#### 3.2 Get User Orders
```http
GET /api/v1/orders?status=PENDING&page=1&limit=20
Authorization: Bearer <access_token>
```

#### 3.3 Get Order Detail
```http
GET /api/v1/orders/:orderId
Authorization: Bearer <access_token>
```

#### 3.4 Cancel Order
```http
DELETE /api/v1/orders/:orderId
Authorization: Bearer <access_token>
```

---

### 4. Payments

#### 4.1 Get Payment Methods
```http
GET /api/v1/payments/methods?amount=23000
Authorization: Bearer <access_token>
```

**Response 200**:
```json
{
  "success": true,
  "data": {
    "methods": [
      {
        "code": "QRIS",
        "name": "QRIS",
        "icon": "/payments/qris.png",
        "fee": {
          "type": "PERCENTAGE",
          "value": 0.7
        },
        "totalFee": 161,
        "isActive": true
      },
      {
        "code": "OVO",
        "name": "OVO",
        "icon": "/payments/ovo.png",
        "fee": {
          "type": "FIXED",
          "value": 1500
        },
        "totalFee": 1500,
        "isActive": true
      },
      {
        "code": "BCA",
        "name": "Transfer BCA",
        "icon": "/payments/bca.png",
        "fee": {
          "type": "FIXED",
          "value": 0
        },
        "totalFee": 0,
        "isActive": true
      }
    ]
  }
}
```

#### 4.2 Create Payment
```http
POST /api/v1/payments
Authorization: Bearer <access_token>
Content-Type: application/json

{
  "orderId": "uuid",
  "method": "QRIS",
  "gateway": "TRIPAY"
}
```

**Response 200**:
```json
{
  "success": true,
  "message": "Payment created",
  "data": {
    "payment": {
      "id": "uuid",
      "paymentUrl": "https://payment.tripay.co/...",
      "qrCode": "data:image/png;base64,...",
      "amount": 23000,
      "fee": 161,
      "totalAmount": 23161,
      "expiresAt": "2025-01-15T12:30:00Z"
    }
  }
}
```

#### 4.3 Check Payment Status
```http
GET /api/v1/payments/:paymentId/status
Authorization: Bearer <access_token>
```

**Response 200**:
```json
{
  "success": true,
  "data": {
    "status": "PAID",
    "paidAt": "2025-01-15T10:15:30Z"
  }
}
```

#### 4.4 Payment Callback (Webhook)
```http
POST /api/v1/payments/callback/:gateway
Content-Type: application/json

{
  "merchant_id": "...",
  "order_id": "...",
  "status": "paid",
  "signature": "..."
}
```

---

### 5. Wallet & Deposit

#### 5.1 Get Wallet Balance
```http
GET /api/v1/wallet/balance
Authorization: Bearer <access_token>
```

**Response 200**:
```json
{
  "success": true,
  "data": {
    "balance": 150000,
    "lockedBalance": 0,
    "totalDeposit": 500000,
    "totalWithdraw": 350000
  }
}
```

#### 5.2 Get Wallet Transactions
```http
GET /api/v1/wallet/transactions?page=1&limit=20
Authorization: Bearer <access_token>
```

#### 5.3 Request Deposit
```http
POST /api/v1/deposits
Authorization: Bearer <access_token>
Content-Type: application/json

{
  "amount": 100000,
  "method": "BCA",
  "gateway": "MANUAL"
}
```

**Response 201**:
```json
{
  "success": true,
  "message": "Deposit request created",
  "data": {
    "deposit": {
      "id": "uuid",
      "depositNumber": "DEP-20250115-67890",
      "amount": 100000,
      "bonusAmount": 5000,
      "totalAmount": 105000,
      "status": "PENDING",
      "bankAccount": {
        "bankName": "BCA",
        "accountNumber": "1234567890",
        "accountName": "PT GAME TOPUP"
      },
      "uniqueCode": "347",
      "transferAmount": 105347
    }
  }
}
```

#### 5.4 Get Deposit History
```http
GET /api/v1/deposits?status=VERIFIED&page=1&limit=20
Authorization: Bearer <access_token>
```

#### 5.5 Upload Transfer Proof
```http
POST /api/v1/deposits/:depositId/proof
Authorization: Bearer <access_token>
Content-Type: multipart/form-data

proof: <file>
```

---

### 6. Vouchers

#### 6.1 Validate Voucher
```http
POST /api/v1/vouchers/validate
Authorization: Bearer <access_token>
Content-Type: application/json

{
  "code": "HEMAT10",
  "productSku": "ML86",
  "amount": 23000
}
```

**Response 200**:
```json
{
  "success": true,
  "data": {
    "valid": true,
    "voucher": {
      "code": "HEMAT10",
      "name": "Hemat 10%",
      "type": "PERCENTAGE",
      "value": 10,
      "discount": 2300,
      "maxDiscount": 50000
    },
    "usage": {
      "used": 2,
      "limit": 3
    }
  }
}
```

#### 6.2 Get Available Vouchers
```http
GET /api/v1/vouchers?category=GAME&productSku=ML86
Authorization: Bearer <access_token>
```

---

### 7. Reviews

#### 7.1 Get Product Reviews
```http
GET /api/v1/products/:sku/reviews?page=1&limit=10&rating=5
```

#### 7.2 Create Review
```http
POST /api/v1/reviews
Authorization: Bearer <access_token>
Content-Type: application/json

{
  "orderId": "uuid",
  "productSku": "ML86",
  "rating": 5,
  "review": "Very fast service!",
  "screenshot": "data:image/png;base64,..."
}
```

#### 7.3 Mark Review as Helpful
```http
POST /api/v1/reviews/:reviewId/helpful
Authorization: Bearer <access_token>
```

---

### 8. Flash Sale

#### 8.1 Get Active Flash Sale
```http
GET /api/v1/flash-sales/active
```

**Response 200**:
```json
{
  "success": true,
  "data": {
    "flashSale": {
      "id": 1,
      "name": "Flash Sale Mobile Legends",
      "startTime": "2025-01-20T10:00:00Z",
      "endTime": "2025-01-20T12:00:00Z",
      "products": [
        {
          "sku": "ML86",
          "name": "Mobile Legends 86 Diamonds",
          "originalPrice": 23000,
          "discountPrice": 18400,
          "maxQty": 100,
          "soldQty": 45,
          "userLimit": 3,
          "userPurchased": 1
        }
      ],
      "isActive": true
    }
  }
}
```

---

### 9. User Profile

#### 9.1 Get Profile
```http
GET /api/v1/profile
Authorization: Bearer <access_token>
```

#### 9.2 Update Profile
```http
PUT /api/v1/profile
Authorization: Bearer <access_token>
Content-Type: application/json

{
  "fullName": "John Doe",
  "phone": "628123456789",
  "dateOfBirth": "1990-01-15"
}
```

#### 9.3 Change Password
```http
PUT /api/v1/profile/password
Authorization: Bearer <access_token>
Content-Type: application/json

{
  "currentPassword": "OldPass123!",
  "newPassword": "NewPass456!"
}
```

#### 9.4 Upload Avatar
```http
POST /api/v1/profile/avatar
Authorization: Bearer <access_token>
Content-Type: multipart/form-data

avatar: <file>
```

---

### 10. Notifications

#### 10.1 Get Notifications
```http
GET /api/v1/notifications?page=1&limit=20
Authorization: Bearer <access_token>
```

#### 10.2 Mark as Read
```http
PUT /api/v1/notifications/:notificationId/read
Authorization: Bearer <access_token>
```

#### 10.3 Mark All as Read
```http
PUT /api/v1/notifications/read-all
Authorization: Bearer <access_token>
```

---

## 🔐 Admin Endpoints

Semua endpoint admin memerlukan role `ADMIN` atau `SUPER_ADMIN`.

### 11. Admin Dashboard

#### 11.1 Get Dashboard Stats
```http
GET /api/v1/admin/dashboard/stats
Authorization: Bearer <admin_access_token>
```

**Response 200**:
```json
{
  "success": true,
  "data": {
    "today": {
      "revenue": 15000000,
      "transactions": 250,
      "successRate": 98.5
    },
    "month": {
      "revenue": 350000000,
      "transactions": 5500,
      "successRate": 97.8
    },
    "topProducts": [
      { "sku": "ML86", "name": "ML 86 Diamonds", "sold": 450, "revenue": 10350000 }
    ],
    "topCustomers": [
      { "userId": "uuid", "name": "John Doe", "totalSpent": 1500000 }
    ]
  }
}
```

---

### 12. Admin Orders

#### 12.1 Get All Orders
```http
GET /api/v1/admin/orders?status=PROCESSING&page=1&limit=50
Authorization: Bearer <admin_access_token>
```

#### 12.2 Get Order Detail
```http
GET /api/v1/admin/orders/:orderId
Authorization: Bearer <admin_access_token>
```

#### 12.3 Process Manual Order
```http
POST /api/v1/admin/orders/:orderId/process
Authorization: Bearer <admin_access_token>
Content-Type: application/json

{
  "vendorOrderId": "DF-123456",
  "notes": "Processed manually via Digiflazz dashboard"
}
```

#### 12.4 Update Order Status
```http
PUT /api/v1/admin/orders/:orderId/status
Authorization: Bearer <admin_access_token>
Content-Type: application/json

{
  "status": "COMPLETED",
  "notes": "Order completed successfully"
}
```

---

### 13. Admin Products

#### 13.1 Get All Products
```http
GET /api/v1/admin/products?page=1&limit=50&category=GAME
Authorization: Bearer <admin_access_token>
```

#### 13.2 Create Product
```http
POST /api/v1/admin/products
Authorization: Bearer <admin_access_token>
Content-Type: application/json

{
  "sku": "ML86",
  "name": "Mobile Legends 86 Diamonds",
  "description": "86 Diamonds",
  "categoryId": 1,
  "vendorId": 1,
  "vendorSku": "ML86",
  "buyPrice": 20000,
  "sellPrice": 23000,
  "stockType": "UNLIMITED",
  "gameCode": "MOBILE_LEGENDS",
  "isIdCheckRequired": true
}
```

#### 13.3 Update Product
```http
PUT /api/v1/admin/products/:productId
Authorization: Bearer <admin_access_token>
Content-Type: application/json
```

#### 13.4 Delete Product
```http
DELETE /api/v1/admin/products/:productId
Authorization: Bearer <admin_access_token>
```

#### 13.5 Bulk Update Products
```http
POST /api/v1/admin/products/bulk-update
Authorization: Bearer <admin_access_token>
Content-Type: application/json

{
  "productIds": ["uuid1", "uuid2"],
  "action": "UPDATE_MARGIN",
  "marginType": "PERCENTAGE",
  "marginValue": 15
}
```

#### 13.6 Import Products
```http
POST /api/v1/admin/products/import
Authorization: Bearer <admin_access_token>
Content-Type: multipart/form-data

file: <csv_file>
```

#### 13.7 Sync Products from Vendor
```http
POST /api/v1/admin/products/sync
Authorization: Bearer <admin_access_token>
Content-Type: application/json

{
  "vendorId": 1
}
```

#### 13.8 Get Sync History
```http
GET /api/v1/admin/products/sync-history
Authorization: Bearer <admin_access_token>
```

---

### 14. Admin Vouchers (Product Stock)

#### 14.1 Get Product Vouchers
```http
GET /api/v1/admin/products/:sku/vouchers?page=1&limit=50
Authorization: Bearer <admin_access_token>
```

#### 14.2 Import Voucher Codes
```http
POST /api/v1/admin/products/:sku/vouchers/import
Authorization: Bearer <admin_access_token>
Content-Type: multipart/form-data

file: <csv_file>
```

**CSV Format**:
```csv
code,notes
ABCD1234EFGH,Batch 1
WXYZ5678IJKL,Batch 1
```

---

### 15. Admin Deposits

#### 15.1 Get Deposit Requests
```http
GET /api/v1/admin/deposits?status=PENDING&page=1&limit=50
Authorization: Bearer <admin_access_token>
```

#### 15.2 Verify Deposit
```http
PUT /api/v1/admin/deposits/:depositId/verify
Authorization: Bearer <admin_access_token>
Content-Type: application/json

{
  "status": "VERIFIED",
  "notes": "Payment confirmed"
}
```

#### 15.3 Reject Deposit
```http
PUT /api/v1/admin/deposits/:depositId/reject
Authorization: Bearer <admin_access_token>
Content-Type: application/json

{
  "reason": "Transfer amount doesn't match"
}
```

---

### 16. Admin Vouchers (Discount)

#### 16.1 Get All Vouchers
```http
GET /api/v1/admin/vouchers?page=1&limit=50
Authorization: Bearer <admin_access_token>
```

#### 16.2 Create Voucher
```http
POST /api/v1/admin/vouchers
Authorization: Bearer <admin_access_token>
Content-Type: application/json

{
  "code": "HEMAT10",
  "name": "Diskon 10%",
  "type": "PERCENTAGE",
  "value": 10,
  "minPurchase": 50000,
  "maxDiscount": 20000,
  "validFrom": "2025-01-01T00:00:00Z",
  "validUntil": "2025-01-31T23:59:59Z",
  "userLimit": 3
}
```

#### 16.3 Update Voucher
```http
PUT /api/v1/admin/vouchers/:voucherId
Authorization: Bearer <admin_access_token>
```

#### 16.4 Delete Voucher
```http
DELETE /api/v1/admin/vouchers/:voucherId
Authorization: Bearer <admin_access_token>
```

---

### 17. Admin Flash Sales

#### 17.1 Get All Flash Sales
```http
GET /api/v1/admin/flash-sales?page=1&limit=20
Authorization: Bearer <admin_access_token>
```

#### 17.2 Create Flash Sale
```http
POST /api/v1/admin/flash-sales
Authorization: Bearer <admin_access_token>
Content-Type: application/json

{
  "name": "Flash Sale Awal Tahun",
  "description": "Diskon hingga 50%",
  "startTime": "2025-01-20T10:00:00Z",
  "endTime": "2025-01-20T12:00:00Z",
  "maxPerUser": 3,
  "products": [
    {
      "sku": "ML86",
      "originalPrice": 23000,
      "discountPrice": 18400,
      "maxQty": 100
    }
  ]
}
```

#### 17.3 Update Flash Sale
```http
PUT /api/v1/admin/flash-sales/:flashSaleId
Authorization: Bearer <admin_access_token>
```

#### 17.4 Delete Flash Sale
```http
DELETE /api/v1/admin/flash-sales/:flashSaleId
Authorization: Bearer <admin_access_token>
```

---

### 18. Admin Banners

#### 18.1 Get All Banners
```http
GET /api/v1/admin/banners
Authorization: Bearer <admin_access_token>
```

#### 18.2 Create Banner
```http
POST /api/v1/admin/banners
Authorization: Bearer <admin_access_token>
Content-Type: multipart/form-data

title: Banner Promosi
type: PROMO
imageDesktop: <file>
imageMobile: <file>
linkType: CATEGORY
linkUrl: /games/mobile-legends
startDate: 2025-01-01
endDate: 2025-01-31
```

#### 18.3 Update Banner
```http
PUT /api/v1/admin/banners/:bannerId
Authorization: Bearer <admin_access_token>
```

#### 18.4 Delete Banner
```http
DELETE /api/v1/admin/banners/:bannerId
Authorization: Bearer <admin_access_token>
```

---

### 19. Admin Reports

#### 19.1 Get Sales Report
```http
GET /api/v1/admin/reports/sales?startDate=2025-01-01&endDate=2025-01-31&group=daily
Authorization: Bearer <admin_access_token>
```

**Response 200**:
```json
{
  "success": true,
  "data": {
    "summary": {
      "totalRevenue": 350000000,
      "totalTransactions": 5500,
      "averageOrderValue": 63636,
      "successRate": 97.8
    },
    "data": [
      {
        "date": "2025-01-01",
        "revenue": 12000000,
        "transactions": 200
      }
    ]
  }
}
```

#### 19.2 Export Report
```http
POST /api/v1/admin/reports/export
Authorization: Bearer <admin_access_token>
Content-Type: application/json

{
  "type": "SALES",
  "format": "XLSX",
  "startDate": "2025-01-01",
  "endDate": "2025-01-31"
}
```

#### 19.3 Get Popular Products
```http
GET /api/v1/admin/reports/products/popular?limit=10
Authorization: Bearer <admin_access_token>
```

---

### 20. Admin Users & Staff

#### 20.1 Get All Users
```http
GET /api/v1/admin/users?page=1&limit=50&search=john&membership=SILVER
Authorization: Bearer <admin_access_token>
```

#### 20.2 Get User Detail
```http
GET /api/v1/admin/users/:userId
Authorization: Bearer <admin_access_token>
```

#### 20.3 Update User Membership
```http
PUT /api/v1/admin/users/:userId/membership
Authorization: Bearer <admin_access_token>
Content-Type: application/json

{
  "level": "GOLD",
  "points": 2500
}
```

#### 20.4 Get Staff List
```http
GET /api/v1/admin/staff
Authorization: Bearer <admin_access_token>
```

#### 20.5 Create Staff
```http
POST /api/v1/admin/staff
Authorization: Bearer <admin_access_token>
Content-Type: application/json

{
  "email": "staff@example.com",
  "fullName": "Staff User",
  "roleId": 3
}
```

#### 20.6 Update Staff Permissions
```http
PUT /api/v1/admin/staff/:staffId/permissions
Authorization: Bearer <admin_access_token>
Content-Type: application/json

{
  "permissions": {
    "orders": { "read": true, "create": true, "update": true, "delete": false },
    "products": { "read": true, "create": false, "update": false, "delete": false }
  }
}
```

---

### 21. Admin Settings

#### 21.1 Get Settings
```http
GET /api/v1/admin/settings?category=THEME
Authorization: Bearer <admin_access_token>
```

#### 21.2 Update Settings
```http
PUT /api/v1/admin/settings
Authorization: Bearer <admin_access_token>
Content-Type: application/json

{
  "category": "THEME",
  "settings": {
    "primaryColor": "#FF6B00",
    "secondaryColor": "#1E3A8A"
  }
}
```

#### 21.3 Update Margin Settings
```http
PUT /api/v1/admin/settings/margin
Authorization: Bearer <admin_access_token>
Content-Type: application/json

{
  "type": "PERCENTAGE",
  "value": 15
}
```

---

### 22. Admin Vendors

#### 22.1 Get All Vendors
```http
GET /api/v1/admin/vendors
Authorization: Bearer <admin_access_token>
```

#### 22.2 Add Vendor
```http
POST /api/v1/admin/vendors
Authorization: Bearer <admin_access_token>
Content-Type: application/json

{
  "name": "Digiflazz",
  "code": "DIGIFLAZZ",
  "apiUrl": "https://api.digiflazz.com/v1",
  "apiKey": "xxx",
  "apiSecret": "xxx"
}
```

#### 22.3 Check Vendor Balance
```http
GET /api/v1/admin/vendors/:vendorId/balance
Authorization: Bearer <admin_access_token>
```

---

### 23. Admin Security

#### 23.1 Get Security Logs
```http
GET /api/v1/admin/security/logs?page=1&limit=50
Authorization: Bearer <admin_access_token>
```

#### 23.2 Ban IP Address
```http
POST /api/v1/admin/security/ban-ip
Authorization: Bearer <admin_access_token>
Content-Type: application/json

{
  "ipAddress": "192.168.1.100",
  "reason": "Multiple failed login attempts",
  "duration": 24
}
```

#### 23.3 Get Banned IPs
```http
GET /api/v1/admin/security/banned-ips
Authorization: Bearer <admin_access_token>
```

---

## 📝 Standard Response Format

### Success Response
```json
{
  "success": true,
  "message": "Operation successful",
  "data": { ... }
}
```

### Error Response
```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Validation failed",
    "details": [
      {
        "field": "email",
        "message": "Email is required"
      }
    ]
  }
}
```

### HTTP Status Codes
- `200 OK` - Success
- `201 Created` - Resource created
- `400 Bad Request` - Validation error
- `401 Unauthorized` - Not authenticated
- `403 Forbidden` - Not authorized
- `404 Not Found` - Resource not found
- `409 Conflict` - Duplicate resource
- `422 Unprocessable Entity` - Semantic error
- `429 Too Many Requests` - Rate limit exceeded
- `500 Internal Server Error` - Server error
- `503 Service Unavailable` - Maintenance mode

---

## 🔒 Rate Limiting

- **Public endpoints**: 10 requests per minute per IP
- **Authenticated**: 100 requests per minute per user
- **Admin endpoints**: 200 requests per minute per admin

Rate limit headers:
```
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 95
X-RateLimit-Reset: 1642260000
```

---

## 📝 Pagination

Default pagination format:
```json
{
  "data": [...],
  "pagination": {
    "page": 1,
    "limit": 20,
    "total": 150,
    "totalPages": 8,
    "hasNext": true,
    "hasPrev": false
  }
}
```

---

## 🔔 Webhooks

### Payment Gateway Callback
```http
POST /api/v1/webhooks/payment/:gateway
Content-Type: application/json

{
  "order_id": "ORD-12345",
  "status": "paid",
  "signature": "..."
}
```

### Vendor Callback
```http
POST /api/v1/webhooks/vendor/:vendorCode
Content-Type: application/json

{
  "ref_id": "ORD-12345",
  "status": "success",
  "message": "Transaction successful",
  "signature": "..."
}
```

---

**Catatan**: Dokumen ini akan terus di-update seiring perkembangan proyek.
