# ZenFlow AI — Personalized Meditation & Yoga Guide

**Live Demo:** [zen-flow-ai.vercel.app](https://zen-flow-ai.vercel.app)

ZenFlow AI is an AI-powered meditation and yoga web application that delivers personalized guided sessions, animated pose guidance, and a retrieval-augmented (RAG) wellness chat assistant powered by Google Gemini.

---

## Features

- **Personalized Session Flow & Player** (`SessionFlow`, `SessionPlayer`, `YogaPose`) — Guided meditation and yoga sessions with animated pose guidance and real-time voice/session progression.
- **RAG Wellness Chat Assistant** (`ChatWidget`, `server.ts`) — Embeds a curated meditation/yoga knowledge base (`src/data/knowledge_base.json`) using `gemini-embedding-2-preview` and answers user questions via `gemini-3.1-pro-preview` with retrieved context.
- **Authentication & User Dashboard** (`Auth`, `Dashboard`, Firebase) — Firebase authentication and Firestore-backed user state.
- **Modern UI** — Built with React 19, Tailwind CSS v4, Framer Motion, and Lucide icons.

---

## Tech Stack

- **Frontend:** React 19, TypeScript, Vite, Tailwind CSS v4, Framer Motion, React Router
- **Backend:** Node.js, Express, `tsx`
- **AI / RAG:** `@google/genai` (`gemini-3.1-pro-preview`, `gemini-embedding-2-preview`) with cosine-similarity retrieval
- **Auth & Data:** Firebase Authentication & Cloud Firestore

---

## Project Structure

```text
.
├── server.ts                      # Express server + Gemini RAG (/api/health, /api/chat)
├── src/
│   ├── App.tsx                    # Root app & routing
│   ├── components/                # LandingPage, Auth, Dashboard, SessionFlow, SessionPlayer, YogaPose, ChatWidget
│   ├── data/knowledge_base.json   # Wellness knowledge base for RAG
│   ├── services/gemini.ts         # Client-side Gemini helpers
│   ├── hooks/useAuth.ts           # Firebase auth hook
│   └── firebase.ts                # Firebase initialization
├── firestore.rules                # Firestore security rules
├── .env.example                   # Environment variable template
└── package.json
```

---

## Run Locally

### Prerequisites
- Node.js 18+
- A Google Gemini API key

### Setup

1. Install dependencies:
   ```bash
   npm install
   ```
2. Copy `.env.example` to `.env` and add your Gemini API key:
   ```env
   GEMINI_API_KEY="your_gemini_api_key"
   ```
3. Start the development server (Express + Vite on port `3000`):
   ```bash
   npm run dev
   ```
4. Build for production:
   ```bash
   npm run build
   ```
