# 🏠 Airbnb Clone - React.js

> A full-featured Airbnb clone with property listings, bookings, authentication, and host dashboard



## ✨ Features

- 🔐 **Authentication** - Register/Login with JWT
- 🏠 **Property Listings** - Browse, search, filter properties
- 📅 **Booking System** - Date picker, instant booking
- ⭐ **Reviews & Ratings** - Rate and review properties
- 👨‍💼 **Host Dashboard** - Manage properties, view bookings
- ❤️ **Wishlist** - Save favorite properties
- 📱 **Responsive** - Works on all devices
- 🗺️ **Map Integration** - View properties on map
- 🖼️ **Image Upload** - Cloudinary integration
- 🌙 **Dark/Light Mode**

## 🛠️ Tech Stack

**Frontend:** React 18, Redux Toolkit, Tailwind CSS, React Router v6, Axios, Framer Motion

**Backend:** Node.js, Express, MongoDB, JWT, Bcrypt, Cloudinary

## 🚀 Quick Start

### Prerequisites
- Node.js >= 14
- MongoDB (local or Atlas)

### Installation

```bash
# Clone repository
git clone https://github.com/yourusername/Airbnb-Clone-using-React-JS.git
cd Airbnb-Clone-using-React-JS

# Install frontend dependencies
npm install

# Install backend dependencies
cd backend
npm install
cd ..

# Setup environment variables
# Create .env in root and backend folder
```

### Environment Variables

**Frontend (.env)**
```env
VITE_API_URL=http://localhost:5000/api
VITE_GOOGLE_MAPS_API_KEY=your_key
VITE_CLOUDINARY_CLOUD_NAME=your_cloud_name
```

**Backend (backend/.env)**
```env
PORT=5000
MONGODB_URI=mongodb://localhost:27017/airbnb
JWT_SECRET=your_jwt_secret
CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret
```

### Run Development Server

```bash
# Frontend (port 3000)
npm run dev

# Backend (port 5000)
cd backend
npm run dev
```

### Build for Production

```bash
# Frontend
npm run build

# Backend
cd backend
npm run build
```

## 📁 Project Structure

```
airbnb-clone/
├── frontend/
│   ├── src/
│   │   ├── api/          # API calls
│   │   ├── components/   # Reusable components
│   │   │   ├── auth/
│   │   │   ├── common/
│   │   │   ├── property/
│   │   │   └── booking/
│   │   ├── pages/        # Page components
│   │   │   ├── Home.jsx
│   │   │   ├── Search.jsx
│   │   │   ├── PropertyPage.jsx
│   │   │   ├── BookingPage.jsx
│   │   │   └── Dashboard.jsx
│   │   ├── redux/        # Redux store & slices
│   │   ├── hooks/        # Custom hooks
│   │   ├── utils/        # Helper functions
│   │   └── styles/       # CSS files
│   ├── .env
│   └── package.json
│
└── backend/
    ├── src/
    │   ├── models/       # Database models
    │   ├── controllers/  # Route controllers
    │   ├── routes/       # API routes
    │   ├── middleware/   # Auth middleware
    │   └── utils/        # Helpers
    ├── .env
    └── package.json
```

## 🔌 API Endpoints

### Auth
```
POST   /api/auth/register   - Register
POST   /api/auth/login      - Login
GET    /api/auth/me         - Get user
```

### Properties
```
GET    /api/properties      - Get all properties
GET    /api/properties/:id  - Get single property
POST   /api/properties      - Create property
PUT    /api/properties/:id  - Update property
DELETE /api/properties/:id  - Delete property
```

### Bookings
```
GET    /api/bookings        - Get user bookings
POST   /api/bookings        - Create booking
DELETE /api/bookings/:id    - Cancel booking
```

### Reviews
```
GET    /api/reviews/:propertyId - Get reviews
POST   /api/reviews         - Create review
```

## 🤝 Contributing

1. Fork the repository
2. Create feature branch (`git checkout -b feature/amazing-feature`)
3. Commit changes (`git commit -m 'Add amazing feature'`)
4. Push to branch (`git push origin feature/amazing-feature`)
5. Open Pull Request

## 📝 License

MIT License - see [LICENSE](LICENSE) file

## 🙏 Acknowledgments

- [Airbnb](https://airbnb.com) for design inspiration
- React & Redux communities

## 📞 Contact

Your Name - Hamza Rashid

---
