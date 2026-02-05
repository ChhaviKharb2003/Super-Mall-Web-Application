# Firebase Setup Instructions

## Step 1: Create Firebase Project

1. Go to [Firebase Console](https://console.firebase.google.com/)
2. Click "Add Project"
3. Enter project name: `supermall-web-app` (or your preferred name)
4. Choose whether to enable Google Analytics (optional)
5. Click "Create Project"

## Step 2: Register Web App

1. In your Firebase project, click the web icon (</>)
2. Enter app nickname: `SuperMall Web App`
3. Check "Also set up Firebase Hosting"
4. Click "Register app"
5. Copy the Firebase configuration object

## Step 3: Update Firebase Configuration

1. Open `js/firebase-config.js`
2. Replace the configuration with your credentials:

```javascript
const firebaseConfig = {
    apiKey: "YOUR_API_KEY",
    authDomain: "YOUR_PROJECT_ID.firebaseapp.com",
    projectId: "YOUR_PROJECT_ID",
    storageBucket: "YOUR_PROJECT_ID.appspot.com",
    messagingSenderId: "YOUR_MESSAGING_SENDER_ID",
    appId: "YOUR_APP_ID"
};
```

## Step 4: Enable Firebase Authentication

1. In Firebase Console, go to "Authentication"
2. Click "Get Started"
3. Go to "Sign-in method" tab
4. Enable "Email/Password"
5. Click "Save"

## Step 5: Create Firestore Database

1. In Firebase Console, go to "Firestore Database"
2. Click "Create database"
3. Choose "Start in test mode" (for development)
4. Select a location (choose closest to your users)
5. Click "Enable"

## Step 6: Set Up Firestore Security Rules

1. In Firestore Database, go to "Rules" tab
2. Replace the rules with:

```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    // Allow read access to all users
    match /{document=**} {
      allow read: if true;
    }
    
    // Allow write access only to authenticated users
    match /shops/{shopId} {
      allow write: if request.auth != null;
    }
    
    match /products/{productId} {
      allow write: if request.auth != null;
    }
    
    match /offers/{offerId} {
      allow write: if request.auth != null;
    }
    
    match /categories/{categoryId} {
      allow write: if request.auth != null;
    }
    
    match /floors/{floorId} {
      allow write: if request.auth != null;
    }
    
    match /users/{userId} {
      allow read, write: if request.auth != null && request.auth.uid == userId;
    }
    
    match /logs/{logId} {
      allow write: if request.auth != null;
      allow read: if request.auth != null;
    }
  }
}
```

3. Click "Publish"

## Step 7: Set Up Firebase Storage

1. In Firebase Console, go to "Storage"
2. Click "Get started"
3. Start in test mode (for development)
4. Click "Next" and "Done"

## Step 8: Set Up Storage Security Rules

1. In Storage, go to "Rules" tab
2. Replace the rules with:

```javascript
rules_version = '2';
service firebase.storage {
  match /b/{bucket}/o {
    match /shops/{allPaths=**} {
      allow read: if true;
      allow write: if request.auth != null
                   && request.resource.size < 5 * 1024 * 1024
                   && request.resource.contentType.matches('image/.*');
    }
    
    match /products/{allPaths=**} {
      allow read: if true;
      allow write: if request.auth != null
                   && request.resource.size < 5 * 1024 * 1024
                   && request.resource.contentType.matches('image/.*');
    }
  }
}
```

3. Click "Publish"

## Step 9: Create Admin User

1. In Firebase Console, go to "Authentication"
2. Go to "Users" tab
3. Click "Add user"
4. Enter email: `admin@supermall.com`
5. Enter password: `admin123` (change this in production!)
6. Click "Add user"

## Step 10: Create Firestore Indexes (Optional but Recommended)

1. In Firestore Database, go to "Indexes" tab
2. Click "Add index"
3. Create indexes for:

**shops index:**
- Collection: `shops`
- Fields: `category` (Ascending), `createdAt` (Descending)

**products index:**
- Collection: `products`
- Fields: `category` (Ascending), `price` (Ascending)

**offers index:**
- Collection: `offers`
- Fields: `isActive` (Ascending), `createdAt` (Descending)

## Step 11: Set Up Firebase Hosting (Optional)

1. Install Firebase CLI:
```bash
npm install -g firebase-tools
```

2. Login to Firebase:
```bash
firebase login
```

3. Initialize Firebase in your project:
```bash
cd /path/to/chhavi
firebase init
```

4. Select:
   - Hosting
   - Use existing project
   - Select your project
   - Public directory: `.` (current directory)
   - Single-page app: `No`
   - Set up automatic builds: `No`

5. Deploy to Firebase:
```bash
firebase deploy
```

## Step 12: Test Your Setup

1. Open `index.html` in a browser
2. Try to navigate to `admin/login.html`
3. Login with the admin credentials
4. If successful, your Firebase setup is complete!

## Troubleshooting

### Issue: "Firebase is not defined"
**Solution**: Make sure Firebase SDK scripts are included in your HTML files before your custom scripts.

### Issue: "Permission denied" errors
**Solution**: Check your Firestore and Storage security rules.

### Issue: "Failed to get document"
**Solution**: Make sure Firestore is initialized and your internet connection is active.

### Issue: "Authentication failed"
**Solution**: Verify that Email/Password authentication is enabled in Firebase Console.

### Issue: "CORS errors"
**Solution**: Make sure you're accessing the app via a proper URL (not file://). Use a local server.

## Production Deployment Checklist

Before deploying to production:

- [ ] Change Firestore rules from test mode to production mode
- [ ] Change Storage rules from test mode to production mode
- [ ] Change default admin password
- [ ] Enable Firebase App Check for additional security
- [ ] Set up Firebase Performance Monitoring
- [ ] Enable Firebase Analytics
- [ ] Configure custom domain for Firebase Hosting
- [ ] Set up SSL certificate (automatic with Firebase Hosting)
- [ ] Test all functionality in production environment
- [ ] Set up backup schedule for Firestore data
- [ ] Configure error reporting and monitoring

## Additional Resources

- [Firebase Documentation](https://firebase.google.com/docs)
- [Firestore Documentation](https://firebase.google.com/docs/firestore)
- [Firebase Authentication Documentation](https://firebase.google.com/docs/auth)
- [Firebase Storage Documentation](https://firebase.google.com/docs/storage)
- [Firebase Hosting Documentation](https://firebase.google.com/docs/hosting)

## Support

For issues or questions, refer to:
- [Firebase Support](https://firebase.google.com/support)
- [Stack Overflow - Firebase](https://stackoverflow.com/questions/tagged/firebase)
