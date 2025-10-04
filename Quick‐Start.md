# Quick Start Guide

Get VisionGrade up and running in just 5 minutes! This guide will help you quickly set up and explore the system.

## 🚀 5-Minute Setup

### Prerequisites Check
Before starting, ensure you have:
- **Docker & Docker Compose** installed
- **Git** installed
- **4GB+ RAM** available
- **Internet connection** for downloading dependencies

### Step 1: Clone & Start (2 minutes)
```bash
# Clone the repository
git clone https://github.com/your-username/visiongrade.git
cd visiongrade

# Start all services with Docker
docker-compose up -d
```

### Step 2: Initialize Database (1 minute)
```bash
# Wait for services to start (about 30 seconds)
docker-compose logs -f backend

# Run database setup
docker-compose exec backend npm run migrate
docker-compose exec backend node scripts/create-default-admin.js
```

### Step 3: Access the Application (30 seconds)
Open your browser and navigate to:
- **Frontend**: http://localhost:3000
- **Backend API**: http://localhost:5000/api/health
- **ML Service**: http://localhost:8000/health

### Step 4: Login & Explore (1.5 minutes)
**Default Admin Credentials:**
- **Email**: `admin@visiongrade.com`
- **Password**: `Admin@123`

## 🎯 First Steps After Login

### As Administrator
1. **Dashboard Overview**: Check system statistics
2. **Create Users**: Add sample students and faculty
3. **Setup Subjects**: Create courses and subjects
4. **Configure Classes**: Set up class sections

### As Faculty (Create a faculty user first)
1. **View Classes**: See assigned classes
2. **Add Marks**: Enter student marks
3. **Mark Attendance**: Record student attendance
4. **Generate Reports**: Create class performance reports

### As Student (Create a student user first)
1. **View Dashboard**: Check academic overview
2. **Check Marks**: Review exam scores
3. **View Attendance**: Monitor attendance status
4. **See Predictions**: View ML-based performance predictions

## 🧪 Sample Data Setup

### Create Sample Users
```bash
# Create sample faculty
docker-compose exec backend node -e "
const { User, Faculty } = require('./models');
User.create({
  email: 'faculty@visiongrade.com',
  password: 'Faculty@123',
  role: 'faculty',
  firstName: 'John',
  lastName: 'Smith'
}).then(user => Faculty.create({
  userId: user.id,
  employeeId: 'FAC001',
  department: 'Computer Science'
}));
"

# Create sample student
docker-compose exec backend node -e "
const { User, Student } = require('./models');
User.create({
  email: 'student@visiongrade.com',
  password: 'Student@123',
  role: 'student',
  firstName: 'Jane',
  lastName: 'Doe'
}).then(user => Student.create({
  userId: user.id,
  rollNumber: 'CS2021001',
  semester: 6,
  section: 'A'
}));
"
```

### Create Sample Academic Data
```bash
# Create sample subject
docker-compose exec backend node -e "
const { Subject } = require('./models');
Subject.create({
  name: 'Data Structures',
  code: 'CS301',
  credits: 4,
  semester: 3
});
"
```

## 🔍 Exploring Key Features

### 1. Performance Predictions
- Navigate to **Student Dashboard**
- Check the **Predictions** section
- View ML-generated performance forecasts
- Understand confidence scores

### 2. Real-time Notifications
- Add some marks below 40% to trigger alerts
- Check the **Notifications** bell icon
- See automatic low-performance alerts

### 3. Report Generation
- Go to **Reports** section
- Generate a **Student Performance Report**
- Download PDF/DOC formats

### 4. Attendance Tracking
- As faculty, mark attendance for a class
- As student, view attendance percentage
- See attendance-based alerts

## 🛠️ Development Mode

If you want to modify code and see live changes:

```bash
# Stop Docker containers
docker-compose down

# Install dependencies locally
npm run install:all

# Start in development mode
npm run dev
```

This will start:
- **Frontend**: http://localhost:3000 (with hot reload)
- **Backend**: http://localhost:5000 (with nodemon)
- **ML Service**: http://localhost:8000 (with auto-reload)

## 📱 Mobile Experience

VisionGrade is fully responsive! Try accessing it on your mobile device:
- Same URL: http://localhost:3000
- Touch-optimized interface
- Mobile-friendly navigation
- Responsive charts and tables

## 🧪 Testing the API

### Using cURL
```bash
# Health check
curl http://localhost:5000/api/health

# Login
curl -X POST http://localhost:5000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"admin@visiongrade.com","password":"Admin@123"}'

# Get dashboard (replace TOKEN with actual token from login)
curl -X GET http://localhost:5000/api/admin/stats \
  -H "Authorization: Bearer YOUR_TOKEN_HERE"
```

### Using Browser DevTools
1. Open browser DevTools (F12)
2. Go to **Network** tab
3. Login to the application
4. Watch API calls in real-time
5. Inspect request/response data

## 🎨 UI/UX Highlights

### Modern Design Elements
- **Glassmorphism**: Translucent cards with blur effects
- **Smooth Animations**: Micro-interactions throughout
- **Dark/Light Mode**: Toggle between themes
- **Responsive Grid**: Adaptive layouts for all screens

### Interactive Components
- **Real-time Charts**: Live performance graphs
- **Interactive Tables**: Sortable and filterable data
- **Smart Forms**: Auto-validation and suggestions
- **Progress Indicators**: Visual progress tracking

## 🔧 Common Quick Fixes

### Services Not Starting
```bash
# Check Docker status
docker-compose ps

# View logs
docker-compose logs backend
docker-compose logs frontend
docker-compose logs ml-service

# Restart services
docker-compose restart
```

### Database Connection Issues
```bash
# Reset database
docker-compose down -v
docker-compose up -d
# Wait 30 seconds, then run migrations again
```

### Port Conflicts
```bash
# Check what's using ports
netstat -tulpn | grep :3000
netstat -tulpn | grep :5000
netstat -tulpn | grep :8000

# Kill conflicting processes
sudo kill -9 <PID>
```

## 📚 Next Steps

After exploring the quick start:

1. **[Installation Guide](Installation-Guide)** - Detailed setup instructions
2. **[User Guides](Student-Guide)** - Role-specific usage guides
3. **[API Documentation](API-Documentation)** - Complete API reference
4. **[Configuration](Configuration)** - Customization options
5. **[Development Setup](Development-Setup)** - For contributors

## 🆘 Need Help?

- **Check Logs**: `docker-compose logs <service-name>`
- **Health Checks**: Visit health endpoints
- **GitHub Issues**: [Report problems](https://github.com/your-username/visiongrade/issues)
- **Documentation**: Browse other wiki pages

## 🎉 What's Next?

Now that you have VisionGrade running:
- Explore different user roles
- Try the ML prediction features
- Generate some reports
- Customize the configuration
- Consider contributing to the project!

Happy exploring! 🚀