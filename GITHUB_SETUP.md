# 🚀 GitHub Pages Deployment Guide

## Step 1 — Create GitHub Account

Go to https://github.com → Sign up (free)

---

## Step 2 — Create Repository

1. Click **"New"** (green button, top left)
2. **Repository name:** `warehouse-wms-pro`
3. **Description:** "Warehouse Stock Mapping System"
4. **Public** ✅
5. ❌ Don't tick "Add README" (we have one)
6. Click **"Create repository"**

---

## Step 3 — Upload Files

### Option A — Drag & Drop (Easiest, no Git needed)

1. Open your new repo: https://github.com/YOUR_USERNAME/warehouse-wms-pro
2. Click **"uploading an existing file"** link
3. Drag these files:
   - `index.html` ← main app
   - `README.md` ← documentation
   - `GITHUB_SETUP.md` ← this file

4. Scroll down → Click **"Commit changes"**

### Option B — Git Command Line

```bash
cd warehouse-wms-pro

git init
git add .
git commit -m "Initial WMS Pro deployment"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/warehouse-wms-pro.git
git push -u origin main
```

---

## Step 4 — Enable GitHub Pages

1. Go to your repo → **Settings** tab
2. Left sidebar → **Pages**
3. Under "Branch" dropdown:
   - Select **main**
   - Folder: **/ (root)**
4. Click **Save**
5. Wait 1–2 minutes

**Your live URL:**
```
https://YOUR_USERNAME.github.io/warehouse-wms-pro
```

---

## Step 5 — Test It

Open your URL in browser → You should see WMS Map login page

**Login:**
- Username: `admin`
- Password: `wms@2024`

---

## 📝 Making Changes

### Edit on GitHub (No Git needed)

1. Go to repo → Click file (e.g. `index.html`)
2. Click ✏️ **Edit this file**
3. Make changes
4. Scroll down → **Commit changes**
5. **Commit directly to main** → **Commit changes**
6. Wait ~30 seconds → changes live!

### Edit Locally + Git Push

```bash
# Download repo
git clone https://github.com/YOUR_USERNAME/warehouse-wms-pro.git
cd warehouse-wms-pro

# Edit files in your editor
nano index.html  # or use VS Code, etc.

# Push changes
git add .
git commit -m "Updated SKU search logic"
git push
```

---

## 🔄 Data Persistence

**Your stock data saves to browser localStorage.**

- ✅ Survives page refresh
- ✅ Survives closing browser
- ✅ **Separate for each device/browser**
- ⚠️ Lost if you clear browser cache

**Backup regularly:**
- Click **Export** button → save Excel file
- Do this daily/weekly as backup

---

## 💾 Want Multi-Device Sync?

To sync data across tablets/phones in real-time, enable **Firebase:**

1. Create free Firebase project: https://console.firebase.google.com
2. Set up Firestore database
3. Copy Firebase config
4. Add to `index.html` (optional feature)

*(We can add this if needed)*

---

## 🛠️ Common Changes

### Add New Users

In `index.html`, find:
```javascript
const USERS={admin:'wms@2024',manager:'mgr@2024'};
```

Add more:
```javascript
const USERS={
  admin:'wms@2024',
  manager:'mgr@2024',
  supervisor:'sup@2024',
  staff:'staff@2024'
};
```

### Change Bin Layout

Find:
```javascript
const MAIN_BINS=['A','B','C','D','E'];
const SUB_COUNT=5;  // 5 sub-bins per main bin (A1-A5, etc)
```

Change to match your warehouse (e.g. 10 sub-bins):
```javascript
const MAIN_BINS=['A','B','C','D','E'];
const SUB_COUNT=10;  // now A1-A10, B1-B10, etc
```

### Change Aisle Positions

Find:
```javascript
const AISLES_AFTER=['B','D'];  // aisles after B and D
```

Change to:
```javascript
const AISLES_AFTER=['A','C'];  // aisles after A and C
```

### Change Stock Capacity

Find:
```javascript
const CAP=100;  // max qty per row
```

Change to:
```javascript
const CAP=500;  // new capacity
```

---

## 🆘 Troubleshooting

| Problem | Solution |
|---------|----------|
| "404 Page Not Found" | Wait 2 minutes, refresh (GitHub takes time) |
| Data disappeared | Check localStorage wasn't cleared; export backup |
| Changes not showing | Hard refresh: **Ctrl+Shift+R** (or Ctrl+F5) |
| Can't login | Check username/password (case-sensitive) |

---

## 📊 Using Your Data

1. **Putaway** items regularly (enter SKU + qty)
2. **Pick** using FIFO (oldest stock first)
3. **Export Excel** daily as backup
4. Review **Transaction Log** for audit trail
5. Check **SKU Search** to find products instantly

---

## ✅ You're Ready!

✨ Your warehouse is now **digitally mapped and tracked**
- Efficient picking (FIFO)
- Real-time stock visibility
- Complete audit trail
- One-click Excel export

**Enjoy! 🏭**

