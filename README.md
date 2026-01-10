# 🅿️ Smart Parking Slot Booking System

A modern full-stack parking slot booking application with real-time timer tracking, payment simulation, and comprehensive admin management features.


## ✨ Features

### 👤 User Features

#### 1. Authentication & Profile
- User registration with validation
- Secure login system
- Profile management

#### 2. Slot Booking
- Browse available parking slots by location
- Real-time slot availability checking
- Vehicle registration (Car, Bike, SUV)
- Date range selection for booking
- QR code generation for bookings

#### 3. Parking Timer (Milestone 3)
- **Real-time duration tracking** when vehicle enters slot
- **Auto-start timer** on check-in
- **Auto-stop timer** on checkout
- Live duration display in hours and minutes

#### 4. Payment System (Milestone 3)
- **Dynamic pricing** based on actual parking duration
- **Tiered rate calculation**: ₹20/hour base rate
- **Cost summary** before payment
- **Dummy payment gateway** simulation
- Payment history tracking

#### 5. Booking History
- View all bookings (Active, Completed, Cancelled)
- Search by vehicle number or slot ID
- Filter by booking status
- Cancel active bookings
- Total spending tracker

### 🔧 Admin Features

#### 1. Slot Management Panel (Milestone 3)
- **Add new parking locations** with details
- **Create individual slots** with unique IDs
- **Edit slot information** (name, price, status)
- **Remove slots** when layout changes
- **Visual slot overview** with status indicators
- **Maintenance mode** for slots under repair

#### 2. Booking Overview (Milestone 3)
- **Monitor all bookings** across locations
- **View current and past bookings** with timestamps
- **Real-time occupancy tracking**
- **User activity monitoring**
- **Slot usage statistics**

#### 3. Analytics Dashboard (Milestone 3)
- **Total bookings** count
- **Peak hours** analysis
- **Average parking duration**
- **Occupancy rates** per location
- **Revenue tracking**
- **Top performing locations**
- **Most popular slots**

#### 4. Monthly Usage Reports (Milestone 3)
- **Detailed utilization metrics**
- **Total bookings** by period
- **Peak usage hours** identification
- **Average duration** per booking
- **Revenue by location**
- **Segment by day/week/month**
- **User type analysis** (regular users)

#### 5. Export Functionality (Milestone 3)
- **CSV export** for spreadsheet compatibility
- **JSON export** for data analysis
- **Filter by date range** (start and end dates)
- **Filter by location** (specific parking areas)
- **Filter by slot ID** (individual slots)
- **Filter by user** (user-specific reports)
- **Filter by booking status** (active/completed/cancelled)
- **Download reports** with timestamps

---

## 🛠️ Technologies Used

### Frontend
- **React 18** - UI framework
- **Vite** - Build tool
- **Tailwind CSS** - Styling
- **React Router v6** - Navigation
- **Lucide React** - Icons

### Backend
- **Node.js** - Runtime
- **Express.js** - Web framework
- **MongoDB** - Database
- **Mongoose** - ODM
- **JWT** - Authentication
- **bcrypt** - Password security
- **QRCode** - QR generation

---

## 📦 Installation

### Prerequisites
- Node.js (v18 or higher)
- MongoDB (v6 or higher)
- npm or yarn

### Steps

1. **Clone the repository**
```bash
git clone https://github.com/yourusername/smart-parking-system.git
cd smart-parking-system
```

2. **Install backend dependencies**
```bash
cd backend
npm install
```

3. **Install frontend dependencies**
```bash
cd ../frontend
npm install
```

4. **Configure environment variables**

Create `.env` in backend folder:
```env
PORT=5000
MONGODB_URI=mongodb://localhost:27017/parking-system
JWT_SECRET=your-secret-key-here
JWT_EXPIRE=7d
```

Create `.env` in frontend folder:
```env
VITE_API_URL=http://localhost:5000/api
```

5. **Start MongoDB**
```bash
mongod
```

6. **Start backend server**
```bash
cd backend
npm run dev
```

7. **Start frontend**
```bash
cd frontend
npm run dev
```

8. **Open browser**
- Frontend: http://localhost:5173
- Backend: http://localhost:5000

---

## 🎯 Usage

### For Users

1. **Register/Login**
   - Create account or login with credentials

2. **Find Parking**
   - Browse available locations
   - Check real-time slot availability

3. **Book Slot**
   - Select available slot
   - Enter vehicle details
   - Confirm booking
   - Get QR code

4. **Check In**
   - Scan QR code or enter booking ID
   - Timer starts automatically
   - Real-time duration tracking begins

5. **Check Out**
   - End parking session
   - Timer stops automatically
   - View total duration
   - Pay calculated amount
   - Complete payment simulation

6. **View History**
   - Access "My Bookings"
   - Filter and search bookings
   - Track spending

### For Admins

1. **Login as Admin**
   - Email: admin@parking.com
   - Password: admin123

2. **Manage Locations**
   - Add new parking locations
   - Edit existing locations
   - Set pricing

3. **Manage Slots**
   - Create slots with unique IDs (A1, A2, etc.)
   - Enable/disable slots
   - Set maintenance mode
   - Delete slots

4. **Monitor Bookings**
   - View all active bookings
   - Track slot occupancy
   - Monitor revenue

5. **View Analytics**
   - Check dashboard statistics
   - Analyze usage patterns
   - Review performance metrics

6. **Generate Reports**
   - Select date range
   - Apply filters (location, slot, user)
   - Export as CSV or JSON
   - Download for analysis

---

## 📁 Project Structure

```
smart-parking-system/
├── backend/
│   ├── config/
│   │   └── db.js                 # MongoDB connection
│   ├── middleware/
│   │   └── auth.js               # JWT authentication
│   ├── models/
│   │   ├── User.js               # User schema
│   │   ├── Location.js           # Location schema
│   │   ├── Slot.js               # Slot schema
│   │   └── Booking.js            # Booking schema
│   ├── routes/
│   │   ├── authRoutes.js         # Auth endpoints
│   │   ├── locationRoutes.js     # Location endpoints
│   │   ├── bookingRoutes.js      # Booking endpoints
│   │   └── adminRoutes.js        # Admin endpoints
│   ├── .env
│   ├── server.js
│   └── package.json
│
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   │   ├── Navbar.jsx
│   │   │   └── BookingForm.jsx
│   │   ├── pages/
│   │   │   ├── RegisterPage.jsx
│   │   │   ├── LoginPage.jsx
│   │   │   ├── Dashboard.jsx
│   │   │   ├── BookingPage.jsx
│   │   │   ├── AdminDashboard.jsx
│   │   │   ├── AdminSlotManagement.jsx
│   │   │   └── AdminReports.jsx
│   │   ├── App.jsx
│   │   └── main.jsx
│   ├── .env
│   ├── vite.config.js
│   ├── tailwind.config.js
│   └── package.json
│
└── README.md
```

---

## 🔌 API Endpoints

### Authentication
```
POST /api/auth/register     - Register new user
POST /api/auth/login        - Login user
```

### Locations & Slots
```
GET  /api/locations              - Get all locations
GET  /api/locations/:id/slots    - Get slots by location
```

### Bookings
```
POST /api/bookings               - Create booking
GET  /api/bookings               - Get user bookings
POST /api/bookings/:id/checkout  - End booking (stop timer)
```

### Admin
```
GET    /api/admin/locations      - Get all locations
POST   /api/admin/slots          - Add new location
PUT    /api/admin/slots/:id      - Edit location
DELETE /api/admin/slots/:id      - Delete location

POST   /api/admin/slots/:id/add     - Add slots to location
PATCH  /api/admin/slots/:id/toggle  - Toggle slot status
DELETE /api/admin/slots/:id/delete  - Delete slot

GET  /api/admin/bookings         - Get all bookings
GET  /api/admin/statistics       - Get analytics
GET  /api/admin/users            - Get all users
```

---

## 🎨 Key Milestone 3 Features

### 1. Parking Timer
- ✅ Real-time duration tracking
- ✅ Auto-start on check-in
- ✅ Auto-stop on checkout
- ✅ Live display in dashboard

### 2. Payment Simulation
- ✅ Dynamic fee calculation
- ✅ Tiered pricing (₹20/hour)
- ✅ Cost summary before payment
- ✅ Dummy payment gateway
- ✅ Payment confirmation

### 3. Slot Management Panel
- ✅ Add new slots with location/ID
- ✅ Edit slot details
- ✅ Remove slots
- ✅ Visual status indicators
- ✅ Maintenance mode

### 4. Booking Overview
- ✅ Current bookings with timestamps
- ✅ Past bookings history
- ✅ Slot occupancy statistics
- ✅ Usage trend analysis

### 5. Monthly Usage Reports
- ✅ Total bookings metrics
- ✅ Peak hours identification
- ✅ Average duration calculation
- ✅ Day/week/month segmentation
- ✅ User type analysis

### 6. Export Functionality
- ✅ CSV format support
- ✅ JSON format support
- ✅ Date range filtering
- ✅ Slot ID filtering
- ✅ User filtering
- ✅ Status filtering

---

## 📊 Data Models

### Booking Schema
```javascript
{
  bookingId: String,
  userId: Number,
  locationId: Number,
  slotId: String,
  vehicleNumber: String,
  vehicleType: String,
  entryTime: Date,        // Timer start
  exitTime: Date,         // Timer stop
  duration: Number,       // Calculated hours
  status: String,         // active/completed/cancelled
  payment: {
    totalAmount: Number,
    paymentStatus: String
  }
}
```

---

## 🚀 Running the Project

### Development Mode
```bash
# Terminal 1 - Backend
cd backend
npm run dev

# Terminal 2 - Frontend
cd frontend
npm run dev
```

### Production Build
```bash
# Build frontend
cd frontend
npm run build

# Start backend
cd backend
npm start
```

---

## 🔒 Default Credentials

**Admin Account:**
- Email: admin@parking.com
- Password: admin123

**Test User:**
- Create your own account via registration

---

## 📝 Scripts

### Backend
```bash
npm run dev      # Start with nodemon
npm start        # Start production
```

### Frontend
```bash
npm run dev      # Start development
npm run build    # Build for production
npm run preview  # Preview build
```

---

## 🐛 Troubleshooting

**MongoDB not starting:**
```bash
sudo systemctl start mongod
```

**Port already in use:**
```bash
# Kill backend port
lsof -ti:5000 | xargs kill -9

# Kill frontend port
lsof -ti:5173 | xargs kill -9
```

**CORS errors:**
- Check backend `.env` has correct frontend URL
- Verify CORS settings in `server.js`

---

## 📈 Future Enhancements

- Mobile app (React Native)
- Email/SMS notifications
- Online payment integration (Razorpay/Stripe)
- Advanced analytics charts
- AI-based parking predictions
- IoT sensor integration
- Multi-language support
- Dark mode


**Made with ❤️ for Smart Parking Management**
