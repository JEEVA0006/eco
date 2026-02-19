# EcoTrack Deployment Guide

Complete guide for deploying EcoTrack to production.

## Table of Contents
1. [Backend Deployment](#backend-deployment)
2. [Database Setup](#database-setup)
3. [Frontend Deployment](#frontend-deployment)
4. [Environment Configuration](#environment-configuration)
5. [Monitoring & Maintenance](#monitoring--maintenance)

---

## Backend Deployment

### Option 1: Deploy to Railway

1. **Create Railway Account**
   - Visit https://railway.app
   - Sign up with GitHub

2. **Create New Project**
   ```bash
   # Install Railway CLI
   npm install -g @railway/cli
   
   # Login
   railway login
   
   # Initialize project
   cd backend
   railway init
   ```

3. **Configure Environment Variables**
   ```bash
   railway variables set MONGO_URI="your_mongodb_atlas_uri"
   railway variables set JWT_SECRET="your_secret_key"
   railway variables set NODE_ENV="production"
   ```

4. **Deploy**
   ```bash
   railway up
   ```

### Option 2: Deploy to Render

1. **Create Render Account**
   - Visit https://render.com
   - Sign up with GitHub

2. **Create Web Service**
   - Click "New +" → "Web Service"
   - Connect your GitHub repository
   - Select `backend` directory

3. **Configure Build Settings**
   - Build Command: `npm install`
   - Start Command: `npm start`

4. **Add Environment Variables**
   ```
   MONGO_URI=your_mongodb_atlas_uri
   JWT_SECRET=your_secret_key
   NODE_ENV=production
   PORT=5000
   ```

5. **Deploy**
   - Click "Create Web Service"

### Option 3: Deploy to Heroku

1. **Install Heroku CLI**
   ```bash
   npm install -g heroku
   ```

2. **Login and Create App**
   ```bash
   heroku login
   cd backend
   heroku create ecotrack-api
   ```

3. **Set Environment Variables**
   ```bash
   heroku config:set MONGO_URI="your_mongodb_atlas_uri"
   heroku config:set JWT_SECRET="your_secret_key"
   heroku config:set NODE_ENV="production"
   ```

4. **Deploy**
   ```bash
   git push heroku main
   ```

5. **Seed Database**
   ```bash
   heroku run npm run seed
   ```

---

## Database Setup

### MongoDB Atlas (Recommended)

1. **Create Account**
   - Visit https://www.mongodb.com/cloud/atlas
   - Sign up for free tier

2. **Create Cluster**
   - Choose cloud provider (AWS/GCP/Azure)
   - Select region closest to your users
   - Choose M0 (Free tier) for development

3. **Configure Network Access**
   - Go to "Network Access"
   - Add IP Address: `0.0.0.0/0` (Allow from anywhere)
   - Or add specific IPs for better security

4. **Create Database User**
   - Go to "Database Access"
   - Add new user with password
   - Grant "Read and write to any database" role

5. **Get Connection String**
   - Click "Connect" on your cluster
   - Choose "Connect your application"
   - Copy connection string
   - Replace `<password>` with your user password
   - Replace `<dbname>` with `ecotrack`

   Example:
   ```
   mongodb+srv://username:password@cluster0.xxxxx.mongodb.net/ecotrack?retryWrites=true&w=majority
   ```

6. **Seed Database**
   ```bash
   # Update .env with Atlas URI
   MONGO_URI=mongodb+srv://username:password@cluster0.xxxxx.mongodb.net/ecotrack
   
   # Run seeder
   npm run seed
   ```

---

## Frontend Deployment

### Android App

1. **Update API Endpoint**
   ```dart
   // lib/services/api_service.dart
   static const String baseUrl = 'https://your-api-domain.com/api';
   ```

2. **Configure App Signing**
   ```bash
   # Generate keystore
   keytool -genkey -v -keystore ~/ecotrack-key.jks -keyalg RSA -keysize 2048 -validity 10000 -alias ecotrack
   ```

3. **Update android/key.properties**
   ```properties
   storePassword=your_store_password
   keyPassword=your_key_password
   keyAlias=ecotrack
   storeFile=/path/to/ecotrack-key.jks
   ```

4. **Update android/app/build.gradle**
   ```gradle
   def keystoreProperties = new Properties()
   def keystorePropertiesFile = rootProject.file('key.properties')
   if (keystorePropertiesFile.exists()) {
       keystoreProperties.load(new FileInputStream(keystorePropertiesFile))
   }

   android {
       ...
       signingConfigs {
           release {
               keyAlias keystoreProperties['keyAlias']
               keyPassword keystoreProperties['keyPassword']
               storeFile keystoreProperties['storeFile'] ? file(keystoreProperties['storeFile']) : null
               storePassword keystoreProperties['storePassword']
           }
       }
       buildTypes {
           release {
               signingConfig signingConfigs.release
           }
       }
   }
   ```

5. **Build Release APK**
   ```bash
   flutter build apk --release
   ```

6. **Build App Bundle (for Play Store)**
   ```bash
   flutter build appbundle --release
   ```

7. **Distribute**
   - Upload to Google Play Console
   - Or distribute APK directly

### iOS App

1. **Update API Endpoint**
   ```dart
   // lib/services/api_service.dart
   static const String baseUrl = 'https://your-api-domain.com/api';
   ```

2. **Configure Xcode**
   ```bash
   cd ios
   pod install
   open Runner.xcworkspace
   ```

3. **Set Bundle Identifier**
   - In Xcode: Runner → General → Identity
   - Set unique bundle ID (e.g., com.yourcompany.ecotrack)

4. **Configure Signing**
   - Select your development team
   - Enable automatic signing

5. **Build Release**
   ```bash
   flutter build ios --release
   ```

6. **Archive and Upload**
   - In Xcode: Product → Archive
   - Upload to App Store Connect

---

## Environment Configuration

### Production Environment Variables

**Backend (.env)**
```env
# Server
PORT=5000
NODE_ENV=production

# Database
MONGO_URI=mongodb+srv://username:password@cluster.mongodb.net/ecotrack

# Security
JWT_SECRET=your_super_secure_random_string_here_min_32_chars

# Optional
CORS_ORIGIN=https://your-frontend-domain.com
```

### Security Best Practices

1. **Generate Strong JWT Secret**
   ```bash
   node -e "console.log(require('crypto').randomBytes(64).toString('hex'))"
   ```

2. **Enable CORS for Specific Origins**
   ```javascript
   // backend/server.js
   app.use(cors({
     origin: process.env.CORS_ORIGIN || '*'
   }));
   ```

3. **Use HTTPS in Production**
   - Railway/Render provide HTTPS automatically
   - For custom domains, use Let's Encrypt

4. **Rate Limiting**
   ```bash
   npm install express-rate-limit
   ```
   
   ```javascript
   const rateLimit = require('express-rate-limit');
   
   const limiter = rateLimit({
     windowMs: 15 * 60 * 1000, // 15 minutes
     max: 100 // limit each IP to 100 requests per windowMs
   });
   
   app.use('/api/', limiter);
   ```

---

## Monitoring & Maintenance

### Backend Monitoring

1. **Add Logging**
   ```bash
   npm install winston
   ```

2. **Health Check Endpoint**
   ```javascript
   // backend/server.js
   app.get('/health', (req, res) => {
     res.json({ status: 'ok', timestamp: new Date() });
   });
   ```

3. **Monitor with UptimeRobot**
   - Visit https://uptimerobot.com
   - Add HTTP(s) monitor for your API

### Database Monitoring

1. **MongoDB Atlas Monitoring**
   - View metrics in Atlas dashboard
   - Set up alerts for high CPU/memory usage

2. **Backup Strategy**
   - Atlas provides automatic backups
   - Configure backup schedule in Atlas

### Application Updates

1. **Backend Updates**
   ```bash
   # Pull latest changes
   git pull origin main
   
   # Install dependencies
   npm install
   
   # Deploy
   railway up  # or your deployment method
   ```

2. **Frontend Updates**
   ```bash
   # Update version in pubspec.yaml
   version: 1.0.1+2
   
   # Build new release
   flutter build apk --release
   
   # Distribute
   ```

### Performance Optimization

1. **Database Indexing**
   ```javascript
   // Add indexes for frequently queried fields
   UserSchema.index({ email: 1 });
   ActivitySchema.index({ user: 1, createdAt: -1 });
   ```

2. **API Caching**
   ```bash
   npm install node-cache
   ```

3. **Compression**
   ```bash
   npm install compression
   ```
   
   ```javascript
   const compression = require('compression');
   app.use(compression());
   ```

---

## Troubleshooting

### Common Issues

1. **MongoDB Connection Failed**
   - Check network access whitelist in Atlas
   - Verify connection string format
   - Ensure database user has correct permissions

2. **JWT Token Invalid**
   - Verify JWT_SECRET matches between environments
   - Check token expiration time

3. **CORS Errors**
   - Add frontend domain to CORS whitelist
   - Verify API URL in frontend

4. **Flutter Build Errors**
   - Run `flutter clean`
   - Delete `pubspec.lock` and run `flutter pub get`
   - Check Flutter version compatibility

### Support

For issues and questions:
- GitHub Issues: [repository-url]/issues
- Email: support@ecotrack.com
- Documentation: [docs-url]

---

## Checklist

Before going live:

- [ ] Backend deployed and accessible
- [ ] Database seeded with emission factors
- [ ] Environment variables configured
- [ ] HTTPS enabled
- [ ] CORS configured correctly
- [ ] Rate limiting enabled
- [ ] Monitoring set up
- [ ] Backup strategy in place
- [ ] Frontend API endpoint updated
- [ ] App signed for release
- [ ] Privacy policy added
- [ ] Terms of service added
- [ ] App store listings prepared
- [ ] Testing completed on production environment

---

**Deployment Complete! 🚀**
