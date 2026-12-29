<div align="center">

<img src="./screenshots/watermelon_logo.png"
     alt="WatermelonAI Logo"
     width="104"
     height="104" />

# WatermelonAI — Frontend Platform

### Intelligent Precision Agriculture, AI-Powered Leaf Disease Diagnosis & Satellite Remote Sensing

An enterprise-grade, multi-role **React 19 · Vite 8 · Tailwind CSS v4** single-page application empowering watermelon farmers, agricultural extension officers, researchers, and platform administrators through AI-powered leaf disease diagnosis, satellite-based remote sensing, NDVI vegetation monitoring, and weather-driven disease risk assessment.

Integrating **ground-level crop images** for deep learning-based disease classification with **Sentinel-2 multispectral satellite imagery**, accessed through **Google Earth Engine (GEE)**, to calculate NDVI and monitor crop health, vegetation conditions, and spatial variations across farmland. The platform also incorporates weather data for environmental monitoring and disease risk alerts, alongside expert consultation, disease escalation workflows, and native trilingual localization (**English · Sinhala · Tamil**).

<p>
  <img src="https://img.shields.io/badge/React-19.2.4-61DAFB?style=for-the-badge&logo=react&logoColor=black" alt="React 19" />
  <img src="https://img.shields.io/badge/Vite-8.0.4-646CFF?style=for-the-badge&logo=vite&logoColor=white" alt="Vite 8" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-4.2.2-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white" alt="Tailwind CSS v4" />
  <img src="https://img.shields.io/badge/TypeScript-TSX-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Leaflet-1.9.4-199900?style=for-the-badge&logo=leaflet&logoColor=white" alt="Leaflet" />
  <img src="https://img.shields.io/badge/Recharts-3.8.1-22B5BF?style=for-the-badge" alt="Recharts" />
  <img src="https://img.shields.io/badge/i18n-EN%20%7C%20SI%20%7C%20TA-2E7D32?style=for-the-badge" alt="Trilingual Support" />
  <img src="https://img.shields.io/badge/Status-Live_Verified-16A34A?style=for-the-badge" alt="Live Verified" />
</p>

<p>
  <a href="#-live-demo-walkthrough">Live Demo</a> ·
  <a href="#-architecture">Architecture</a> ·
  <a href="#-light--dark-theme">Themes</a> ·
  <a href="#-roles--access-control">RBAC</a> ·
  <a href="#-tech-stack">Tech Stack</a> ·
 <!--<a href="#-screenshots-gallery-downloadable">Screenshots</a> · -->
  <a href="#-getting-started">Quick Start</a> ·
  <a href="#-api-integration-directory">API Reference</a>
</p>

</div>

---

## 📑 Table of Contents

1. [Live Demo Walkthrough](#-live-demo-walkthrough)
2. [Light & Dark Theme Showcase](#-light--dark-theme-showcase)
3. [Project Overview & Value Proposition](#-project-overview--value-proposition)
4. [Architecture](#-architecture)
5. [Roles & Access Control](#-roles--access-control)
6. [Tech Stack](#-tech-stack)
<!--7. [Screenshots Gallery (Downloadable)](#-screenshots-gallery-downloadable) -->
7. [Repository Structure](#-repository-structure)
8. [Getting Started](#-getting-started)
9. [Configuration & Runtime Events](#-configuration--runtime-events)
10. [API Integration Directory](#-api-integration-directory)
11. [Localization & Theming](#-localization--theming)
12. [Troubleshooting & FAQ](#-troubleshooting--faq)
13. [Contributing & License](#-contributing--license)

---

## 🎬 Live Demo Walkthrough

Recorded directly against the **live running React frontend (`localhost:5173`) and Django REST backend (`127.0.0.1:8000`)**, demonstrating real authentication, live weather risk telemetry, online AI model status (`Watermelon-V1`), active officer/contact directories, dark mode, researcher NDVI analytics, and ground-truth training feedback.

<div align="center">
  <img src="./screenshots/watermelonai_live_demo.gif" alt="WatermelonAI Live Frontend Walkthrough Demo" width="920" />
  <br />
  
</div>

---

## 🌗 Light & Dark Theme Showcase

A pre-render bootstrap script in `index.html` guarantees **zero theme flash** on page load while keeping public and authentication views cleanly in light mode. Authenticated workspaces instantly respect the user's saved theme preference.

| ☀️ Light Mode (Live Farmer Dashboard) | 🌙 Dark Mode (Live Farmer Dashboard) |
| :---: | :---: |
| <img src="./screenshots/live/live_05_farmer_dashboard.png" width="440" alt="Light Mode Dashboard" /> | <img src="./screenshots/live/live_12_dashboard_dark.png" width="440" alt="Dark Mode Dashboard" /> |
| <sub>Live Anuradhapura weather alert: `27°C · 89% Humidity · 14 km/h Wind · Heavy Rain`</sub> | <sub>Synchronized Recharts hover tooltip, dark slate palette & accessible contrast</sub> |

---

## 📖 Project Overview & Value Proposition

Watermelon crops across South Asia face severe yield losses from foliar pathogens such as **Downy Mildew** and **Anthracnose**. **WatermelonAI** delivers a unified, role-aware digital agriculture platform that connects field-level growers directly to AI diagnostics, satellite imagery, and agricultural experts:

| Capability | Description |
| :--- | :--- |
| **Instant AI Leaf Diagnosis** | Drag-and-drop leaf upload (`JPG`/`PNG`, max 10 MB) connected to `/api/disease/analyze/` with live model status (`MODEL STATUS: ONLINE`), active model switcher (`Watermelon-V1`), confidence scores, and treatment guidance. |
| **Satellite NDVI Monitoring** | Interactive **Leaflet** satellite map supporting location search, custom farm polygon boundary drawing, vegetation health legend (`Stressed → Healthy`), and patch recovery tracking. |
| **Micro-Climate Weather Alerts** | Real-time regional weather widget (temperature, humidity, wind, rain risk) highlighting emerging or fading crop disease risks. |
| **3-Step Expert Case Escalation** | Farmers select a problem case, choose an available verified Agricultural Officer, attach field notes, and track resolution status in real time. |
| **Communications Hub & Broadcasts** | Direct farmer ↔ officer messaging with online presence indicators, plus regional broadcast alerts polled globally every 10 seconds with Web Audio chimes and animated unread badges. |
| **AI Training Feedback Loop** | Researchers and admins inspect officer-verified ground-truth samples (image, AI prediction, expert correction) and export curated **JSON** annotations or **ZIP** image archives. |
| **Advisory & Report Exports** | Real-time outbreak trend breakdown (`Healthy · Mildew · Anthracnose`) with one-click **PDF**, **Excel (XLS)**, and **CSV** generation. |
| **Admin Governance & Support** | Full account lifecycle management (block/unblock, daily policy caps) and triage queue for landing-page problem reports. |

---

## 🏗️ Architecture

### 1. System & Integration Architecture

```mermaid
flowchart LR
    subgraph Client["Frontend SPA — React 19 + Vite 8"]
        direction TB
        SHELL["App Shell (App.tsx)\nRBAC · History Sync · Polling"]
        UI["UI Layer\nTailwind CSS v4 + Radix UI + Lucide"]
        VIZ["Geospatial & Analytics\nLeaflet + Recharts"]
        I18N["Localization & Theme\nEN / SI / TA · Dark / Light"]
    end

    subgraph Browser["Browser APIs"]
        LS["localStorage\nJWT · Theme · Lang · Active Tab"]
        AUDIO["Web Audio API\nBroadcast Alert Chime"]
    end

    subgraph Backend["Django REST Backend (http://127.0.0.1:8000)"]
        AUTH["/api/auth/* & /api/email/*\nJWT Auth · Profiles · Admin"]
        AI["/api/disease/*\nInference · History · Models"]
        SAT["/api/satellite/*\nFarms · NDVI · Insights"]
        ESC["/api/escalation/*\nEscalations · Chat · Training Data"]
        MGMT["/api/management/* & /api/settings/*\nPDF/XLS/CSV Exports · Prefs"]
    end

    SHELL <--> UI
    UI <--> VIZ
    SHELL <--> I18N
    SHELL <--> LS
    SHELL --> AUDIO
    SHELL <--> AUTH
    UI <--> AI
    VIZ <--> SAT
    SHELL <--> ESC
    UI <--> MGMT
```

### 2. Role-Based Navigation & Module Map

```mermaid
flowchart TD
    ENTRY["App.tsx (Entry & State Router)"] --> AUTH{"JWT access_token\nin localStorage?"}

    AUTH -->|No| PUB["Public & Auth Views (Forced Light Mode)"]
    PUB --> P1["LandingPage (/)"]
    PUB --> P2["Login (/login)"]
    PUB --> P3["Register (/register)"]
    PUB --> P4["PasswordResetRequest / Confirm"]
    PUB --> P5["EmailVerification (/verify-email)"]

    AUTH -->|Yes| BOOT["Parallel GET /api/auth/profile/ & /api/settings/"]
    BOOT --> ROLE{"Resolve User Role"}

    ROLE -->|Farmer| F["Analytics · Satellite · AI Diagnosis\nComms · Escalate · Data · Settings"]
    ROLE -->|Agri Officer| O["Analytics · Comms · Expert Review\nData · Settings"]
    ROLE -->|Researcher| R["Analytics · AI Training Center\nSatellite Insights · Data · Settings"]
    ROLE -->|Admin / Superuser| A["Analytics · AI Training Center\nUser Accounts · Problem Reports · Settings"]
```

### 3. Zero-Flash Auth, Theme & Settings Bootstrap

```mermaid
sequenceDiagram
    participant HTML as index.html (Pre-Render)
    participant APP as App.tsx
    participant API as Backend API
    participant LS as localStorage

    HTML->>LS: Inspect access_token & theme_preference
    Note over HTML: Applies dark/light class BEFORE React mounts<br/>(Auth & landing routes stay light)
    HTML->>APP: Mount React 19 Root
    APP->>API: Promise.all([GET /api/auth/profile/, GET /api/settings/])
    alt 401 Unauthorized
        API-->>APP: 401
        APP->>LS: Clear access_token
        APP-->>HTML: Redirect /login + Toast notification
    else 200 OK
        API-->>APP: role, is_restricted, theme_preference, language, lat/lng
        APP->>LS: Persist settings & coordinates
        APP->>APP: Dispatch watermelon-language-change event
        APP->>APP: Guard activeSection against role allowedSections
        APP-->>HTML: Render role-scoped Sidebar + Workspace
    end
```

---

## 👥 Roles & Access Control

| Module | Route | Farmer | Agri Officer | Researcher | Admin |
| :--- | :--- | :---: | :---: | :---: | :---: |
| **Analytics Dashboard** | `/dashboard` | ✅ | ✅ | ✅ | ✅ |
| **Weather & Crop Risk Widget** | `/dashboard` | ✅ | — | — | — |
| **Satellite NDVI Monitoring** | `/satellite` | ✅ | — | — | — |
| **AI Disease Diagnosis** | `/diagnosis` | ✅ | — | — | — |
| **Communications Hub** | `/communications` | ✅ | ✅ | — | — |
| **Escalate Case (3-Step Wizard)** | `/escalate` | ✅ | — | — | — |
| **Expert Review Queue** | `/expert-review` | — | ✅ | — | — |
| **Satellite Data Insights** | `/satellite-insights` | — | — | ✅ | — |
| **AI Training Center** | `/ai-training` | — | — | ✅ | ✅ |
| **Data Management & Exports** | `/data` | ✅ | ✅ | ✅ | — |
| **User Account Management** | `/user-management` | — | — | — | ✅ |
| **Problem Reports & Tickets** | `/support-tickets` | — | — | — | ✅ |
| **System Settings** | `/settings` | ✅ | ✅ | ✅ | ✅ |

### Account Restriction Policy Enforcement

When `profile.is_restricted` is enabled by an Administrator, a global amber warning banner and toast alert are displayed across the workspace enforcing role-specific daily quotas:

| Role | Daily Quota Cap | Remaining Counter Field |
| :--- | :--- | :--- |
| **Farmer** | `3` disease scans / day | `daily_remaining_scans` |
| **Agri Officer** | `3` farmer case reviews / day | `daily_remaining_reviews` |
| **Researcher** | `3` dataset downloads / day | `daily_remaining_downloads` |

---

## 🧰 Tech Stack

| Category | Technology | Version | Rationale |
| :--- | :--- | :--- | :--- |
| **Core Framework** | React | `^19.2.4` | Modern concurrent UI & hook ecosystem |
| **Build & Dev Server** | Vite | `^8.0.4` | Instant HMR & optimized Rollup production builds |
| **Styling** | Tailwind CSS + `@tailwindcss/vite` | `^4.2.2` | Zero-runtime CSS utilities & class-based dark mode |
| **Animations** | `tailwindcss-animate` / `tw-animate-css` | `^1.0.7` / `^1.4.0` | Smooth mount, dialog & state transitions |
| **Component Primitives** | Radix UI (`@radix-ui/react-*`) | `^1.x – ^2.x` | Accessible, keyboard-navigable headless primitives |
| **Icons** | `lucide-react` | `^1.8.0` | Crisp SVG icon library |
| **Maps & GIS** | Leaflet + `react-leaflet` | `^1.9.4` / `^5.0.0` | High-resolution satellite tiles & polygon drawing |
| **Data Visualization** | Recharts | `^3.8.1` | Responsive bar, trend & donut charts with tooltips |
| **Notifications** | Sonner | `^2.0.7` | Stackable toast alerts for auth, warnings & broadcasts |
| **Theming** | `next-themes` + Pre-render Sync | `^0.4.6` | Persistent Light/Dark theme without FOUC |
| **Panels** | `react-resizable-panels` | `^4.10.0` | Flexible dashboard layout control |
| **Linting & Automation** | ESLint + `puppeteer-core` | `^9.39.4` / `^25.11.0` | Code quality & automated browser verification |

---

## 📸 Screenshots Gallery (Downloadable)

All live captures are stored as individual **1440×900 PNG** files inside [`screenshots/live/`](./screenshots/live/) (plus complete role archives in [`screenshots/roles/`](./screenshots/roles/) and annotated versions in [`screenshots/annotated/`](./screenshots/annotated/)). Click any **⬇️ Download** link to save an individual screenshot separately.

### 🌐 Public & Authentication Flow

| Preview | Screen & Download |
| :---: | :--- |
| <img src="./screenshots/live/live_01_landing.png" width="380" alt="Landing Page" /> | **Landing Page** — Hero banner, features, technology overview & support modal.<br />[⬇️ Download `live_01_landing.png`](./screenshots/live/live_01_landing.png) |
| <img src="./screenshots/live/live_02_register_roles.png" width="380" alt="Register Roles" /> | **Register — Role Selection** — Choose Farmer, Researcher, or Agri Officer.<br />[⬇️ Download `live_02_register_roles.png`](./screenshots/live/live_02_register_roles.png) |
| <img src="./screenshots/live/live_04_login.png" width="380" alt="Login Page" /> | **Login Page** — Live JWT authentication form connected to `/api/auth/login/`.<br />[⬇️ Download `live_04_login.png`](./screenshots/live/live_04_login.png) |

### 👨‍🌾 Farmer Portal (Live Backend Data)

| Preview | Screen & Download |
| :---: | :--- |
| <img src="./screenshots/live/live_05_farmer_dashboard.png" width="380" alt="Farmer Dashboard" /> | **Analytics Dashboard** — Live auth toast, KPI cards, Recharts activity chart & live Anuradhapura weather alert (`27°C`, `89%` humidity, `Heavy Rain`).<br />[⬇️ Download `live_05_farmer_dashboard.png`](./screenshots/live/live_05_farmer_dashboard.png) |
| <img src="./screenshots/live/live_06_satellite_map.png" width="380" alt="Satellite Monitoring" /> | **Satellite Monitoring** — Interactive Leaflet map with location search, farm boundary drawing & NDVI health legend.<br />[⬇️ Download `live_06_satellite_map.png`](./screenshots/live/live_06_satellite_map.png) |
| <img src="./screenshots/live/live_07_ai_diagnosis.png" width="380" alt="AI Disease Diagnosis" /> | **AI Disease Diagnosis** — **`MODEL STATUS: ONLINE`**, active model `Watermelon-V1`, endpoint `/api/disease/analyze/` & leaf upload panel.<br />[⬇️ Download `live_07_ai_diagnosis.png`](./screenshots/live/live_07_ai_diagnosis.png) |
| <img src="./screenshots/live/live_08_communications.png" width="380" alt="Communications Hub" /> | **Communications Hub** — Live online contacts (`Test user 123`, `gangula`), officer tab & regional broadcast alerts.<br />[⬇️ Download `live_08_communications.png`](./screenshots/live/live_08_communications.png) |
| <img src="./screenshots/live/live_09_case_escalation.png" width="380" alt="Case Escalation" /> | **Case Escalation** — Live verified officers (`Sandaru`, `Demo Officer`) ready for 3-step expert consultation.<br />[⬇️ Download `live_09_case_escalation.png`](./screenshots/live/live_09_case_escalation.png) |
| <img src="./screenshots/live/live_10_data_export.png" width="380" alt="Data Management" /> | **Data Management** — Live outbreak trends (`Healthy 75% · Mildew 15% · Anthracnose 10%`), dynamic alerts & PDF/Excel/CSV export.<br />[⬇️ Download `live_10_data_export.png`](./screenshots/live/live_10_data_export.png) |
| <img src="./screenshots/live/live_11_settings.png" width="380" alt="Settings Module" /> | **System Settings** — Profile info, default GPS coordinates, broadcast alert toggle, theme & language (`EN / SI / TA`).<br />[⬇️ Download `live_11_settings.png`](./screenshots/live/live_11_settings.png) |
| <img src="./screenshots/live/live_12_dashboard_dark.png" width="380" alt="Dark Mode Dashboard" /> | **Dark Mode Dashboard** — Full dark slate theme with synchronized Recharts tooltip & live weather metrics.<br />[⬇️ Download `live_12_dashboard_dark.png`](./screenshots/live/live_12_dashboard_dark.png) |

### 🌾 Agricultural Officer Portal

| Preview | Screen & Download |
| :---: | :--- |
| <img src="./screenshots/live/live_13_officer_review.png" width="380" alt="Officer Review Queue" /> | **Expert Review Queue** — Live officer session reviewing farmer-escalated diagnosis requests with search & filter controls.<br />[⬇️ Download `live_13_officer_review.png`](./screenshots/live/live_13_officer_review.png) |
| <img src="./screenshots/live/live_14_officer_broadcast.png" width="380" alt="Officer Broadcasts" /> | **Officer Communications & Broadcasts** — Direct consultations & regional alert broadcasting.<br />[⬇️ Download `live_14_officer_broadcast.png`](./screenshots/live/live_14_officer_broadcast.png) |

### 🔬 Researcher Portal (Live Backend Data)

| Preview | Screen & Download |
| :---: | :--- |
| <img src="./screenshots/live/live_15_researcher_insights.png" width="380" alt="Satellite Data Insights" /> | **Satellite Data Insights** — Live `4 Total Plots`, `4 Total Scans`, `0.44 Avg NDVI`, **NDVI Monthly Trend** chart & **Health Distribution** donut (`25%` each).<br />[⬇️ Download `live_15_researcher_insights.png`](./screenshots/live/live_15_researcher_insights.png) |
| <img src="./screenshots/live/live_16_researcher_training.png" width="380" alt="AI Training Center" /> | **AI Training Center** — Live verified **Sample #1** leaf image (`Downy Mildew`, `100.0%` confidence, verified by `Sandaru`), `100%` verification rate, JSON & ZIP image export.<br />[⬇️ Download `live_16_researcher_training.png`](./screenshots/live/live_16_researcher_training.png) |

### 🛡️ Administrator Portal

| Preview | Screen & Download |
| :---: | :--- |
| <img src="./screenshots/roles/role4_admin_02_user_management.png" width="380" alt="User Management" /> | **User Account Management** — Platform-wide role inspection, block/unblock controls & daily restriction policy enforcement.<br />[⬇️ Download `role4_admin_02_user_management.png`](./screenshots/roles/role4_admin_02_user_management.png) |
| <img src="./screenshots/roles/role4_admin_03_support_tickets.png" width="380" alt="Problem Reports" /> | **Problem Reports & Support Tickets** — Triage landing-page user inquiries, filter by category/priority & send resolutions.<br />[⬇️ Download `role4_admin_03_support_tickets.png`](./screenshots/roles/role4_admin_03_support_tickets.png) |

> **Additional Screenshot Packs:** Clean single-view captures live in [`screenshots/`](./screenshots/), full role archives live in [`screenshots/roles/`](./screenshots/roles/), and annotated UI walkthroughs live in [`screenshots/annotated/`](./screenshots/annotated/).

---

## 📁 Repository Structure

```text
watermelonApp/
├── index.html                        # Entry HTML + zero-flash light/dark bootstrap script
├── package.json                      # Dependencies & npm scripts
├── vite.config.js                    # Vite 8 + React + Tailwind v4 plugin config
├── eslint.config.js                  # ESLint rules
├── watermelon_logo.png               # Brand logo
├── public/                           # Static backgrounds, icons & favicon
├── screenshots/
│   ├── watermelonai_live_demo.gif    # Live backend-backed animated walkthrough GIF (64 frames)
│   ├── watermelonai_demo.gif         # Standard role walkthrough GIF (56 frames)
│   ├── live/                         # Live-captured screenshots with real backend data
│   ├── roles/                        # Role-organized PNG archive (21 files)
│   └── annotated/                    # Annotated UI captures (14 files)
└── src/
    ├── main.tsx                      # React 19 root mount
    ├── styles/                       # Tailwind v4, fonts & theme CSS tokens
    ├── assets/                       # Bundled static media
    └── app/
        ├── App.tsx                   # App shell, URL sync, RBAC, polling & theme engine
        ├── utils/
        │   └── translations.ts       # Trilingual dictionary (en · si · ta)
        └── components/
            ├── Sidebar.tsx           # Role-filtered navigation + unread broadcast badge
            ├── AnalyticsDashboard.tsx
            ├── AIDiagnosisModule.tsx
            ├── AITrainingCenter.tsx
            ├── SatelliteMonitoringView.tsx
            ├── SatelliteInsightsPanel.tsx
            ├── WeatherRiskWidget.tsx
            ├── TreatmentRecommendation.tsx
            ├── RecentScansTable.tsx
            ├── EscalationModule.tsx
            ├── OfficerEscalationTable.tsx
            ├── CommunicationModule.tsx
            ├── DataExportModule.tsx
            ├── UserManagementModule.tsx
            ├── AdminSupportModule.tsx
            ├── SettingsModule.tsx
            ├── landing/LandingPage.tsx
            ├── auth/                 # Login, Register, EmailVerification, PasswordReset
            └── ui/                   # Reusable Radix UI + Tailwind primitives (48 files)
```

---

## 🚀 Getting Started

### Prerequisites

- **Node.js** `>= 18.x` (LTS `20.x` recommended)
- **npm** `>= 9.x`
- **WatermelonAI Backend API** running at `http://127.0.0.1:8000`

### Installation & Run

```bash
# 1. Clone the repository
git clone https://github.com/Gangula-Sandaru/watermelonAI-front-end.git
cd watermelonAI-front-end

# 2. Install dependencies
npm install

# 3. Start development server with HMR
npm run dev
```

Visit `http://localhost:5173` in your browser.

### Available Scripts

| Command | Description |
| :--- | :--- |
| `npm run dev` | Starts Vite dev server with Hot Module Replacement |
| `npm run build` | Builds optimized production bundle into `dist/` |
| `npm run preview` | Serves the production bundle locally for QA |
| `npm run lint` | Runs ESLint across all source files |

---

## ⚙️ Configuration & Runtime Events

### `localStorage` Keys

| Key | Purpose |
| :--- | :--- |
| `access_token` | JWT Bearer token used for authenticated REST requests |
| `theme_preference` | Saved theme (`light` \| `dark`) applied before first paint |
| `language_preference` | Active UI language (`en` \| `si` \| `ta`) |
| `watermelon_active_section` | Restores last active workspace tab across refreshes |
| `default_latitude` / `default_longitude` | Saved farm location coordinates for weather & map widgets |
| `broadcast_alerts` | Toggle (`true` \| `false`) for global broadcast toast + audio alerts |

### Custom Window Events

| Event Name | Trigger |
| :--- | :--- |
| `watermelon-theme-change` | Synchronizes Light/Dark mode across components and `documentElement` |
| `watermelon-language-change` | Updates all translated strings instantaneously without reloading |
| `watermelon-profile-updated` | Broadcasts profile edits from Settings to Header & Sidebar |
| `watermelon-auth-error` | Handles expired JWT (`401`) globally by clearing session and redirecting |

---

## 🔌 API Integration Directory

All requests target `http://127.0.0.1:8000` with `Authorization: Bearer <access_token>` for protected routes.

<details>
<summary><b>Click to expand all 40 integrated REST endpoints</b></summary>

### Auth, Email & Admin
- `POST /api/auth/login/` — Obtain JWT access & refresh tokens
- `POST /api/auth/register/` — Register Farmer, Researcher, or Agri Officer
- `GET  /api/auth/profile/` — Retrieve profile, role & restriction counters
- `POST /api/auth/password-change/` — Update account password
- `POST /api/auth/contact/` — Submit landing-page support / problem report
- `GET  /api/auth/admin/users/` — Admin user account management & restrictions
- `GET  /api/auth/admin/contact-submissions/` — Admin support ticket queue
- `POST /api/email/request-verification/` — Trigger verification email
- `POST /api/email/verify-email/` — Verify account email token
- `POST /api/email/request-password-reset/` — Send password reset email
- `POST /api/email/reset-password/` — Confirm password reset

### AI Disease Diagnosis & Models
- `POST /api/disease/analyze/` — Classify uploaded watermelon leaf image
- `GET  /api/disease/history/` — Fetch scan history records
- `GET  /api/disease/analytics/` — Dashboard KPI cards & weekly activity data
- `GET  /api/disease/researcher/analytics/` — Aggregated researcher pathogen analytics
- `GET  /api/disease/model/info/` — Active model metadata
- `GET  /api/disease/model/health/` — Model runtime health status
- `GET  /api/disease/model/available/` — List installed `.h5` models
- `POST /api/disease/model/switch/` — Switch active leaf classifier
- `GET  /api/disease/services/status/` — Backend & external AI service health

### Satellite & NDVI Monitoring
- `GET/POST /api/satellite/farms/` — List or save farm polygon boundaries
- `GET  /api/satellite/ndvi/` — Fetch vegetation index (NDVI) data
- `GET  /api/satellite/insights/` — Multi-farm NDVI trends & health distribution
- `GET  /api/satellite/export/` — Export satellite scan dataset

### Escalation, Communications & AI Training Loop
- `GET/POST /api/escalation/requests/` — Create or list case escalations
- `GET  /api/escalation/officers/` — List available agricultural officers
- `GET  /api/escalation/contacts/` — Messaging contacts & online status
- `POST /api/escalation/contacts/initiate/` — Start new consultation thread
- `GET/POST /api/escalation/broadcast/` — Fetch or publish regional broadcasts
- `GET  /api/escalation/disease-tags/` — Fetch standardized disease labels
- `GET  /api/escalation/dashboard/all-escalations/` — Officer review queue
- `GET  /api/escalation/dashboard/analytics/` — Escalation metrics
- `GET  /api/escalation/dashboard/performance/` — Officer response performance
- `GET  /api/escalation/dashboard/stats/` — Summary counts
- `GET  /api/escalation/dashboard/urgent/` — Urgent case alerts
- `GET  /api/escalation/training-data/` — Verified ground-truth samples (`JSON`)
- `GET  /api/escalation/training-data/images/` — Verified leaf images archive (`ZIP`)

### Data Exports & User Preferences
- `GET/POST /api/management/exports/` — Generate & list export history (`PDF` / `XLS` / `CSV`)
- `GET  /api/management/exports/trends-preview/` — Real-time outbreak trend advisory
- `GET/PATCH /api/settings/` — Persist language, theme, coordinates & alert flags

</details>

---

## 🌐 Localization & Theming

- **Trilingual Dictionary (`src/app/utils/translations.ts`)** — Full runtime translations for **English (`en`)**, **Sinhala (`si`)**, and **Tamil (`ta`)** consumed through the `useTranslation()` hook.
- **Role-Aware Theme Behavior** — Public and authentication pages intentionally render in crisp light mode for visual clarity, while all authenticated dashboards support instant switching between **Light** and **Dark** modes.

---

## 🛠️ Troubleshooting & FAQ

- **Model shows `OFFLINE` on AI Disease Diagnosis:** Ensure the backend AI inference service is loaded and reachable at `/api/disease/model/info/` and `/api/disease/model/available/`.
- **Session redirects back to `/login`:** The backend returned `401 Unauthorized` (expired or missing JWT token). Sign in again to refresh `access_token`.
- **Leaflet map tiles look blank:** Verify outbound internet access for satellite basemap tiles and ensure container height is intact.
- **CORS / network error on login:** Confirm the Django server is running on `http://127.0.0.1:8000` with CORS configured for `http://localhost:5173`.

---

## 🤝 Contributing & License

Contributions, bug reports, and feature requests are welcome:

1. Fork the repository
2. Create a branch (`git checkout -b feature/your-feature`)
3. Commit your changes (`git commit -m "feat: describe your change"`)
4. Push to the branch (`git push origin feature/your-feature`)
5. Open a Pull Request

This frontend is maintained as part of the **WatermelonAI** intelligent agriculture platform by **[Gangula-Sandaru](https://github.com/Gangula-Sandaru)**. Contact the repository owner for licensing and deployment terms.

<div align="center">
  <sub>Built with care for smarter, sustainable watermelon farming across South Asia.</sub>
</div>
