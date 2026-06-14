# 🔧 SWAGGER API SETUP GUIDE

## Installation & Setup

### 1. Install Dependencies

The Swagger dependencies have been added to your project:

```bash
npm install swagger-ui-express swagger-jsdoc
```

**Packages Installed:**
- `swagger-ui-express` - Express middleware for serving Swagger UI
- `swagger-jsdoc` - JSDoc to Swagger/OpenAPI converter

### 2. Configuration Files

The following files have been created/updated:

#### **config/swagger.js** (New)
- OpenAPI 3.0 specification
- Defines base paths, schemas, and security schemes
- References all route files for JSDoc parsing

#### **routes/auth.js** (Updated)
- Added Swagger documentation for admin login endpoint

#### **routes/mpesaRoutes.js** (Updated)
- Added documentation for payment endpoints

#### **routes/admin.js** (Rewritten)
- Comprehensive Swagger documentation for all admin endpoints
- User management, transactions, network, and support endpoints

#### **routes/getMac.js** (Updated)
- Added documentation for device info endpoint

#### **index.js** (Updated)
- Integrated Swagger UI middleware
- Available at `/api/docs`

### 3. Environment Setup

Ensure your `.env` file contains:

```env
PORT=5000
NODE_ENV=development
JWT_SECRET=your_secret_key
FRONTEND_ORIGIN=http://localhost:3000
```

---

## 🚀 Running the Project

### Start the Backend

```bash
npm install
node index.js
```

You should see:
```
✅ Server running on port 5000
✅ CORS allowed origin: http://localhost:3000
✅ Environment: development
```

### Access Swagger Documentation

Open your browser and navigate to:
```
http://localhost:5000/api/docs
```

---

## 📖 Using Swagger UI

### Features

1. **Browse Endpoints**
   - All endpoints organized by tags (Authentication, Payments, Admin, etc.)
   - Click to expand endpoint details

2. **Try It Out**
   - Click "Try it out" button on any endpoint
   - Fill in required parameters
   - Click "Execute" to make real API calls

3. **Authentication**
   - Click the lock icon to authorize with your JWT token
   - Token persists for the session

4. **Schema Definitions**
   - Scroll down to view reusable schema definitions
   - See request/response structure

---

## 🔐 Testing Protected Endpoints

### Step 1: Get JWT Token

1. Navigate to `/api/docs`
2. Expand **Authentication** section
3. Find **POST** `/auth/admin/login`
4. Click **"Try it out"**
5. Enter credentials:
   ```json
   {
     "email": "admin@example.com",
     "password": "password123"
   }
   ```
6. Click **"Execute"**
7. Copy the `token` from response

### Step 2: Authorize Swagger UI

1. Click the **Authorize** button at the top
2. Paste your JWT token in the format: `Bearer YOUR_TOKEN_HERE`
3. Click **"Authorize"** then **"Close"**

### Step 3: Test Protected Endpoints

Now you can test any protected endpoint:

- **GET** `/api/admin/summary` - Dashboard stats
- **GET** `/api/users` - List users
- **GET** `/api/transactions` - List transactions
- **POST** `/api/network/disconnect-all` - Disconnect all users

---

## 🔄 Updating API Documentation

### Adding New Endpoints

1. **Add JSDoc comments** to your route handler:

```javascript
/**
 * @swagger
 * /api/new-endpoint:
 *   get:
 *     summary: Endpoint Summary
 *     description: Detailed description
 *     tags:
 *       - TagName
 *     parameters:
 *       - in: query
 *         name: paramName
 *         schema:
 *           type: string
 *     responses:
 *       200:
 *         description: Success response
 */
router.get("/new-endpoint", (req, res) => {
  // Implementation
});
```

2. **Ensure route file is referenced** in `config/swagger.js`:

```javascript
apis: [
  './routes/auth.js',
  './routes/mpesaRoutes.js',
  './routes/admin.js',
  './routes/getMac.js',
  './routes/your-new-route.js'  // Add here
]
```

3. **Restart the server** - changes apply automatically

### Modifying Schemas

Edit `config/swagger.js` to add/update response schemas:

```javascript
schemas: {
  YourSchema: {
    type: 'object',
    properties: {
      field1: { type: 'string' },
      field2: { type: 'number' }
    }
  }
}
```

---

## 📤 Exporting API Specification

### Get OpenAPI Spec JSON

```bash
curl http://localhost:5000/api/docs/swagger.json > api-spec.json
```

### Use with Other Tools

The OpenAPI spec can be imported into:
- **Postman** - Import and generate client SDKs
- **IntelliJ IDEA** - REST client support
- **VS Code** - REST Client extension
- **AWS API Gateway** - API deployment

---

## 🐳 Docker Deployment

### Docker Setup

The Swagger UI is automatically available in containerized deployments:

1. Build image:
```bash
docker build -t mpesa-wifi-billing .
```

2. Run container:
```bash
docker run -p 5000:5000 \
  -e PORT=5000 \
  -e JWT_SECRET=your_secret \
  mpesa-wifi-billing
```

3. Access docs:
```
http://localhost:5000/api/docs
```

### Production Deployment

Update `config/swagger.js` to point to production URL:

```javascript
servers: [
  {
    url: 'https://api.yourdomain.com',
    description: 'Production Server'
  }
]
```

---

## 🎯 Best Practices

### For API Consumers

1. ✅ Use Swagger UI to explore endpoints
2. ✅ Copy sample request/response from docs
3. ✅ Test with "Try it out" before coding
4. ✅ Check rate limits for each endpoint
5. ✅ Store JWT token securely

### For API Developers

1. ✅ Keep JSDoc comments updated with code changes
2. ✅ Use meaningful tags for endpoint grouping
3. ✅ Document all response codes (200, 400, 401, 500)
4. ✅ Include example values in parameters
5. ✅ Test endpoints in Swagger UI regularly

### Security Notes

1. 🔒 Never expose JWT_SECRET in documentation
2. 🔒 Use HTTPS in production
3. 🔒 Implement rate limiting (already done)
4. 🔒 Validate all input parameters
5. 🔒 Use Bearer token for authentication

---

## 🐛 Troubleshooting

### Swagger UI Not Loading

**Problem:** `/api/docs` returns 404
- **Solution:** Verify `swagger-ui-express` is installed: `npm install swagger-ui-express`
- Restart the server

### JSDoc Comments Not Appearing

**Problem:** New endpoint not showing in Swagger
- **Solution:** 
  - Check route file is referenced in `config/swagger.js`
  - Ensure JSDoc format is correct (starts with `/**` and ends with `*/`)
  - Restart the server

### Bearer Token Not Working

**Problem:** "401 Unauthorized" on protected endpoints
- **Solution:**
  - Verify token format: `Bearer YOUR_TOKEN`
  - Check token hasn't expired (1 hour validity)
  - Regenerate token from login endpoint

### CORS Error

**Problem:** Frontend can't call API endpoints
- **Solution:**
  - Check `FRONTEND_ORIGIN` in `.env`
  - Verify it matches your frontend URL
  - Restart server after changing `.env`

---

## 📚 Additional Resources

- [OpenAPI 3.0 Specification](https://spec.openapis.org/oas/v3.0.0)
- [Swagger UI Documentation](https://swagger.io/tools/swagger-ui/)
- [swagger-jsdoc GitHub](https://github.com/Surnet/swagger-jsdoc)
- [API Documentation Best Practices](https://swagger.io/blog/api-documentation/)

---

## 🎓 Next Steps

1. **Test all endpoints** in Swagger UI
2. **Generate API client** from OpenAPI spec
3. **Share Swagger URL** with frontend team
4. **Document authentication flow** for mobile app
5. **Set up monitoring** for API usage

---

**Setup Completed!** 🎉

Your API is now fully documented and ready for integration. Access Swagger UI at:
```
http://localhost:5000/api/docs
```

For questions or issues, refer to the main `API_DOCUMENTATION.md` file.
