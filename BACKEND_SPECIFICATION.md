# FlexiSub Backend Specification - Spring Boot

**Project Name:** FlexiSub - Flexible Subscription Management Platform  
**Frontend Framework:** React + Vite + Tailwind CSS  
**Backend Framework:** Spring Boot  
**Database:** PostgreSQL (Recommended)  
**Date:** February 3, 2026

---

## 1. PROJECT OVERVIEW

**Purpose:** A flexible subscription management platform that allows users to:
- Choose from predefined subscription plans
- Configure billing frequency (1, 2, 3, 6, 9, or 12 months)
- Select pricing transparency model (transparent or transitional)
- Manage their subscriptions with complete pricing transparency
- Process payments securely
- Access their transaction history and invoices

**Key Differentiator:** Complete pricing transparency with no hidden fees. Users get a 10% discount for choosing the transparent pricing model.

---

## 2. DATABASE SCHEMA

### Core Tables

#### Users Table
```sql
CREATE TABLE users (
  id UUID PRIMARY KEY,
  email VARCHAR(255) UNIQUE NOT NULL,
  password_hash VARCHAR(255) NOT NULL,
  first_name VARCHAR(100),
  last_name VARCHAR(100),
  phone VARCHAR(20),
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  is_active BOOLEAN DEFAULT TRUE,
  last_login TIMESTAMP
);
```

#### Subscription Plans Table
```sql
CREATE TABLE plans (
  id UUID PRIMARY KEY,
  name VARCHAR(100) NOT NULL,
  description TEXT,
  price DECIMAL(10, 2) NOT NULL,
  billing_cycle_days INT DEFAULT 30,
  features JSONB,
  is_best_value BOOLEAN DEFAULT FALSE,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  is_active BOOLEAN DEFAULT TRUE
);
```

**Sample Plans Data:**
- Weekly: $9.99/cycle, features: [basic features]
- Twice Weekly: $19.99/cycle, features: [more features], is_best_value: TRUE
- Monthly: $49.99/cycle, features: [premium features]
- Twice Monthly: $79.99/cycle, features: [maximum features]

#### Subscriptions Table
```sql
CREATE TABLE subscriptions (
  id UUID PRIMARY KEY,
  user_id UUID NOT NULL REFERENCES users(id),
  plan_id UUID NOT NULL REFERENCES plans(id),
  duration_months INT NOT NULL,
  transparency_model VARCHAR(20) NOT NULL, -- 'transparent' or 'transitional'
  status VARCHAR(20) DEFAULT 'active', -- active, paused, cancelled, expired
  start_date DATE NOT NULL,
  end_date DATE NOT NULL,
  total_amount DECIMAL(10, 2) NOT NULL,
  discount_applied DECIMAL(10, 2) DEFAULT 0,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  cancelled_at TIMESTAMP,
  cancellation_reason TEXT,
  FOREIGN KEY (user_id) REFERENCES users(id),
  FOREIGN KEY (plan_id) REFERENCES plans(id)
);
```

#### Orders/Transactions Table
```sql
CREATE TABLE orders (
  id UUID PRIMARY KEY,
  subscription_id UUID NOT NULL REFERENCES subscriptions(id),
  user_id UUID NOT NULL REFERENCES users(id),
  order_number VARCHAR(50) UNIQUE NOT NULL,
  status VARCHAR(20) DEFAULT 'pending', -- pending, completed, failed, refunded
  amount DECIMAL(10, 2) NOT NULL,
  tax_amount DECIMAL(10, 2) DEFAULT 0,
  total_amount DECIMAL(10, 2) NOT NULL,
  payment_method VARCHAR(50), -- card, paypal, google_pay, apple_pay
  transaction_id VARCHAR(255),
  payment_status VARCHAR(20), -- processing, success, failed
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  completed_at TIMESTAMP,
  FOREIGN KEY (user_id) REFERENCES users(id),
  FOREIGN KEY (subscription_id) REFERENCES subscriptions(id)
);
```

#### Invoices Table
```sql
CREATE TABLE invoices (
  id UUID PRIMARY KEY,
  subscription_id UUID NOT NULL REFERENCES subscriptions(id),
  order_id UUID REFERENCES orders(id),
  invoice_number VARCHAR(50) UNIQUE NOT NULL,
  user_id UUID NOT NULL REFERENCES users(id),
  amount DECIMAL(10, 2) NOT NULL,
  status VARCHAR(20) DEFAULT 'sent', -- sent, paid, overdue, cancelled
  issued_date DATE NOT NULL,
  due_date DATE NOT NULL,
  paid_date DATE,
  pdf_url VARCHAR(500),
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (user_id) REFERENCES users(id),
  FOREIGN KEY (subscription_id) REFERENCES subscriptions(id)
);
```

#### Payment Methods Table
```sql
CREATE TABLE payment_methods (
  id UUID PRIMARY KEY,
  user_id UUID NOT NULL REFERENCES users(id),
  payment_type VARCHAR(50), -- card, paypal, etc
  is_default BOOLEAN DEFAULT FALSE,
  last_four VARCHAR(4),
  expiry_month INT,
  expiry_year INT,
  stripe_payment_method_id VARCHAR(255),
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (user_id) REFERENCES users(id)
);
```

---

## 3. PRICING CALCULATION LOGIC

### Transparent Pricing Model
- All costs shown upfront
- No hidden fees
- **Discount:** 10% off total amount
- Formula: `(plan_price × duration_months) × 0.90`

### Transitional Pricing Model
- Introductory rates that increase gradually
- Perfect for testing services
- Formula: 
  - Month 1-2: Base price × 0.85
  - Month 3-6: Base price × 0.92
  - Month 7+: Base price × 1.0

### Example Calculation
**Plan:** Twice Weekly ($19.99/cycle)  
**Duration:** 6 months  
**Transparent Model:** ($19.99 × 6) × 0.90 = $107.94  
**Transitional Model:** (19.99×0.85×2) + (19.99×0.92×4) = $107.96

---

## 4. API ENDPOINTS REQUIRED

### Authentication Endpoints
```
POST   /api/auth/register           - User registration
POST   /api/auth/login              - User login (returns JWT)
POST   /api/auth/refresh            - Refresh access token
POST   /api/auth/logout             - User logout
POST   /api/auth/forgot-password    - Request password reset
POST   /api/auth/reset-password     - Reset password with token
GET    /api/auth/verify-email       - Email verification
```

### Plans Endpoints
```
GET    /api/plans                   - Get all active plans
GET    /api/plans/{id}              - Get plan details
GET    /api/plans/{id}/features     - Get plan features
```

### Subscription Endpoints
```
POST   /api/subscriptions           - Create new subscription
GET    /api/subscriptions/{id}      - Get subscription details
GET    /api/subscriptions           - List user subscriptions
PUT    /api/subscriptions/{id}      - Update subscription
DELETE /api/subscriptions/{id}      - Cancel subscription
POST   /api/subscriptions/{id}/pause - Pause subscription
POST   /api/subscriptions/{id}/resume - Resume subscription
```

### Pricing Endpoints
```
POST   /api/pricing/calculate       - Calculate price based on config
GET    /api/pricing/breakdown/{subscriptionId} - Get price breakdown
```

### Orders/Payment Endpoints
```
POST   /api/orders                  - Create order
GET    /api/orders/{id}             - Get order details
GET    /api/orders                  - List user orders
POST   /api/orders/{id}/payment     - Process payment
GET    /api/orders/{id}/status      - Get payment status
```

### Invoices Endpoints
```
GET    /api/invoices                - List user invoices
GET    /api/invoices/{id}           - Get invoice details
GET    /api/invoices/{id}/download  - Download invoice PDF
POST   /api/invoices/{id}/resend    - Resend invoice email
```

### Payment Methods Endpoints
```
GET    /api/payment-methods         - List user payment methods
POST   /api/payment-methods         - Add payment method
PUT    /api/payment-methods/{id}    - Update payment method
DELETE /api/payment-methods/{id}    - Delete payment method
PUT    /api/payment-methods/{id}/default - Set as default
```

### User Profile Endpoints
```
GET    /api/users/profile           - Get user profile
PUT    /api/users/profile           - Update user profile
GET    /api/users/preferences       - Get user preferences
PUT    /api/users/preferences       - Update preferences
```

### Admin Endpoints (Optional)
```
GET    /api/admin/users             - List all users
GET    /api/admin/subscriptions     - List all subscriptions
GET    /api/admin/orders            - List all orders
GET    /api/admin/analytics         - Get analytics data
POST   /api/admin/plans             - Create/manage plans
```

---

## 5. REQUEST/RESPONSE EXAMPLES

### Create Subscription Request
```json
{
  "planId": "uuid-123",
  "durationMonths": 6,
  "transparencyModel": "transparent",
  "paymentMethodId": "uuid-pm-456"
}
```

### Calculate Price Response
```json
{
  "planName": "Twice Weekly",
  "planPrice": 19.99,
  "durationMonths": 6,
  "transparencyModel": "transparent",
  "baseTotal": 119.94,
  "discount": 11.99,
  "discountPercentage": 10,
  "finalTotal": 107.95,
  "breakdown": {
    "planCost": 119.94,
    "discountApplied": 11.99,
    "taxEstimate": 0,
    "total": 107.95
  }
}
```

### Subscription Response
```json
{
  "id": "sub-123",
  "userId": "user-456",
  "planId": "plan-789",
  "planName": "Twice Weekly",
  "status": "active",
  "durationMonths": 6,
  "transparencyModel": "transparent",
  "startDate": "2026-02-03",
  "endDate": "2026-08-03",
  "totalAmount": 107.95,
  "discountApplied": 11.99,
  "renewalDate": "2026-08-03",
  "nextBillingDate": "2026-08-03",
  "createdAt": "2026-02-03T10:30:00Z",
  "features": ["Everything in Weekly plan", "Twice weekly updates", ...]
}
```

---

## 6. AUTHENTICATION & SECURITY

### JWT Token Structure
```
Header: {
  "alg": "HS256",
  "typ": "JWT"
}

Payload: {
  "sub": "user-id",
  "email": "user@example.com",
  "roles": ["USER"],
  "iat": 1675000000,
  "exp": 1675003600
}
```

### Token Configuration
- **Access Token Expiry:** 1 hour
- **Refresh Token Expiry:** 7 days
- **Secret Key:** Use environment variable `JWT_SECRET`

### Required Security Headers
```
- Authorization: Bearer {token}
- Content-Type: application/json
- CORS: Allow frontend URL (http://localhost:5173 for dev)
```

### Password Requirements
- Minimum 8 characters
- At least 1 uppercase letter
- At least 1 lowercase letter
- At least 1 number
- At least 1 special character

---

## 7. PAYMENT INTEGRATION

### Stripe Integration
```
API Keys (Environment Variables):
- STRIPE_PUBLIC_KEY
- STRIPE_SECRET_KEY
- STRIPE_WEBHOOK_SECRET

Endpoints:
- POST /api/payments/create-intent     (Create payment intent)
- POST /api/payments/confirm           (Confirm payment)
- POST /api/payments/webhook           (Webhook for Stripe events)
```

### PayPal Integration (Optional)
```
API Keys (Environment Variables):
- PAYPAL_CLIENT_ID
- PAYPAL_CLIENT_SECRET

Endpoints:
- POST /api/payments/paypal/create
- POST /api/payments/paypal/approve
- POST /api/payments/paypal/execute
```

---

## 8. EMAIL NOTIFICATIONS

### Email Templates Required
1. **Welcome Email** - New user registration
2. **Order Confirmation** - Subscription purchased
3. **Invoice Email** - Invoice attached (PDF)
4. **Renewal Reminder** - 7 days before renewal
5. **Payment Failed** - Payment failure notification
6. **Subscription Cancelled** - Cancellation confirmation
7. **Password Reset** - Password reset link

### Email Configuration
```
SMTP Server: (Configure based on provider)
SMTP Port: 587
SMTP Username: (Environment variable)
SMTP Password: (Environment variable)
From Email: support@flexisub.com
```

---

## 9. ENVIRONMENT VARIABLES TEMPLATE

```env
# Server Configuration
SERVER_PORT=8080
SERVER_SERVLET_CONTEXT_PATH=/api
SPRING_APPLICATION_NAME=flexisub-backend

# Database
SPRING_DATASOURCE_URL=jdbc:postgresql://localhost:5432/flexisub
SPRING_DATASOURCE_USERNAME=postgres
SPRING_DATASOURCE_PASSWORD=your_password
SPRING_JPA_HIBERNATE_DDL_AUTO=validate
SPRING_JPA_SHOW_SQL=false

# JWT
JWT_SECRET=your_secret_key_min_32_characters_long
JWT_EXPIRATION=3600000
JWT_REFRESH_EXPIRATION=604800000

# CORS
CORS_ALLOWED_ORIGINS=http://localhost:5173,http://localhost:3000

# Stripe Payment
STRIPE_PUBLIC_KEY=pk_test_...
STRIPE_SECRET_KEY=sk_test_...
STRIPE_WEBHOOK_SECRET=whsec_...

# PayPal (Optional)
PAYPAL_CLIENT_ID=...
PAYPAL_CLIENT_SECRET=...

# Email
MAIL_HOST=smtp.gmail.com
MAIL_PORT=587
MAIL_USERNAME=your_email@gmail.com
MAIL_PASSWORD=your_app_password
MAIL_FROM=support@flexisub.com

# Logging
LOGGING_LEVEL_ROOT=INFO
LOGGING_LEVEL_COM_FLEXISUB=DEBUG
```

---

## 10. FRONTEND-BACKEND INTEGRATION DETAILS

### API Base URL
```javascript
// Frontend will call:
const API_BASE = 'http://localhost:8080/api'
```

### Current Frontend State (from React Context)

**SubscriptionContext State:**
```javascript
{
  selection: {
    planId: "uuid",
    months: 6,
    transparency: "transparent"
  },
  config: {
    plan: { id, name, price, features, description, bestValue },
    months: 6,
    transparency: "transparent",
    totalCost: 107.95
  }
}
```

### Frontend Request Flow
1. User selects plan → `POST /api/subscriptions`
2. System returns `subscriptionId` and `orderId`
3. Frontend redirects to checkout with order details
4. User completes payment → `POST /api/orders/{orderId}/payment`
5. Payment confirmed → Subscription activated
6. Frontend receives success response and displays confirmation

---

## 11. DEPLOYMENT REQUIREMENTS

### Build & Runtime
```bash
# Maven
mvn clean package
java -jar target/flexisub-backend.jar

# Docker
docker build -t flexisub-backend .
docker run -p 8080:8080 --env-file .env flexisub-backend
```

### Docker Compose (with PostgreSQL)
```yaml
version: '3.8'
services:
  postgres:
    image: postgres:15
    environment:
      POSTGRES_DB: flexisub
      POSTGRES_PASSWORD: password
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data

  backend:
    build: .
    ports:
      - "8080:8080"
    environment:
      SPRING_DATASOURCE_URL: jdbc:postgresql://postgres:5432/flexisub
      SPRING_DATASOURCE_PASSWORD: password
    depends_on:
      - postgres

volumes:
  postgres_data:
```

---

## 12. IMPORTANT NOTES FOR BACKEND TEAM

✅ **Must Implement:**
- JWT authentication with refresh token mechanism
- Subscription lifecycle management (active, paused, cancelled)
- Accurate pricing calculation for both models
- Transaction logging for all order operations
- Email notifications on key events
- Proper error handling with meaningful HTTP status codes
- Request validation and sanitization

⚠️ **Important Considerations:**
- Use database transactions for subscription creation + payment
- Implement idempotency for payment endpoints (prevent duplicate charges)
- Schedule job for subscription renewal (use Spring Scheduler)
- Implement rate limiting on auth endpoints
- Validate discount eligibility before applying 10% transparent discount
- Store sensitive data encrypted (passwords, payment tokens)
- Implement audit logging for all changes

🔒 **Security Requirements:**
- Enable HTTPS in production
- Implement CSRF protection
- Use prepared statements to prevent SQL injection
- Validate all inputs server-side
- Implement request size limits
- Use appropriate HTTP status codes
- Never log sensitive information (passwords, tokens)

📊 **Monitoring:**
- Log all API requests with timestamps
- Track payment success/failure rates
- Monitor database query performance
- Set up alerts for failed payments
- Track subscription churn rate

---

## 13. TESTING CHECKLIST

- [ ] User registration and login
- [ ] JWT token generation and refresh
- [ ] Pricing calculation (transparent model)
- [ ] Pricing calculation (transitional model)
- [ ] Subscription creation
- [ ] Order creation and payment processing
- [ ] Invoice generation
- [ ] Email notifications
- [ ] Subscription cancellation
- [ ] Payment method management
- [ ] Error handling for all endpoints
- [ ] Authentication and authorization
- [ ] CORS handling
- [ ] Database transactions and rollback
- [ ] Rate limiting

---

## 14. GIT REPOSITORY STRUCTURE

```
flexisub-backend/
├── src/
│   ├── main/
│   │   ├── java/com/flexisub/
│   │   │   ├── config/          (JWT, Stripe, Email config)
│   │   │   ├── controller/      (REST endpoints)
│   │   │   ├── service/         (Business logic)
│   │   │   ├── repository/      (Database access)
│   │   │   ├── entity/          (JPA entities)
│   │   │   ├── dto/             (Request/Response DTOs)
│   │   │   ├── security/        (JWT, Auth)
│   │   │   ├── exception/       (Custom exceptions)
│   │   │   ├── util/            (Utility classes)
│   │   │   └── FlexisubApplication.java
│   │   └── resources/
│   │       ├── application.properties
│   │       ├── application-dev.properties
│   │       ├── application-prod.properties
│   │       └── db/migration/    (Flyway scripts)
│   └── test/
├── pom.xml
├── Dockerfile
├── docker-compose.yml
└── README.md
```

---

## 15. CONTACT & SUPPORT

**Frontend Developer:** (Your Name)  
**Backend Requirements:** See above specifications  
**Database:** PostgreSQL 14+  
**Java Version:** 17 or higher  
**Spring Boot Version:** 3.0 or higher

For questions about frontend behavior, refer to:
- Frontend repository: `/src/components/` and `/src/pages/`
- Context structure: `/src/context/SubscriptionContext.jsx`
- Current theme system: `/src/context/ThemeContext.jsx`

---

**Document Version:** 1.0  
**Last Updated:** February 3, 2026  
**Status:** Ready for Backend Development
