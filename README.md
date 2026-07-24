# Study Buddy — AI Career Coach

A simple Node.js + Express full-stack app with a plain HTML/CSS/JS frontend.
It works out of the box in **demo mode** (mock responses) — plug in your
Google Gemini API key whenever you're ready and every feature switches to
real AI output automatically. No frontend or backend code needs to change.

## Features
- Resume Analyzer — score + strengths + improvements
- Career Roadmap Generator — month-by-month plan
- Skill Gap Analysis — current vs. target job
- Job Description Analyzer — match % + tips
- Mock Interview — multi-turn Q&A with scoring
- Career Chat Assistant — freeform career Q&A

## Setup

```bash
npm install
```

## Run (demo mode, no API key needed)

```bash
npm start
```

Then open http://localhost:3000 — every feature works immediately, returning
clearly-labeled mock responses.

## Add your Gemini API key

1. Get a free key: https://aistudio.google.com/app/apikey
2. Copy `.env.example` to `.env`:
   ```bash
   cp .env.example .env
   ```
3. Open `.env` and set:
   ```
   GEMINI_API_KEY=your_key_here
   ```
4. Restart the server (`npm start`). That's it — real Gemini responses now
   flow through every feature.

## Project structure

```
study-buddy/
├── server.js               # Express entrypoint
├── routes/api.js           # All API endpoints (/api/generate, /api/chat, /api/interview)
├── services/geminiService.js   # <-- Gemini API call lives here (mock fallback included)
├── public/                 # Frontend (plain HTML/CSS/JS)
│   ├── index.html
│   ├── style.css
│   └── script.js
├── .env.example
└── package.json
```

## Notes
- Requires Node.js 18+ (uses the built-in `fetch`).
- The model used is `gemini-1.5-flash` — change `GEMINI_MODEL` in
  `services/geminiService.js` if you want a different Gemini model.
- All Gemini calls are isolated in `services/geminiService.js`, so swapping
  providers later only means editing one file.
