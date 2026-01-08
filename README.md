# EduPulse

EduPulse is a modern online learning platform built with React Native and Expo. Discover courses across multiple subjects, learn from expert instructors, track your learning journey, and share reviews with a sleek, intuitive interface.

## 🚀 Features

- **User Authentication**: Secure login and registration with hybrid authentication (DummyJSON API + local storage).
- **Course Discovery**: Browse and search through 30+ curated courses across multiple subjects.
- **Smart Search**: Search by course title, instructor name, or subject with real-time filtering.
- **Subject Categories**: Filter courses by Coding, Design, Business, Marketing, Science, and Arts.
- **Dynamic Home Screen**: 
  - Personalized greeting based on time of day
  - Featured "Course of the Day"
  - Trending courses carousel
  - Subject-based filtering
- **Detailed Course Pages**: 
  - High-quality course thumbnails
  - Video previews with YouTube integration
  - Course overview and learning outcomes
  - Expert instructor profiles
  - Community reviews and ratings
- **Personalized Learning Path**: 
  - Bookmark courses to "My Learning"
  - Track progress with status indicators (Want to Learn, Learning, Completed)
  - Smart recommendations based on your interests
- **Reviews & Ratings**: Rate courses and write personal reviews with an interactive 5-star system.
- **Instructor Profiles**: View detailed instructor credentials, expertise, and course offerings.
- **Modern UI/UX**: 
  - **Glassmorphism**: Elegant blur effects for a premium aesthetic
  - **Skeleton Loaders**: Smooth loading placeholders
  - **Subtle Haptics**: Tactile feedback for key interactions
  - **Smooth Animations**: LayoutAnimation for seamless transitions
- **Dark Mode Support**: Seamlessly toggle between light and dark themes.
- **Responsive Design**: Optimized for both iOS and Android devices.

## 🛠 Tech Stack

- **Framework**: [React Native](https://reactnative.dev/) with [Expo](https://expo.dev/)
- **State Management**: [Redux Toolkit](https://redux-toolkit.js.org/)
- **Navigation**: [React Navigation](https://reactnavigation.org/) (Stack, Drawer, and Bottom Tabs)
- **Animation**: [React Native Reanimated](https://docs.swmansion.com/react-native-reanimated/) & LayoutAnimation
- **Multimedia**: `react-native-youtube-iframe` for course video previews
- **Forms & Validation**: [Formik](https://formik.org/) & [Yup](https://github.com/jquense/yup)
- **UI Components**: 
  - `expo-image` for optimized image loading
  - `expo-linear-gradient` for gradient effects
  - `expo-blur` for glassmorphism effects
- **Icons**: [Feather Icons](https://feathericons.com/) via `react-native-feather`
- **Persistence**: [AsyncStorage](https://react-native-async-storage.github.io/async-storage/)
- **Haptic Feedback**: `expo-haptics`
- **Fonts**: Inter font family via `@expo-google-fonts/inter`
- **APIs Used**:
  - [DummyJSON](https://dummyjson.com/) (User authentication)
  - Mock data for courses, instructors, and reviews

## 📋 Prerequisites

Before you begin, ensure you have the following installed:
- [Node.js](https://nodejs.org/) (LTS version recommended, v16 or higher)
- [npm](https://www.npmjs.com/) or [yarn](https://yarnpkg.com/)
- [Expo Go](https://expo.dev/client) app on your physical device (iOS/Android) OR an emulator/simulator

## ⚙️ Installation

1. **Clone the repository:**
   ```bash
   git clone <repository-url>
   cd EduPulse
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

## 🏃 Running the Application

Start the Expo development server:

```bash
npm start
```

### On Mobile Device
Scan the QR code displayed in the terminal using:
- **Android**: Expo Go app
- **iOS**: Camera app (opens in Expo Go)

### On Emulator/Simulator
- **Android**: Press `a` in the terminal
- **iOS**: Press `i` in the terminal
- **Web**: Press `w` in the terminal (experimental)

## 📁 Project Structure

```text
EduPulse/
├── assets/                 # Images, icons, and splash screen
│   ├── icon.png
│   ├── splash-icon.png
│   ├── adaptive-icon.png
│   └── favicon.png
├── src/
│   ├── components/         # Reusable UI components
│   │   ├── common/         # Generic components
│   │   │   ├── CustomButton.js
│   │   │   ├── EmptyState.js
│   │   │   ├── LoadingSpinner.js
│   │   │   ├── SkeletonLoader.js
│   │   │   └── ThemeToggle.js
│   │   └── specific/       # Feature-specific components
│   │       └── CourseCard.js
│   ├── navigation/         # Navigation configuration
│   │   ├── AppNavigator.js
│   │   ├── AuthStack.js
│   │   ├── MainDrawer.js
│   │   └── MainTabs.js
│   ├── screens/            # Main application screens
│   │   ├── auth/           # Authentication screens
│   │   │   ├── LandingScreen.js
│   │   │   ├── LoginScreen.js
│   │   │   ├── OnboardingScreen.js
│   │   │   └── RegisterScreen.js
│   │   ├── home/           # Home and course screens
│   │   │   ├── HomeScreen.js
│   │   │   └── CourseDetailsScreen.js
│   │   ├── instructor/     # Instructor profile screens
│   │   │   └── InstructorDetailsScreen.js
│   │   ├── profile/        # User profile screens
│   │   │   ├── MyLearningScreen.js
│   │   │   └── ProfileScreen.js
│   │   └── recommendations/
│   │       └── RecommendationsScreen.js
│   ├── services/           # API services and business logic
│   │   └── api.js
│   ├── store/              # Redux store configuration
│   │   ├── store.js
│   │   ├── hooks.js
│   │   └── slices/
│   │       ├── authSlice.js
│   │       ├── historySlice.js
│   │       ├── learningSlice.js
│   │       ├── recentlyViewedSlice.js
│   │       └── reviewsSlice.js
│   ├── theme/              # Theming and styling
│   │   ├── colors.js
│   │   └── ThemeContext.js
│   └── utils/              # Helper functions
│       ├── images.js
│       └── validation.js
├── App.js                  # Root component
├── app.json                # Expo configuration
├── package.json            # Dependencies
└── README.md               # You are here!
```

## 🔑 Test Credentials

For testing the authentication flow, you can use credentials from the `TEST_CREDENTIALS.md` file.

### Quick Test Users:

**Pre-existing Test User (from DummyJSON):**
- **Email:** `[email protected]`
- **Username:** `emilys`
- **Password:** `emilyspass`

**Or Register a New Account:**
1. Go to the Register screen
2. Enter your name, email, and password (minimum 6 characters)
3. You'll be automatically logged in after registration

## 🎯 Key Features Explained

### Course Management
- **Browse**: Explore 30+ courses across 6 subject categories
- **Search**: Find courses by title, instructor, or subject
- **Filter**: View courses by specific subjects
- **Bookmark**: Save courses to "My Learning"
- **Track**: Update your learning status (Want to Learn → Learning → Completed)

### Video Integration
Each course includes a preview video powered by YouTube, allowing you to sample the teaching style before committing.

### Smart Recommendations
The recommendations screen suggests courses based on:
- Your recently viewed courses
- Your saved learning list
- Popular trending courses

### Reviews System
- Rate courses with a 5-star system
- Write detailed reviews
- Edit or delete your reviews anytime
- View community reviews from other learners

## 🎨 Theme Support

Toggle between light and dark themes with a single tap. The theme preference is persisted across app sessions.

## 📱 Supported Platforms

- ✅ iOS (iPhone & iPad)
- ✅ Android (Phones & Tablets)
- ⚠️ Web (Experimental support via Expo Web)

## 🔧 Development Scripts

```bash
# Start development server
npm start

# Run on Android device/emulator
npm run android

# Run on iOS simulator (macOS only)
npm run ios

# Run on web browser
npm run web
```

## 🌐 API Information

### Authentication
- **Base URL**: `https://dummyjson.com`
- **Endpoints**:
  - `POST /auth/login` - User login
  - Local AsyncStorage for registered users

### Course Data
All course data, instructors, and community reviews are currently mocked within the application. This allows the app to function fully offline after the initial authentication.

## 🚧 Known Limitations

- Course video previews require an internet connection
- YouTube videos may not play in all regions due to content restrictions
- Web platform support is experimental and may have limited functionality

## 📄 License

This project is licensed under the MIT License.

## 🙏 Acknowledgments

- Course thumbnail images from [Unsplash](https://unsplash.com/)
- Instructor profile images from [Unsplash](https://unsplash.com/)
- Authentication API powered by [DummyJSON](https://dummyjson.com/)
- Video previews powered by [YouTube](https://youtube.com/)
- Icons by [Feather Icons](https://feathericons.com/)

---

**Built with ❤️ using React Native and Expo**
