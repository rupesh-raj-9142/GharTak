# 🚀 GharTak Deployment Guide

## 📋 Prerequisites

### Required Accounts
- **Vercel Account** (for frontend deployment)
- **Render Account** (for backend deployment)
- **MongoDB Atlas** (for production database)
- **GitHub/GitLab** (for source code hosting)

### Environment Variables Needed
- **Backend**: MONGO_URI, JWT_SECRET, NODE_ENV
- **Frontend**: VITE_API_URL

## 🌐 Frontend Deployment (Vercel)

### Step 1: Prepare Frontend
```bash
# Navigate to frontend directory
cd frontend

# Install dependencies
npm install

# Build for production
npm run build
```

### Step 2: Deploy to Vercel
```bash
# Install Vercel CLI
npm i -g vercel

# Login to Vercel
vercel login

# Deploy from frontend directory
cd frontend
vercel --prod
```

### Step 3: Configure Environment Variables
In Vercel Dashboard:
1. Go to Project Settings → Environment Variables
2. Add `VITE_API_URL` with your Render backend URL
3. Redeploy to apply changes

### Vercel Configuration
- **Build Command**: `npm run build`
- **Output Directory**: `dist`
- **Node Version**: `18.x`
- **Environment**: Production

## 🖥 Backend Deployment (Render)

### Step 1: Prepare Backend
```bash
# Navigate to backend directory
cd backend

# Install production dependencies
npm ci --only=production
```

### Step 2: Deploy to Render
1. Connect your GitHub repository to Render
2. Create new "Web Service"
3. Select repository: `ghartak`
4. Configure service settings:
   - **Build Command**: `npm install`
   - **Start Command**: `npm start`
   - **Runtime**: `Node 18.x`
   - **Root Directory**: `backend`

### Step 3: Configure Environment Variables
In Render Dashboard:
1. Go to Service → Environment
2. Add required variables:
   ```
   NODE_ENV=production
   MONGO_URI=mongodb+srv://your-atlas-connection-string
   JWT_SECRET=your-super-secret-jwt-key
   PORT=10000
   FRONTEND_URL=https://your-vercel-app.vercel.app
   ```
3. Add optional variables:
   ```
   GEMINI_API_KEY=your-gemini-key
   TWILIO_ACCOUNT_SID=your-twilio-sid
   TWILIO_AUTH_TOKEN=your-twilio-token
   ```

## 🗄️ Database Setup (MongoDB Atlas)

### Step 1: Create Atlas Cluster
1. Go to [MongoDB Atlas](https://cloud.mongodb.com)
2. Create new cluster (M0 Sandbox is free)
3. Choose cloud provider and region
4. Wait for cluster creation

### Step 2: Configure Database
1. Go to Database Access → Add New User
2. Create database user with strong password
3. Note username and password for .env

### Step 3: Network Access
1. Go to Network Access → Add IP Address
2. Choose "Allow Access from Anywhere" (0.0.0.0/0)
3. Or add your Vercel and Render IP ranges

### Step 4: Get Connection String
1. Go to Database → Connect
2. Choose "Connect your application"
3. Select "Node.js" driver
4. Copy connection string
5. Replace `<password>` with your database password

## 🔗 Connecting Services

### Update Frontend API URL
After backend deployment:
```bash
# Update frontend .env or Vercel environment
VITE_API_URL=https://your-backend-name.onrender.com/api
```

### Update Backend CORS
In backend code, update CORS origin:
```javascript
// In server.js
app.use(cors({
  origin: [
    'https://your-vercel-app.vercel.app',
    'http://localhost:5173'
  ],
  credentials: true
}));
```

## 📱 PWA Configuration

### Service Worker Registration
Ensure service worker is properly registered:
```javascript
// In main.jsx or App.jsx
if ('serviceWorker' in navigator) {
  window.addEventListener('load', () => {
    navigator.serviceWorker.register('/sw.js');
  });
}
```

### Manifest Configuration
Verify manifest.json has correct paths:
```json
{
  "start_url": "/",
  "scope": "/",
  "icons": [
    {
      "src": "/icons/icon-192x192.png",
      "sizes": "192x192"
    }
  ]
}
```

## 🔧 Production Optimizations

### Frontend Optimizations
- ✅ Code splitting implemented
- ✅ Lazy loading configured
- ✅ Bundle optimization enabled
- ✅ Source maps for production debugging
- ✅ Chunk size warnings configured

### Backend Optimizations
- ✅ Production build script added
- ✅ Environment-based configuration
- ✅ Error handling implemented
- ✅ Security headers configured

## 🚨 Troubleshooting

### Common Deployment Issues

#### CORS Errors
```bash
# Check if frontend URL is in CORS origins
# Verify environment variables are set correctly
# Test API endpoints directly
```

#### Database Connection Issues
```bash
# Verify MongoDB Atlas IP whitelist
# Check connection string format
# Ensure database user has correct permissions
# Test connection locally first
```

#### Build Failures
```bash
# Clear node_modules and reinstall
npm ci --only=production

# Check for missing dependencies
npm audit

# Verify build configuration
npm run build --verbose
```

#### Environment Variable Issues
```bash
# Verify variable names match exactly
# Check for typos in .env files
# Ensure no trailing spaces
# Test with hardcoded values first
```

## 📊 Deployment Checklist

### Pre-Deployment Checklist
- [ ] All environment variables documented
- [ ] Database connection tested
- [ ] Build process works locally
- [ ] API endpoints tested
- [ ] Error handling verified
- [ ] Security measures implemented
- [ ] Performance optimizations applied

### Post-Deployment Checklist
- [ ] Frontend loads correctly
- [ ] Backend API responds
- [ ] Database connection works
- [ ] User authentication functions
- [ ] File uploads work
- [ ] Real-time features operational
- [ ] PWA features available
- [ ] Error monitoring set up
- [ ] SSL certificates valid

## 🔄 CI/CD Pipeline (Optional)

### GitHub Actions Workflow
```yaml
# .github/workflows/deploy.yml
name: Deploy to Production

on:
  push:
    branches: [main]

jobs:
  deploy-frontend:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
        with:
          node-version: '18'
      - run: cd frontend && npm ci
      - uses: vercel/action@v1
        with:
          vercel-token: ${{ secrets.VERCEL_TOKEN }}
          vercel-org-id: ${{ secrets.VERCEL_ORG_ID }}
          vercel-project-id: ${{ secrets.VERCEL_PROJECT_ID }}

  deploy-backend:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
        with:
          node-version: '18'
      - run: cd backend && npm ci
      - uses: render/deploy-action@v1
        with:
          render-token: ${{ secrets.RENDER_TOKEN }}
          service-id: ${{ secrets.RENDER_SERVICE_ID }}
```

## 📞 Support Resources

### Vercel Documentation
- [Vercel Docs](https://vercel.com/docs)
- [Environment Variables](https://vercel.com/docs/concepts/projects/environment-variables)
- [Deployments](https://vercel.com/docs/platform/deployments)

### Render Documentation
- [Render Docs](https://render.com/docs)
- [Web Services](https://render.com/docs/web-services)
- [Environment Variables](https://render.com/docs/web-services#environment-variables)

### MongoDB Atlas Documentation
- [Atlas Docs](https://docs.mongodb.com/manual/introduction/)
- [Connection Guide](https://docs.mongodb.com/manual/reference/connection-string/)
- [Security Best Practices](https://docs.mongodb.com/manual/administration/security-checklist/)

## 🎯 Success Metrics

### Performance Targets
- **First Contentful Paint**: < 1.5s
- **Largest Contentful Paint**: < 2.5s
- **Time to Interactive**: < 3.0s
- **Bundle Size**: < 1MB (gzipped)

### Reliability Targets
- **Uptime**: > 99.9%
- **Error Rate**: < 1%
- **Response Time**: < 200ms (API)
- **Database Uptime**: > 99.9%

---

## 🚀 Ready for Production!

The GharTak platform is now fully configured for production deployment on Vercel (frontend) and Render (backend).

**Next Steps**:
1. Set up MongoDB Atlas database
2. Deploy backend to Render
3. Deploy frontend to Vercel
4. Configure environment variables
5. Test full application in production

**Deployment Status**: ✅ PRODUCTION READY
