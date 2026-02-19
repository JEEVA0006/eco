# EcoTrack - Carbon Footprint Tracking Application

A production-ready, scalable carbon footprint tracking application that helps users understand their daily climate impact and provides personalized eco-friendly alternatives.

## 🌍 Overview

EcoTrack enables users to:
- Track daily activities across transportation, food, energy, shopping, and waste
- Calculate real-time CO₂ emissions using standard emission factors
- Visualize trends with interactive charts
- Receive personalized eco-friendly suggestions
- Gamify sustainability with achievements, streaks, and leaderboards
- Monitor progress with an Eco Score (0-100)

## 🏗️ Architecture

### Tech Stack

**Backend:**
- Node.js + Express.js
- MongoDB (Mongoose ODM)
- JWT Authentication
- RESTful API

**Frontend:**
- Flutter (Mobile - iOS/Android)
- Provider for state management
- FL Chart for data visualization
- Secure storage for tokens

**Database:**
- MongoDB with 6 core collections
- Indexed for performance

## 📁 Project Structure

```
ecotrack/
├── backend/
│   ├── src/
│   │   ├── config/
│   │   │   └── db.js
│   │   ├── controllers/
│   │   │   ├── authController.js
│   │   │   ├── activitiesController.js
│   │   │   ├── dashboardController.js
│   │   │   ├── suggestionsController.js
│   │   │   └── progressController.js
│   │   ├── middleware/
│   │   │   └── auth.js
│   │   ├── models/
│   │   │   ├── User.js
│   │   │   ├── Activity.js
│   │   │   ├── EmissionFactor.js
│   │   │   ├── Suggestion.js
│   │   │   ├── Achievement.js
│   │   │   └── UserProgress.js
│   │   ├── routes/
│   │   │   ├── auth.js
│   │   │   ├── activities.js
│   │   │   ├── dashboard.js
│   │   │   ├── suggestions.js
│   │   │   └── progress.js
│   │   └── utils/
│   │       └── gamification.js
│   ├── .env
│   ├── server.js
│   ├── seeder.js
│   └── package.json
│
└── eco_track/ (Flutter)
    ├── lib/
    │   ├── models/
    │   │   └── activity.dart
    │   ├── screens/
    │   │   ├── landing_page.dart
    │   │   ├── login_page.dart
    │   │   ├── register_page.dart
    │   │   ├── dashboard_screen.dart
    │   │   ├── log_activity_screen.dart
    │   │   └── suggestions_screen.dart
    │   ├── services/
    │   │   └── api_service.dart
    │   └── main.dart
    └── pubspec.yaml
```

## 🚀 Getting Started

### Prerequisites

- Node.js (v14+)
- MongoDB (v4.4+)
- Flutter SDK (v3.0+)
- Android Studio / Xcode (for mobile development)

### Backend Setup

1. Navigate to backend directory:
```bash
cd backend
```

2. Install dependencies:
```bash
npm install
```

3. Configure environment variables:
```bash
# Edit backend/.env
PORT=5000
MONGO_URI=mongodb://localhost:27017/ecotrack
JWT_SECRET=your_super_secret_jwt_key_here
NODE_ENV=development
```

4. Seed the database with emission factors and suggestions:
```bash
npm run seed
```

5. Start the server:
```bash
npm start
```

Server will run on `http://localhost:5000`

### Frontend Setup

1. Navigate to Flutter directory:
```bash
cd eco_track
```

2. Install dependencies:
```bash
flutter pub get
```

3. Update API endpoint in `lib/services/api_service.dart`:
```dart
static const String baseUrl = 'http://YOUR_IP:5000/api';
// For Android emulator: http://10.0.2.2:5000/api
// For iOS simulator: http://localhost:5000/api
// For physical device: http://YOUR_LOCAL_IP:5000/api
```

4. Run the app:
```bash
flutter run
```

## 📊 Database Schema

### User
```javascript
{
  name: String,
  email: String (unique),
  password: String (hashed),
  location: { country, city },
  lifestyleType: Enum,
  sustainabilityGoal: String,
  implementedSuggestions: [ObjectId]
}
```

### Activity
```javascript
{
  user: ObjectId,
  activityType: Enum,
  details: { category, value, unit },
  co2Emissions: Number,
  timestamps: true
}
```

### EmissionFactor
```javascript
{
  activityType: String,
  category: String (unique),
  factor: Number,
  unit: String,
  source: String
}
```

### Suggestion
```javascript
{
  title: String,
  description: String,
  estimatedCo2Savings: Number,
  difficulty: Enum,
  estimatedCostSavings: Number,
  category: String,
  triggeringRule: Object
}
```

### UserProgress
```javascript
{
  user: ObjectId (unique),
  ecoScore: Number (0-100),
  level: Enum,
  greenPoints: Number,
  currentStreak: Number,
  longestStreak: Number,
  lastActivityDate: Date,
  achievements: [{ achievement, unlockedAt }]
}
```

### Achievement
```javascript
{
  name: String,
  description: String,
  criteria: Map,
  badgeIcon: String,
  points: Number
}
```

## 🔌 API Endpoints

### Authentication
- `POST /api/auth/register` - Register new user
- `POST /api/auth/login` - Login user

### Activities
- `POST /api/activities` - Log new activity
- `GET /api/activities` - Get user's activities
- `GET /api/activities/summary` - Get activity summary

### Dashboard
- `GET /api/dashboard` - Get dashboard data (today's CO₂, weekly trend)

### Suggestions
- `GET /api/suggestions` - Get personalized suggestions
- `POST /api/suggestions/:id/implement` - Mark suggestion as implemented

### Progress
- `GET /api/progress` - Get user progress (eco score, level, achievements)
- `GET /api/progress/leaderboard` - Get top 10 users

## 🎮 Gamification Features

### Eco Score (0-100)
Calculated based on user's emissions vs. national average:
- 70-100: Excellent (Green)
- 40-69: Good (Orange)
- 0-39: Needs Improvement (Red)

### Levels
- Beginner (0-99 points)
- Eco Warrior (100-499 points)
- Climate Champion (500+ points)

### Achievements
- First Step: Log first activity (10 points)
- Week Warrior: 7-day streak (50 points)
- Eco Champion: 500 green points (100 points)
- Carbon Cutter: 20% reduction (75 points)

### Streaks
- Daily activity logging maintains streak
- Missing a day resets streak to 0
- Longest streak is tracked

## 🧮 Emission Factors

### Transportation (kgCO₂/km)
- Car: 0.21
- Bus: 0.05
- Train: 0.04
- Bike/Walking: 0
- Flight (short): 0.25
- Flight (long): 0.15

### Food (kgCO₂/meal)
- Beef: 7.0
- Chicken: 2.0
- Vegetarian: 0.5
- Vegan: 0.3
- Dairy-heavy: 1.5
- Processed: 1.2

### Energy
- Electricity: 0.5 kgCO₂/kWh
- AC/Heater: 2.0 kgCO₂/hour

### Shopping
- Clothes: 10 kgCO₂/item
- Electronics: 50 kgCO₂/item
- Household: 5 kgCO₂/item

### Waste
- Recycled: -0.5 kgCO₂/kg (carbon credit)
- Non-recycled: 0.8 kgCO₂/kg

## 🔒 Security Features

- JWT-based authentication
- Password hashing with bcrypt (10 salt rounds)
- Secure token storage (Flutter Secure Storage)
- Protected API routes with auth middleware
- Input validation
- CORS enabled

## 🚢 Deployment

### Backend Deployment (Heroku/Railway/Render)

1. Set environment variables on platform
2. Connect MongoDB Atlas
3. Deploy from Git repository

### Frontend Deployment

**Android:**
```bash
flutter build apk --release
```

**iOS:**
```bash
flutter build ios --release
```

## 🧪 Testing

### Backend
```bash
# Test API endpoints
curl -X POST http://localhost:5000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{"name":"Test User","email":"test@example.com","password":"test123"}'
```

### Frontend
```bash
flutter test
```

## 📈 Future Enhancements

- [ ] AI Assistant integration (OpenAI/Gemini)
- [ ] Carbon offset marketplace
- [ ] Receipt scanner (OCR)
- [ ] Location-based emission factors
- [ ] Push notifications
- [ ] Social features (friends, challenges)
- [ ] Admin analytics dashboard
- [ ] Multi-language support
- [ ] Dark mode
- [ ] Export data (PDF/CSV)

## 🤝 Contributing

1. Fork the repository
2. Create feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit changes (`git commit -m 'Add AmazingFeature'`)
4. Push to branch (`git push origin feature/AmazingFeature`)
5. Open Pull Request

## 📄 License

This project is licensed under the MIT License.

## 👥 Authors

EcoTrack Development Team

## 🙏 Acknowledgments

- Emission factors based on EPA and IPCC data
- UI/UX inspired by modern sustainability apps
- Community feedback and testing

---

**Built with ❤️ for a sustainable future 🌱**
