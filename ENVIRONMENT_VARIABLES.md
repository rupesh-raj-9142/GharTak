# 🔐 Environment Variables for Production Deployment

## 🖥️ Backend (Render) Environment Variables

### Required Variables
```env
NODE_ENV=production
PORT=10000
MONGO_URI=mongodb+srv://your-username:your-password@cluster.mongodb.net/ghartak?retryWrites=true&w=majority
JWT_SECRET=your-super-secret-jwt-key-min-32-characters-long
FRONTEND_URL=https://your-app-name.vercel.app
```

### Optional Variables
```env
GEMINI_API_KEY=your-gemini-api-key-here
TWILIO_ACCOUNT_SID=your-twilio-account-sid
TWILIO_AUTH_TOKEN=your-twilio-auth-token
TWILIO_PHONE_NUMBER=+1234567890
EMAIL_HOST=smtp.gmail.com
EMAIL_PORT=587
EMAIL_USER=your-email@gmail.com
EMAIL_PASS=your-app-password
```

## 🌐 Frontend (Vercel) Environment Variables

### Required Variables
```env
VITE_API_URL=https://your-backend-name.onrender.com/api
```

### Optional Variables
```env
VITE_APP_NAME=GharTak
VITE_APP_DESCRIPTION=Local Shopping Platform
VITE_PWA_NAME=GharTak
VITE_PWA_SHORT_NAME=GharTak
```

## 📋 Setup Instructions

### Step 1: Backend (Render)
1. Go to Render Dashboard → Your Service → Environment
2. Add all required backend variables
3. Add optional variables if using those features
4. Click "Save Changes"
5. Redeploy to apply environment variables

### Step 2: Frontend (Vercel)
1. Go to Vercel Dashboard → Your Project → Settings → Environment Variables
2. Add `VITE_API_URL` with your Render backend URL
3. Add optional variables if needed
4. Redeploy to apply changes

### Step 3: MongoDB Atlas Setup
1. Go to MongoDB Atlas → Database → Connect
2. Choose "Connect your application"
3. Copy the connection string
4. Replace `<password>` with your database user password
5. Add the complete connection string to Render environment variables

## 🔗 URL Examples

### Development URLs
```
Frontend: http://localhost:5173
Backend: http://localhost:5000/api
```

### Production URLs
```
Frontend: https://ghartak.vercel.app
Backend: https://ghartak-backend.onrender.com/api
```

## ⚠️ Important Notes

### Security
- Never commit `.env` files to version control
- Use strong, unique JWT secrets (minimum 32 characters)
- Use MongoDB Atlas with IP whitelist enabled
- Rotate API keys regularly

### CORS Configuration
- Update `FRONTEND_URL` to match your Vercel deployment URL
- The backend CORS is configured to use this environment variable
- Multiple origins are supported for development and production

### Database Connection
- Use `mongodb+srv://` for Atlas connections
- Include `retryWrites=true&w=majority` for production
- Ensure database user has read/write permissions

## 🧪 Testing Environment Variables

### Test Backend Connection
```bash
# Test with curl
curl https://your-backend.onrender.com/api/health

# Test in browser
# Visit: https://your-backend.onrender.com/api/shops
```

### Test Frontend Connection
```bash
# Check network tab in browser
# Look for API calls to your backend URL
# Verify no CORS errors
```

## 🚨 Troubleshooting

### Common Issues
1. **CORS Errors**: Check `FRONTEND_URL` matches exactly
2. **Database Connection**: Verify MongoDB Atlas IP whitelist
3. **API Calls**: Ensure `VITE_API_URL` is correct
4. **Environment Variables**: Check for typos and missing values

### Debug Steps
1. Check Render logs for backend errors
2. Check Vercel function logs for frontend errors
3. Test environment variables locally first
4. Use curl to test API endpoints directly

---

## ✅ Deployment Checklist

- [ ] Backend environment variables configured in Render
- [ ] Frontend environment variables configured in Vercel
- [ ] MongoDB Atlas connection string updated
- [ ] CORS origins updated to production URL
- [ ] API endpoints tested in production
- [ ] Frontend-backend communication verified
- [ ] Error monitoring set up
- [ ] SSL certificates verified

**Ready for Production Deployment! 🚀**
