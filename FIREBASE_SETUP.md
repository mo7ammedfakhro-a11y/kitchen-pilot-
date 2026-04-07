# Firebase Setup Guide

Your Kitchen Pilot app is now configured to use Firebase for authentication and data storage! Follow these steps to complete the setup:

## Step 1: Create a Firebase Project

1. Go to [Firebase Console](https://console.firebase.google.com/)
2. Click "Add project" or select an existing project
3. Follow the setup wizard (you can skip Google Analytics for now)

## Step 2: Enable Authentication

1. In your Firebase project, go to **Authentication** > **Get Started**
2. Click **Sign-in method** tab
3. Enable **Email/Password** authentication
4. Click **Save**

## Step 3: Create Firestore Database

1. Go to **Firestore Database** in the left sidebar
2. Click **Create database**
3. Choose **Start in test mode** (for development)
4. Select a location closest to your users
5. Click **Enable**

## Step 4: Set Up Security Rules (Important!)

1. Go to **Firestore Database** > **Rules** tab
2. Replace the default rules with:

```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /userData/{userId} {
      // Users can only read/write their own data
      allow read, write: if request.auth != null && request.auth.uid == userId;
    }
  }
}
```

3. Click **Publish**

## Step 5: Add Your Mobile App to Firebase

### For iOS (iPhone/iPad):

1. Go to **Project Settings** (gear icon) > **General** tab
2. Scroll down to **Your apps** section
3. Click the **iOS** icon (🍎) to add an iOS app
4. Enter your **Bundle ID** (e.g., `com.yourcompany.kitchenpilot`)
   - You can find this in Xcode under your project settings
5. Register the app
6. Download the `GoogleService-Info.plist` file
7. Add it to your iOS project in Xcode (drag into the project root)

### For Android:

1. Go to **Project Settings** (gear icon) > **General** tab
2. Scroll down to **Your apps** section
3. Click the **Android** icon (🤖) to add an Android app
4. Enter your **Package name** (e.g., `com.yourcompany.kitchenpilot`)
   - You can find this in `android/app/build.gradle` under `applicationId`
5. Enter your app nickname (optional)
6. Register the app
7. Download the `google-services.json` file
8. Place it in `android/app/` directory of your React Native project

### For Web (if you also want web support):

1. Click the **Web** icon (`</>`) to add a web app
2. Register your app (you can name it "Kitchen Pilot Web")
3. Copy the `firebaseConfig` object

## Step 6: Update Your Firebase Config

### For React Native Mobile App:

The Firebase config is automatically loaded from:
- **iOS**: `GoogleService-Info.plist` (no manual config needed)
- **Android**: `google-services.json` (no manual config needed)

However, if you're using React Native Firebase, you may need to initialize it. Update `/services/firebase.ts`:

```typescript
import { initializeApp, getApps } from 'firebase/app';
import { getAuth, initializeAuth, getReactNativePersistence } from 'firebase/auth';
import { getFirestore } from 'firebase/firestore';
import AsyncStorage from '@react-native-async-storage/async-storage';

// For React Native, Firebase auto-detects config from google-services.json / GoogleService-Info.plist
// But you can also manually configure:
const firebaseConfig = {
  apiKey: "YOUR_API_KEY",
  authDomain: "YOUR_PROJECT_ID.firebaseapp.com",
  projectId: "YOUR_PROJECT_ID",
  storageBucket: "YOUR_PROJECT_ID.appspot.com",
  messagingSenderId: "YOUR_MESSAGING_SENDER_ID",
  appId: "YOUR_APP_ID"
};

// Initialize Firebase
const app = getApps().length === 0 ? initializeApp(firebaseConfig) : getApps()[0];

// Initialize Auth with AsyncStorage persistence
const auth = initializeAuth(app, {
  persistence: getReactNativePersistence(AsyncStorage)
});

export const db = getFirestore(app);
export { auth };
export default app;
```

### For Web App:

1. Open `/services/firebase.ts` in your project
2. Replace the placeholder values with your actual Firebase config:

```typescript
const firebaseConfig = {
  apiKey: "YOUR_API_KEY",
  authDomain: "YOUR_PROJECT_ID.firebaseapp.com",
  projectId: "YOUR_PROJECT_ID",
  storageBucket: "YOUR_PROJECT_ID.appspot.com",
  messagingSenderId: "YOUR_MESSAGING_SENDER_ID",
  appId: "YOUR_APP_ID"
};
```

## Step 7: Install React Native Dependencies (For Mobile)

If you're building a mobile app with React Native, install these packages:

```bash
npm install @react-native-firebase/app @react-native-firebase/auth @react-native-firebase/firestore
npm install @react-native-async-storage/async-storage

# For iOS
cd ios && pod install && cd ..
```

## Step 8: Test Your Setup

### For Mobile App:
1. Run your React Native app:
   - **iOS**: `npx react-native run-ios`
   - **Android**: `npx react-native run-android`
2. You should see a login/signup screen
3. Create a new account
4. Your data will now be stored in Firebase!

### For Web App:
1. Start your dev server: `npm run dev`
2. Open your app in the browser
3. You should see a login/signup screen
4. Create a new account
5. Your data will now be stored in Firebase!

## Features Now Available

✅ **User Authentication** - Sign up and sign in with email/password
✅ **Cloud Storage** - All your data is stored in Firebase Firestore
✅ **Multi-Device Access** - Access your data from any device
✅ **Secure** - Each user can only access their own data

## Troubleshooting

- **"Firebase: Error (auth/invalid-api-key)"**: Make sure you copied the correct API key from Firebase Console
- **"Permission denied"**: Check your Firestore security rules
- **Data not saving**: Verify Firestore is enabled and security rules are published

## Converting Your Web App to React Native

If you want to convert your current React web app to a mobile app:

1. **Install React Native CLI**:
   ```bash
   npm install -g react-native-cli
   npx react-native init KitchenPilotMobile
   ```

2. **Copy your components** from `components/` to the new React Native project

3. **Update imports**:
   - Replace `lucide-react` with `react-native-vector-icons` or `@expo/vector-icons`
   - Replace HTML elements (`div`, `button`, etc.) with React Native components (`View`, `TouchableOpacity`, etc.)
   - Replace CSS classes with React Native `StyleSheet`

4. **Use React Native Firebase** instead of web Firebase SDK

5. **Alternative: Use Expo** (easier for beginners):
   ```bash
   npx create-expo-app KitchenPilotMobile
   npm install firebase
   ```

## Next Steps

- Consider enabling additional authentication methods (Google, Facebook, Apple Sign-In, etc.)
- Set up Firebase Hosting for web deployment
- Configure Firebase Analytics to track usage
- Set up Firebase Cloud Messaging for push notifications (mobile)
- Test on both iOS and Android devices

Happy cooking! 🍳📱

