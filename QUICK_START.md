# Quick Start Guide - SuperMall Web Application

## 🚀 Getting Started in 5 Minutes

### Step 1: Open the Project
Navigate to the `chhavi` folder on your desktop.

### Step 2: View Locally
Open `index.html` in your web browser, or use a local server:
```bash
cd /Users/gurpreetsingh/Desktop/chhavi
npx serve
```

### Step 3: Configure Firebase (Required for full functionality)
1. Create a Firebase project at [Firebase Console](https://console.firebase.google.com/)
2. Enable Authentication (Email/Password)
3. Create Firestore Database
4. Enable Firebase Storage
5. Copy your config to `js/firebase-config.js`

See [FIREBASE_SETUP.md](FIREBASE_SETUP.md) for detailed instructions.

---

## 📁 Project Structure

```
chhavi/
├── index.html                 # Main landing page
├── admin/                     # Admin panel
│   ├── login.html            # Admin login
│   ├── dashboard.html        # Admin dashboard
│   └── shops.html            # Shop management
├── user/                      # User interface
│   └── home.html             # Browse shops
├── css/                       # Stylesheets
│   ├── style.css             # Main styles
│   ├── admin.css             # Admin styles
│   └── user.css              # User styles
├── js/                        # JavaScript files
│   ├── firebase-config.js    # Firebase setup
│   ├── auth.js               # Authentication
│   ├── logger.js             # Logging utility
│   └── utils.js              # Helper functions
└── docs/                      # Documentation
    ├── LLD.md                # Low-level design
    ├── Architecture.md       # System architecture
    └── TestCases.md          # Test cases
```

---

## 🔑 Key Features

### Admin Features
- ✅ Secure authentication
- ✅ Dashboard with statistics
- ✅ Manage shops (CRUD)
- ✅ Manage products (CRUD)
- ✅ Manage offers (CRUD)
- ✅ Manage categories & floors
- ✅ Image upload
- ✅ Search & filter

### User Features
- ✅ Browse shops
- ✅ Browse products
- ✅ Search functionality
- ✅ Advanced filters
- ✅ Compare products
- ✅ View offers
- ✅ Responsive design

---

## 🎯 Quick Actions

### To Test Admin Panel:
1. Navigate to `/admin/login.html`
2. Create admin user in Firebase Console
3. Login with credentials
4. Explore dashboard and management features

### To Test User Features:
1. Navigate to `/user/home.html`
2. Browse shops and products
3. Use search and filters
4. Compare products

---

## 🔧 Common Tasks

### Add a New Shop (Admin)
1. Login to admin panel
2. Go to "Manage Shops"
3. Click "Add Shop"
4. Fill in details
5. Upload image
6. Save

### Add a New Product (Admin)
1. Login to admin panel
2. Go to "Manage Products"
3. Click "Add Product"
4. Select shop
5. Fill in details
6. Upload image
7. Save

### Create an Offer (Admin)
1. Login to admin panel
2. Go to "Manage Offers"
3. Click "Add Offer"
4. Select shop and product
5. Set discount and validity
6. Save

---

## 📊 Database Collections

### shops
- Shop information
- Owner details
- Category and floor
- Images

### products
- Product details
- Prices and stock
- Shop association
- Features and images

### offers
- Discount information
- Validity period
- Shop/product association
- Active status

### categories & floors
- Organization structure
- Mall layout

---

## 🔐 Security

### Firestore Rules (Basic)
```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /{document=**} {
      allow read: if true;
      allow write: if request.auth != null;
    }
  }
}
```

### Storage Rules (Basic)
```javascript
rules_version = '2';
service firebase.storage {
  match /b/{bucket}/o {
    match /{allPaths=**} {
      allow read: if true;
      allow write: if request.auth != null
                   && request.resource.size < 5 * 1024 * 1024;
    }
  }
}
```

---

## 🐛 Troubleshooting

### Issue: Firebase not working
**Solution:** Check if you've updated `js/firebase-config.js` with your credentials

### Issue: Authentication fails
**Solution:** Ensure Email/Password authentication is enabled in Firebase Console

### Issue: Can't upload images
**Solution:** Check Firebase Storage is enabled and rules are set

### Issue: Data not showing
**Solution:** Check browser console for errors, verify Firestore rules

---

## 📚 Documentation

- **[README.md](README.md)** - Project overview and setup
- **[PROJECT_REPORT.md](PROJECT_REPORT.md)** - Detailed project report
- **[FIREBASE_SETUP.md](FIREBASE_SETUP.md)** - Firebase configuration guide
- **[docs/LLD.md](docs/LLD.md)** - Low-level design document
- **[docs/Architecture.md](docs/Architecture.md)** - System architecture
- **[docs/TestCases.md](docs/TestCases.md)** - Test cases

---

## 🚀 Deployment

### Deploy to Firebase Hosting
```bash
# Install Firebase CLI
npm install -g firebase-tools

# Login
firebase login

# Initialize
firebase init

# Deploy
firebase deploy
```

### Deploy to GitHub Pages
1. Push code to GitHub
2. Go to repository settings
3. Enable GitHub Pages
4. Select main branch
5. Your site will be live at `https://username.github.io/chhavi`

---

## 📝 Next Steps

1. ✅ Configure Firebase
2. ✅ Create admin user
3. ✅ Add sample data (shops, products)
4. ✅ Test all features
5. ✅ Deploy to production
6. ✅ Share your project!

---

## 🎓 Learning Resources

- [Firebase Documentation](https://firebase.google.com/docs)
- [JavaScript MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
- [CSS Grid Guide](https://css-tricks.com/snippets/css/complete-guide-grid/)
- [Flexbox Guide](https://css-tricks.com/snippets/css/a-guide-to-flexbox/)

---

## 💡 Tips

1. **Test locally first** before deploying
2. **Use browser DevTools** to debug issues
3. **Check Firebase Console** for backend status
4. **Monitor Firebase usage** to stay within free tier
5. **Back up your data** regularly
6. **Keep credentials secure** - never commit to Git

---

## 📧 Support

For issues or questions:
- Check documentation in `/docs` folder
- Review Firebase Console logs
- Check browser console for errors
- Refer to Firebase documentation

---

## 🎉 Features Showcase

### Responsive Design
✅ Works on desktop, tablet, and mobile
✅ Adaptive layouts
✅ Touch-friendly interface

### Performance
✅ Fast page loads
✅ Optimized images
✅ Efficient queries
✅ Debounced search

### Security
✅ Secure authentication
✅ Input validation
✅ XSS prevention
✅ Role-based access

---

**Happy Coding! 🚀**

For detailed information, refer to the complete documentation in the project folder.
