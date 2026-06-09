# 📖 WMS Pro — Complete Usage Guide

## 🔐 Login

**Default Credentials:**
- Username: `admin` / Password: `wms@2024`
- Username: `manager` / Password: `mgr@2024`

Enter and click **Sign In**.

---

## 🗺️ Map View (Default)

### Navigate the Floor

- **Zoom:** Use +/− buttons (bottom right), or 100% for reset
- **Racks:** Color shows stock level
  - 🟣 Purple = 1–29% (Low)
  - 🔵 Blue = 30–69% (Medium)
  - 🟢 Green = 70–100% (Full)
  - ⬛ Dark = Empty

### Select a Rack

1. Click any rack (e.g., **A1**)
2. Right sidebar shows rack details:
   - Number of rows
   - Total quantity
   - Utilization %

### Select a Row

1. In left panel, you'll see all rows for the rack
2. Rows are **sorted by FIFO** (oldest first)
3. Click a row to select

### Putaway (Stock In)

For the selected row:

1. **SKU:** Enter product code (e.g., `BOLT-M8`, `ITEM-001`)
2. **Quantity:** Enter amount to add
3. Click **Putaway** button

**What happens:**
- Row records the SKU, quantity, and **timestamp** (for FIFO)
- Shelf fill bar updates
- Timestamp saved for FIFO picking order

### Pick (Stock Out)

For the selected row:

1. **Quantity:** Enter amount to remove
2. Click **Pick** button

**FIFO Alert (Important!):**
- If this is NOT the oldest stock for that SKU, you'll get a warning
- ⚠️ **"FIFO Alert! Oldest stock for ITEM-001 is in Bin C2"**
- Choose:
  - **OK** → Automatically switch to FIFO bin C2 (pick there instead)
  - **Cancel** → Pick here anyway (override FIFO)

**Best Practice:** Always click **OK** to maintain FIFO order!

### Add Row

- Click **Add row** button (+ icon)
- New row added to that bin
- Start using immediately

### Delete Row

- Row must be **empty** (qty = 0)
- Click **Delete** button (trash icon)
- Row removed permanently

---

## 🔍 SKU Search

Click **"🔍 SKU Search"** tab (top navigation)

### Search for a Product

1. Type SKU in search box (e.g., `BOLT`)
2. See **all locations** instantly
   - Shows all bins where this product exists
   - Shows quantity at each location
   - **"FIFO 1st"** badge = pick from here first (oldest stock)

### Click on Location

- Click any location pill (e.g., **A1/R3**)
- Automatically switches to **Map view**
- That bin opens in detail panel
- Perfect for finding products fast!

---

## 📦 Inventory Tab

Click **"📦 Inventory"** tab

### Per-SKU Summary

See all products at a glance:

| SKU | Total Qty | Locations |
|-----|-----------|-----------|
| BOLT-M8 | 45 | A1, C3, E2 |
| ITEM-001 | 120 | A2, B1 |

- **SKU:** Product code
- **Total Qty:** Sum across all locations
- **Locations:** All bins holding this product

### Use It For:

- Quick overview of what's in stock
- Which products are where
- Reorder decisions

---

## 📋 Log Tab

Click **"📋 Log"** tab

### Transaction History

Every action is logged:

```
2024-01-15 14:32:45 · A1/R2 · admin
PUTAWAY 50 × BOLT-M8

2024-01-15 14:35:12 · C3/R1 · admin
PICK 20 × ITEM-001

2024-01-15 14:37:44 · A1/R2 · admin
PUTAWAY 30 × BOLT-M8
```

**Tracked:**
- Date & time
- Bin & row
- User who did it
- Operation type (PUTAWAY / PICK)
- Product & quantity

### Why It Matters:

- **Audit trail** for compliance
- Track who moved what & when
- Spot trends
- Investigate discrepancies

---

## 📊 Excel Export

Click **"Export"** button (top right)

### What You Get

**File name:** `wms_export_YYYY-MM-DD.xlsx`

**3 Sheets:**

1. **Stock Map** (detailed)
   - Every bin, row, SKU, qty, capacity, fill %, in-date, FIFO sequence
   - Most detailed view

2. **SKU Summary** (aggregate)
   - Per-product total qty
   - All locations for each SKU
   - FIFO first bin (pick here first)

3. **Transaction Log** (history)
   - Date, time, operation, bin, SKU, qty, user
   - Full audit trail

### Use For:

- 📈 Daily reports
- 🔍 Stock audits
- 📉 Analytics
- 🔐 Compliance documentation
- 💾 Backup (recommended weekly!)

---

## ⏰ FIFO (First-In-First-Out) Picking

### Why FIFO?

- **Fresher products first** (especially perishables)
- **Older stock out first** (prevents spoilage)
- **Fair rotation** (no stock sits forever)

### How It Works

1. **Putaway timestamp:** When you put items in, system records date/time & sequence
2. **Pick warning:** When picking, if this isn't oldest stock for that SKU:
   ```
   ⚠️ FIFO Alert!
   Oldest stock for ITEM-001 is in Bin C2.
   Pick from there first?
   ```
3. **Click OK:** Jump to oldest bin automatically
4. **Click Cancel:** Override (only if intentional)

### Map Highlighting

- 🟡 **Amber glow** = FIFO first location (pick here!)
- 🔷 **Cyan glow** = Other locations for searched SKU
- 🟢 **Green glow** = Currently selected bin

---

## 💾 Data & Persistence

### Where's My Data?

- **Stored in:** Browser's localStorage
- **Survives:** Refresh, closing browser, restart
- **Lost when:** Browser cache cleared, cookies deleted

### Backup Strategy

1. **Every day:** Click **Export** → Save Excel file
   - Named: `wms_export_2024-01-15.xlsx`
   - Safe place (Google Drive, Dropbox, etc.)

2. **Weekly:** Full audit review
   - Check Transaction Log
   - Verify counts
   - Look for anomalies

3. **Monthly:** Archive exports
   - Keep copy of each week
   - For compliance/audit

---

## 👥 User Management

### Current Users

- **admin** / `wms@2024` — Full access
- **manager** / `mgr@2024` — Full access

### Add More Users

Ask admin to edit GitHub:

1. Go to repo → `index.html` → Edit
2. Find: `const USERS={admin:'wms@2024',manager:'mgr@2024'};`
3. Add: `staff:'staff@2024',supervisor:'sup@2024'`
4. Commit → Done!

### Track Who Did What

- Every operation logged with username
- Transaction Log shows `[user]` column
- Accountability built-in

---

## ⚠️ Important Tips

### ✅ Do This:

- ✅ Use FIFO when picking (prevents waste)
- ✅ Export & backup regularly
- ✅ Update SKU clearly (no typos)
- ✅ Check logs weekly
- ✅ Add rows only when needed

### ❌ Don't Do This:

- ❌ Override FIFO without reason
- ❌ Delete rows by accident (can't undo!)
- ❌ Keep obsolete SKUs (clean up)
- ❌ Skip transaction log review
- ❌ Share password (use separate users)

---

## 🆘 Troubleshooting

| Issue | Solution |
|-------|----------|
| **Can't login** | Check CAPS LOCK, verify credentials with admin |
| **Lost data** | Check localStorage not cleared; restore from Excel backup |
| **FIFO picking not working** | Make sure you putaway items (timestamp is created then) |
| **Can't find SKU** | Use Search tab, check spelling |
| **Row won't delete** | Clear quantity to 0 first |
| **Export button not working** | Try refreshing page, check browser allows downloads |

---

## 🎯 Daily Workflow

**Morning:**
1. Login
2. View Map
3. Check yesterday's log
4. Review current stock (Inventory tab)

**During Day:**
1. Putaway incoming stock
2. Pick orders (check FIFO!)
3. Add rows as needed

**End of Day:**
1. Review log for accuracy
2. Export & backup
3. Logout

**Weekly:**
1. Archive export
2. Audit counts vs. system
3. Report anomalies

---

## ✨ Pro Tips

- **Zoom in** for detailed viewing
- **FIFO badges** highlight oldest stock — respect them!
- **Color coding** = instant stock level check
- **Search** = fastest way to find products
- **Export** = comprehensive data for analysis

---

**Questions? Check README.md or GITHUB_SETUP.md** 📚

**Happy warehouse managing! 🏭**

