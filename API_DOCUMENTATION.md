# 📚 API DOCUMENTATION GUIDE

## Overview

This M-Pesa WiFi Billing System includes **comprehensive API documentation** powered by **Swagger/OpenAPI 3.0**.

### 🚀 Access Documentation

**Local Development:**
```
http://localhost:5000/api/docs
```

**Production:**
```
https://yourdomain.com/api/docs
```

---

## 📋 API Endpoints Overview

### Authentication

#### Admin Login
- **POST** `/auth/admin/login`
- Authenticate admin and receive JWT token
- **Request Body:**
  ```json
  {
    "email": "admin@example.com",
    "password": "securePassword123"
  }
  ```
- **Response:**
  ```json
  {
    "success": true,
    "message": "Login successful",
    "token": "eyJhbGciOiJIUzI1NiIs..."
  }
  ```
- **Rate Limit:** 5 attempts per 15 minutes

---

### Payments

#### Initiate Payment (STK Push)
- **POST** `/api/payments/initiate`
- Send M-Pesa STK Push to user's phone
- **Request Body:**
  ```json
  {
    "phone": "254712345678",
    "amount": 100,
    "macAddress": "AA:BB:CC:DD:EE:FF",
    "package": "basic",
    "speed": "10mbps"
  }
  ```
- **Response:**
  ```json
  {
    "success": true,
    "data": {
      "transactionId": "TXN_1718373000000",
      "mpesaRef": "ws_CO_123456789",
      "status": "pending",
      "expiresAt": null
    },
    "message": "STK Push sent!"
  }
  ```
- **Rate Limit:** 3 requests per minute
- **Phone Format:** Accepts `+2547XXXXXXXX` or `2547XXXXXXXX`

#### Check Payment Status
- **GET** `/api/payments/status/{transactionId}`
- Poll payment status
- **Response:**
  ```json
  {
    "success": true,
    "data": {
      "status": "pending|completed|failed",
      "mpesaRef": "ws_CO_123456789",
      "expiresAt": null
    }
  }
  ```

---

### Admin Dashboard

#### Get Dashboard Summary *(Protected)*
- **GET** `/api/admin/summary`
- Get key metrics: total users, revenue, active sessions
- **Headers:** `Authorization: Bearer {JWT_TOKEN}`
- **Response:**
  ```json
  {
    "success": true,
    "data": {
      "totalUsers": 150,
      "totalRevenue": 15000,
      "activeSessions": 45,
      "pendingPayments": 12
    }
  }
  ```

#### Get All Payments *(Protected)*
- **GET** `/api/admin/payments`
- Retrieve all payment records
- **Headers:** `Authorization: Bearer {JWT_TOKEN}`
- **Response:**
  ```json
  {
    "success": true,
    "data": [
      {
        "phone": "254712345678",
        "amount": 100,
        "time_purchased": "2026-06-14T14:24:21Z",
        "status": "completed"
      }
    ]
  }
  ```

---

### Users Management *(Protected)*

#### List Users
- **GET** `/api/users?search=&status=all&page=1&limit=10`
- **Query Parameters:**
  - `search` (string): Search by phone number
  - `status` (all|active|blocked|inactive): Filter by status
  - `page` (number): Page number (default: 1)
  - `limit` (number): Results per page (default: 10)
- **Response:**
  ```json
  {
    "success": true,
    "data": {
      "users": [...],
      "total": 150,
      "page": 1,
      "totalPages": 15
    }
  }
  ```

#### Block User
- **POST** `/api/users/{id}/block`
- Block user from WiFi access

#### Unblock User
- **POST** `/api/users/{id}/unblock`
- Restore user access

#### Disconnect User
- **POST** `/api/users/{id}/disconnect`
- Immediately disconnect user via MikroTik

#### Delete User
- **DELETE** `/api/users/{id}`
- Remove user record

---

### Transactions *(Protected)*

#### List Transactions
- **GET** `/api/transactions?search=&status=all&page=1&limit=10&startDate=&endDate=`
- **Query Parameters:**
  - `search`: Search by phone, transaction ID, or M-Pesa reference
  - `status` (all|pending|completed|failed): Filter by status
  - `page`: Page number
  - `limit`: Results per page
  - `startDate`: Start date (YYYY-MM-DD)
  - `endDate`: End date (YYYY-MM-DD)
- **Response:**
  ```json
  {
    "success": true,
    "data": {
      "transactions": [
        {
          "id": "TXN_123",
          "phone": "254712345678",
          "amount": 100,
          "status": "completed",
          "timestamp": "2026-06-14T14:24:21Z",
          "mpesa_ref": "ws_CO_123456789"
        }
      ],
      "total": 500,
      "page": 1,
      "totalPages": 50
    }
  }
  ```

#### Get Transaction Receipt
- **GET** `/api/transactions/{transactionId}/receipt`
- Generate transaction receipt

#### Refund Transaction
- **POST** `/api/transactions/{transactionId}/refund`
- Initiate refund (M-Pesa integration required)

---

### Network Management *(Protected)*

#### Get Active Devices
- **GET** `/api/network/devices`
- List all connected devices from MikroTik
- **Response:**
  ```json
  {
    "success": true,
    "data": [
      {
        "macAddress": "AA:BB:CC:DD:EE:FF",
        "ipAddress": "192.168.1.100",
        "bandwidth": "5mbps"
      }
    ]
  }
  ```

#### Get Network Status
- **GET** `/api/network/status`
- Get router and network health metrics

#### Disconnect All Users
- **POST** `/api/network/disconnect-all`
- Emergency: Disconnect all connected users

---

### Support *(Protected)*

#### Submit Support Contact
- **POST** `/api/support/contact`
- Submit a support request
- **Request Body:**
  ```json
  {
    "name": "John Doe",
    "email": "john@example.com",
    "subject": "Payment Issue",
    "message": "Payment not processed"
  }
  ```

#### Get Support Requests *(Admin)*
- **GET** `/api/support/requests`
- Retrieve all support tickets

---

## 🔐 Authentication

All **admin endpoints** require JWT Bearer token in the `Authorization` header:

```bash
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
```

### Token Details
- **Valid for:** 1 hour
- **Type:** JWT (JSON Web Token)
- **Secret:** Stored in `JWT_SECRET` environment variable

### Example Request
```bash
curl -X GET http://localhost:5000/api/admin/summary \
  -H "Authorization: Bearer YOUR_JWT_TOKEN" \
  -H "Content-Type: application/json"
```

---

## 📊 Rate Limiting

Different endpoints have different rate limits to prevent abuse:

| Endpoint Type | Limit |
|---------------|-------|
| Authentication | 5 requests per 15 minutes |
| Payment | 3 requests per minute |
| General API | 100 requests per 15 minutes |

**Response on Rate Limit Exceeded:**
```json
{
  "error": "Too many requests, please try again later."
}
```
HTTP Status: `429 Too Many Requests`

---

## ✅ Common Response Format

All API responses follow this structure:

**Success Response (200):**
```json
{
  "success": true,
  "data": { /* endpoint-specific data */ },
  "message": "Operation successful"
}
```

**Error Response (4xx/5xx):**
```json
{
  "success": false,
  "error": "Description of error"
}
```

---

## 🔧 Environment Variables Required

```env
# Server
PORT=5000
NODE_ENV=development

# JWT Authentication
JWT_SECRET=your_secret_key_here

# M-Pesa Configuration
MPESA_CONSUMER_KEY=your_key
MPESA_CONSUMER_SECRET=your_secret
MPESA_PASSKEY=your_passkey
MPESA_SHORTCODE=your_shortcode

# Database
DATABASE_URL=mysql://user:password@localhost/dbname

# CORS
FRONTEND_ORIGIN=http://localhost:3000
```

---

## 🧪 Testing Endpoints

### Using cURL

**1. Admin Login:**
```bash
curl -X POST http://localhost:5000/auth/admin/login \
  -H "Content-Type: application/json" \
  -d '{"email":"admin@example.com","password":"password123"}'
```

**2. Get Dashboard Summary:**
```bash
curl -X GET http://localhost:5000/api/admin/summary \
  -H "Authorization: Bearer YOUR_TOKEN"
```

**3. Initiate Payment:**
```bash
curl -X POST http://localhost:5000/api/payments/initiate \
  -H "Content-Type: application/json" \
  -d '{
    "phone":"254712345678",
    "amount":100,
    "macAddress":"AA:BB:CC:DD:EE:FF"
  }'
```

### Using Swagger UI

1. Open `http://localhost:5000/api/docs`
2. Click on any endpoint to expand details
3. Click **"Try it out"** button
4. Fill in required parameters
5. Click **"Execute"** to test

---

## 📝 Error Codes

| Code | Meaning | Example |
|------|---------|---------|
| 200 | Success | Payment processed |
| 400 | Bad Request | Missing required field |
| 401 | Unauthorized | Invalid JWT token |
| 429 | Too Many Requests | Rate limit exceeded |
| 500 | Server Error | Database error |

---

## 🚀 Deployment Notes

### Docker Deployment
Swagger docs are automatically available at `/api/docs` in containerized environments.

### HTTPS/SSL
Ensure `HTTPS` is enabled in production. Update Swagger server URL in `config/swagger.js`:

```javascript
servers: [
  {
    url: 'https://api.yourdomain.com',
    description: 'Production Server'
  }
]
```

### CORS Configuration
Whitelist your frontend URL in `.env`:
```env
FRONTEND_ORIGIN=https://yourdomain.com
```

---

## 📞 Support

For API issues or integration help:
- **Email:** hr@stackverify.site
- **Documentation:** Check Swagger UI at `/api/docs`
- **Issues:** Submit via `/api/support/contact`

---

**Generated:** 2026-06-14  
**API Version:** 1.0.0  
**Schema:** OpenAPI 3.0
