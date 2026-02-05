# SuperMall Web Application

## Project Overview
A SuperMall Web application that allows merchants to advertise and sell their products at developing counters, enabling rural towns to sell their commodities globally.

## Technologies Used
- **Frontend**: HTML5, CSS3, JavaScript (ES6+)
- **Backend**: Firebase (Authentication, Firestore, Storage)
- **Hosting**: Firebase Hosting

## Problem Statement
The SuperMall Web app is a website that allows merchants to advertise and sell their products at developing counters. Rural towns would be able to sell their commodities to the rest of the globe as a result of this. The goal is to establish a portal that allows consumers to securely update product information using a mobile device while also allowing them to purchase goods from merchants.

## System Modules

### Admin Module
- Login/Authentication
- Create Shop Details
- Manage Shop Details
- Manage Offer Details
- Manage Category & Floor

### User Module
- Category Wise Details
- List of Shop Details
- List Offer Products
- Compare Products Cost & Features
- Filter Options
- Shop Wise Offers
- Floor Wise Details
- View Shop Details

## Project Structure
```
chhavi/
├── index.html              # Landing page
├── admin/
│   ├── login.html         # Admin login page
│   ├── dashboard.html     # Admin dashboard
│   ├── shops.html         # Manage shops
│   ├── offers.html        # Manage offers
│   ├── categories.html    # Manage categories & floors
│   └── admin.js           # Admin JavaScript logic
├── user/
│   ├── home.html          # User home page
│   ├── shops.html         # Shop listing
│   ├── products.html      # Product listing
│   ├── compare.html       # Product comparison
│   └── user.js            # User JavaScript logic
├── css/
│   ├── style.css          # Main stylesheet
│   ├── admin.css          # Admin styles
│   └── user.css           # User styles
├── js/
│   ├── firebase-config.js # Firebase configuration
│   ├── auth.js            # Authentication logic
│   ├── logger.js          # Logging utility
│   └── utils.js           # Utility functions
├── assets/
│   └── images/            # Image assets
├── docs/
│   ├── LLD.md             # Low Level Design
│   ├── Architecture.md    # System Architecture
│   └── TestCases.md       # Test Cases
└── README.md              # Project documentation
```

## Setup Instructions

### Prerequisites
- Node.js (v14 or higher)
- Firebase account
- Modern web browser

### Installation Steps

1. **Clone the repository**
   ```bash
   git clone <your-repo-url>
   cd chhavi
   ```

2. **Firebase Setup**
   - Create a new Firebase project at [Firebase Console](https://console.firebase.google.com/)
   - Enable Authentication (Email/Password)
   - Create a Firestore Database
   - Enable Firebase Storage
   - Copy your Firebase configuration

3. **Configure Firebase**
   - Update `js/firebase-config.js` with your Firebase credentials

4. **Install Firebase CLI (Optional for hosting)**
   ```bash
   npm install -g firebase-tools
   firebase login
   firebase init
   ```

5. **Run Locally**
   - Simply open `index.html` in a web browser
   - Or use a local server:
   ```bash
   npx serve
   ```

## Firebase Collections Structure

### shops
```javascript
{
  shopId: string,
  name: string,
  description: string,
  floor: string,
  category: string,
  ownerName: string,
  contact: string,
  email: string,
  image: string,
  createdAt: timestamp,
  updatedAt: timestamp
}
```

### products
```javascript
{
  productId: string,
  shopId: string,
  name: string,
  description: string,
  price: number,
  category: string,
  features: array,
  image: string,
  stock: number,
  createdAt: timestamp,
  updatedAt: timestamp
}
```

### offers
```javascript
{
  offerId: string,
  shopId: string,
  productId: string,
  title: string,
  description: string,
  discount: number,
  validFrom: timestamp,
  validTo: timestamp,
  isActive: boolean,
  createdAt: timestamp
}
```

### categories
```javascript
{
  categoryId: string,
  name: string,
  description: string,
  floor: string,
  createdAt: timestamp
}
```

### floors
```javascript
{
  floorId: string,
  name: string,
  description: string,
  shopCount: number,
  createdAt: timestamp
}
```

## Features

### Admin Features
- ✅ Secure authentication
- ✅ Create and manage shops
- ✅ Manage products and offers
- ✅ Organize categories and floors
- ✅ Real-time data updates
- ✅ Image upload for shops/products

### User Features
- ✅ Browse shops by category
- ✅ View products and offers
- ✅ Compare products
- ✅ Filter by price, category, floor
- ✅ Search functionality
- ✅ Responsive design

## Workflow

1. **Admin Workflow**
   - Admin logs in → Dashboard → Manage Shops/Products/Offers → Data stored in Firebase

2. **User Workflow**
   - User visits site → Browse categories → View shops → View products → Compare → Make decisions

## Coding Standards
- Modular code structure
- ES6+ JavaScript features
- Consistent naming conventions (camelCase for variables, PascalCase for classes)
- Comprehensive error handling
- Detailed logging for all operations
- Comments for complex logic
- Responsive design principles

## Testing
See `docs/TestCases.md` for detailed test cases covering:
- Unit tests
- Integration tests
- User acceptance tests
- Performance tests

## Deployment

### Firebase Hosting
```bash
firebase deploy
```

### Other Platforms
- GitHub Pages
- Netlify
- Vercel

## Security Considerations
- Firebase Authentication for secure login
- Firestore Security Rules
- Input validation and sanitization
- XSS protection
- CORS configuration

## Optimization Strategies
- Code minification
- Image optimization
- Lazy loading
- Caching strategies
- Database indexing
- Pagination for large datasets

## Future Enhancements
- Payment gateway integration
- Mobile app development
- AI-based product recommendations
- Analytics dashboard
- Multi-language support
- Push notifications

## Contributors
- Project Developer: [Chhavi]

## License
MIT License

## Contact
For queries or support, please contact: [your-email@example.com]

---
**Note**: This project is developed as part of an academic/training requirement demonstrating full-stack web development capabilities with Firebase integration.
