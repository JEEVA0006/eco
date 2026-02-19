# EcoTrack - Troubleshooting Guide

## 🔍 Activities Not Showing in History

### Step 1: Check if MongoDB is Running

**Windows:**
```bash
# Check if MongoDB service is running
net start | findstr MongoDB

# If not running, start it
net start MongoDB
```

**Mac:**
```bash
brew services list
# If not running
brew services start mongodb-community
```

**Linux:**
```bash
sudo systemctl status mongod
# If not running
sudo systemctl start mongod
```

### Step 2: Test MongoDB Connection

```bash
cd backend
node test-connection.js
```

**Expected output:**
```
✅ MongoDB Connected Successfully!

📦 Available Collections:
  - users
  - activities
  - emissionfactors
  - suggestions
  - achievements
  - userprogresses
```

### Step 3: Verify Backend is Running

```bash
cd backend
npm start
```

**Expected output:**
```
Server is running in development mode on port 5000
MongoDB Connected...
```

### Step 4: Check if Data Was Seeded

```bash
cd backend
npm run seed
```

**Expected output:**
```
Data Imported...

✅ Test User Created:
   Email: test@example.com
   Password: test123
```

### Step 5: Test API Manually

**Test logging an activity:**
```bash
# First, login to get token
curl -X POST http://localhost:5000/api/auth/login \
  -H "Content-Type: application/json" \
  -d "{\"email\":\"test@example.com\",\"password\":\"test123\"}"

# Copy the token from response, then:
curl -X POST http://localhost:5000/api/activities \
  -H "Content-Type: application/json" \
  -H "x-auth-token: YOUR_TOKEN_HERE" \
  -d "{\"activityType\":\"transportation\",\"details\":{\"category\":\"car\",\"value\":10,\"unit\":\"km\"}}"
```

**Expected response:**
```json
{
  "activity": {
    "_id": "...",
    "activityType": "transportation",
    "details": {
      "category": "car",
      "value": 10,
      "unit": "km"
    },
    "co2Emissions": 2.1,
    "createdAt": "..."
  },
  "newAchievements": []
}
```

### Step 6: Check Flutter Logs

When logging an activity, check the Flutter console for:

```
🔵 Logging activity...
Token: eyJhbGciOiJIUzI1NiI...
Data: {activityType: transportation, details: {...}}
Response status: 200
Response body: {"activity":{...}}
✅ Activity logged successfully
```

**If you see errors:**
- Status 401: Token invalid or expired (login again)
- Status 400: Invalid data format
- Status 500: Server error (check backend logs)
- Connection refused: Backend not running

### Step 7: Verify API URL in Flutter

Check `eco_track/lib/services/api_service.dart`:

```dart
// For Android Emulator
static const String baseUrl = 'http://10.0.2.2:5000/api';

// For iOS Simulator
static const String baseUrl = 'http://localhost:5000/api';

// For Physical Device (replace with your computer's IP)
static const String baseUrl = 'http://192.168.1.X:5000/api';
```

**Find your IP:**
- Windows: `ipconfig`
- Mac/Linux: `ifconfig`

## 🐛 Common Issues & Solutions

### Issue 1: "No activities yet" in History

**Cause:** Activities not being saved to database

**Solution:**
1. Check MongoDB is running
2. Check backend logs for errors
3. Verify emission factors are seeded
4. Try logging activity via API (Step 5 above)

### Issue 2: CO₂ Calculation Shows 0 or NaN

**Cause:** Emission factor not found

**Solution:**
```bash
cd backend
npm run seed:destroy
npm run seed
```

### Issue 3: "Failed to log activity" Error

**Cause:** Backend not reachable or token expired

**Solution:**
1. Restart backend: `npm start`
2. Logout and login again in app
3. Check API URL matches your setup

### Issue 4: Activities Logged but Not Showing

**Cause:** Frontend not refreshing or fetching wrong user

**Solution:**
1. Pull to refresh on History screen
2. Logout and login again
3. Check backend logs for user ID

### Issue 5: "Token is not valid" Error

**Cause:** JWT token expired or invalid

**Solution:**
1. Logout from app
2. Login again
3. Token will be refreshed

## 📊 Debug Checklist

Run through this checklist:

- [ ] MongoDB is running
- [ ] Backend is running on port 5000
- [ ] Database is seeded (emission factors exist)
- [ ] Test user exists (test@example.com)
- [ ] Can login successfully
- [ ] API URL is correct in Flutter app
- [ ] Token is being saved (check Flutter logs)
- [ ] Backend receives requests (check backend logs)
- [ ] Activities are saved to database

## 🔧 Quick Reset

If nothing works, do a complete reset:

```bash
# 1. Stop everything (Ctrl+C in all terminals)

# 2. Reset database
cd backend
npm run seed:destroy
npm run seed

# 3. Restart backend
npm start

# 4. In Flutter, clear app data
flutter clean
cd eco_track
flutter pub get

# 5. Restart app
flutter run

# 6. Login with test@example.com / test123

# 7. Log a test activity
```

## 📝 Enable Detailed Logging

### Backend Logging

Add to `backend/server.js`:
```javascript
app.use((req, res, next) => {
  console.log(`${new Date().toISOString()} - ${req.method} ${req.path}`);
  console.log('Body:', req.body);
  next();
});
```

### Flutter Logging

Already added! Check console for:
- 🔵 Blue dots: Info messages
- ✅ Green checks: Success
- ❌ Red X: Errors

## 🆘 Still Not Working?

1. **Check backend terminal** for error messages
2. **Check Flutter console** for error messages
3. **Verify MongoDB** is running and accessible
4. **Test API** with curl/Postman
5. **Check firewall** isn't blocking port 5000

## 📞 Quick Test Commands

```bash
# Test MongoDB
mongosh
use ecotrack
db.activities.find()

# Test Backend
curl http://localhost:5000

# Test Login
curl -X POST http://localhost:5000/api/auth/login \
  -H "Content-Type: application/json" \
  -d "{\"email\":\"test@example.com\",\"password\":\"test123\"}"
```

---

**If you follow these steps, you should be able to identify and fix the issue!**
