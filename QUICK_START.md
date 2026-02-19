# EcoTrack Quick Start Guide

Get EcoTrack running in 5 minutes!

## Prerequisites Check

```bash
# Check Node.js (need v14+)
node --version

# Check MongoDB (need v4.4+)
mongod --version

# Check Flutter (need v3.0+)
flutter --version
```

## 1. Clone & Setup Backend (2 minutes)

```bash
# Navigate to backend
cd backend

# Install dependencies
npm install

# Start MongoDB (if local)
# Windows: net start MongoDB
# Mac: brew services start mongodb-community
# Linux: sudo systemctl start mongod

# Seed database with sample data
npm run seed

# Start server
npm start
```

✅ Backend running at `http://localhost:5000`

## 2. Setup Frontend (2 minutes)

```bash
# Open new terminal
cd eco_track

# Install dependencies
flutter pub get

# For Android Emulator, update API URL:
# Edit lib/services/api_service.dart
# Change: static const String baseUrl = 'http://10.0.2.2:5000/api';

# Run app
flutter run
```

✅ App running on emulator/device

## 3. Test the App (1 minute)

### Option A: Use Test User (Fastest)
After seeding, a test user is automatically created:

**Email:** `test@example.com`  
**Password:** `test123`

1. Open app
2. Click "Login"
3. Enter the credentials above
4. Start logging activities!

### Option B: Register a New User
1. Open app
2. Click "Register"
3. Fill form:
   - Name: Test User
   - Email: test@example.com
   - Password: test123
   - Country: USA
   - City: New York
   - Lifestyle: student
   - Goal: reduce 20%
4. Click "Register"

### Log Your First Activity
1. Navigate to Dashboard
2. Click "Log Activity"
3. Select:
   - Type: transportation
   - Category: car
   - Value: 10 (km)
4. Click "Log Activity"

### View Your Impact
- Check Dashboard for CO₂ emissions
- View Eco Score
- Check Suggestions tab

## Quick Commands Reference

### Backend
```bash
# Start server
npm start

# Seed database
npm run seed

# Clear database
npm run seed:destroy

# View logs
# Check terminal output
```

### Frontend
```bash
# Run on specific device
flutter devices
flutter run -d <device-id>

# Hot reload
# Press 'r' in terminal

# Hot restart
# Press 'R' in terminal

# Clear cache
flutter clean
flutter pub get
```

## Common Issues & Fixes

### Issue: "Cannot connect to MongoDB"
```bash
# Check if MongoDB is running
# Windows: services.msc → MongoDB
# Mac: brew services list
# Linux: sudo systemctl status mongod

# Start MongoDB
# Windows: net start MongoDB
# Mac: brew services start mongodb-community
# Linux: sudo systemctl start mongod
```

### Issue: "Port 5000 already in use"
```bash
# Change port in backend/.env
PORT=5001

# Update Flutter API URL
# lib/services/api_service.dart
static const String baseUrl = 'http://localhost:5001/api';
```

### Issue: "Flutter app can't connect to API"
```bash
# For Android Emulator
# Use: http://10.0.2.2:5000/api

# For iOS Simulator
# Use: http://localhost:5000/api

# For Physical Device
# Find your computer's IP
# Windows: ipconfig
# Mac/Linux: ifconfig
# Use: http://YOUR_IP:5000/api
```

### Issue: "Emission factor not found"
```bash
# Re-seed database
cd backend
npm run seed
```

## Test API with cURL

```bash
# Register user
curl -X POST http://localhost:5000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Test User",
    "email": "test@example.com",
    "password": "test123",
    "location": {"country": "USA", "city": "NYC"},
    "lifestyleType": "student",
    "sustainabilityGoal": "reduce 20%"
  }'

# Login (save the token)
curl -X POST http://localhost:5000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email": "test@example.com", "password": "test123"}'

# Log activity (replace YOUR_TOKEN)
curl -X POST http://localhost:5000/api/activities \
  -H "Content-Type: application/json" \
  -H "x-auth-token: YOUR_TOKEN" \
  -d '{
    "activityType": "transportation",
    "details": {"category": "car", "value": 10, "unit": "km"}
  }'

# Get dashboard (replace YOUR_TOKEN)
curl http://localhost:5000/api/dashboard \
  -H "x-auth-token: YOUR_TOKEN"
```

## Next Steps

1. **Explore Features**
   - Log different activity types
   - Check weekly trends
   - View personalized suggestions
   - Track your streak

2. **Customize**
   - Add more emission factors (backend/seeder.js)
   - Create custom suggestions
   - Modify UI theme (eco_track/lib/main.dart)

3. **Deploy**
   - See DEPLOYMENT_GUIDE.md
   - Deploy backend to Railway/Render
   - Build mobile app for distribution

## Development Tips

### Backend Development
```bash
# Watch mode (auto-restart on changes)
npm install -g nodemon
nodemon server.js

# Test endpoints
# Use Postman or Insomnia
# Import API_DOCUMENTATION.md
```

### Frontend Development
```bash
# Hot reload is automatic
# Just save files and see changes

# Debug mode
flutter run --debug

# Profile mode
flutter run --profile

# Check for issues
flutter doctor
```

## Project Structure Quick Reference

```
backend/
├── src/
│   ├── controllers/    # Business logic
│   ├── models/         # Database schemas
│   ├── routes/         # API endpoints
│   ├── middleware/     # Auth, validation
│   └── utils/          # Helper functions
├── server.js           # Entry point
└── seeder.js           # Database seeder

eco_track/
├── lib/
│   ├── screens/        # UI pages
│   ├── services/       # API calls
│   ├── models/         # Data models
│   └── main.dart       # Entry point
└── pubspec.yaml        # Dependencies
```

## Support

- 📖 Full Documentation: README.md
- 🚀 Deployment: DEPLOYMENT_GUIDE.md
- 🔌 API Reference: backend/API_DOCUMENTATION.md
- 🐛 Issues: [GitHub Issues]
- 💬 Discussions: [GitHub Discussions]

---

**Happy Coding! 🌱**
