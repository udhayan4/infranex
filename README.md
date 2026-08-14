# InfraNex — Telecom Infrastructure Intelligence Platform

> **AI-Powered Telecom Infrastructure Intelligence & Field Operations Platform**  
> Built by **Infranite Globaltech Private Limited** (India · Est. 2023)

---

## 📡 Overview

**InfraNex** is an indigenous AI platform that fuses network, equipment, power, and field data from distributed telecom sites — predicting risk, prioritising field work, and validating visual evidence before issues escalate into network downtime.

The platform combines NOC-grade intelligence with a mobile/PWA field execution layer, serving telecom operators, tower companies, and EPC infrastructure partners across India.

---

## 🎨 Design System & Aesthetic

- **Theme**: Telecom Network Operations Center (NOC) dark theme (`#0B1220`)
- **Accent Colors**: Amber (`#FFB020` — signal/status lights) & Teal (`#2DD4BF` — live data telemetry)
- **Geometry**: Engineered `2px` sharp border radius, hairline borders (`rgba(232, 236, 243, 0.10)`), and luminous corner markers
- **Typography**:
  - `Space Grotesk` — Display headlines
  - `Inter` — Body copy
  - `IBM Plex Mono` — Telemetry readouts, metrics, coordinates, and CTAs
- **Signature Feature**: Interactive **36-Node Site Health Grid** with live radar scanning beam, interactive filter tabs (`ALL`, `CRIT`, `WARN`, `OK`), and real-time telemetry readout.

---

## 📁 Project Structure

```
├── .firebaserc              # Firebase project alias configuration
├── firebase.json            # Firebase Hosting configuration (SPA rewrites, cache & security headers)
├── .gitignore               # Git exclusions (node_modules, dist, .firebase, env files)
├── package.json             # Scripts & dependencies
├── vite.config.js           # Vite build configuration
├── index.html               # Entry HTML with Google Fonts & NOC favicon
├── src/
│   ├── components/
│   │   ├── Navbar.jsx        # Sticky glass NOC header with IST operational clock
│   │   ├── Hero.jsx          # Interactive 36-node Site Health Grid with live telemetry inspector
│   │   ├── StatStrip.jsx     # 4-stat hairline panel (50–100 sites, 05 capabilities, 10 KPIs, 2023)
│   │   ├── Context.jsx       # Problem statement for India's 4G/5G rollout scale
│   │   ├── Innovation.jsx    # 5 capability cards (RISK, MAINTENANCE, FIELD OPS, EVIDENCE, ENERGY)
│   │   ├── PilotPipeline.jsx # 8-step numbered sequence (01–08) responsive stepper
│   │   ├── PilotKPIs.jsx     # 10-row baseline measurement benchmark table with progress meters
│   │   ├── Outcome.jsx       # 2-column transformation panel & TRL readiness badge
│   │   ├── Company.jsx       # Modular B2B commercialisation & Infranite Globaltech credentials
│   │   ├── Vision.jsx        # Full-width quote band with amber-highlighted intelligence layer
│   │   ├── ClosingCTA.jsx    # Centered conversion band with pilot pipeline & pitch deck mailto
│   │   ├── Footer.jsx        # Corporate metadata & copyright
│   │   ├── ScrollProgress.jsx# Top laser scroll progress bar
│   │   └── ScrollToTop.jsx   # Floating NOC beacon return button
│   ├── hooks/
│   │   └── useScrollReveal.js# Directional and staggered scroll reveal hook
│   ├── App.jsx               # Main application container
│   ├── index.css             # Design tokens, NOC styling, animations, responsive rules
│   └── main.jsx              # React DOM mounting entry point
└── dist/                     # Static production bundle for Firebase Hosting
```

---

## 💻 Local Development

### 1. Install Dependencies
```bash
npm install
```

### 2. Run Local Development Server
```bash
npm run dev
```
Open [http://localhost:3000](http://localhost:3000) in your browser.

### 3. Build for Production
```bash
npm run build
```
The optimized static production bundle is generated in the `dist/` directory.

### 4. Preview the Production Build
```bash
npm run preview
```

---

## 🔥 Firebase Hosting Deployment

This project is pre-configured for **Firebase Hosting** with SPA routing rewrites (`source: "**" -> destination: "/index.html"`), cache control headers for static assets, and security headers.

### Prerequisites
Install the Firebase CLI globally if you haven't already:
```bash
npm install -g firebase-tools
```

### Step 1: Login to Firebase
```bash
firebase login
```

### Step 2: Set or Switch Firebase Project
Link your Firebase project:
```bash
firebase use <your-firebase-project-id>
```
*(Or create a new project in the [Firebase Console](https://console.firebase.google.com/)).*

### Step 3: Build & Deploy
Run the automated deploy script:
```bash
npm run deploy
```
Or run the steps manually:
```bash
npm run build
firebase deploy --only hosting
```

Your site will be deployed live at:
`https://<your-firebase-project-id>.web.app` or `https://<your-firebase-project-id>.firebaseapp.com`.

---

## 🔒 Security & Performance

- **Zero Secrets**: Contains no API keys, private credentials, or environment secrets.
- **Fast Lighthouse Score**: Zero heavy imagery, system-rendered CSS/SVG graphics, and optimized asset bundling.
- **Security Headers**: Includes `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, `X-XSS-Protection: 1; mode=block`, and `Referrer-Policy: strict-origin-when-cross-origin`.
- **Cache Optimization**: Immutable 1-year caching for fingerprinted assets in `/assets/**`.

---

## 🏢 Corporate Entity

**Infranite Globaltech Private Limited**  
Incorporated: May 2023 · India  
Domain: Telecom Infrastructure Software & AI Operations
