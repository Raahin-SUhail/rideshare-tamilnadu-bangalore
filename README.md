# 🚗 RideShare Tamil Nadu & Bangalore

**A Modern Ride-Sharing Application for Tamil Nadu and Bangalore**

A comprehensive, production-ready ride-sharing application built with React, TypeScript, and modern web technologies. Features 100+ locations across Tamil Nadu and Bangalore with INR currency integration and responsive design.

## 🚀 Key Features

### 📍 Location Coverage
- **100+ Locations**: Comprehensive coverage across Tamil Nadu and Bangalore
- **Major Cities**: Chennai, Bangalore, Coimbatore, Madurai, Salem, and more
- **Detailed Areas**: Specific neighborhoods, IT hubs, airports, railway stations
- **Smart Search**: Auto-complete suggestions with real-time filtering

### 💰 Localized Experience
- **INR Currency**: All pricing in Indian Rupees (₹)
- **Regional Focus**: Tailored for Tamil Nadu and Karnataka users
- **Popular Destinations**: Quick-select for airports, malls, temples, IT parks

### 📱 Modern UI/UX
- **Responsive Design**: Perfect 50-50 split layout (map + selector)
- **Mobile-First**: Optimized for both desktop and mobile devices
- **Smooth Animations**: Framer Motion powered interactions
- **Professional Styling**: Modern Uber-like interface

### For Drivers
- **Driver Dashboard**: Comprehensive dashboard with earnings and statistics
- **Online/Offline Toggle**: Control availability and receive ride requests
- **Real-time Location**: Automatic location broadcasting to riders
- **Ride Management**: Accept, start, and complete rides
- **Earnings Tracking**: Daily, weekly, and monthly earnings reports

### Technical Features
- **Real-time Communication**: Socket.IO for live updates
- **Interactive Maps**: Google Maps integration with route visualization
- **Responsive Design**: Mobile-first design that works on all devices
- **Type Safety**: Full TypeScript support for better development experience
- **Authentication**: JWT-based authentication with role-based access
- **Error Handling**: Comprehensive error handling and user feedback

## 🛠 Tech Stack

### Frontend
- **React 18** with hooks and functional components
- **TypeScript** for type safety and better development experience
- **Tailwind CSS** for responsive and modern styling
- **React Router DOM** for client-side routing
- **Google Maps API** for mapping and location services
- **Socket.IO Client** for real-time communication
- **Axios** for HTTP requests
- **React Hook Form** with Yup validation
- **Lucide React** for consistent iconography

### Backend (API Requirements)
- **Node.js** with Express.js framework
- **MongoDB** with Mongoose ODM
- **Socket.IO** for real-time features
- **JWT** for authentication
- **Stripe API** for payment processing
- **Google Maps APIs** (Places, Directions, Distance Matrix)

## 📋 Prerequisites

Before running this application, make sure you have:

1. **Node.js** (version 16 or higher)
2. **Google Maps API Key** with the following APIs enabled:
   - Maps JavaScript API
   - Places API
   - Directions API
   - Distance Matrix API
3. **Stripe Account** for payment processing
4. **Backend API** running (see Backend Setup section)

## 🚀 Quick Start

### 1. Clone and Install

```bash
# Clone the repository
git clone <repository-url>
cd rideshare-app

# Install dependencies
npm install
```

### 2. Environment Configuration

Create a `.env` file in the root directory and add your configuration:

```env
# API Configuration
VITE_API_BASE_URL=http://localhost:5000/api
VITE_SOCKET_URL=http://localhost:5000

# Google Maps API Key
VITE_GOOGLE_MAPS_API_KEY=your_google_maps_api_key_here

# Stripe Configuration
VITE_STRIPE_PUBLISHABLE_KEY=your_stripe_publishable_key_here
```

### 3. Google Maps API Setup

1. Go to the [Google Cloud Console](https://console.cloud.google.com/)
2. Create a new project or select an existing one
3. Enable the required APIs:
   - Maps JavaScript API
   - Places API
   - Directions API
   - Distance Matrix API
4. Create credentials (API key)
5. Add the API key to your `.env` file

### 4. Start Development Server

```bash
npm run dev
```

The application will be available at `http://localhost:5173`

## 🔧 Backend API Requirements

The frontend expects a REST API with the following endpoints:

### Authentication Endpoints
```
POST /api/auth/register - Register new user
POST /api/auth/login - User login
GET /api/auth/me - Get current user
POST /api/auth/logout - User logout
```

### User Endpoints
```
GET /api/users/profile - Get user profile
PUT /api/users/profile - Update user profile
```

### Ride Endpoints
```
POST /api/rides/book - Book a new ride
POST /api/rides/:id/accept - Accept a ride (driver)
POST /api/rides/:id/cancel - Cancel a ride
POST /api/rides/:id/start - Start a ride (driver)
POST /api/rides/:id/complete - Complete a ride (driver)
GET /api/rides/:id/status - Get ride status
POST /api/rides/estimate - Get fare estimate
GET /api/rides/history - Get ride history
```

### Driver Endpoints
```
GET /api/drivers/nearby - Get nearby drivers
PUT /api/drivers/location - Update driver location
PUT /api/drivers/status - Update driver status
```

### Payment Endpoints
```
POST /api/payments/process - Process payment
POST /api/payments/estimate - Estimate fare
```

### Sample Backend Implementation

For a complete backend implementation, you can use this Node.js/Express starter:

```javascript
// server.js
const express = require('express');
const mongoose = require('mongoose');
const cors = require('cors');
const jwt = require('jsonwebtoken');
const bcrypt = require('bcryptjs');
const socketIo = require('socket.io');
const http = require('http');

const app = express();
const server = http.createServer(app);
const io = socketIo(server, {
  cors: {
    origin: "http://localhost:5173",
    methods: ["GET", "POST"]
  }
});

// Middleware
app.use(cors());
app.use(express.json());

// Connect to MongoDB
mongoose.connect('mongodb://localhost:27017/rideshare');

// Socket.IO for real-time features
io.on('connection', (socket) => {
  console.log('User connected:', socket.id);
  
  socket.on('updateLocation', (data) => {
    // Broadcast driver location to nearby riders
    socket.broadcast.emit('driverLocationUpdate', data);
  });
  
  socket.on('disconnect', () => {
    console.log('User disconnected:', socket.id);
  });
});

// Start server
const PORT = process.env.PORT || 5000;
server.listen(PORT, () => {
  console.log(`Server running on port ${PORT}`);
});
```

## 📱 Usage

### For Riders

1. **Registration/Login**: Create an account or sign in
2. **Set Pickup Location**: Use the search or tap on the map
3. **Set Destination**: Search for your destination
4. **View Fare Estimate**: See the estimated cost and time
5. **Book Ride**: Confirm your booking
6. **Track Driver**: See your driver's location in real-time
7. **Complete Ride**: Rate your experience

### For Drivers

1. **Registration**: Sign up as a driver and complete verification
2. **Go Online**: Toggle your availability
3. **Receive Requests**: Get notified of nearby ride requests
4. **Accept Rides**: Choose which rides to accept
5. **Navigate to Pickup**: Use the integrated map
6. **Complete Ride**: Start and finish rides
7. **Track Earnings**: Monitor your daily earnings

## 🎨 Customization

### Styling
The application uses Tailwind CSS for styling. You can customize the design by:

1. Modifying the `tailwind.config.js` file
2. Updating component styles in individual component files
3. Adding custom CSS in `src/index.css`

### Configuration
- **API endpoints**: Update in service files (`src/services/`)
- **Map styling**: Modify in `GoogleMap.tsx`
- **Colors and theme**: Update Tailwind configuration

## 🔒 Security Considerations

- **API Keys**: Never commit API keys to version control
- **HTTPS**: Use HTTPS in production
- **Input Validation**: Implement proper validation on both frontend and backend
- **Authentication**: Use secure JWT implementation
- **Rate Limiting**: Implement rate limiting on API endpoints

## 📊 Performance Optimization

- **Code Splitting**: Implement lazy loading for routes
- **Image Optimization**: Use optimized images and lazy loading
- **API Caching**: Cache API responses where appropriate
- **Bundle Analysis**: Use `npm run build` and analyze bundle size

## 🚀 Deployment

### Frontend Deployment (Vercel/Netlify)

1. **Build the application**:
   ```bash
   npm run build
   ```

2. **Deploy to Vercel**:
   ```bash
   npm install -g vercel
   vercel
   ```

3. **Deploy to Netlify**:
   - Connect your GitHub repository
   - Set build command: `npm run build`
   - Set publish directory: `dist`

### Environment Variables for Production

Make sure to set these environment variables in your deployment platform:

```env
VITE_API_BASE_URL=https://your-api-domain.com/api
VITE_SOCKET_URL=https://your-api-domain.com
VITE_GOOGLE_MAPS_API_KEY=your_production_api_key
VITE_STRIPE_PUBLISHABLE_KEY=your_production_stripe_key
```

## 🧪 Testing

Run the test suite:

```bash
npm run test
```

For end-to-end testing:

```bash
npm run test:e2e
```

## 📖 API Documentation

### Authentication Flow

1. User registers/logs in
2. Server returns JWT token
3. Token is stored in localStorage
4. Token is sent with each API request
5. Server validates token and processes request

### Real-time Features

- **Driver Location Updates**: Sent every 5 seconds when online
- **Ride Status Updates**: Immediate updates on ride status changes
- **Notifications**: Real-time notifications for ride requests/updates

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/your-feature`
3. Commit changes: `git commit -am 'Add your feature'`
4. Push to branch: `git push origin feature/your-feature`
5. Submit a pull request

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 🆘 Support

If you encounter any issues:

1. Check the console for error messages
2. Verify all environment variables are set correctly
3. Ensure the backend API is running
4. Check that all required APIs are enabled in Google Cloud Console

## 🔄 Version History

- **v1.0.0**: Initial release with core functionality
- **v1.1.0**: Added real-time tracking
- **v1.2.0**: Payment integration
- **v1.3.0**: Enhanced driver dashboard

---

Built with ❤️ using React, TypeScript, and modern web technologies.