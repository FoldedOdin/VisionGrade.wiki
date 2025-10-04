# Architecture Overview

VisionGrade follows a modern microservices architecture designed for scalability, maintainability, and performance. This document provides a comprehensive overview of the system architecture.

## 🏗️ High-Level Architecture

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│                 │    │                 │    │                 │
│    Frontend     │◄──►│     Backend     │◄──►│   ML Service    │
│   (React.js)    │    │   (Node.js)     │    │   (Python)      │
│                 │    │                 │    │                 │
└─────────────────┘    └─────────────────┘    └─────────────────┘
         │                       │                       │
         │                       │                       │
         ▼                       ▼                       ▼
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│                 │    │                 │    │                 │
│   Web Browser   │    │   PostgreSQL    │    │   File System   │
│                 │    │   Database      │    │   (Models)      │
│                 │    │                 │    │                 │
└─────────────────┘    └─────────────────┘    └─────────────────┘
                                │
                                │
                                ▼
                       ┌─────────────────┐
                       │                 │
                       │     Redis       │
                       │   (Optional)    │
                       │                 │
                       └─────────────────┘
```

## 🎯 Core Components

### 1. Frontend Layer (React.js)
**Technology Stack:**
- **Framework**: React.js 18+ with Hooks
- **Build Tool**: Vite for fast development and building
- **Styling**: Tailwind CSS with custom components
- **State Management**: React Context API + Custom hooks
- **Routing**: React Router v6
- **HTTP Client**: Axios for API communication
- **UI Components**: Custom glassmorphism design system

**Key Features:**
- Responsive design for all device sizes
- Real-time updates via WebSocket connections
- Progressive Web App (PWA) capabilities
- Optimized bundle splitting and lazy loading
- Comprehensive error boundaries

**Directory Structure:**
```
frontend/
├── src/
│   ├── components/     # Reusable UI components
│   ├── pages/         # Route-based page components
│   ├── hooks/         # Custom React hooks
│   ├── services/      # API service layer
│   ├── utils/         # Utility functions
│   ├── contexts/      # React contexts
│   └── assets/        # Static assets
├── public/            # Public assets
└── dist/             # Build output
```

### 2. Backend Layer (Node.js)
**Technology Stack:**
- **Runtime**: Node.js 18+ with Express.js framework
- **Database ORM**: Sequelize for PostgreSQL
- **Authentication**: JWT with refresh token rotation
- **Validation**: Joi for request validation
- **Security**: Helmet, CORS, rate limiting
- **File Upload**: Multer with validation
- **Logging**: Winston with structured logging
- **Testing**: Jest with Supertest

**Key Features:**
- RESTful API design with OpenAPI documentation
- Role-based access control (RBAC)
- Comprehensive input validation and sanitization
- Automated database migrations and seeding
- Background job processing
- Real-time notifications

**Directory Structure:**
```
backend/
├── controllers/       # Route handlers
├── middleware/        # Custom middleware
├── models/           # Sequelize models
├── routes/           # API route definitions
├── services/         # Business logic layer
├── utils/            # Utility functions
├── config/           # Configuration files
├── migrations/       # Database migrations
├── seeders/          # Database seeders
└── tests/            # Test files
```

### 3. ML Service Layer (Python)
**Technology Stack:**
- **Framework**: Flask with RESTful API design
- **ML Libraries**: Scikit-learn, XGBoost, Pandas, NumPy
- **Data Processing**: Pandas for data manipulation
- **Model Persistence**: Joblib for model serialization
- **Validation**: Marshmallow for request/response validation
- **Testing**: Pytest with fixtures

**Key Features:**
- Performance prediction algorithms
- Automated model training and evaluation
- Feature engineering pipeline
- Model versioning and rollback
- Batch prediction processing
- Real-time prediction API

**Directory Structure:**
```
ml-service/
├── models/           # Trained ML models
├── services/         # ML business logic
├── utils/            # ML utility functions
├── data/             # Training data and features
├── config/           # ML configuration
└── tests/            # ML service tests
```

## 🗄️ Data Layer

### PostgreSQL Database
**Design Principles:**
- Normalized database design (3NF)
- Foreign key constraints for data integrity
- Indexes for query optimization
- Audit trails for sensitive operations
- Soft deletes for data recovery

**Key Tables:**
- **Users**: Authentication and profile data
- **Students**: Student-specific information
- **Faculty**: Faculty-specific information
- **Subjects**: Course/subject definitions
- **Classes**: Class/section management
- **Marks**: Academic performance data
- **Attendance**: Attendance tracking
- **Notifications**: System notifications

### Redis Cache (Optional)
**Usage:**
- Session storage for JWT tokens
- Caching frequently accessed data
- Rate limiting counters
- Real-time data for WebSocket connections

## 🔐 Security Architecture

### Authentication Flow
```
1. User Login Request
   ↓
2. Credential Validation
   ↓
3. JWT Token Generation
   ↓
4. Token Storage (HttpOnly Cookie + Local Storage)
   ↓
5. Subsequent API Requests with Token
   ↓
6. Token Validation Middleware
   ↓
7. Role-based Access Control
```

### Security Layers
- **Transport Security**: HTTPS/TLS encryption
- **Authentication**: JWT with secure token rotation
- **Authorization**: Role-based access control (RBAC)
- **Input Validation**: Comprehensive request validation
- **SQL Injection Prevention**: Parameterized queries via ORM
- **XSS Protection**: Output encoding and CSP headers
- **CSRF Protection**: CSRF tokens for state-changing operations
- **Rate Limiting**: API endpoint protection
- **File Upload Security**: Type validation and size limits

## 🚀 Deployment Architecture

### Development Environment
```
Docker Compose Setup:
├── Frontend Container (Port 3000)
├── Backend Container (Port 5000)
├── ML Service Container (Port 8000)
├── PostgreSQL Container (Port 5432)
└── Redis Container (Port 6379) [Optional]
```

### Production Environment
```
Load Balancer (Nginx)
├── Frontend Servers (Multiple instances)
├── Backend API Servers (Multiple instances)
├── ML Service Servers (Multiple instances)
├── Database Cluster (Primary + Replicas)
└── Redis Cluster (High Availability)
```

## 📊 Data Flow

### Student Performance Prediction Flow
```
1. Student Data Collection
   ├── Marks Entry (Faculty)
   ├── Attendance Tracking
   └── Historical Performance
   
2. Data Processing
   ├── Feature Engineering
   ├── Data Validation
   └── Normalization
   
3. ML Model Processing
   ├── Model Selection
   ├── Prediction Generation
   └── Confidence Scoring
   
4. Result Delivery
   ├── API Response
   ├── Dashboard Updates
   └── Notification Triggers
```

### Real-time Notification Flow
```
1. Event Trigger
   ├── Low Attendance Detection
   ├── Poor Performance Alert
   └── System Notifications
   
2. Notification Processing
   ├── Rule Engine Evaluation
   ├── Recipient Determination
   └── Message Generation
   
3. Delivery Channels
   ├── In-app Notifications
   ├── Email Notifications
   └── Dashboard Alerts
```

## 🔄 API Design Patterns

### RESTful API Design
- **Resource-based URLs**: `/api/students/123/marks`
- **HTTP Methods**: GET, POST, PUT, DELETE
- **Status Codes**: Proper HTTP status code usage
- **Pagination**: Cursor-based pagination for large datasets
- **Filtering**: Query parameter-based filtering
- **Sorting**: Multi-field sorting support

### Response Format
```json
{
  "success": true,
  "data": {
    // Response data
  },
  "meta": {
    "pagination": {
      "page": 1,
      "limit": 20,
      "total": 100
    }
  }
}
```

### Error Handling
```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid input data",
    "details": {
      "field": "error description"
    }
  }
}
```

## 📈 Performance Considerations

### Frontend Optimization
- **Code Splitting**: Route-based and component-based splitting
- **Lazy Loading**: Dynamic imports for non-critical components
- **Caching**: Browser caching with proper cache headers
- **Bundle Optimization**: Tree shaking and minification
- **Image Optimization**: WebP format with fallbacks

### Backend Optimization
- **Database Indexing**: Strategic index placement
- **Query Optimization**: Efficient SQL queries with joins
- **Caching Strategy**: Redis for frequently accessed data
- **Connection Pooling**: Database connection optimization
- **Compression**: Gzip compression for API responses

### ML Service Optimization
- **Model Caching**: In-memory model storage
- **Batch Processing**: Efficient batch predictions
- **Feature Caching**: Preprocessed feature storage
- **Async Processing**: Non-blocking prediction requests

## 🔍 Monitoring & Observability

### Logging Strategy
- **Structured Logging**: JSON format with consistent fields
- **Log Levels**: DEBUG, INFO, WARN, ERROR, FATAL
- **Correlation IDs**: Request tracing across services
- **Security Logging**: Authentication and authorization events

### Metrics Collection
- **Application Metrics**: Response times, error rates
- **System Metrics**: CPU, memory, disk usage
- **Business Metrics**: User engagement, prediction accuracy
- **Database Metrics**: Query performance, connection counts

### Health Checks
- **Service Health**: Individual service status endpoints
- **Database Health**: Connection and query validation
- **External Dependencies**: Third-party service availability
- **ML Model Health**: Model accuracy and performance metrics

## 🔧 Configuration Management

### Environment-based Configuration
- **Development**: Local development settings
- **Testing**: Test environment configuration
- **Staging**: Pre-production environment
- **Production**: Production-optimized settings

### Configuration Sources
- **Environment Variables**: Sensitive configuration
- **Configuration Files**: Non-sensitive settings
- **Database Configuration**: Dynamic configuration
- **Feature Flags**: Runtime feature toggles

## 📚 Additional Resources

- **[Database Schema](Database-Schema)** - Detailed database design
- **[API Documentation](API-Documentation)** - Complete API reference
- **[Security Guide](Security-Guide)** - Security implementation details
- **[Deployment Guide](Deployment)** - Production deployment instructions
- **[Performance Tuning](Performance-Tuning)** - Optimization guidelines