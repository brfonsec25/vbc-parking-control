# VBC Parking Control

**Volumetric Building Companies — Tracy Facility**  
Internal parking management application for permit tracking, violation logging, and ticket printing.

---

## 🚀 Live Demo

Hosted on **GitHub Pages** → `https://<your-username>.github.io/<repo-name>/`  
Hosted on **Tiiny.site** → Upload `index.html` at [tiiny.site](https://tiiny.site)

---

## 📋 Features

| Module | Description |
|--------|-------------|
| **Dashboard** | Live metrics — active permits, violations, expiring permits, user count |
| **Permits** | Create, edit, delete parking permits · Print permit card with QR code |
| **Verify Vehicle** | Instant license plate lookup · Valid / Expired / No Permit result |
| **Violations** | Log violations · Photo evidence · 🖨 Print ticket directly from record |
| **🗺 Parking Map** | Aerial photo with zone overlays · Printer recommendations |
| **👤 Users** | Add/edit/remove users · Administrator / Manager / Reporter roles |
| **Search** | Search permits by plate, name, employee ID, permit number |

---

## 🖨 Ticket Formats

| Format | Size | Best Printer |
|--------|------|-------------|
| 3" Thermal Roll | 58mm × auto | **MUNBYN ITPP941** (~$69–$89) |
| Manila Tag | 4.25" × 9.25" | **Brother QL-820NWB** (~$149–$179) |
| Industrial Field Use | 3" thermal | **Zebra ZQ320 Plus** (~$299–$349) |

---

## 📱 Device Compatibility

- ✅ Desktop / Laptop (Chrome, Firefox, Edge, Safari)
- ✅ iPad / Tablet (landscape + portrait)
- ✅ iPhone / Android (mobile-optimized layout)
- ✅ Any modern browser — no installation required

---

## 💾 Data Storage

All data is stored in **browser localStorage** on each device:
- Permits, violations, users, and ticket sequence persist across sessions
- Data is **per-device** — not synced between devices by default
- Use **Export Backup** (Users tab) to save a JSON file and **Import Backup** to restore on another device

> **Note:** localStorage is device-specific. For multi-device use, host the app and manually export/import the backup JSON between devices, or integrate a backend (see below).

---

## 🌐 Hosting Options

### Option 1 — Tiiny.site (Easiest, no account needed)
1. Go to [tiiny.site](https://tiiny.site)
2. Drag and drop `index.html`
3. Get a live URL instantly (e.g. `vbc-parking.tiiny.site`)
4. Share the URL with your team

### Option 2 — GitHub Pages (Recommended for version control)
1. Create a GitHub account at [github.com](https://github.com)
2. Create a new **public** repository (e.g. `vbc-parking-control`)
3. Upload `index.html` and `README.md` to the repository
4. Go to **Settings → Pages → Source → main branch → / (root)**
5. GitHub will publish at: `https://<username>.github.io/vbc-parking-control/`

```bash
# Or via Git CLI:
git init
git add index.html README.md
git commit -m "Initial VBC Parking Control deployment"
git branch -M main
git remote add origin https://github.com/<username>/vbc-parking-control.git
git push -u origin main
```

Then enable GitHub Pages in repository Settings → Pages.

### Option 3 — Local Network (Office Wi-Fi)
Open `index.html` directly in any browser — no server needed.  
Share the file via email, SharePoint, or USB for offline use.

---

## 🔐 Default Users

| Name | Role | PIN |
|------|------|-----|
| Bruno Fonseca | Administrator | 1234 |
| Jose M. Gonzalez | Administrator | 5678 |
| Jose Valencia | Manager | 9012 |
| Mike Torres | Parking Reporter | 3456 |
| Lisa Chen | Parking Reporter | 7890 |

> ⚠ Change PINs after first use via the **Users** tab → Edit user.

---

## 📂 Files

```
index.html          ← Main application (single file, self-contained)
README.md           ← This file
```

Everything is in a single HTML file — no dependencies, no build step, no server required.

---

## 🏢 VBC Tracy Facility — Parking Zones

| Zone | Color | Description |
|------|-------|-------------|
| Employee Parking | 🟢 Green | Main lot — Team Members Entrance |
| Visitor Parking | 🟡 Yellow | Front center — Guests Entrance |
| Side Office Parking | 🔴 Red | Right side — Office staff only |
| Handicap Parking | 🔵 Blue | ADA spaces — Valid permit required |

---

*VBC Parking Control · Tracy Facility · Internal Use Only*
