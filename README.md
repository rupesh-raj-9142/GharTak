# 🛍️ GharTak - Local Shopping Platform

A complete e-commerce platform connecting local shops with customers for fast delivery and fresh products.

## 🚀 Features

### For Customers
- **Shop Discovery**: Browse local shops by category, location, and search
- **Product Catalog**: Detailed product information with real-time stock
- **Smart Cart**: Single-shop cart with quantity management
- **Order Tracking**: Real-time order status with visual progress
- **Secure Checkout**: Multiple payment options with delivery address
- **Order History**: Complete order management and reorder functionality
- **PWA Support**: Install as native app on mobile devices

### For Vendors
- **Shop Registration**: Easy onboarding with geolocation
- **Product Management**: Complete CRUD operations for products
- **Order Management**: Accept, prepare, and deliver orders
- **AI Business Advisor**: Smart insights powered by Gemini AI
- **Analytics Dashboard**: Sales metrics and performance tracking
- **Image Uploads**: Real shop and product photos

### For Admin
- **User Management**: Customer and vendor account management
- **Shop Verification**: Approve and manage shop listings
- **Order Oversight**: Monitor all platform orders
- **Analytics**: Platform-wide business intelligence

## 🛠️ Tech Stack

### Frontend
- **React 19.2.4** - Modern React with hooks
- **React Router 7.13.1** - Client-side routing
- **TailwindCSS 4.2.1** - Utility-first CSS framework
- **Axios 1.13.6** - HTTP client for API calls
- **React Helmet Async** - SEO meta tag management
- **Context API** - State management for cart, auth, toasts

### Backend
- **Node.js** - JavaScript runtime
- **Express.js** - Web framework
- **MongoDB** - NoSQL database with Mongoose ODM
- **Multer** - File upload middleware
- **JWT** - Authentication tokens
- **Socket.io** - Real-time order updates
- **Gemini AI** - Business intelligence insights

### DevOps & Tools
- **Vite 8.0.0** - Build tool and dev server
- **ESLint** - Code linting and formatting
- **PWA** - Progressive Web App features
- **Git** - Version control

## 📋 Prerequisites

### Required Software
- **Node.js** (v18 or higher)
- **npm** (v9 or higher)
- **MongoDB** (v5.0 or higher)
- **Git** (for version control)

### Environment Variables
Create a `.env` file in the backend directory:

```env
# Database
MONGODB_URI=mongodb://localhost:27017/ghartak

# JWT Secret
JWT_SECRET=your-super-secret-jwt-key-here

# Gemini AI (Optional)
GEMINI_API_KEY=your-gemini-api-key-here

# Server
PORT=5000
NODE_ENV=development

# Frontend URL (for CORS)
FRONTEND_URL=http://localhost:5173
```

## 🚀 Quick Start

### 1. Clone the Repository
```bash
git clone https://github.com/your-username/ghartak.git
cd ghartak
```

### 2. Install Dependencies

#### Backend Dependencies
```bash
cd backend
npm install
```

#### Frontend Dependencies
```bash
cd frontend
npm install
```

### 3. Environment Setup
```bash
# Backend
cd backend
cp .env.example .env
# Edit .env with your configuration

# Frontend
cd ../frontend
# No additional setup required
```

### 4. Database Setup
```bash
# Start MongoDB (if running locally)
mongod

# Or connect to MongoDB Atlas
# Update MONGODB_URI in .env
```

### 5. Start Development Servers

#### Start Backend (Terminal 1)
```bash
cd backend
npm run dev
```
Server runs on: `http://localhost:5000`

#### Start Frontend (Terminal 2)
```bash
cd frontend
npm run dev
```
App runs on: `http://localhost:5173`

## 📁 Project Structure

```
ghartak/
├── backend/                 # Node.js server
│   ├── controllers/       # Route controllers
│   ├── middleware/        # Auth, upload, validation
│   ├── models/           # MongoDB schemas
│   ├── routes/           # API routes
│   ├── services/         # Business logic & AI
│   ├── uploads/          # File upload directory
│   ├── server.js         # Main server file
│   └── socketServer.js    # Real-time socket server
├── frontend/              # React application
│   ├── public/           # Static assets & PWA files
│   ├── src/
│   │   ├── components/   # Reusable UI components
│   │   ├── contexts/     # React contexts (state)
│   │   ├── pages/        # Page components
│   │   ├── services/     # API service layer
│   │   ├── utils/        # Helper functions
│   │   └── assets/       # Static assets
│   └── package.json
├── .gitignore              # Git ignore rules
└── README.md
```

## 🔧 Development Scripts

### Backend Scripts
```bash
npm run dev          # Start development server
npm start            # Start production server
npm test             # Run test suite
```

### Frontend Scripts
```bash
npm run dev          # Start Vite dev server
npm run build        # Build for production
npm run preview      # Preview production build
npm run lint         # Run ESLint
```

## 🌐 API Endpoints

### Authentication
- `POST /api/auth/register` - User registration
- `POST /api/auth/login` - User login
- `POST /api/auth/logout` - User logout

### Shops
- `GET /api/shops` - Get all shops
- `GET /api/shops/:id` - Get shop by ID
- `POST /api/shops` - Create new shop
- `PUT /api/shops/:id` - Update shop
- `DELETE /api/shops/:id` - Delete shop

### Products
- `GET /api/products/shop/:shopId` - Get products by shop
- `POST /api/products` - Create product
- `PUT /api/products/:id` - Update product
- `DELETE /api/products/:id` - Delete product

### Orders
- `POST /api/orders` - Create order
- `GET /api/orders/user/:userId` - Get user orders
- `GET /api/orders/shop/:shopId` - Get shop orders
- `PATCH /api/orders/:id/status` - Update order status

### AI Insights
- `GET /api/ai/insights/:shopId` - Get AI business tips

## 🎨 UI Components

### Core Components
- **Header** - Navigation and user menu
- **Footer** - Site information and links
- **LoadingSpinner** - Consistent loading states
- **ErrorMessage** - Error display component
- **Toast** - Notification system
- **SEO** - Meta tag management
- **AuthGuard** - Route protection

### Page Components
- **Home** - Shop discovery with search/filter
- **ShopDetail** - Individual shop and products
- **Cart** - Shopping cart management
- **Checkout** - Order placement
- **TrackOrder** - Real-time order tracking
- **Profile** - User profile management
- **VendorDashboard** - Shop management hub

## 📱 PWA Features

### Manifest Configuration
- App name: "GharTak - Local Shopping"
- Theme color: `#2ECC71` (Green)
- Display mode: `standalone`
- Icons: Multiple sizes for all devices
- Shortcuts: Quick access to key features

### Service Worker
- Cache management for offline functionality
- Background sync for order updates
- Push notifications for order status

## � Security Features

### Authentication
- JWT-based authentication
- Password hashing with bcrypt
- Role-based access control (customer/vendor/admin)
- Protected routes with middleware

### Data Validation
- Input sanitization and validation
- File upload restrictions (images only, 5MB max)
- SQL injection prevention with Mongoose

### CORS Configuration
- Configured for development and production
- Secure headers for API responses
- Environment-based CORS settings

## � Database Schema

### User Model
```javascript
{
  name: String,
  email: String,
  phone: String,
  password: String, // hashed
  role: String, // customer/vendor/admin
  address: {
    street: String,
    city: String,
    state: String,
    pincode: String
  },
  image: String,
  createdAt: Date,
  updatedAt: Date
}
```

### Shop Model
```javascript
{
  name: String,
  owner: ObjectId,
  category: String,
  address: {
    street: String,
    city: String,
    coordinates: [Number] // [longitude, latitude]
  },
  operatingHours: Object,
  delivery: {
    radius: Number,
    minOrderAmount: Number,
    deliveryCharge: Number
  },
  rating: {
    average: Number,
    count: Number
  },
  isActive: Boolean,
  image: String,
  slug: String
}
```

### Order Model
```javascript
{
  user: ObjectId,
  shop: ObjectId,
  items: [{
    product: ObjectId,
    quantity: Number,
    price: Number
  }],
  totalAmount: Number,
  deliveryAddress: Object,
  status: String, // Pending/Preparing/Delivered
  paymentMethod: String,
  createdAt: Date,
  updatedAt: Date
}
```

## 🚀 Deployment

### Production Build
```bash
# Build Frontend
cd frontend
npm run build

# Build artifacts in ./dist folder
```

### Environment Setup
```bash
# Production Environment Variables
NODE_ENV=production
MONGODB_URI=mongodb+srv://your-production-db
JWT_SECRET=production-secret-key
GEMINI_API_KEY=production-ai-key
```

### Docker Deployment
```dockerfile
# Backend Dockerfile
FROM node:18-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production
COPY . .
EXPOSE 5000
CMD ["npm", "start"]

# Frontend Dockerfile
FROM node:18-alpine as build
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM nginx:alpine
COPY --from=build /app/dist /usr/share/nginx/html
EXPOSE 80
```

## 🧪 Testing

### Run Tests
```bash
# Backend Tests
cd backend
npm test

# Frontend Tests
cd frontend
npm test
```

### Test Coverage
- Unit tests for API endpoints
- Integration tests for user flows
- Component testing for React components
- E2E testing for critical user journeys

## 🐛 Troubleshooting

### Common Issues

#### Port Already in Use
```bash
# Kill process on port 5000
lsof -ti:5000 | xargs kill -9

# Or use different port
PORT=5001 npm run dev
```

#### MongoDB Connection Issues
```bash
# Check MongoDB status
brew services list | grep mongodb

# Restart MongoDB
brew services restart mongodb
```

#### CORS Issues
- Verify `FRONTEND_URL` in `.env`
- Check browser console for CORS errors
- Ensure API routes have CORS middleware

#### Build Issues
```bash
# Clear node modules
rm -rf node_modules package-lock.json
npm install

# Clear Vite cache
npm run dev -- --force
```

## 📚 Documentation

### API Documentation
- Swagger/OpenAPI documentation available at `/api-docs`
- Postman collection included in `/docs/postman`

### Component Documentation
- Storybook for component showcase
- JSDoc comments for function documentation
- Inline code documentation

## 🤝 Contributing

### Development Workflow
1. Fork the repository
2. Create feature branch (`git checkout -b feature/amazing-feature`)
3. Make changes and test thoroughly
4. Commit changes (`git commit -m 'Add amazing feature'`)
5. Push to branch (`git push origin feature/amazing-feature`)
6. Create Pull Request

### Code Style
- Follow ESLint configuration
- Use Prettier for formatting
- Write meaningful commit messages
- Add tests for new features

## � License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🆘 Support

### Documentation
- [Wiki](https://github.com/your-username/ghartak/wiki)
- [API Docs](https://docs.ghartak.com)

### Community
- [Discussions](https://github.com/your-username/ghartak/discussions)
- [Issues](https://github.com/your-username/ghartak/issues)

### Contact
git clone https://github.com/your-username/ghartak.git
cd ghartak
npm install
```

### 2. Environment Setup
```bash
# Backend
cd backend
cp .env.example .env
# Edit .env with your settings

# Frontend  
cd frontend
cp .env.example .env.local
# Edit .env.local with your settings
```

### 3. Local Development
```bash
# Backend (Terminal 1)
cd backend
npm run dev

# Frontend (Terminal 2)
cd frontend
npm run dev

# Access app
# Frontend: http://localhost:5173
# Backend API: http://localhost:5000/api
```

## 🚀 Production Deployment

### Vercel (Frontend) + Render (Backend)

#### Quick Deploy
```bash
# Deploy Frontend to Vercel
cd frontend
npm run build
npx vercel --prod

# Deploy Backend to Render
# Connect GitHub repo to Render
# Auto-deploys on push to main branch
```

#### Environment Variables
**Backend (.env)**:
```env
NODE_ENV=production
MONGO_URI=mongodb+srv://your-atlas-connection-string
JWT_SECRET=your-super-secret-jwt-key
PORT=10000
FRONTEND_URL=https://your-app.vercel.app
```

**Frontend (Vercel Dashboard)**:
```
VITE_API_URL=https://your-backend.onrender.com/api
```

#### Detailed Deployment Guide
See [DEPLOYMENT_GUIDE.md](./DEPLOYMENT_GUIDE.md) for complete step-by-step instructions.

### Docker Deployment (Alternative)
```bash
# Build and deploy with Docker
docker-compose up -d
```

### Platform-Specific Instructions
- **Vercel**: Static site hosting for React frontend
- **Render**: Node.js hosting for Express backend
- **MongoDB Atlas**: Production database hosting
- **GitHub Actions**: CI/CD pipeline (optional)

## ✅ Project Cleanliness Status

### ✅ Organized Structure
- **Backend files properly organized** in models/, controllers/, routes/, middleware/
- **Frontend components organized** in components/ and pages/ directories
- **Services separated** for business logic and API calls
- **Upload directory** with proper .gitkeep for tracking

### ✅ Clean Environment
- **No unused files** found in project root
- **No temporary test scripts** cluttering the codebase
- **Proper .gitignore** files for both frontend and backend
- **Empty directories handled** with .gitkeep files where needed

### ✅ Production Ready
- **Environment configuration** properly set up
- **Build processes** configured for production
- **Security best practices** implemented
- **PWA features** ready for deployment

🎉 **Clean and ready for production deployment!** 🎉
- 📦 **Order Tracking** - Real-time delivery status updates
- 📱 **Mobile Responsive** - Works perfectly on all devices

### For Shopkeepers (Vendors)
- 📊 **Vendor Dashboard** - Complete business management
- 📈 **AI Business Advisor** - Smart tips in Hinglish powered by Gemini AI
- 📦 **Order Management** - Process and track orders
- 🏪 **Product Management** - Add, update, and manage inventory
- 💰 **Sales Analytics** - Track revenue and performance

### Technical Features
- 🌐 **RESTful APIs** - Complete backend with Express.js
- 🗄️ **MongoDB** - Scalable database with Mongoose ODM
- 🎨 **Modern UI** - React with Tailwind CSS
- 🤖 **AI Integration** - Google Gemini for business insights
- 📱 **PWA Ready** - Progressive Web App capabilities

## 📋 Prerequisites

Before you begin, ensure you have the following installed:

- **Node.js** (v16 or higher)
- **npm** or **yarn**
- **MongoDB** (local installation or MongoDB Atlas)
- **Google Gemini API Key** (for AI features)

## 🛠️ Installation

### 1. Clone the Repository
```bash
git clone <repository-url>
cd GharTak
```

### 2. Backend Setup

Navigate to the backend directory:
```bash
cd backend
```

Install dependencies:
```bash
npm install
```

Create a `.env` file with the following variables:
```env
PORT=5000
MONGO_URI=mongodb://localhost:27017/ghartak
GEMINI_API_KEY=your_gemini_api_key_here
```

### 3. Frontend Setup

Navigate to the frontend directory:
```bash
cd frontend
```

Install dependencies:
```bash
npm install
```

### 4. MongoDB Setup

**Option A: Local MongoDB**
- Install MongoDB on your system
- Start MongoDB service
- The default connection string should work: `mongodb://localhost:27017/ghartak`

**Option B: MongoDB Atlas**
- Create a free account at [MongoDB Atlas](https://www.mongodb.com/atlas)
- Create a new cluster
- Get your connection string and update the `MONGO_URI` in `.env`

### 5. Gemini API Setup

1. Visit [Google AI Studio](https://aistudio.google.com/)
2. Create a new API key
3. Replace `your_gemini_api_key_here` in the backend `.env` file

## 🚀 Running the Application

### Start Backend Server
```bash
cd backend
npm run dev
```
The backend will start on `http://localhost:5000`

### Start Frontend Development Server
```bash
cd frontend
npm run dev
```
The frontend will start on `http://localhost:5173` (or next available port)

## 📱 Accessing the Application

Once both servers are running:

- **Customer App**: `http://localhost:5173`
- **Vendor Dashboard**: `http://localhost:5173/vendor`
- **Track Order**: `http://localhost:5173/track-order`
- **API Documentation**: `http://localhost:5000` (basic welcome message)

## 🏗️ Project Structure

```
GharTak/
├── backend/
│   ├── controllers/          # API controllers
│   │   ├── aiController.js
│   │   ├── orderController.js
│   │   ├── productController.js
│   │   └── shopController.js
│   ├── models/              # Mongoose models
│   │   ├── Order.js
│   │   ├── Product.js
│   │   ├── Shop.js
│   │   └── User.js
│   ├── routes/              # API routes
│   │   ├── aiRoutes.js
│   │   ├── orderRoutes.js
│   │   ├── productRoutes.js
│   │   └── shopRoutes.js
│   ├── services/            # Business logic services
│   │   └── aiService.js
│   ├── .env                # Environment variables
│   ├── package.json
│   └── server.js           # Main server file
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── components/       # React components
│   │   │   ├── ErrorBoundary.jsx
│   │   │   ├── ErrorMessage.jsx
│   │   │   ├── Header.jsx
│   │   │   └── LoadingSpinner.jsx
│   │   ├── pages/           # Page components
│   │   │   ├── CartPage.jsx
│   │   │   ├── Home.jsx
│   │   │   ├── ShopPage.jsx
│   │   │   ├── TrackOrderPage.jsx
│   │   │   └── VendorDashboard.jsx
│   │   ├── services/        # API service layer
│   │   │   └── api.js
│   │   ├── utils/
│   │   ├── App.jsx          # Main App component
│   │   └── index.css
│   ├── package.json
│   └── vite.config.js
└── README.md
```

## 🔧 API Endpoints

### Shops
- `GET /api/shops/nearby?lat=X&lng=Y` - Get nearby shops
- `POST /api/shops` - Register new shop
- `GET /api/shops/:id` - Get shop details
- `PUT /api/shops/:id` - Update shop

### Products
- `GET /api/products/shop/:shopId` - Get shop products
- `POST /api/products` - Add product
- `PUT /api/products/:id` - Update product
- `DELETE /api/products/:id` - Delete product

### Orders
- `POST /api/orders` - Place order
- `GET /api/orders/user/:userId` - Get user orders
- `GET /api/orders/shop/:shopId` - Get shop orders
- `PUT /api/orders/:id/status` - Update order status

### AI Insights
- `GET /api/ai/shop/:shopId/insights` - Get AI business insights
- `GET /api/ai/business-tip` - Get general business tip

## 🎯 Usage Guide

### For Customers
1. **Allow Location Access** - Grant location permission when prompted
2. **Browse Shops** - View nearby shops on the home page
3. **Select Shop** - Click on a shop to view products
4. **Add to Cart** - Add items to your shopping cart
5. **Place Order** - Checkout and place your order
6. **Track Delivery** - Use Track Order page to monitor delivery status

### For Shopkeepers
1. **Register Shop** - Add your shop with location details
2. **Add Products** - List your products with prices and stock
3. **Monitor Orders** - Check vendor dashboard for new orders
4. **Process Orders** - Update order status as you prepare and deliver
5. **Get AI Insights** - Review AI-powered business tips

## 🤖 AI Features

The application integrates Google Gemini AI to provide:

- **Business Insights** - Analysis of sales patterns and performance
- **Smart Tips** - Actionable advice in Hinglish
- **Inventory Suggestions** - Stock recommendations based on demand
- **Pacing Analysis** - Order processing efficiency tips

Example AI Tips:
- *"Aapke area mein aaj-kal sabji zyada bik rahi hai, stock badhaiye"*
- *"Weekend pe zyada customer aate hain, staff badhaiye aur service fast karo"*

## 🔒 Environment Variables

### Backend (.env)
```env
PORT=5000
MONGO_URI=mongodb://localhost:27017/ghartak
GEMINI_API_KEY=your_gemini_api_key_here
```

## 🐛 Troubleshooting

### Common Issues

**1. MongoDB Connection Error**
- Ensure MongoDB is running locally
- Check connection string in .env file
- Verify MongoDB Atlas credentials (if using cloud)

**2. Gemini API Errors**
- Verify API key is correct
- Check Gemini API quota and usage
- Ensure internet connectivity

**3. Frontend Build Issues**
- Clear node_modules and reinstall: `rm -rf node_modules && npm install`
- Check Node.js version (requires v16+)
- Verify all dependencies installed correctly

**4. Location Not Working**
- Enable location services in browser
- Use HTTPS for production (location requires secure context)
- Check browser permissions

### Debug Mode

Enable debug logging by setting:
```bash
DEBUG=ghartak:* npm run dev
```

## 🚀 Deployment

### Backend Deployment (Heroku Example)
```bash
# Install Heroku CLI
# Login to Heroku
heroku login

# Create app
heroku create your-app-name

# Set environment variables
heroku config:set PORT=5000
heroku config:set MONGO_URI=your_production_mongo_uri
heroku config:set GEMINI_API_KEY=your_gemini_api_key

# Deploy
git subtree push --prefix backend heroku main
```

### Frontend Deployment (Vercel Example)
```bash
# Install Vercel CLI
npm i -g vercel

# Deploy from frontend directory
cd frontend
vercel --prod
```

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/amazing-feature`
3. Commit changes: `git commit -m 'Add amazing feature'`
4. Push to branch: `git push origin feature/amazing-feature`
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- **React** - Frontend framework
- **Tailwind CSS** - CSS framework
- **Express.js** - Backend framework
- **MongoDB** - Database
- **Google Gemini AI** - AI insights
- **Vite** - Build tool

## 📞 Support

For support and queries:
- Create an issue in the GitHub repository
- Email: support@ghartak.com
- Documentation: Check this README and code comments

---

**Built with ❤️ for local businesses and communities**
