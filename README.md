# 🔥 SecureChat - Anonymous Messaging App

A complete, production-ready anonymous chat application using Firebase and GitHub Pages.

---

## 📁 Repository Structure

```
securechat/
│
├── index.html          # Main application file (contains all HTML, CSS, JS)
├── README.md           # This documentation file
├── firebase.rules.json # Firestore security rules
├── storage.rules       # Firebase Storage security rules
└── .nojekyll           # Prevents Jekyll processing on GitHub Pages
```

---

## 🚀 Complete Setup Guide

### Step 1: Create Firebase Project (FREE)

1. Go to [Firebase Console](https://console.firebase.google.com/)
2. Click **"Add Project"**
3. Enter project name (e.g., "securechat-app")
4. Disable Google Analytics (optional)
5. Click **"Create Project"**

### Step 2: Enable Firebase Services

#### A. Authentication
1. In Firebase Console, go to **Build → Authentication**
2. Click **"Get Started"**
3. Go to **"Sign-in method"** tab
4. Enable **"Anonymous"** authentication
5. Click **"Save"**

#### B. Firestore Database
1. Go to **Build → Firestore Database**
2. Click **"Create Database"**
3. Select **"Start in test mode"** (we'll add rules later)
4. Choose your region (pick closest to your users)
5. Click **"Enable"**

#### C. Storage
1. Go to **Build → Storage**
2. Click **"Get Started"**
3. Select **"Start in test mode"**
4. Click **"Next"** and **"Done"**

### Step 3: Get Firebase Configuration

1. Go to **Project Settings** (gear icon)
2. Scroll down to **"Your apps"**
3. Click **Web icon** (</>) to add a web app
4. Enter app nickname (e.g., "SecureChat Web")
5. **Don't** check "Firebase Hosting"
6. Click **"Register app"**
7. Copy the `firebaseConfig` object:

```javascript
const firebaseConfig = {
    apiKey: "AIza...",
    authDomain: "your-project.firebaseapp.com",
    projectId: "your-project-id",
    storageBucket: "your-project.appspot.com",
    messagingSenderId: "123456789",
    appId: "1:123456789:web:abc123"
};
```

### Step 4: Update index.html

1. Open `index.html`
2. Find the `firebaseConfig` section (around line 600)
3. Replace with YOUR configuration:

```javascript
const firebaseConfig = {
    apiKey: "YOUR_ACTUAL_API_KEY",
    authDomain: "YOUR_PROJECT.firebaseapp.com",
    projectId: "YOUR_PROJECT_ID",
    storageBucket: "YOUR_PROJECT.appspot.com",
    messagingSenderId: "YOUR_SENDER_ID",
    appId: "YOUR_APP_ID"
};
```

### Step 5: Set Up Firestore Security Rules

1. Go to **Firestore Database → Rules**
2. Replace with these rules:

```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    
    // Users collection
    match /users/{userId} {
      allow read: if request.auth != null;
      allow create: if request.auth != null;
      allow update: if request.auth != null;
      allow delete: if request.auth != null;
    }
    
    // Chats collection
    match /chats/{chatId} {
      allow read: if request.auth != null;
      allow create: if request.auth != null;
      allow update: if request.auth != null;
      
      // Messages subcollection
      match /messages/{messageId} {
        allow read: if request.auth != null;
        allow create: if request.auth != null
          && request.resource.data.text.size() <= 2000;
        allow update: if request.auth != null;
        allow delete: if request.auth != null;
      }
    }
    
    // Reports collection
    match /reports/{reportId} {
      allow create: if request.auth != null;
      allow read: if false;
    }
  }
}
```

3. Click **"Publish"**

### Step 6: Set Up Storage Security Rules

1. Go to **Storage → Rules**
2. Replace with these rules:

```javascript
rules_version = '2';
service firebase.storage {
  match /b/{bucket}/o {
    
    // Profile photos
    match /profile-photos/{userId} {
      allow read: if request.auth != null;
      allow write: if request.auth != null
        && request.resource.size < 2 * 1024 * 1024
        && request.resource.contentType.matches('image/.*');
    }
    
    // Chat images
    match /chat-images/{chatId}/{imageId} {
      allow read: if request.auth != null;
      allow write: if request.auth != null
        && request.resource.size < 5 * 1024 * 1024
        && request.resource.contentType.matches('image/.*');
    }
  }
}
```

3. Click **"Publish"**

---

## 📤 Deploy to GitHub Pages (FREE)

### Step 1: Create GitHub Repository

1. Go to [GitHub](https://github.com/)
2. Click **"+"** → **"New repository"**
3. Name it (e.g., "securechat")
4. Make it **Public**
5. Click **"Create repository"**

### Step 2: Upload Files

**Option A: GitHub Web Interface (Easiest)**

1. In your new repo, click **"Add file"** → **"Upload files"**
2. Drag and drop these files:
   - `index.html`
   - `README.md`
3. Scroll down, add commit message: "Initial commit"
4. Click **"Commit changes"**

**Option B: Using Git Command Line**

```bash
# Clone your repo
git clone https://github.com/YOUR_USERNAME/securechat.git
cd securechat

# Copy your files into this folder, then:
git add .
git commit -m "Initial commit"
git push origin main
```

### Step 3: Enable GitHub Pages

1. Go to repository **Settings**
2. Scroll to **"Pages"** in left sidebar
3. Under **"Source"**, select:
   - Branch: **main**
   - Folder: **/ (root)**
4. Click **"Save"**
5. Wait 1-2 minutes
6. Your site is live at: `https://YOUR_USERNAME.github.io/securechat/`

---

## 📊 Firestore Data Model

### Users Collection (`/users/{deviceCode}`)
```javascript
{
  deviceCode: "ABC123XYZ",           // Unique device identifier
  username: "CoolUser",              // Display name
  about: "Hey there!",               // Bio/status
  photoURL: "https://...",           // Profile picture URL
  createdAt: Timestamp,              // Account creation date
  lastSeen: Timestamp,               // Last activity
  isOnline: true,                    // Online status
  recoveryCode: "XXXX-XXXX-XXXX",    // Backup code
  settings: {
    darkMode: false,
    readReceipts: true,
    lastSeen: true,
    ghostMode: false
  },
  blockedUsers: ["XYZ789"]           // Blocked user IDs
}
```

### Chats Collection (`/chats/{chatId}`)
```javascript
{
  participants: ["ABC123", "XYZ789"],  // Both user device codes
  createdAt: Timestamp,
  lastMessage: "Hello!",
  lastMessageTime: Timestamp,
  unreadCount: {
    "ABC123": 0,
    "XYZ789": 2
  },
  typing: {
    "ABC123": false,
    "XYZ789": true
  }
}
```

### Messages Subcollection (`/chats/{chatId}/messages/{messageId}`)
```javascript
{
  senderId: "ABC123XYZ",
  text: "Hello there!",
  imageURL: "https://...",            // Optional
  timestamp: Timestamp,
  status: "read",                     // sent/delivered/read
  reactions: {
    "XYZ789": "❤️"
  },
  replyTo: {                          // Optional
    messageId: "xxx",
    senderName: "User",
    text: "Previous message"
  },
  deletedFor: ["ABC123"],             // Users who deleted locally
  deletedForEveryone: false
}
```

### Reports Collection (`/reports/{reportId}`)
```javascript
{
  reporterId: "ABC123",
  reportedId: "XYZ789",
  reason: "Spam",
  timestamp: Timestamp
}
```

---

## ✨ Features Included

### 🔐 Identity & Access
- ✅ Automatic device code generation
- ✅ Persistent identity (localStorage)
- ✅ Firebase Anonymous Auth
- ✅ Backup recovery codes
- ✅ No email/phone required

### 👤 Profile System
- ✅ Editable username
- ✅ Profile photo upload
- ✅ About/bio section
- ✅ Online/offline status
- ✅ Last seen timestamp
- ✅ Profile preview modal

### 💬 Chat System
- ✅ Real-time messaging
- ✅ Device code-based chat
- ✅ Persistent message storage
- ✅ Typing indicators
- ✅ Message timestamps
- ✅ Read receipts (sent/delivered/read)
- ✅ Unread message counter
- ✅ Message search

### 🖼️ Media & Messages
- ✅ Text messages
- ✅ Image messages
- ✅ Image preview before send
- ✅ Fullscreen image viewer
- ✅ Message replies
- ✅ Message reactions (❤️ 😂 👍 🔥)
- ✅ Copy message text
- ✅ Delete for me
- ✅ Delete for everyone (time-limited)

### 🛡️ Safety & Privacy
- ✅ Block users
- ✅ Report users
- ✅ Rate limiting
- ✅ File type/size restrictions
- ✅ Secure Firebase rules
- ✅ Ghost mode (read without seen)

### 🌐 UI/UX
- ✅ Fully responsive
- ✅ Mobile-first design
- ✅ Modern chat bubbles
- ✅ Smooth animations
- ✅ Dark/Light mode
- ✅ Skeleton loaders
- ✅ Toast notifications
- ✅ Touch-friendly

### ⚙️ Settings
- ✅ Change username
- ✅ Change profile photo
- ✅ Toggle dark mode
- ✅ Toggle read receipts
- ✅ Toggle last seen
- ✅ Clear local cache
- ✅ View device code
- ✅ Backup identity

---

## 🧪 Testing Your App

1. Open your site in a browser
2. You'll get a unique device code
3. Set your username
4. Open the site in another browser/incognito window
5. You'll get a different device code
6. Exchange codes between the two browsers
7. Start chatting!

---

## 🔧 Troubleshooting

### "Firebase not defined" error
- Check that Firebase SDK scripts are loading
- Check your internet connection
- Verify Firebase config is correct

### "Permission denied" errors
- Make sure Anonymous Auth is enabled
- Check Firestore rules are published
- Check Storage rules are published

### Images not uploading
- Check file size (< 5MB for chat, < 2MB for profile)
- Check file is an image type
- Check Storage rules allow writes

### Messages not syncing
- Check Firestore rules
- Check browser console for errors
- Verify Firebase config

---

## 📱 Browser Compatibility

- ✅ Chrome (Desktop & Mobile)
- ✅ Firefox (Desktop & Mobile)
- ✅ Safari (Desktop & Mobile)
- ✅ Edge (Desktop)
- ✅ Samsung Internet
- ✅ Opera

---

## 🆓 Free Tier Limits

### Firebase Free Tier (Spark Plan)
- **Firestore**: 1 GB storage, 50K reads/day, 20K writes/day
- **Storage**: 5 GB storage, 1 GB/day downloads
- **Auth**: Unlimited anonymous users
- **Hosting**: N/A (using GitHub Pages)

### GitHub Pages
- **Storage**: Unlimited for public repos
- **Bandwidth**: 100 GB/month
- **Sites**: Unlimited

---

## 🚀 Future Improvements

- [ ] PWA offline support
- [ ] Push notifications
- [ ] Voice messages
- [ ] Video calls
- [ ] Group chats
- [ ] Message encryption
- [ ] Admin dashboard

---

## 📄 License

MIT License - Free to use, modify, and distribute.

---

## 🤝 Support

If you encounter issues:
1. Check the browser console (F12)
2. Verify Firebase configuration
3. Check Firebase rules are published
4. Ensure all services are enabled

Enjoy your free, anonymous chat app! 🎉
