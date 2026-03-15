# 🌈 My Day Planner — Deployment Guide

A fun daily routine app for kids, built as a Progressive Web App (PWA).

---

## 🚀 Deploy to Netlify (Free, ~10 minutes)

### Step 1 — Create a free Netlify account
Go to https://netlify.com and sign up for free.

### Step 2 — Deploy the app
**Option A: Drag & Drop (easiest)**
1. Open https://app.netlify.com/drop in your browser
2. Drag the entire `dayplanner` folder onto the page
3. Wait ~60 seconds — Netlify will give you a live URL like `https://rainbow-unicorn-abc123.netlify.app`

**Option B: Via GitHub (best for updates)**
1. Upload this folder to a GitHub repository
2. In Netlify: New site → Import from Git → select your repo
3. Build command: `npm run build`
4. Publish directory: `build`
5. Click Deploy!

### Step 3 — Install on your daughter's iPad 📱
1. On the iPad, open **Safari** (must be Safari, not Chrome)
2. Go to your Netlify URL
3. Tap the **Share button** (box with arrow pointing up)
4. Scroll down and tap **"Add to Home Screen"**
5. Tap **"Add"** in the top right
6. Done! 🎉 The app now appears on her home screen like a real app

---

## 💾 About Saving
All data is saved automatically to the iPad's local storage (localStorage).
This means:
- ✅ Changes persist after closing the app
- ✅ Works fully offline
- ✅ No account or login needed
- ℹ️ Data is stored on that specific device only

---

## 🔑 Parent PIN
Default PIN is `1234`
To change it, open `src/App.jsx` and find the line:
```
if (pin === "1234")
```
Change `1234` to your preferred PIN, then redeploy.

---

## 🛠 Running Locally (optional)
```bash
npm install
npm start
```
Then open http://localhost:3000

---

## 📁 Project Structure
```
dayplanner/
├── public/
│   ├── index.html      # HTML shell with PWA meta tags
│   ├── manifest.json   # PWA manifest (name, icon, colors)
│   ├── sw.js           # Service worker (offline support)
│   ├── icon-192.png    # App icon
│   ├── icon-512.png    # App icon (large)
│   └── splash.png      # Splash screen
├── src/
│   ├── index.js        # React entry point
│   └── App.jsx         # Main app (all components)
├── netlify.toml        # Netlify build config
└── package.json        # Dependencies
```
