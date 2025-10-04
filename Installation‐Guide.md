# Installation Guide

This guide will walk you through installing VisionGrade on your system.

## 📋 Prerequisites

### System Requirements
- **OS**: Windows 10/11, macOS 10.15+, or Linux (Ubuntu 18.04+)
- **RAM**: Minimum 4GB, Recommended 8GB+
- **Storage**: 2GB free space
- **Network**: Internet connection for dependencies

### Required Software
- **Node.js**: v18.0.0 or higher
- **Python**: v3.8.0 or higher
- **PostgreSQL**: v12.0 or higher
- **Git**: Latest version
- **Docker** (optional): For containerized deployment

## 🚀 Installation Methods

### Method 1: Docker Installation (Recommended)

#### 1. Clone the Repository
```bash
git clone https://github.com/your-username/visiongrade.git
cd visiongrade
```

#### 2. Environment Setup
```bash
# Copy environment files
cp backend/.env.example backend/.env
cp ml-service/.env.example ml-service/.env

# Edit the .env files with your configuration
```

#### 3. Start with Docker Compose
```bash
# Development environment
docker-compose up -d

# Production environment
docker-compose -f docker-compose.prod.yml up -d
```

#### 4. Initialize Database
```bash
# Run database migrations
docker-compose exec backend npm run migrate

# Create default admin user
docker-compose exec backend node scripts/create-default-admin.js
```

### Method 2: Manual Installation

#### 1. Clone and Setup
```bash
git clone https://github.com/your-username/visiongrade.git
cd visiongrade
```

#### 2. Install Dependencies
```bash
# Install all dependencies
npm run install:all

# Or install individually
cd backend && npm install
cd ../frontend && npm install
cd ../ml-service && pip install -r requirements.txt
```

#### 3. Database Setup
```bash
# Create PostgreSQL database
createdb visiongrade_db

# Configure environment
cp backend/.env.example backend/.env
# Edit backend/.env with your database credentials
```

#### 4. Run Migrations
```bash
cd backend
npm run migrate
npm run seed  # Optional: Add sample data
```

#### 5. Start Services
```bash
# Start all services
npm run dev

# Or start individually
npm run dev:backend    # Port 5000
npm run dev:frontend   # Port 3000
npm run dev:ml         # Port 8000
```

## ⚙️ Configuration

### Backend Configuration (`backend/.env`)
```bash
# Server
NODE_ENV=development
PORT=5000

# Database
DB_HOST=localhost
DB_PORT=5432
DB_NAME=visiongrade_db
DB_USER=your_username
DB_PASSWORD=your_password

# JWT Secrets (Generate secure random keys)
JWT_SECRET=your_secure_jwt_secret_64_chars_minimum
JWT_REFRESH_SECRET=your_secure_refresh_secret_64_chars
JWT_RESET_SECRET=your_secure_reset_secret_64_chars

# Email (Optional)
EMAIL_ENABLED=false
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=your_email@gmail.com
SMTP_PASS=your_app_password
```

### Frontend Configuration (`frontend/.env`)
```bash
VITE_API_URL=http://localhost:5000/api
VITE_APP_NAME=VisionGrade
VITE_DEBUG=true
```

### ML Service Configuration (`ml-service/.env`)
```bash
FLASK_ENV=development
FLASK_PORT=8000
MODEL_PATH=./models/
API_BASE_URL=http://localhost:5000/api
```

## 🔐 Security Setup

### 1. Generate JWT Secrets
```bash
# Generate secure random secrets
node -e "console.log('JWT_SECRET=' + require('crypto').randomBytes(64).toString('hex'))"
node -e "console.log('JWT_REFRESH_SECRET=' + require('crypto').randomBytes(64).toString('hex'))"
node -e "console.log('JWT_RESET_SECRET=' + require('crypto').randomBytes(64).toString('hex'))"
```

### 2. Create Admin User
```bash
cd backend

# Quick setup with default credentials
node scripts/create-default-admin.js

# Or interactive setup for production
node scripts/create-first-admin.js
```

## ✅ Verification

### 1. Check Services
```bash
# Backend API
curl http://localhost:5000/api/health

# Frontend
curl http://localhost:3000

# ML Service
curl http://localhost:8000/health
```

### 2. Login Test
- Navigate to `http://localhost:3000`
- Login with admin credentials:
  - **Email**: `admin@visiongrade.com`
  - **Password**: `Admin@123` (if using default setup)

## 🐛 Troubleshooting

### Common Issues

#### Port Already in Use
```bash
# Find and kill process using port
lsof -ti:5000 | xargs kill -9  # Backend
lsof -ti:3000 | xargs kill -9  # Frontend
lsof -ti:8000 | xargs kill -9  # ML Service
```

#### Database Connection Issues
```bash
# Check PostgreSQL status
pg_isready -h localhost -p 5432

# Restart PostgreSQL
sudo systemctl restart postgresql  # Linux
brew services restart postgresql   # macOS
```

#### Permission Issues
```bash
# Fix npm permissions
sudo chown -R $(whoami) ~/.npm
sudo chown -R $(whoami) /usr/local/lib/node_modules
```

#### Python Dependencies
```bash
# Create virtual environment
python -m venv venv
source venv/bin/activate  # Linux/macOS
venv\Scripts\activate     # Windows

# Install dependencies
pip install -r ml-service/requirements.txt
```

## 📚 Next Steps

After successful installation:

1. **[Configuration](Configuration)** - Detailed configuration options
2. **[Quick Start](Quick-Start)** - Basic usage guide
3. **[Admin Guide](Admin-Guide)** - Administrative setup
4. **[Development Setup](Development-Setup)** - For contributors

## 🆘 Getting Help

- **Documentation**: Check other wiki pages
- **Issues**: [GitHub Issues](https://github.com/your-username/visiongrade/issues)
- **Discussions**: [GitHub Discussions](https://github.com/your-username/visiongrade/discussions)