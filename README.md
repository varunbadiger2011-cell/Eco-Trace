# 🌿 EcoTrace — AI Carbon Footprint Tracker
### WAD Internal Project · Version 2.0

---

## 🚀 Quick Start (VS Code + Live Server)

1. **Extract** `ecotrace_project.zip` to a folder
2. Open the `ecotrace` folder in **VS Code**
3. Install the **Live Server** extension _(Ritwick Dey, 5-star, 40M+ downloads)_
4. Right-click **`index.html`** → **"Open with Live Server"**
5. Browser opens at `http://127.0.0.1:5500` — done ✅

> ⚠️ Open via Live Server, not by double-clicking the file directly.  
> Requires internet for Google Fonts + Chart.js CDN (or see offline note below).

---

## 📁 Project Structure

```
ecotrace/
├── index.html              ← Landing page (Hero, Calculator, Features)
├── css/
│   └── style.css           ← All styles — homepage + dashboard + about
├── js/
│   ├── main.js             ← Cursor, canvas particles, scroll reveal, hamburger
│   └── calculator.js       ← Fixed emission engine, step navigation, localStorage save
├── pages/
│   ├── dashboard.html      ← Full dashboard with 4 Chart.js charts + sidebar
│   └── about.html          ← Project info, emission factors, tech stack
├── assets/
│   └── favicon.svg
└── README.md
```

---

## ✅ What's Fixed in v2.0

| Issue | Fix Applied |
|-------|-------------|
| Calculator not computing correctly | Rewrote all emission factor maps — keys now perfectly match dropdown `value` attributes |
| Energy tab showing 0 | Grid EF look-up (`coal`/`mixed`/`partial`/`solar`) now correctly mapped |
| Food tab wrong values | `dietType`, `wasteLevel`, `localFood` keys aligned with select values |
| Dashboard sidebar collapsing | Sidebar now `position:fixed`, `height:100vh` with `dash-main` using `margin-left:260px` |
| Charts not rendering properly | Added `destroyChart()` before rebuilds; fixed `maintainAspectRatio:false` + min-height on `.chart-body` |
| Dashboard UI broken on mobile | Mobile: sidebar hidden off-screen, toggle button reveals it; all chart rows stack to single column |
| Results not appearing | Added `.calc-results.show` pattern; results auto-scroll into view after calculation |
| No data flow between pages | `localStorage.setItem('ecotrace_latest', ...)` in calculator; dashboard reads on load |
| History not persisting | Added `ecotrace_history` array — appends each calculation, capped at 12 entries |

---

## 🔢 Verified Emission Factors

### Transport
| Vehicle | Factor |
|---------|--------|
| Petrol car | 0.21 kg CO₂/km |
| Diesel car | 0.17 kg CO₂/km |
| Electric car | 0.05 kg CO₂/km |
| Motorcycle | 0.09 kg CO₂/km |

*Source: UK DEFRA 2023, IPCC AR6*

### Food
| Diet | kg CO₂e/month |
|------|---------------|
| Vegan | 50 |
| Vegetarian | 80 |
| Mixed | 120 |
| High Meat | 180 |
| High Beef | 220 |

*Source: Poore & Nemecek (2018)*

### Energy
| Grid | kg CO₂/kWh |
|------|------------|
| Coal-heavy | 0.82 |
| Mixed | 0.53 |
| Partial renewables | 0.22 |
| 100% Solar | 0.05 |

*Source: CEA India 2023, IEA*

---

## 🛠 Tech Stack

| Layer | Tech |
|-------|------|
| Markup | HTML5 |
| Styling | CSS3 (Custom Properties, Grid, Flexbox, Animations) |
| Logic | Vanilla JavaScript ES6+ |
| Charts | Chart.js v4 (CDN) |
| Fonts | Google Fonts — Syne + Instrument Sans |
| Storage | Browser localStorage |

---

## 🌐 Pages & Navigation

| Page | File | Description |
|------|------|-------------|
| Home | `index.html` | Hero, Calculator, Features, How it Works, Tech Stack |
| Dashboard | `pages/dashboard.html` | KPI cards, 4 charts, AI recs, Goals, History |
| About | `pages/about.html` | Project info, emission factor tables, timeline |

---

## 🔁 Data Flow

```
Calculator (index.html)
  │
  ├─ calcEmissions() runs on button click
  ├─ Saves to localStorage['ecotrace_latest']
  └─ Appends to localStorage['ecotrace_history']
           │
           ▼
Dashboard (pages/dashboard.html)
  ├─ Reads 'ecotrace_latest' on page load
  ├─ Reads 'ecotrace_history' for trend chart
  ├─ Builds 4 Chart.js charts
  ├─ Renders AI recommendations
  └─ Loads / saves goals
```

---

## 🏗 MERN Stack Upgrade (Future)

The project is architected to migrate to MERN:

```
client/          ← React (Vite/CRA)
  src/
    components/  ← Navbar, Calculator, Dashboard, Charts
    context/     ← AuthContext (JWT login state)
    utils/       ← calcEmissions.js (same logic, ES module)

server/          ← Node.js + Express
  models/
    User.js      ← Mongoose user schema
    Entry.js     ← Carbon entry with calculated results
  routes/
    auth.js      ← Register / Login / Me
    entries.js   ← CRUD for carbon entries
    dashboard.js ← Aggregated stats
  index.js       ← Express + MongoDB connection
```

**To run MERN version:**
```bash
# Server
cd server && npm install && npm run dev

# Client
cd client && npm install && npm start
```
Set `MONGODB_URI` in `server/.env` to your Atlas connection string.

---

## 📋 Offline Usage

If you don't have internet, download these two files and add them locally:
- Chart.js: https://cdn.jsdelivr.net/npm/chart.js@4.4.0/dist/chart.umd.min.js
- Google Fonts: embed the @import in style.css with downloaded font files

---

*EcoTrace — Built with 💚 for a greener planet*
