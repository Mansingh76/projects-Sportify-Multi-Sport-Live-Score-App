# 🏆 Sportify – Multi-Sport Live Score App

A clean, **ad-free**, multi-sport live score application built with the **MERN stack**.  
Supports **Cricket, Football, Basketball, UFC, Tennis, and F1**, with real-time updates, favorites, and pinned matches.  

---

## 🚀 Features
- 📊 **Live Scores** – Multi-sport support via APIs.
- 🏟 **Match Details** – Sport-specific layouts.
- 🔐 **User Authentication** – JWT-based login & signup.
- 📌 **Pin Matches** – Save matches to *My Matches*.
- ⭐ **Favorites** – Teams & leagues feed.
- 🌙 **Dark Mode** – Seamless theme toggle.
- 🎨 **Modern UI** – Clean, card-based design with TailwindCSS.

---

## 🛠 Tech Stack
**Frontend:** React.js + TailwindCSS  
**Backend:** Node.js + Express.js  
**Database:** MongoDB  
**Auth:** JWT (JSON Web Tokens)  
**APIs:**
- 🏏 CricAPI (Cricket)
- ⚽ API-Football
- 🏀 API-Basketball
- 🥊 UFC API
- 🎾 API-Tennis
- 🏎 Ergast F1 API

---

## 📂 Project Structure
```
/client   → React + Tailwind frontend
/server   → Node.js + Express backend
```

### Frontend (React)
```
/src
  App.js
  /components
    Navbar.jsx
    SportTabs.jsx
    MatchCard.jsx
    MatchDetail.jsx
    PinnedMatches.jsx
    Favorites.jsx
    Profile.jsx
  /pages
    Home.jsx
    Login.jsx
    Signup.jsx
    MyMatches.jsx
    MatchDetailPage.jsx
```

### Backend (Node.js)
```
/server
  index.js
  /routes
  /models
  /controllers
  /middleware
```

---

## ⚙️ Installation & Setup

### 1. Clone the Repository
```bash
git clone https://github.com/your-username/sportify.git
cd sportify
```

### 2. Setup Backend
```bash
cd server
cp .env.example .env   # Add your MongoDB URI + JWT Secret + API keys
npm install
npm run dev
```

### 3. Setup Frontend
```bash
cd client
npm install
npm run dev
```

Frontend → http://localhost:5173  
Backend → http://localhost:5000  

---

## 📅 Development Plan
- **Week 1:** MERN setup + Auth + UI skeleton.
- **Week 2:** Cricket API integration + Match Details → Expand to Football/Basketball.
- **Week 3:** Pin Matches + Favorites + My Matches tab.
- **Week 4:** Theme toggle, polish UI, deploy (Vercel + Render).

---

## 📦 Deployment
- **Frontend:** [Vercel](https://vercel.com/)
- **Backend:** [Render](https://render.com/)
- **Database:** [MongoDB Atlas](https://www.mongodb.com/cloud/atlas)

---

## ✨ Future Enhancements
- Push notifications for live events.
- Multi-language support.
- Advanced analytics (stats, player profiles).

---

## 🤝 Contributing
1. Fork the project.
2. Create your feature branch (`git checkout -b feature/amazing-feature`).
3. Commit your changes (`git commit -m 'Add amazing feature'`).
4. Push to the branch (`git push origin feature/amazing-feature`).
5. Open a Pull Request.

---

## 📜 License
MIT License © 2025 [Your Name]
