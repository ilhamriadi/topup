# Arsitektur Sistem - Game Top-Up Platform

## 📐 Overview Arsitektur

Platform ini menggunakan arsitektur **Client-Server** dengan pendekatan **RESTful API** dan **Microservices-ready** design.

```
┌─────────────────────────────────────────────────────────────────────┐
│                              CLIENT                                 │
│                        (ReactJS Frontend)                           │
└───────────────────────────┬─────────────────────────────────────────┘
                            │ HTTPS/WSS
                            ▼
┌─────────────────────────────────────────────────────────────────────┐
│                         LOAD BALANCER                               │
│                        (Nginx / HAProxy)                            │
└──────┬──────────────────────────────────────────────┬───────────────┘
       │                                              │
       ▼                                              ▼
┌──────────────────┐                    ┌──────────────────────────┐
│   Backend API    │                    │   Backend API            │
│   Server 1       │◄──────────────────►│   Server 2               │
│   (Node.js)      │   Redis Cluster    │   (Node.js)              │
└────────┬─────────┘                    └────────┬─────────────────┘
         │                                       │
         └───────────────┬───────────────────────┘
                         ▼
            ┌────────────────────────┐
            │   PostgreSQL Primary   │
            │    (Master Database)   │
            └────────────┬───────────┘
                         │ Replication
                         ▼
            ┌────────────────────────┐
            │   PostgreSQL Replica   │
            │    (Read Replica)      │
            └────────────────────────┘
```

## 🏗️ Komponen Utama

### 1. Frontend Layer

**Responsibility**: User Interface, User Experience

```
frontend/
├── src/
│   ├── pages/              # Halaman utama
│   │   ├── Home.tsx
│   │   ├── ProductList.tsx
│   │   ├── OrderForm.tsx
│   │   ├── Profile.tsx
│   │   └── Dashboard/
│   ├── components/         # Reusable components
│   │   ├── Header/
│   │   ├── Footer/
│   │   ├── ProductCard/
│   │   ├── PaymentForm/
│   │   └── Notification/
│   ├── hooks/              # Custom hooks
│   │   ├── useAuth.ts
│   │   ├── useOrder.ts
│   │   └── usePayment.ts
│   ├── services/           # API calls
│   │   ├── api.ts
│   │   ├── auth.service.ts
│   │   └── payment.service.ts
│   ├── store/              # State management
│   │   ├── authStore.ts
│   │   ├── cartStore.ts
│   │   └── userStore.ts
│   ├── utils/              # Utility functions
│   │   ├── validation.ts
│   │   ├── formatting.ts
│   │   └── constants.ts
│   └── types/              # TypeScript types
│       ├── api.types.ts
│       └── domain.types.ts
├── public/
└── package.json
```

### 2. Backend Layer

**Responsibility**: Business Logic, API Endpoints, Integration

```
backend/
├── src/
│   ├── routes/             # API routes
│   │   ├── auth.routes.ts
│   │   ├── product.routes.ts
│   │   ├── order.routes.ts
│   │   ├── payment.routes.ts
│   │   ├── user.routes.ts
│   │   └── admin.routes.ts
│   ├── controllers/        # Request handlers
│   │   ├── auth.controller.ts
│   │   ├── product.controller.ts
│   │   ├── order.controller.ts
│   │   └── payment.controller.ts
│   ├── services/           # Business logic
│   │   ├── auth.service.ts
│   │   ├── order.service.ts
│   │   ├── payment.service.ts
│   │   ├── vendor.service.ts
│   │   ├── notification.service.ts
│   │   └── mutation.service.ts
│   ├── models/             # Database models
│   │   ├── User.model.ts
│   │   ├── Product.model.ts
│   │   ├── Order.model.ts
│   │   └── Transaction.model.ts
│   ├── middleware/         # Express middleware
│   │   ├── auth.middleware.ts
│   │   ├── validation.middleware.ts
│   │   ├── rateLimit.middleware.ts
│   │   └── error.middleware.ts
│   ├── integrations/       # External API integrations
│   │   ├── digiflazz/
│   │   │   ├── client.ts
│   │   │   └── webhook.ts
│   │   ├── jollymax/
│   │   ├── payment-gateway/
│   │   │   ├── duitku.ts
│   │   │   ├── midtrans.ts
│   │   │   └── tripay.ts
│   │   ├── whatsapp.ts
│   │   └── email.ts
│   ├── jobs/               # Background jobs
│   │   ├── order.processor.ts
│   │   ├── mutation.checker.ts
│   │   ├── product.sync.ts
│   │   └── notification.queue.ts
│   ├── utils/              # Utility functions
│   │   ├── logger.ts
│   │   ├── validator.ts
│   │   └── response.ts
│   ├── config/             # Configuration
│   │   ├── database.ts
│   │   ├── redis.ts
│   │   └── env.ts
│   └── app.ts              # Express app setup
├── prisma/                 # Prisma schema
│   └── schema.prisma
└── package.json
```

## 🔄 Alur Transaksi

### Alur Transaksi Otomatis

```
User → Frontend → Backend API → Validation
                                    ↓
                            Create Order (Pending)
                                    ↓
                            Payment Gateway
                                    ↓
                            Payment Callback
                                    ↓
                            ┌───────────────┐
                            │ Status Update │
                            └───────┬───────┘
                                    ▼
                            Process Order
                                    ↓
                        ┌───────────────────────┐
                        │ Check Transaction Type │
                        └───────────┬───────────┘
                                    │
                    ┌───────────────┴───────────────┐
                    ▼                               ▼
            [Automatic]                      [Manual]
                    │                               │
                    ▼                               ▼
        Call Vendor API              Admin Processing
                    │                               │
                    ▼                               ▼
        Vendor Callback            Admin Confirmation
                    │                               │
                    └───────────────┬───────────────┘
                                    ▼
                            Update Order Status
                                    ↓
                            Send Notification (WA & Email)
                                    ↓
                            Complete Transaction
```

### Alur Cek Mutasi Otomatis

```
Cron Job (Every 1-5 minutes)
            ↓
    Mutation Service
            ↓
    Connect to iBanking API
            ↓
    Fetch Mutations
            ↓
    ┌──────────────────┐
    │ Parse Mutations │
    └────────┬─────────┘
             ↓
    Match with Pending Orders
             ↓
    ┌──────────────────────┐
    │ Found Match?         │
    └────┬────────────┬────┘
         │ Yes        │ No
         ▼            ▼
    Process       Skip/Next
    Payment
         │
         ▼
    Update Order
    to Paid
         │
         ▼
    Trigger Order
    Processing
```

## 🗄️ Database Strategy

### PostgreSQL

**Purpose**: Primary data storage

**What to store**:
- User data & authentication
- Product catalog
- Orders & transactions
- Payment records
- Vendor configurations
- System settings

**Connection Pooling**:
- Max connections: 100
- Min connections: 10
- Idle timeout: 30s

### Redis

**Purpose**: Caching & Session Management

**Use Cases**:
1. **Session Storage**: User sessions (TTL: 24 hours)
2. **Cache Layer**: Product data, hot products (TTL: 5 minutes)
3. **Rate Limiting**: API request limits per user
4. **Queue**: Job queue for background tasks
5. **Locking**: Distributed lock for critical operations
6. **Real-time**: Pub/Sub for live updates

**Redis Data Structures**:
```
session:{userId}          → Hash  (user session)
product:{productId}       → Hash  (product cache)
product:list              → List  (product list)
order:pending             → Set   (pending orders)
rate_limit:{userId}       → String (API rate limit)
mutation:queue            → List  (mutation check queue)
notification:queue        → List  (notification queue)
lock:order:{orderId}      → String (distributed lock)
```

## 🔐 Security Architecture

### Layer 1: Network Security
- SSL/TLS encryption
- Firewall rules
- DDOS protection (Cloudflare / AWS Shield)
- IP whitelisting untuk admin

### Layer 2: Application Security
- JWT Authentication (Access token: 15m, Refresh token: 7d)
- Input validation & sanitization
- SQL Injection prevention (Parameterized queries)
- XSS protection (Content Security Policy)
- CSRF protection (CSRF tokens)
- Rate limiting (100 req/min per user)

### Layer 3: Data Security
- Password hashing (bcrypt, rounds: 12)
- Sensitive data encryption (AES-256)
- PII protection
- Audit logging

### Layer 4: API Security
- API Key authentication untuk vendor
- Webhook signature verification
- Request signing
- CORS configuration

## 📦 Deployment Architecture

### Development Environment
```
Local Machine
├── Docker Compose
│   ├── Frontend (localhost:3000)
│   ├── Backend (localhost:5000)
│   ├── PostgreSQL (localhost:5432)
│   └── Redis (localhost:6379)
```

### Production Environment
```
Cloud Provider (AWS / GCP / Azure)
├── Load Balancer
├── Backend Servers (Auto-scaling, 2-4 instances)
├── PostgreSQL (Managed with replica)
├── Redis (Managed cluster)
├── CDN for static assets
└── Monitoring & Logging
```

## 🔧 Configuration Management

### Environment Variables

**Backend** (.env):
```env
# Application
NODE_ENV=production
PORT=5000
API_URL=https://api.example.com
FRONTEND_URL=https://example.com

# Database
DATABASE_URL=postgresql://user:pass@host:5432/dbname
DATABASE_POOL_MIN=10
DATABASE_POOL_MAX=100

# Redis
REDIS_URL=redis://host:6379
REDIS_PASSWORD=your_password

# JWT
JWT_SECRET=your_secret_key
JWT_ACCESS_EXPIRY=15m
JWT_REFRESH_EXPIRY=7d

# Payment Gateway
DUITKU_API_KEY=xxx
DUITKU_SECRET_KEY=xxx
MIDTRANS_SERVER_KEY=xxx
TRIPAY_API_KEY=xxx

# Vendor API
DIGIFLAZZ_USERNAME=xxx
DIGIFLAZZ_API_KEY=xxx
JOLLYMAX_API_KEY=xxx

# Notification
WA_API_URL=xxx
WA_API_KEY=xxx
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=xxx
SMTP_PASS=xxx

# Bank Mutation
BANK_API_URL=xxx
BANK_CORPORATE_ID=xxx
BANK_API_KEY=xxx

# Security
RATE_LIMIT_WINDOW=60000
RATE_LIMIT_MAX_REQUESTS=100
```

**Frontend** (.env):
```env
VITE_API_URL=https://api.example.com
VITE_APP_NAME=Game Top-Up
VITE_MIDTRANS_CLIENT_KEY=xxx
```

## 📊 Monitoring & Logging

### Application Logging
- **Framework**: Winston / Pino
- **Levels**: error, warn, info, debug
- **Destinations**: Console, File, Cloud Logging

### Metrics to Monitor
- Request rate & response time
- Error rate
- Active users
- Transaction volume
- Payment success rate
- Database connection pool
- Redis hit/miss ratio
- CPU & Memory usage

### Alerts
- High error rate (> 5%)
- Slow response time (> 2s)
- Payment failure spike
- Database connection issues
- Redis connectivity issues
- Failed background jobs

## 🚀 Scalability Strategy

### Horizontal Scaling
- Stateless application design
- Session storage in Redis
- Shared database/Redis
- Load balancer distribution

### Vertical Scaling
- Increase server resources
- Database read replicas
- Redis clustering

### Caching Strategy
1. **API Response Cache**: Cache frequently accessed data
2. **Database Query Cache**: Query result caching
3. **CDN Cache**: Static assets (images, CSS, JS)
4. **Edge Computing**: Global content delivery

### Performance Optimization
- Database indexing
- Query optimization
- Connection pooling
- Compression (gzip/brotli)
- Lazy loading
- Code splitting (Frontend)
- Image optimization

## 🔄 Service Communication

### Internal Services
```
Frontend → REST API → Service Layer → Database/External APIs
```

### External Integrations
- **Payment Gateway**: REST API
- **Vendor API**: REST API
- **WhatsApp**: HTTP API
- **Email**: SMTP
- **Bank iBanking**: REST API / Webhook

### Asynchronous Processing
```
Request → Queue → Worker Processing → Result → Notification
```

Job Queue untuk:
- Order processing
- Payment status check
- Product sync from vendor
- Mutation checking
- Notification sending

---

**Note**: Dokumen ini adalah living document. Update jika ada perubahan arsitektur.
