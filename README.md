# 🦖 Jurassic Journey (JurassiVerse)

Welcome to **Jurassic Journey (JurassiVerse)**, a full-stack, interactive prehistoric expedition web application. Built with **React + Vite** and **FastAPI + MongoDB**, the platform combines a Three.js 3D dinosaur gallery, a searchable prehistoric species catalog, an adaptive ML-powered trivia quiz with a Gemini AI Doubt Solver, a peer-reviewed research hub, a real-time WebSocket community forum, a Mesozoic cinema archive, and a role-protected admin dashboard.

---

## 🌟 Key Features

### 💻 Frontend (`frontends/my-app` — React 19 + Vite)
- **Home Expedition Hub (`/`)**: Animated hero with intro documentary modal, expedition selector, featured dinosaurs preview (`/timeline/preview`), era timeline showcase, and testimonials.
- **Research Database (`/research-database`) & Species Dossiers (`/dinosaur/:slug`)**: Search and filter dinosaur profiles by era (Triassic, Jurassic, Cretaceous), diet, and threat level, with detailed physical stats, taxonomy, fossil discoveries, DNA insights, behavior dossiers, and documentary embeds.
- **Interactive 3D Gallery (`/viewer/:slug`)**: First-person Three.js gallery room with pointer-lock WASD/mouse navigation, touch D-pad controls on mobile, and `.glb` 3D dinosaur model loading (`public/models/` + Google Drive / DB URLs) with a kinetic sculpture fallback.
- **Interactive Mesozoic Timeline (`/timeline`)**: Draggable horizontal geological ruler spanning Triassic, Jurassic, and Cretaceous periods with direct filtering into the research database.
- **Mesozoic Cinema (`/cinema`)**: Curated dinosaur films and documentaries alongside live feeds from the Wikipedia API and Internet Archive search.
- **Research Hub (`/research` & `/research/:slug`)**: Searchable scientific dossiers, researcher stats, leading researcher spotlight, contributor leaderboard, dossier observation comments, and a research submission form with evidence/avatar upload.
- **Adaptive Mesozoic Quiz & AI Doubt Solver (`/quiz`)**: Explorer dashboard, quiz progression powered by a `scikit-learn` Random Forest model, global leaderboard, answer review, and an interactive **Jurassic AI Doubt Solver** powered by Google Gemini.
- **Live Community Forum (`/community`)**: Real-time Reddit-style feed over WebSockets (`/community/ws`) supporting post creation, upvotes/downvotes, search/sorting, and nested threaded replies.
- **Admin Dashboard (`/admin`)**: Role-gated (`role: "admin"`) control room to create, edit, and delete dinosaur records and moderate research papers, research comments, community posts, and community comments.
- **Additional Pages**: Testimonials (`/testimonials`), About (`/about`), Contact HQ (`/contact`), Privacy Policy (`/privacy`), and Terms & Conditions (`/terms`).
- **Authentication**: Integrated with **Clerk** (`@clerk/clerk-react`) via a glassmorphic auth modal (`GlassAuthModal`) supporting email/password, email OTP verification, and Google OAuth (`/sso-callback`).

### ⚙️ Backend (`backend/` — FastAPI + MongoDB)
- **Modular FastAPI Routers**: `/auth`, `/dinosaurs`, `/timeline`, `/research`, `/quiz`, `/community`, `/contact`, and `/admin`.
- **Clerk JWT Verification & User Sync**: Verifies Bearer tokens using `clerk-backend-api` and automatically syncs/creates user profiles in MongoDB (`GET /auth/me`). Supports local `mock_*` tokens when `CLERK_SECRET_KEY` is unset/mock.
- **Adaptive Quiz ML Engine**: `services/quiz_ml.py` uses a `scikit-learn` `RandomForestClassifier` (`services/quiz_data.csv` / `services/quiz_model.pkl`) to dynamically adjust user difficulty (`easy`, `medium`, `hard`).
- **AI Doubt Solver**: Uses `google-genai` (`gemini-flash-latest`) in `/quiz/ai_chat` to answer post-quiz paleontology questions with full quiz context.
- **Media & Email Integrations**:
  - **Cloudinary** (`services/cloudinary_service.py`) for research evidence documents and researcher avatars.
  - **Brevo (primary) & Resend (fallback)** (`services/email_service.py`) for `/contact/` feedback emails and one-click research approve/reject admin emails (`/research/approve/{title}`, `/research/reject/{title}`).
- **Real-Time WebSockets**: Connection manager in `routes/community_redit.py` broadcasts new posts, votes, and comments to connected clients.

---

## 🛠️ Technology Stack

| Layer | Technologies |
|---|---|
| **Frontend** | React 19, Vite 8, React Router DOM 7, Clerk (`@clerk/clerk-react`), Three.js, Framer Motion, Tailwind CSS, Lucide React, React Icons, Oxlint |
| **Backend** | Python 3.10+, FastAPI, Uvicorn, PyMongo, Pydantic, Clerk Backend API, Google GenAI (`google-genai`), Scikit-Learn, Cloudinary, Brevo REST API, Resend, Python-Dotenv |
| **Database** | MongoDB (Local / Atlas) — collections: `user`, `dinosaur`, `research`, `quiz`, `quiz_attempt`, `researcher_detail`, `comment`, `community_posts`, `community_comments` |
| **Deployment** | Vercel (`vercel.json` SPA rewrites) |

---

## 📁 Repository Structure

```bash
web_wonder_2026/
├── backend/
│   ├── core/
│   │   └── config.py               # Environment variable loading & CORS config
│   ├── db/
│   │   ├── database.py             # PyMongo client & collection handles
│   │   └── redis_client.py         # Optional legacy Redis OTP helper
│   ├── dependencies/
│   │   └── auth.py                 # Clerk authentication & admin_required guard
│   ├── routes/
│   │   ├── admin.py                # Admin overview, dinosaur CRUD & moderation
│   │   ├── auth.py                 # /auth/me user profile sync
│   │   ├── community_redit.py      # Community posts, votes, comments & WebSocket /ws
│   │   ├── contact.py              # Contact/feedback email route
│   │   ├── dinosaur.py             # Catalog list, preview, detail & model-proxy
│   │   ├── quiz.py                 # Quiz dashboard, start, submit, leaderboard & AI chat
│   │   ├── research.py             # Research hub, dossier, uploads & approve/reject
│   │   └── timeline.py             # Timeline preview, search & slug lookup
│   ├── schemas/                    # Pydantic validation models
│   ├── services/
│   │   ├── cloudinary_service.py   # Cloudinary upload helper
│   │   ├── email_service.py        # Brevo + Resend email sender
│   │   ├── geocoding_service.py    # Open-Meteo / Nominatim geocoding helper
│   │   ├── quiz_ml.py              # Random Forest adaptive difficulty predictor
│   │   ├── quiz_data.csv           # Training dataset for quiz difficulty model
│   │   └── quiz_model.pkl          # Pre-trained Random Forest model
│   ├── main.py                     # FastAPI entrypoint (default port 5001)
│   ├── .env.example                # Backend environment variables template
│   └── requirements.txt            # Backend Python dependencies
├── frontends/
│   └── my-app/
│       ├── public/
│       │   ├── images/             # Static images (fossil.jpg, dna.jpg, behaviour.jpg)
│       │   ├── models/             # 3D .glb dinosaur models
│       │   └── videos/             # Local fallback & showcase .mp4 videos
│       ├── src/
│       │   ├── assets/             # Dinosaur portraits & backgrounds
│       │   ├── components/         # Navbar, Hero, Expedition, Featured, Timeline, Footer, GlassAuthModal, GreetingToast, etc.
│       │   ├── config/
│       │   │   └── api.js          # API_URL resolver (VITE_API_URL or /api proxy)
│       │   ├── pages/
│       │   │   ├── RESEARCH_PAGE/  # Research Hub, Dossier, Leaderboard & Submission form
│       │   │   ├── AboutPage.jsx
│       │   │   ├── AdminDashboard.jsx
│       │   │   ├── CinemaPage.jsx
│       │   │   ├── CommunityPage.jsx
│       │   │   ├── ContactPage.jsx
│       │   │   ├── Dinosaur.jsx
│       │   │   ├── Home.jsx
│       │   │   ├── QuizPage.jsx
│       │   │   ├── ResearchDatabase.jsx
│       │   │   ├── TestimonialsPage.jsx
│       │   │   ├── TimelinePage.jsx
│       │   │   └── Viewer.jsx
│       │   ├── App.jsx             # Client-side routes
│       │   └── main.jsx            # ClerkProvider & token sync root
│       ├── package.json
│       └── vite.config.js          # Dev server (port 3000) & /api -> 127.0.0.1:5001 proxy
├── vercel.json                     # Root Vercel SPA rewrite configuration
└── README.md
```

---

## 🚀 Installation & Local Setup

Ensure you have **Node.js (v20+)**, **npm**, **Python (3.10+)**, and a **MongoDB** instance (local or MongoDB Atlas).

### 1. Database Setup
Make sure MongoDB is running locally on port `27017` (or have your MongoDB Atlas URI ready):
- **macOS (Homebrew)**:
  ```bash
  brew services start mongodb-community
  ```
- **Windows / Linux**: Ensure the `mongod` service is running on `localhost:27017`.

### 2. Backend Setup (`backend/`)
1. Navigate to the backend directory:
   ```bash
   cd backend
   ```
2. Create and activate a virtual environment:
   - **macOS / Linux**:
     ```bash
     python3 -m venv venv
     source venv/bin/activate
     ```
   - **Windows (PowerShell)**:
     ```powershell
     python -m venv venv
     .\venv\Scripts\Activate.ps1
     ```
3. Install Python dependencies:
   ```bash
   pip install --upgrade pip
   pip install -r requirements.txt
   ```
4. Create `backend/.env` from `backend/.env.example`:
   ```env
   PORT=5001
   CORS_ALLOWED_ORIGINS=http://localhost:3000,http://127.0.0.1:3000,http://localhost:5173,http://127.0.0.1:5173

   # Required: MongoDB
   MONGO_URI=mongodb://localhost:27017
   DATABASE_NAME=JurrasiVerse

   # Clerk Authentication (required for production Clerk tokens)
   CLERK_SECRET_KEY=sk_test_...
   CLERK_JWT_KEY="-----BEGIN PUBLIC KEY-----\n...\n-----END PUBLIC KEY-----"

   # Optional Third-Party Integrations
   GEMINI_API_KEY=your_gemini_api_key          # Required for /quiz/ai_chat
   BREVO_API_KEY=your_brevo_api_key            # Primary email provider
   RESEND_API_KEY=re_...                       # Fallback email provider
   RECEIVER_EMAIL=your_email@example.com       # Admin recipient for contact & research review emails
   CLOUDINARY_CLOUD_NAME=your_cloud_name       # Required for research file/avatar uploads
   CLOUDINARY_API_KEY=your_api_key
   CLOUDINARY_API_SECRET=your_api_secret
   ```
   > **Note:** Without `GEMINI_API_KEY`, `CLOUDINARY_*`, or `BREVO_API_KEY`/`RESEND_API_KEY`, the backend still starts cleanly; only those specific feature endpoints (AI Doubt Solver, research file uploads, email sending) will report a configuration error when called.

5. Start the FastAPI server (runs on port `5001` by default):
   ```bash
   uvicorn main:app --host 127.0.0.1 --port 5001 --reload
   ```
   Interactive API docs (Swagger UI) will be available at [http://127.0.0.1:5001/docs](http://127.0.0.1:5001/docs).

### 3. Frontend Setup (`frontends/my-app/`)
1. Navigate to the frontend directory:
   ```bash
   cd frontends/my-app
   ```
2. Install npm packages (use `--legacy-peer-deps` if needed for React 19 peer dependency compatibility):
   ```bash
   npm install --legacy-peer-deps
   ```
3. *(Optional)* Create `frontends/my-app/.env` if you want to override defaults:
   ```env
   # Optional in local dev (Vite proxies /api -> http://127.0.0.1:5001 automatically)
   # Required when deploying frontend separately from backend:
   VITE_API_URL=http://127.0.0.1:5001

   # Your Clerk Publishable Key (falls back to built-in test key if omitted)
   VITE_CLERK_PUBLISHABLE_KEY=pk_test_...
   ```
4. Start the Vite development server:
   ```bash
   npm run dev
   ```
5. Open **[http://localhost:3000](http://localhost:3000)** in your browser.

---

## 🔌 API Overview

| Prefix | Purpose | Auth Required |
|---|---|---|
| `/auth` | Sync & fetch current user profile (`/auth/me`) | Clerk Bearer JWT |
| `/dinosaurs` | Dinosaur catalog, search/filter, preview, detail & Drive model proxy | Public |
| `/timeline` | Era timeline preview, search & specimen details | Public |
| `/research` | Stats, leaderboard, leading researcher, dossiers, submissions, comments & approval links | `/pending` requires Admin |
| `/quiz` | Dashboard, adaptive quiz start/submit, leaderboard & Gemini AI chat | Clerk Bearer JWT |
| `/community` | Posts, voting, nested comments & live WebSocket (`/community/ws`) | Public |
| `/contact` | Explorer feedback email submission (`POST /contact/`) | Public |
| `/admin` | Overview stats, Dinosaur CRUD, research & community moderation | Admin (`role: "admin"`) |

> **Admin Access:** To access `/admin`, ensure your synced user document in the MongoDB `user` collection has `"role": "admin"`.
