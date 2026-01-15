# Docker Setup Guide

## 📋 Prerequisites

Pastikan sudah menginstall:
- Docker Desktop (Windows/Mac) atau Docker Engine (Linux)
- Docker Compose (biasanya sudah include dengan Docker Desktop)
- Git (opsional, untuk clone repository)

Download Docker Desktop: https://www.docker.com/products/docker-desktop/

---

## 🚀 Quick Start

### 1. Clone Repository

```bash
git clone <repository-url>
cd game
```

### 2. Setup Environment Files

#### Backend
```bash
cd backend
cp .env.example .env
# Edit .env sesuai konfigurasi
nano .env
```

#### Frontend
```bash
cd ../frontend
cp .env.example .env
# Edit .env sesuai konfigurasi
nano .env
```

### 3. Build & Start Containers

```bash
cd .. # Back to root directory
docker-compose up -d
```

### 4. Install Dependencies & Initialize Database

```bash
# Backend dependencies
docker-compose exec backend npm install

# Frontend dependencies
docker-compose exec frontend npm install

# Initialize database (Prisma migrate)
docker-compose exec backend npx prisma migrate dev

# Seed database (optional)
docker-compose exec backend npx prisma db seed
```

### 5. Access Application

- **Frontend**: http://localhost:3000
- **Backend API**: http://localhost:5000
- **PgAdmin** (Database Management): http://localhost:5050
  - Email: admin@gametopup.com
  - Password: admin123
- **Redis Commander**: http://localhost:8081

---

## 📂 Docker Services

### Services yang Dijalankan

| Service | Container Name | Port | Description |
|---------|---------------|------|-------------|
| PostgreSQL | game_topup_postgres | 5432 | Database utama |
| Redis | game_topup_redis | 6379 | Cache & Queue |
| Backend | game_topup_backend | 5000 | API Server |
| Frontend | game_topup_frontend | 3000 | Web App |
| PgAdmin | game_topup_pgadmin | 5050 | DB Management (Optional) |
| Redis Commander | game_topup_redis_commander | 8081 | Redis Management (Optional) |

---

## 🛠️ Common Commands

### Start Services
```bash
docker-compose up -d
```

### Stop Services
```bash
docker-compose down
```

### Restart Services
```bash
docker-compose restart
```

### View Logs
```bash
# All services
docker-compose logs -f

# Specific service
docker-compose logs -f backend
docker-compose logs -f frontend
docker-compose logs -f postgres
docker-compose logs -f redis
```

### Rebuild Service
```bash
# Rebuild specific service
docker-compose up -d --build backend

# Rebuild all
docker-compose up -d --build
```

### Execute Command in Container
```bash
# Backend
docker-compose exec backend bash
docker-compose exec backend npm run dev
docker-compose exec backend npx prisma studio

# Frontend
docker-compose exec frontend bash
docker-compose exec frontend npm run dev

# PostgreSQL
docker-compose exec postgres psql -U gametopup -d game_topup_db

# Redis
docker-compose exec redis redis-cli
```

---

## 🗄️ Database Management

### Backup Database
```bash
# Backup ke file
docker-compose exec postgres pg_dump -U gametopup game_topup_db > backup.sql

# Backup dengan timestamp
docker-compose exec postgres pg_dump -U gametopup game_topup_db > "backup-$(date +%Y%m%d-%H%M%S).sql"
```

### Restore Database
```bash
# Restore dari file
docker-compose exec -T postgres psql -U gametopup game_topup_db < backup.sql
```

### Access Database Directly
```bash
# Using psql
docker-compose exec postgres psql -U gametopup -d game_topup_db

# Using Prisma Studio (Backend)
docker-compose exec backend npx prisma studio
```

### Reset Database
```bash
# Stop services
docker-compose down

# Remove volumes (hapus semua data!)
docker volume rm game_postgres_data game_redis_data

# Start again
docker-compose up -d
```

---

## 📊 Monitoring

### Check Container Status
```bash
docker-compose ps
```

### Check Resource Usage
```bash
docker stats
```

### Check Logs
```bash
# Real-time logs
docker-compose logs -f --tail=100

# Logs for last 1 hour
docker-compose logs --since=1h
```

---

## 🔧 Troubleshooting

### Port Already in Use

Jika port sudah digunakan:
```bash
# Cari proses yang menggunakan port
netstat -ano | findstr :3000  # Windows
lsof -i :3000                 # Mac/Linux

# Kill proses atau ubah port di docker-compose.yml
```

### Container Not Starting

```bash
# Check logs
docker-compose logs backend

# Rebuild from scratch
docker-compose down -v
docker-compose up -d --build
```

### Database Connection Error

```bash
# Check if PostgreSQL is running
docker-compose ps postgres

# Check PostgreSQL logs
docker-compose logs postgres

# Restart PostgreSQL
docker-compose restart postgres
```

### Redis Connection Error

```bash
# Check if Redis is running
docker-compose ps redis

# Test Redis connection
docker-compose exec redis redis-cli ping
# Should return: PONG
```

### Out of Disk Space

```bash
# Clean up unused Docker resources
docker system prune -a

# Remove unused volumes
docker volume prune
```

---

## 🔄 Development Workflow

### Hot Reload

Development menggunakan hot reload, jadi perubahan code akan otomatis direfresh.

**Backend**:
- File changes otomatis terdeteksi oleh `nodemon`
- Automatic restart

**Frontend**:
- Vite HMR (Hot Module Replacement)
- Fast refresh

### Add New Dependencies

```bash
# Backend
docker-compose exec backend npm install package-name
docker-compose exec backend npm install -D package-name # Dev dependency

# Frontend
docker-compose exec frontend npm install package-name
```

### Run Tests

```bash
# Backend tests
docker-compose exec backend npm test

# Frontend tests
docker-compose exec frontend npm test
```

---

## 🚢 Production Deployment

### Build Production Image

```bash
# Backend
docker build -t gametopup-backend:latest ./backend

# Frontend
docker build -t gametopup-frontend:latest ./frontend
```

### Production Docker Compose

Buat `docker-compose.prod.yml`:
```yaml
version: '3.8'

services:
  postgres:
    image: postgres:15-alpine
    environment:
      POSTGRES_USER: ${DB_USER}
      POSTGRES_PASSWORD: ${DB_PASSWORD}
      POSTGRES_DB: ${DB_NAME}
    volumes:
      - postgres_data:/var/lib/postgresql/data
    restart: always

  redis:
    image: redis:7-alpine
    volumes:
      - redis_data:/data
    restart: always

  backend:
    image: gametopup-backend:latest
    environment:
      NODE_ENV: production
      DATABASE_URL: ${DATABASE_URL}
      REDIS_URL: ${REDIS_URL}
    restart: always
    depends_on:
      - postgres
      - redis

  frontend:
    image: gametopup-frontend:latest
    ports:
      - "80:80"
    restart: always

volumes:
  postgres_data:
  redis_data:
```

Run production:
```bash
docker-compose -f docker-compose.prod.yml up -d
```

---

## 🔒 Security Best Practices

### Environment Variables
- Jangan commit `.env` file ke git
- Gunakan strong passwords di production
- Gunakan different credentials untuk development & production

### Docker Security
- Regularly update base images
```bash
docker-compose pull
docker-compose up -d --build
```

- Limit container resources (di docker-compose.yml)
```yaml
services:
  backend:
    deploy:
      resources:
        limits:
          cpus: '1'
          memory: 1G
```

---

## 📝 Useful Docker Commands Reference

```bash
# List all containers
docker ps -a

# List all images
docker images

# Remove stopped containers
docker container prune

# Remove unused images
docker image prune -a

# Remove everything (dangerous!)
docker system prune -a --volumes

# Inspect container
docker inspect <container_name>

# Get container IP
docker inspect --format='{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' <container_name>

# Copy file from container
docker cp <container_name>:/path/to/file ./local/path

# Copy file to container
docker cp ./local/path <container_name>:/path/to/file
```

---

## 💡 Tips

1. **Use Docker Compose Profiles** untuk development vs production tools
   ```bash
   docker-compose --profile tools up -d
   ```

2. **Multiple environments** dengan different compose files:
   ```bash
   docker-compose -f docker-compose.yml -f docker-compose.dev.yml up -d
   ```

3. **Auto-start containers** on boot:
   ```yaml
   services:
     backend:
       restart: always
   ```

4. **Health checks** untuk monitoring:
   ```yaml
   healthcheck:
     test: ["CMD", "curl", "-f", "http://localhost:5000/health"]
     interval: 30s
     timeout: 10s
     retries: 3
   ```

---

**Need Help?** Check the main [README.md](../README.md) or other documentation in `/docs` folder.
