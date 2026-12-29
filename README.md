# 🌦️ Weather Insight App (React.js)

A responsive weather application built with **React.js** and **Vite**. It is the React version of my vanilla JavaScript weather app, featuring city search, current weather details, a 3-day forecast, saved last city (`localStorage`), and a dark/light theme toggle.

---

## 🚀 Live Demo
👉 **[View Live Weather App](https://04-weather-app-react.vercel.app/)**

---

## ✨ Features
- **City Search:** Search weather by city name using the search button or the `Enter` key.
- **Current Weather & Forecast:** Displays current temperature, condition, humidity, and a 3-day forecast from the `wttr.in` API.
- **Loading & Error Handling:** Shows a loading state while fetching, validates empty input, and checks `res.ok` to handle failed requests.
- **Persistent State:** Automatically saves and loads the last searched city using `localStorage` (defaults to Delhi if empty).
- **Dark / Light Theme:** Toggle between light and dark modes with a clean, glassmorphism-inspired responsive UI.

---

## 📦 Tech Stack
- **Frontend:** React.js (Functional Components & Hooks: `useState`, `useEffect`)
- **Build Tool:** Vite
- **API:** `wttr.in` (`?format=j1` JSON API)
- **Styling:** Modern CSS3 (Responsive Grid, Glassmorphism, Media Queries)
- **Storage:** Browser `localStorage`

---

## 📂 Project Structure
```text
src/
├── App.jsx    # Main component handling API fetch, state, search, and UI
├── App.css    # Responsive layout, glassmorphism styles, and dark mode
└── main.jsx   # Entry point mounting the React app to the DOM
```

---

## 🖥️ Run Locally
```bash
git clone [https://github.com/siddharthjohare/04-Weather-app-react.git](https://github.com/siddharthjohare/04-Weather-app-react.git)
cd 04-Weather-app-react
npm install
npm run dev
```

---

## 🔧 Future Improvements
- Add search-as-you-type debounce
- Show a specific "City not found" message for invalid city names
- Add a screenshot or short demo GIF
