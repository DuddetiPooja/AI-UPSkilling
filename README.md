# 🚀 AI Upskilling – Adaptive Technology Upskilling Platform

**AI Upskilling** is a web platform that helps students and developers reach their career goals. It assesses your current skills, finds the gaps for your target role, recommends what to learn next, builds a personal learning roadmap and tracks your progress. It's built with **React**, **TypeScript** and **Tailwind CSS**.

🔗 **Live Demo:** https://ai-upskilling.onrender.com/profile

---

## 🎯 How It Works

1. **Sign up** and log in.
2. **Take the assessment:** choose your career goal (for example Frontend Developer, Data Scientist or Cloud Engineer), your current skills, your interests and your weekly study hours.
3. **See your skill gap analysis:** compare your skills with what the role needs.
4. **Get recommendations:** technologies to learn, ordered by priority, with resources and estimated hours.
5. **Follow your roadmap:** a phase-by-phase learning plan with sessions to complete.
6. **Track your progress:** readiness score, streaks, hours and badges.
7. **Ask the AI Mentor** for help with technical topics.

---

## ✨ Features

- 🔐 **Sign up and log in**, with protected pages
- 📝 **Adaptive skill assessment** based on your goal, level and interests
- 📊 **Skill gap analysis** that marks each skill as Mastered, On Track, Gap Identified or Critical Missing
- 💡 **Smart technology recommendations** with priority, difficulty and learning resources
- 🗺️ **Personal learning roadmap** split into phases and sessions
- 📈 **Progress dashboard** with career readiness score, hours invested and activity streak
- 🏆 **Achievement badges** for streaks, skills and milestones
- 🤖 **AI Mentor** chat for learning help
- 👤 **Profile settings** with learning modes: Adaptive, Fast-Track and Deep-Dive
- 💾 **Saves your data** in the browser, so your progress stays after a refresh
- 📱 **Responsive design** with smooth animations

---

## 🧭 Supported Career Goals

Frontend Developer • Backend Developer • MERN Stack • Java Full Stack • Python Full Stack • Full Stack Developer • AI Engineer • Machine Learning Engineer • Data Scientist • Data Analyst • Cloud Engineer • and more

---

## 🛠️ Built With

| Technology | Purpose |
|------------|---------|
| **React 19** | User interface |
| **TypeScript** | Type-safe JavaScript |
| **Vite** | Development server and build tool |
| **Tailwind CSS** | Styling |
| **React Router** | Page navigation and protected routes |
| **Context API** | Global app state |
| **Motion** | Animations |
| **Lucide React & React Icons** | Icons |
| **localStorage** | Saving user data in the browser |

---

## 📁 Folder Structure

```
AI-UPSkilling/
├── index.html              # Main HTML page
├── package.json            # Project info and scripts
├── vite.config.ts          # Vite settings
├── tsconfig.json           # TypeScript settings
├── .env.example            # Example environment variables
└── src/
    ├── main.tsx            # App entry point
    ├── App.tsx             # Routes and protected pages
    ├── index.css           # Global styles
    ├── types.ts            # TypeScript types
    ├── context/
    │   └── AppContext.tsx  # App state, login, assessment logic
    ├── components/
    │   ├── Navbar.tsx      # Top navigation bar
    │   ├── Footer.tsx      # Footer
    │   └── AppLayout.tsx   # Shared page layout
    └── pages/
        ├── Home.tsx            # Landing page
        ├── Login.tsx           # Login page
        ├── Signup.tsx          # Sign-up page
        ├── Dashboard.tsx       # Main dashboard
        ├── Assessment.tsx      # Skill assessment
        ├── GapAnalysis.tsx     # Skill gap analysis
        ├── Recommendations.tsx # Technology recommendations
        ├── Roadmap.tsx         # Learning roadmap
        ├── Progress.tsx        # Progress tracker
        ├── Profile.tsx         # User profile
        └── AIMentor.tsx        # AI Mentor chat
```

---

## 🚀 Run Locally

1. Clone the repository:
   ```bash
   git clone https://github.com/DuddetiPooja/AI-UPSkilling.git
   ```
2. Open the folder:
   ```bash
   cd AI-UPSkilling
   ```
3. Install the packages:
   ```bash
   npm install
   ```
4. Start the app:
   ```bash
   npm run dev
   ```
5. Open `http://localhost:3000` in your browser.

> ⚠️ You need [Node.js](https://nodejs.org) installed.

---

## 🌐 Build and Deploy

```bash
npm run build
```

Upload the `dist` folder to **Vercel**, **Netlify** or **Render**.

---

## 🔮 Future Improvements

- Connect the AI Mentor to the **Gemini API** for real AI answers
- Add a backend and database for secure login and saved progress across devices
- Add quizzes inside roadmap sessions
- Add certificates when a roadmap is completed

---

## 👩‍💻 Author

**Duddeti Pooja**
- GitHub: [@DuddetiPooja](https://github.com/DuddetiPooja)

---

⭐ If you found this project useful, consider giving it a star!
