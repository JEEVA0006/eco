# 📱 EcoTrack - Mobile APK Setup Guide

## ❌ Problem: Can't Login on Physical Device

The APK uses `localhost` which only works on emulator, not physical devices.

---

## ✅ Solution: Update API URL

### **Step 1: Find Your Computer's IP Address**

**Windows:**
```bash
ipconfig
```

**Look for:** `IPv4 Address` under your WiFi or Ethernet adapter

**Example output:**
```
Wireless LAN adapter Wi-Fi:
   IPv4 Address. . . . . . . . . . . : 192.168.1.105
```

**Your IP is:** `192.168.1.105` (yours will be different)

---

### **Step 2: Update API URL**

Edit `eco_track/lib/services/api_service.dart`:

**Change from:**
```dart
static const String baseUrl = 'http://localhost:5000/api';
```

**Change to:** (replace with YOUR IP)
```dart
static const String baseUrl = 'http://192.168.1.105:5000/api';
```

---

### **Step 3: Make Sure Backend is Accessible**

#### **A. Allow Backend Through Firewall**

1. Open **Windows Defender Firewall**
2. Click **"Allow an app through firewall"**
3. Click **"Change settings"**
4. Click **"Allow another app"**
5. Browse to: `C:\Program Files\nodejs\node.exe`
6. Check both **Private** and **Public** networks
7. Click **OK**

#### **B. Or Temporarily Disable Firewall (Testing Only)**

1. Open **Windows Defender Firewall**
2. Click **"Turn Windows Defender Firewall on or off"**
3. Select **"Turn off"** for Private network
4. Click **OK**

**⚠️ Remember to turn it back on after testing!**

---

### **Step 4: Ensure Phone and Computer on Same Network**

- Both must be connected to the **same WiFi network**
- Check your phone's WiFi settings
- Check your computer's WiFi settings

---

### **Step 5: Rebuild APK**

```bash
cd C:\Users\Student\Desktop\eco\eco_track

# Clean previous build
flutter clean

# Get dependencies
flutter pub get

# Build new APK with updated IP
flutter build apk --release
```

**New APK location:**
```
eco_track\build\app\outputs\flutter-apk\app-release.apk
```

---

### **Step 6: Transfer and Install New APK**

1. **Copy new APK to phone**
2. **Uninstall old app** (if installed)
3. **Install new APK**

---

### **Step 7: Start Backend on Computer**

```bash
cd C:\Users\Student\Desktop\eco\backend
npm start
```

**Make sure you see:**
```
Server is running in development mode on port 5000
MongoDB Connected...
```

---

### **Step 8: Test Connection from Phone**

1. Open **Chrome browser** on your phone
2. Go to: `http://YOUR_IP:5000` (replace with your IP)
3. You should see: **"EcoTrack Backend is running!"**

**If you see this, the connection works!** ✅

**If you don't see this:**
- Check firewall settings
- Verify both devices on same WiFi
- Verify backend is running
- Verify IP address is correct

---

## 🔧 Quick Fix Commands

```bash
# 1. Find your IP
ipconfig

# 2. Update eco_track/lib/services/api_service.dart
# Change: http://localhost:5000/api
# To: http://YOUR_IP:5000/api

# 3. Rebuild APK
cd C:\Users\Student\Desktop\eco\eco_track
flutter clean
flutter build apk --release

# 4. Start backend
cd C:\Users\Student\Desktop\eco\backend
npm start

# 5. Install new APK on phone
```

---

## 📝 Example Configuration

**If your IP is `192.168.1.105`:**

```dart
// eco_track/lib/services/api_service.dart
class ApiService {
  static const String baseUrl = 'http://192.168.1.105:5000/api';
  final storage = FlutterSecureStorage();
  // ... rest of code
}
```

---

## 🧪 Testing Checklist

Before installing APK:

- [ ] Found computer's IP address
- [ ] Updated API URL in api_service.dart
- [ ] Rebuilt APK with `flutter build apk --release`
- [ ] Backend is running on computer
- [ ] Phone and computer on same WiFi
- [ ] Firewall allows Node.js
- [ ] Can access `http://YOUR_IP:5000` from phone browser

---

## 🚨 Common Issues

### **Issue 1: "Connection refused" or "Network error"**

**Cause:** Firewall blocking connection

**Solution:**
1. Allow Node.js through firewall (see Step 3A above)
2. Or temporarily disable firewall for testing

### **Issue 2: "Unable to connect to server"**

**Cause:** Wrong IP address or backend not running

**Solution:**
1. Verify IP with `ipconfig`
2. Check backend is running: `npm start`
3. Test in phone browser: `http://YOUR_IP:5000`

### **Issue 3: "Invalid credentials" but credentials are correct**

**Cause:** Connecting to wrong backend or database not seeded

**Solution:**
```bash
cd backend
npm run seed
npm start
```

### **Issue 4: Phone and computer on different networks**

**Cause:** Phone on mobile data or different WiFi

**Solution:**
1. Connect phone to same WiFi as computer
2. Disable mobile data on phone
3. Verify both on same network

---

## 🌐 Alternative: Deploy Backend Online

If local connection doesn't work, deploy backend to cloud:

### **Option 1: Railway (Free)**

1. Go to https://railway.app
2. Sign up with GitHub
3. Deploy backend folder
4. Get deployment URL (e.g., `https://ecotrack.railway.app`)
5. Update API URL in Flutter:
```dart
static const String baseUrl = 'https://ecotrack.railway.app/api';
```
6. Rebuild APK

### **Option 2: Render (Free)**

1. Go to https://render.com
2. Sign up
3. Create new Web Service
4. Connect GitHub repo
5. Deploy backend
6. Update API URL with Render URL
7. Rebuild APK

---

## 📱 Final Steps

1. **Update API URL** with your computer's IP
2. **Rebuild APK**: `flutter build apk --release`
3. **Start backend**: `npm start`
4. **Install APK** on phone
5. **Login** with test@example.com / test123

---

## ✅ Success Indicators

When everything works:

- ✅ Backend shows: "Server is running on port 5000"
- ✅ Phone browser shows: "EcoTrack Backend is running!"
- ✅ App connects and shows login screen
- ✅ Can login with test credentials
- ✅ Can log activities
- ✅ Activities appear in history

---

**Follow these steps and your APK will work on your phone!** 📱✨
