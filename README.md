# 🕌 Zakat & Donation Management System

**SMIT Hackathon Project** - A complete donation and Zakat management system built with HTML, Tailwind CSS, and Vanilla JavaScript.

## 📋 Project Overview

This system allows users to:
- ✅ Register and login with role-based access (User/Admin)
- ✅ Make donations (Zakat, Sadqah, Fitra, General)
- ✅ Track donation history and download receipts
- ✅ View and contribute to donation campaigns
- ✅ Admins can manage donations, verify contributions, and create campaigns

## 🛠️ Technology Stack

- **Frontend**: HTML5, Tailwind CSS, Vanilla JavaScript
- **Backend**: Firebase (Authentication + Firestore)
- **SDK**: Firebase Modular SDK v10+

## 📁 Project Structure

```
DonationZakatSystem/
│
├── index.html              # Login & Signup page
├── dashboard.html          # User dashboard
├── admin.html              # Admin dashboard
│
├── css/
│   └── style.css           # Custom styles
│
├── js/
│   ├── firebase-config.js  # Firebase configuration
│   ├── auth.js             # Authentication (signup, login, logout)
│   ├── donations.js        # Donation management & receipts
│   └── admin.js            # Admin functions & campaigns
│
└── README.md               # This file
```

## 🚀 Setup Instructions

### Step 1: Create Firebase Project

1. Go to [Firebase Console](https://console.firebase.google.com/)
2. Click **"Add Project"**
3. Enter project name: `zakat-donation-system`
4. Follow setup wizard (disable Google Analytics for demo)
5. Click **"Create Project"**

### Step 2: Enable Authentication

1. In Firebase Console, click **Authentication** (left sidebar)
2. Click **"Get Started"**
3. Go to **"Sign-in method"** tab
4. Click **Email/Password**
5. Enable it and click **"Save"**

### Step 3: Create Firestore Database

1. Click **Firestore Database** (left sidebar)
2. Click **"Create Database"**
3. Select **"Start in test mode"** (for hackathon demo)
4. Choose location (closest to you)
5. Click **"Enable"**

### Step 4: Get Firebase Configuration

1. Click **⚙️ Project Settings** (gear icon)
2. Scroll to **"Your apps"** section
3. Click **Web icon** (`</>`)
4. Register app: `Zakat Donation System`
5. **Copy the config object**

### Step 5: Configure Project

1. Open `js/firebase-config.js`
2. Replace the placeholder values:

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

### Step 6: Run the Project

**Option A: VS Code Live Server**
- Install "Live Server" extension
- Right-click `index.html` → "Open with Live Server"

**Option B: Python HTTP Server**
```bash
python -m http.server 8000
# Open: http://localhost:8000
```

**Option C: Node.js http-server**
```bash
npx http-server
# Open: http://localhost:8080
```

## 👤 Creating Test Accounts

### Create Admin Account

1. Open the application
2. Click **"Sign Up"** tab
3. Fill form:
   - Name: `Admin User`
   - Email: `admin@test.com`
   - Phone: `1234567890`
   - Password: `admin123`
   - **Role: Select "Admin"**
4. Click **"Sign Up"**
5. Login with these credentials

### Create User Account

1. Click **"Sign Up"** tab
2. Fill form:
   - Name: `Test User`
   - Email: `user@test.com`
   - Phone: `0987654321`
   - Password: `user123`
   - **Role: Select "User"**
3. Click **"Sign Up"**
4. Login with these credentials

## ✨ Features Explained

### 1. Authentication System
- **Signup**: Register with name, email, phone, password, role
- **Login**: Email/password authentication
- **Role-based Access**: Users → dashboard.html, Admins → admin.html
- **Logout**: Secure logout functionality

### 2. Donation Form
- Amount (Rs.)
- Type: Zakat, Sadqah, Fitra, General
- Category: Food, Education, Medical
- Payment Method: Cash, Bank, Online
- Optional: Campaign selection, Notes

### 3. User Dashboard
- **Statistics**: Total donations, count, verified count
- **Donation List**: All user donations with details
- **Status**: Pending (awaiting verification) / Verified
- **Receipt Download**: Download receipt for any donation

### 4. Admin Dashboard
- **Summary Statistics**: Total donations, donors, pending, verified
- **Donations Table**: View all donations from all users
- **Status Management**: Change donation status (Pending/Verified)
- **Search & Filter**: Search by name/email, filter by status/type
- **Donors List**: View all donors with contribution summaries
- **Campaign Management**: Create and manage campaigns

### 5. Campaign System
- **Create Campaigns** (Admin only):
  - Campaign name and description
  - Goal amount
  - Deadline date
- **View Campaigns**: All users can see active campaigns
- **Progress Tracking**: Visual progress bar
- **Donate to Campaign**: Users can contribute to specific campaigns

### 6. Receipt System
- **Auto-generation**: Receipt automatically generated after donation
- **Receipt Details**: Receipt number, donor info, date, amount, type, status
- **Downloadable**: Receipt downloads as HTML file
- **Printable**: Receipt opens in new window for printing

## 🎨 UI Design

- **Islamic-style Theme**: Blue gradient background with mosque icon
- **Clean & Professional**: Modern Tailwind CSS design
- **Responsive**: Works on desktop, tablet, and mobile
- **User-friendly**: Clear navigation and intuitive interface

## 📝 Code Structure

### File Responsibilities

- **firebase-config.js**: Firebase initialization and exports
- **auth.js**: All authentication functions (signup, login, logout, role check)
- **donations.js**: Donation CRUD operations, display, receipt generation
- **admin.js**: Admin-specific functions (status updates, filters, campaigns)

## 🎯 Explaining to Judges

### Key Points:

1. **Technology Choice**: 
   - Pure HTML/CSS/JS (no frameworks) - beginner-friendly
   - Firebase for backend (scalable, secure)
   - Tailwind CSS for rapid UI development

2. **Features**:
   - Complete authentication system
   - Role-based access control
   - Real-time data with Firestore
   - Receipt generation
   - Campaign management

3. **Code Quality**:
   - Well-commented code
   - Modular structure
   - Error handling
   - User feedback

4. **User Experience**:
   - Clean, Islamic-themed UI
   - Responsive design
   - Intuitive navigation

## 🐛 Troubleshooting

**"Firebase not initialized"**
- Check `js/firebase-config.js` has correct credentials

**"Permission denied" in Firestore**
- Check Firestore rules are set to test mode

**Receipt not downloading**
- Check browser popup blocker settings

**Can't login after signup**
- Make sure Email/Password authentication is enabled in Firebase

## ✅ Checklist Before Hackathon

- [ ] Firebase project created and configured
- [ ] Authentication enabled
- [ ] Firestore database created
- [ ] Test accounts created (admin and user)
- [ ] All features tested
- [ ] Receipt generation working
- [ ] Campaign creation working
- [ ] Admin dashboard functional
- [ ] Code is well-commented
- [ ] README is complete

---

**Good luck with your hackathon presentation! 🚀**

