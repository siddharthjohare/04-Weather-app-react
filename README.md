# 🌦️ Weather Insight App (React.js Version)

A responsive weather app built with React.js and Vite. It is the React version of my vanilla JavaScript weather app: city search, current weather, 3-day forecast, saved last city (LocalStorage) and a dark/light theme.

---

### 🚀 Live Deployment
👉 **[Click Here to View Live Weather Dashboard](https://04-weather-app-react.vercel.app/)**

---
**🛠️ Technical Implementation & Core Concepts**

This repository serves as a practical assessment of modular UI structuring and state lifecycle syncing:

Declarative State Hooks (useState): Managed independent rendering matrices tracking city metrics, operational loaders (loading), validation errors (error), and layout configurations (dark).

Lifecycle Synchronization (useEffect): Implemented clean page-load state syncing to trigger native network transfers instantly upon initial element mounting.

Asynchronous Web Operations: Authored try-catch block architectures wrapping native Fetch API arrays to cleanly query the wttr.in?format=j1 dataset using non-blocking JS structures.

Persistent Cache Management: Synchronized active state inputs with the client's browser layer (localStorage) to guarantee data integrity across unexpected view transitions and hardware drops.

Iterative Loop Mapping: Parsed multidimensional JSON telemetry streams using standard JavaScript .map() iterations to paint 3-day responsive weather summaries cleanly without runtime lag.

Advanced Responsive Interface: Programmed a modular glassmorphism visual viewport (backdrop-filter: blur) containing interactive grid styling setups, micro-interaction transformations, and adaptive CSS media blocks targeting viewport scale constraints under 520px.

**📦 Tech Stack Used**
Core UI Engine: React.js (Functional Architecture)

Build Architecture: Vite Bundler Engine

Style Engine: Modern Responsive CSS3 (Glassmorphic Profiles & Dynamic Media Wrappers)

API Engine: wttr.in Automated Global Weather Data Provider

Data Caching: Browser LocalStorage Web API

**📂 Codebase Folder Layout**
src/App.jsx - Master entry component containing mathematical data fetch handlers, state machines, and view fragments.

src/App.css - UI layout system implementing cross-platform media view adaptive grids and custom dark mode layout settings.

src/main.jsx - Root execution node mapping the functional DOM setup directly into the browser viewport canvas.

**📂 Codebase Folder Layout**
src/App.jsx - Master entry component containing mathematical data fetch handlers, state machines, and view fragments.

src/App.css - UI layout system implementing cross-platform media view adaptive grids and custom dark mode layout settings.

src/main.jsx - Root execution node mapping the functional DOM setup directly into the browser viewport canvas.

---

### 🎮 Functional Lifecycle & Architecture

The application flow strictly follows declarative React component principles:
```text
Component Mounts (useEffect)
       ↓
Checks LocalStorage for 'savedCity' (Defaults to "Delhi" if empty)
       ↓
getWeather() async function fires Fetch API payload
       ↓
JSON mapped into 'weather' state OR caught inside 'error' state boundary
       ↓
Dynamic layout rendering loop tracks UI theme switches (.container.dark)

---

### ✨ Features
- Search weather by city (button or Enter key)
- Current temperature, condition, humidity and forecast
- Loading and error messages; empty-input validation
- Last searched city saved in LocalStorage
- Dark / Light theme

### 🖥️ Run Locally
```bash
git clone https://github.com/siddharthjohare/04-Weather-app-react.git
cd 04-Weather-app-react
npm install
npm run dev
```

### 📸 Screenshot
<!-- Yahan apni screenshot/GIF lagao: ![App Screenshot](./screenshot.png) -->

### 🔧 Known Improvements (Next Steps)
- Add debounce for search-as-you-type
- Show a 'City not found' message for unknown cities
