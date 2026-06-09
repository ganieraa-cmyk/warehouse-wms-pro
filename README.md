# 🏭 WMS Map — Warehouse Stock Mapping System

Professional warehouse inventory management with visual floor mapping, SKU search, FIFO picking, and admin controls.

**Features:**
- 🗺️ **Visual Floor Map** — Interactive rack layout (A1–E5), color-coded by stock level
- 🔍 **SKU Search** — Find products across all bins, see all locations instantly
- 📦 **Per-SKU Inventory** — Aggregate stock summary by product
- 🔄 **FIFO Picking** — Automatic oldest-first picking with warnings
- 📊 **Admin Login** — User authentication, transaction logging
- 💾 **Auto-Save** — localStorage persistence (no server needed)
- 📈 **Excel Export** — Stock Map, SKU Summary, Transaction Log (3 sheets)
- 📋 **Transaction Log** — Full audit trail with timestamps & usernames

---

## 🚀 Quick Start

**Open directly:**
```
https://YOUR_USERNAME.github.io/warehouse-wms-pro
```

**Login:**
- Username: `admin`
- Password: `wms@2024`

Or: `manager` / `mgr@2024`

---

## 📖 Usage

### 1️⃣ **Map View**
- Click any rack (A1–E5) to select
- Left sidebar shows rows in **FIFO order** (oldest stock first)
- Click a row to select
- Enter **SKU + Qty → Putaway** (stores with timestamp)
- Enter **Qty → Pick** (FIFO warning if not picking oldest)
- **Add Row** button to expand capacity
- **Delete Row** when empty

### 2️⃣ **SKU Search**
- Type product SKU
- See **all locations** (bins & rows) at a glance
- **FIFO 1st** badge = pick from here first (oldest stock)
- Click location pill → jump to that bin on map
- Shows per-location quantity

### 3️⃣ **Inventory Tab**
- **Per-SKU summary** — total quantity across all bins
- Locations listed for each product
- Sortable by total quantity

### 4️⃣ **Log Tab**
- All putaway/pick operations
- Date, time, user, bin, SKU, quantity
- For audit trail & tracking

### 5️⃣ **Export**
- **Excel download** (3 sheets)
- Stock Map: bin-by-bin detail
- SKU Summary: per-product aggregate
- Transaction Log: full history

---

## 🎨 Map Colors

| Color | Meaning |
|-------|---------|
| 🟣 Purple | 1–29% full (Low) |
| 🔵 Blue | 30–69% full (Medium) |
| 🟢 Green | 70–100% full (Full) |
| ⬛ Dark | Empty |

---

## 💾 Data Persistence

- **All data saves to browser's localStorage** (no login needed after first save)
- Survives page refresh, browser restart
- Each browser/device has separate data
- **Export regularly as backup** (Excel button)

---

## 🔐 Admin Features

- Putaway with SKU validation
- FIFO picking (warns if not picking oldest)
- Add/delete rows per bin
- Clear all data (with confirmation)
- User tracking in logs
- Export audit trail

---

## 📋 Default Users

| User | Password | Role |
|------|----------|------|
| admin | wms@2024 | Full access |
| manager | mgr@2024 | Full access |

---

## ⚙️ Customization

**Edit on GitHub:**

1. Go to repo → `index.html` → ✏️ pencil icon
2. Find section you want to change (all in `<script>`)
3. Make changes → Commit
4. Wait 30 seconds → live on GitHub Pages

**Common edits:**
- Add users: Find `USERS={admin:...}` → add more
- Change capacity: `const CAP=100;` → change number
- Change bin layout: `const MAIN_BINS=['A','B','C','D','E'];` → modify
- Change aisle positions: `const AISLES_AFTER=['B','D'];` → adjust

---

## 📱 Offline Use

- Works completely **offline** (no internet needed after first load)
- All data stays in your device
- Perfect for warehouse floor use

---

## 🔄 Multi-Device Sync (Premium)

Want to sync data across tablets/phones?

1. Enable **Firebase** (Firestore backend)
2. Create free Firebase project
3. Update config in code
4. All devices sync in real-time

*(Contact for Firebase setup guide)*

---

## 📞 Support

- Check **Transaction Log** for operation history
- Export Excel to analyze stock
- Clear data only when intentional (confirmation required)
- Data auto-saves on every action

---

## 📄 License

MIT — Use freely, modify, redistribute

---

**Made for efficient warehouse operations** 🏭
