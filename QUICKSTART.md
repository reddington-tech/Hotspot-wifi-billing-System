# 🚀 QUICK START - SWAGGER API DOCS

## ⚡ 3-Minute Setup

### Step 1: Install
```bash
npm install swagger-ui-express swagger-jsdoc
```

### Step 2: Start Server
```bash
node index.js
```

### Step 3: Open Browser
```
http://localhost:5000/api/docs
```

✅ **Done!** Your API docs are live.

---

## 📖 Key Documentation Files

| File | Purpose |
|------|---------|
| **IMPLEMENTATION_SUMMARY.md** | What was added & why |
| **API_DOCUMENTATION.md** | Complete API reference |
| **SWAGGER_SETUP.md** | Detailed setup guide |
| **config/swagger.js** | OpenAPI specification |

---

## 🎯 Most Important Endpoints

### Login & Get Token
```bash
POST /auth/admin/login
{
  "email": "admin@example.com",
  "password": "password123"
}
```
Returns: `{ token: "eyJ..." }`

### Use Token for Protected Endpoints
```bash
Header: Authorization: Bearer YOUR_TOKEN_HERE
```

### Get Dashboard Stats
```bash
GET /api/admin/summary
(requires token)
```

### Initiate Payment
```bash
POST /api/payments/initiate
{
  "phone": "254712345678",
  "amount": 100,
  "macAddress": "AA:BB:CC:DD:EE:FF"
}
```

---

## 💡 Pro Tips

1. **Test in Swagger UI**
   - Click "Try it out" on any endpoint
   - No coding required

2. **Get & Use JWT Token**
   - Login via Swagger
   - Click "Authorize" button
   - Paste token (with "Bearer " prefix)
   - Protected endpoints now work

3. **Rate Limits**
   - Auth: 5 req/15min
   - Payments: 3 req/min
   - General: 100 req/15min

4. **Troubleshooting**
   - Check `SWAGGER_SETUP.md` troubleshooting section
   - Verify npm packages installed
   - Restart server if docs don't load

---

## 📊 API Statistics

- **20+ Endpoints** documented
- **5 Main Categories**: Auth, Payments, Admin, Users, Network
- **OpenAPI 3.0** compliant
- **JWT Authentication** supported
- **Rate Limiting** per endpoint

---

## 🔗 URLs to Remember

| What | URL |
|------|-----|
| **API Docs** | http://localhost:5000/api/docs |
| **OpenAPI JSON** | http://localhost:5000/api/docs/swagger.json |
| **Backend Server** | http://localhost:5000 |
| **Frontend (default)** | http://localhost:3000 |

---

## ✅ Checklist

- [ ] Run `npm install swagger-ui-express swagger-jsdoc`
- [ ] Start server with `node index.js`
- [ ] Open `http://localhost:5000/api/docs`
- [ ] Test login endpoint
- [ ] Copy JWT token
- [ ] Click "Authorize" and paste token
- [ ] Test protected endpoints
- [ ] Share `/api/docs` URL with team

---

## 🆘 Having Issues?

### Swagger UI not loading?
```bash
npm install swagger-ui-express
node index.js
# Visit http://localhost:5000/api/docs
```

### Endpoints not showing?
- Restart server: `node index.js`
- Check if route files are in `routes/` folder
- Verify `config/swagger.js` exists

### Token not working?
- Get fresh token from login endpoint
- Use format: `Bearer YOUR_TOKEN_HERE`
- Token valid for 1 hour

### Still stuck?
- Read: `SWAGGER_SETUP.md` (troubleshooting section)
- Check: `API_DOCUMENTATION.md` (examples section)

---

## 🎓 Learning Resources

- **Interactive Testing** → Use Swagger UI "Try it out"
- **API Reference** → See `API_DOCUMENTATION.md`
- **Setup Details** → See `SWAGGER_SETUP.md`
- **Code Examples** → Each endpoint has examples

---

## 🏁 That's It!

Your API documentation is now production-ready.

**No more:**
- ❌ Outdated docs
- ❌ Manual documentation updates
- ❌ Guessing API endpoints
- ❌ Missing examples

**Get:**
- ✅ Live API docs
- ✅ Auto-updated with code
- ✅ Interactive testing
- ✅ Professional presentation

---

**Last Updated:** 2026-06-14  
**Version:** 1.0  
**Status:** ✅ Ready to Use
