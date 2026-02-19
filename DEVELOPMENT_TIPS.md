# EcoTrack - Development Tips & Best Practices

## 🛠️ Development Environment Setup

### Recommended Tools

**Backend Development:**
- VS Code with extensions:
  - ESLint
  - Prettier
  - REST Client
  - MongoDB for VS Code
- Postman or Insomnia (API testing)
- MongoDB Compass (database GUI)
- Nodemon (auto-restart)

**Frontend Development:**
- VS Code with extensions:
  - Flutter
  - Dart
  - Flutter Widget Snippets
- Android Studio (Android development)
- Xcode (iOS development - Mac only)
- Flutter DevTools

### Quick Setup Commands

```bash
# Backend with auto-restart
npm install -g nodemon
cd backend
nodemon server.js

# Flutter with hot reload
cd eco_track
flutter run
# Press 'r' for hot reload
# Press 'R' for hot restart
```

## 💡 Common Development Tasks

### Adding a New Activity Type

1. **Add Emission Factor** (backend/seeder.js):
```javascript
{
  activityType: 'newtype',
  category: 'newcategory',
  factor: 1.5,
  unit: 'kgCO2/unit'
}
```

2. **Update Frontend** (eco_track/lib/screens/log_activity_screen.dart):
```dart
final Map<String, List<String>> _categories = {
  'newtype': ['newcategory', 'anothercategory'],
  // ... existing categories
};
```

3. **Re-seed Database**:
```bash
cd backend
npm run seed:destroy
npm run seed
```

### Creating a New Suggestion

**Add to seeder.js:**
```javascript
{
  title: 'Your Suggestion Title',
  description: 'Detailed description...',
  estimatedCo2Savings: 5,
  difficulty: 'Easy',
  estimatedCostSavings: 50,
  category: 'transportation',
  triggeringRule: {
    activityType: 'transportation',
    category: 'car',
    threshold: 20,
    period: 'week'
  }
}
```

### Adding a New Achievement

**Add to seeder.js:**
```javascript
{
  name: 'Achievement Name',
  description: 'What user needs to do',
  criteria: new Map([
    ['type', 'streak'],  // or 'points', 'activities', 'reduction'
    ['value', 30]
  ]),
  badgeIcon: '🏅',
  points: 100
}
```

**Update gamification logic** (backend/src/utils/gamification.js):
```javascript
// Add new achievement check in checkAchievements function
if (achievement.criteria.get('type') === 'newtype') {
  // Your logic here
  unlocked = true;
}
```

## 🐛 Debugging Tips

### Backend Debugging

**Enable detailed logging:**
```javascript
// Add to server.js
app.use((req, res, next) => {
  console.log(`${req.method} ${req.path}`, req.body);
  next();
});
```

**Test specific endpoint:**
```bash
# Using curl
curl -X POST http://localhost:5000/api/activities \
  -H "Content-Type: application/json" \
  -H "x-auth-token: YOUR_TOKEN" \
  -d '{"activityType":"transportation","details":{"category":"car","value":10}}'

# Using the test script
cd backend
bash scripts/test-api.sh
```

**Check MongoDB data:**
```bash
# Using MongoDB shell
mongosh
use ecotrack
db.activities.find().pretty()
db.users.find().pretty()
```

### Frontend Debugging

**Enable verbose logging:**
```dart
// Add to api_service.dart
print('Request: ${response.request}');
print('Response: ${response.body}');
```

**Check Flutter logs:**
```bash
flutter logs
```

**Debug network issues:**
```dart
// Test API connectivity
try {
  final response = await http.get(Uri.parse('$baseUrl/health'));
  print('API Status: ${response.statusCode}');
} catch (e) {
  print('Connection Error: $e');
}
```

## 🔧 Common Issues & Solutions

### Issue: "Cannot connect to MongoDB"

**Solution:**
```bash
# Check if MongoDB is running
# Windows
net start MongoDB

# Mac
brew services start mongodb-community

# Linux
sudo systemctl start mongod

# Verify connection
mongosh
```

### Issue: "JWT token invalid"

**Causes:**
1. Token expired (100 hours default)
2. JWT_SECRET mismatch
3. Token not sent in header

**Solution:**
```bash
# Generate new secret
node backend/scripts/generate-jwt-secret.js

# Update .env
JWT_SECRET=new_generated_secret

# Restart server
```

### Issue: "Emission factor not found"

**Solution:**
```bash
# Re-seed database
cd backend
npm run seed:destroy
npm run seed
```

### Issue: "Flutter app can't reach API"

**Solution:**
```dart
// Update baseUrl in lib/services/api_service.dart

// For Android Emulator
static const String baseUrl = 'http://10.0.2.2:5000/api';

// For iOS Simulator
static const String baseUrl = 'http://localhost:5000/api';

// For Physical Device (find your IP)
// Windows: ipconfig
// Mac/Linux: ifconfig
static const String baseUrl = 'http://192.168.1.X:5000/api';
```

### Issue: "CORS error"

**Solution:**
```javascript
// backend/server.js
const cors = require('cors');
app.use(cors({
  origin: '*', // or specific origin
  credentials: true
}));
```

## 🚀 Performance Optimization

### Backend Optimization

**Add database indexes:**
```javascript
// In model files
UserSchema.index({ email: 1 });
ActivitySchema.index({ user: 1, createdAt: -1 });
UserProgressSchema.index({ user: 1 });
```

**Enable compression:**
```bash
npm install compression
```

```javascript
// server.js
const compression = require('compression');
app.use(compression());
```

**Add caching:**
```bash
npm install node-cache
```

```javascript
const NodeCache = require('node-cache');
const cache = new NodeCache({ stdTTL: 600 }); // 10 minutes

// In controller
const cachedData = cache.get('key');
if (cachedData) return res.json(cachedData);
// ... fetch data
cache.set('key', data);
```

### Frontend Optimization

**Lazy loading:**
```dart
// Use lazy routes
routes: {
  '/dashboard': (context) => DashboardScreen(),
  // Load heavy screens on demand
}
```

**Image optimization:**
```dart
// Use cached network images
import 'package:cached_network_image/cached_network_image.dart';
```

**State management:**
```dart
// Use Provider for global state
import 'package:provider/provider.dart';
```

## 📝 Code Style Guidelines

### Backend (JavaScript)

```javascript
// Use async/await
exports.getActivities = async (req, res) => {
  try {
    const activities = await Activity.find({ user: req.user.id });
    res.json(activities);
  } catch (err) {
    console.error(err.message);
    res.status(500).send('Server Error');
  }
};

// Use descriptive variable names
const todayCo2Emissions = activities.reduce((sum, a) => sum + a.co2Emissions, 0);

// Add comments for complex logic
// Calculate eco score: lower emissions = higher score
const ecoScore = 100 - (totalCo2 / nationalAverage * 50);
```

### Frontend (Dart)

```dart
// Use meaningful widget names
class DashboardScreen extends StatefulWidget {
  @override
  _DashboardScreenState createState() => _DashboardScreenState();
}

// Extract reusable widgets
Widget _buildStatCard(String title, String value, IconData icon, Color color) {
  return Card(
    child: Column(
      children: [
        Icon(icon, color: color),
        Text(value),
        Text(title),
      ],
    ),
  );
}

// Use const constructors
const SizedBox(height: 16)
```

## 🧪 Testing Strategies

### Backend Testing

**Manual API testing:**
```bash
# Use the provided test script
cd backend
bash scripts/test-api.sh
```

**Unit testing setup:**
```bash
npm install --save-dev jest supertest
```

```javascript
// tests/auth.test.js
const request = require('supertest');
const app = require('../server');

describe('Auth Endpoints', () => {
  it('should register a new user', async () => {
    const res = await request(app)
      .post('/api/auth/register')
      .send({
        name: 'Test User',
        email: 'test@example.com',
        password: 'test123'
      });
    expect(res.statusCode).toEqual(200);
    expect(res.body).toHaveProperty('token');
  });
});
```

### Frontend Testing

**Widget testing:**
```dart
// test/widget_test.dart
testWidgets('Login page has email and password fields', (WidgetTester tester) async {
  await tester.pumpWidget(MyApp());
  
  expect(find.byType(TextField), findsNWidgets(2));
  expect(find.text('Login'), findsOneWidget);
});
```

**Integration testing:**
```bash
flutter test integration_test/
```

## 📊 Monitoring & Analytics

### Add Request Logging

```javascript
// backend/server.js
const morgan = require('morgan');
app.use(morgan('combined'));
```

### Track User Metrics

```javascript
// Add to controllers
const logUserAction = async (userId, action) => {
  console.log(`User ${userId} performed ${action} at ${new Date()}`);
  // Could save to analytics collection
};
```

### Monitor Performance

```javascript
// Add timing middleware
app.use((req, res, next) => {
  const start = Date.now();
  res.on('finish', () => {
    const duration = Date.now() - start;
    console.log(`${req.method} ${req.path} - ${duration}ms`);
  });
  next();
});
```

## 🔐 Security Best Practices

### Environment Variables

```bash
# Never commit .env files
# Use .env.example for documentation

# .env.example
PORT=5000
MONGO_URI=your_mongodb_uri_here
JWT_SECRET=generate_with_script
NODE_ENV=development
```

### Input Validation

```javascript
// Use express-validator
const { body, validationResult } = require('express-validator');

router.post('/activities',
  auth,
  [
    body('activityType').isIn(['transportation', 'food', 'energy', 'shopping', 'waste']),
    body('details.value').isNumeric().isFloat({ min: 0 })
  ],
  (req, res) => {
    const errors = validationResult(req);
    if (!errors.isEmpty()) {
      return res.status(400).json({ errors: errors.array() });
    }
    // Process request
  }
);
```

### Rate Limiting

```javascript
const rateLimit = require('express-rate-limit');

const limiter = rateLimit({
  windowMs: 15 * 60 * 1000, // 15 minutes
  max: 100 // limit each IP to 100 requests per windowMs
});

app.use('/api/', limiter);
```

## 🎨 UI/UX Tips

### Consistent Spacing

```dart
// Use consistent spacing values
const double smallSpacing = 8.0;
const double mediumSpacing = 16.0;
const double largeSpacing = 24.0;

SizedBox(height: mediumSpacing)
```

### Loading States

```dart
// Always show loading indicators
if (isLoading) {
  return Center(child: CircularProgressIndicator());
}
```

### Error Handling

```dart
// Show user-friendly error messages
try {
  await apiService.logActivity(data);
  ScaffoldMessenger.of(context).showSnackBar(
    SnackBar(content: Text('Activity logged successfully!')),
  );
} catch (e) {
  ScaffoldMessenger.of(context).showSnackBar(
    SnackBar(
      content: Text('Failed to log activity. Please try again.'),
      backgroundColor: Colors.red,
    ),
  );
}
```

## 📚 Learning Resources

### Backend
- Express.js docs: https://expressjs.com
- Mongoose docs: https://mongoosejs.com
- JWT docs: https://jwt.io

### Frontend
- Flutter docs: https://flutter.dev/docs
- Dart docs: https://dart.dev/guides
- Material Design: https://material.io

### Best Practices
- Clean Code by Robert Martin
- RESTful API design principles
- Flutter architecture patterns

## 🤝 Contributing Guidelines

### Before Committing

```bash
# Format code
# Backend
npm run format  # if configured

# Frontend
flutter format .

# Run tests
npm test
flutter test

# Check for issues
flutter analyze
```

### Commit Message Format

```
type(scope): subject

body

footer
```

Example:
```
feat(activities): add cycling activity type

- Added cycling to transportation categories
- Updated emission factor to 0 kgCO2/km
- Updated UI to show cycling option

Closes #123
```

## 🎯 Next Steps for Development

1. **Add more emission factors** for specific regions
2. **Implement AI suggestions** using OpenAI API
3. **Add social features** (friends, challenges)
4. **Create admin dashboard** for analytics
5. **Add push notifications** for streak reminders
6. **Implement data export** (PDF/CSV)
7. **Add dark mode** support
8. **Internationalization** (i18n) support

---

**Happy Coding! 🚀**

For questions or issues, refer to:
- README.md (overview)
- API_DOCUMENTATION.md (API reference)
- DEPLOYMENT_GUIDE.md (deployment)
- QUICK_START.md (getting started)
