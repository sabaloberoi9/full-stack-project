# AI Coding Challenge Hub

An interactive full-stack technical assessment platform built with **FastAPI**, **React (Vite)**, **SQLite**, **Clerk Auth**, and the **Google Gemini API**. Dynamically generates multiple-choice challenges across four CS tracks, enforces a rolling 24-hour usage quota, verifies answers server-side, and tracks live accuracy metrics.

---

## Demo

<!-- Paste your muted GitHub Issue/PR upload URL on the line below (on its own line, no Markdown formatting) so GitHub renders an inline video player: -->
<!-- PASTE_GITHUB_VIDEO_URL_HERE -->

---

## Attribution & Foundation

This project started from the tutorial *How To Build a FastAPI & React Full Stack App | Clerk, Databases, LLMs & More* by **Tech With Tim**, which provided the baseline wiring for FastAPI, Clerk authentication, SQLite persistence, and basic LLM generation.

Everything listed below was designed and added on top of that foundation as a full-stack overhaul.

---

## Independent Enhancements & Overhaul

1. **Google Gemini Engine & 4 Technical Tracks (`google-genai`)**
   * Replaced the baseline provider with the Google Gemini API.
   * Expanded into four tracks: *Programming*, *Data Structures & Algorithms*, *Large Language Models (Prompting, Architecture, Logits)*, and *Cloud Architecture*.
   * Added difficulty tiers (*Easy*, *Medium*, *Hard*) that dynamically tune prompt constraints and generation temperature.
2. **State-Driven Answer Tracking & Safe Schema Migrations**
   * Extended the SQLAlchemy `Challenge` model with `selected_option` and `is_correct` columns.
   * Added runtime SQLite migrations to patch existing tables without dropping prior submission history, paired with `Base.metadata.create_all` at startup.
3. **Server-Side Verification & Live Analytics API**
   * Built `PATCH /api/challenges/{id}/answer` to evaluate submissions server-side against the stored answer key and persist outcomes.
   * Built `GET /api/stats` using SQLAlchemy aggregations to return total answered, total correct, and live accuracy percentage, wired to an instant-refresh UI banner.
4. **Rolling 24-Hour Rate Limiting**
   * Enforced a 5-challenge cap per 24-hour rolling window via FastAPI `HTTP 429` responses, paired with client-side lockout states when remaining quota hits zero.
5. **Developer OAuth Login**
   * Added Clerk social connections for one-click GitHub OAuth and Google SSO alongside email login.
6. **React Component-Recycling Bug Fix**
   * Fixed a state bug where selecting an option on one question caused newly generated questions to inherit already-answered UI state by enforcing lifecycle re-mounting with `key={challenge.id}`.
7. **Dual-View Navigation (`App.jsx`)**
   * Rebuilt the single view into two persistent tabs — **Generator** and **History** — so users can review past submissions and stored explanations without losing session state.

---

## Engineering Retrospective: Why Full Dark Mode Was Rolled Back

An early sprint tested a full slate-and-navy dark theme (`#0f172a` canvas, dark inputs, and styled Clerk authentication modals), which surfaced three practical conflicts:

* **Third-party modal collisions:** Clerk's internal styling clashed with custom CSS variables, turning login inputs into low-contrast grey boxes and obscuring modal text.
* **Inherited contrast failures:** Nested option buttons and borders retained light-theme defaults, causing unreadable white-on-off-white states.
* **Legibility overhead:** Multiple-choice drills rely on rapid scanning and unambiguous pass/fail feedback.

**Decision:** Rather than maintaining fragile CSS overrides across Clerk's third-party modal styling, the page shell, navigation, welcome view, and auth modals stay light and high-contrast, while challenge cards, dropdowns, History items, and the metrics bar use dark slate surfaces with crisp white typography and green/red semantic feedback badges.

---

## Known Limitations & Next Steps

* **Plain-text code & math formatting:** LLM-returned fenced code blocks (`` ```python `` / `` ```javascript ``) and LaTeX math delimiters (e.g., `$\Delta W = BA$`) currently render literally; planned fix is adding a Markdown syntax-highlighting and math renderer on the challenge card component.
* **Rounding consistency:** The live accuracy display currently shows mixed decimal precision across denominators (e.g., `57%` vs. `62.5%`).

---

## Tech Stack

* **Backend:** FastAPI (Python 3.12+), Uvicorn, SQLAlchemy, SQLite
* **AI Provider:** Google Gemini API (`google-genai`)
* **Frontend:** React 18, Vite, JavaScript (ES6+)
* **Auth:** Clerk (JWT verification, GitHub OAuth, Google SSO)
* **Tooling:** `uv`, `npm`

---

## Local Setup

### Prerequisites
* Python 3.12+ and `uv`
* Node.js 18+
* Google Gemini API key and Clerk publishable/secret keys

### Backend
```bash
cd backend

# Add to backend/.env (do not commit .env):
# GEMINI_API_KEY=your_gemini_api_key_here
# CLERK_SECRET_KEY=your_clerk_secret_key_here

uv run server.py
```
API runs at `http://localhost:8000`.

### Frontend
```bash
cd frontend

# Add to frontend/.env (do not commit .env):
# VITE_CLERK_PUBLISHABLE_KEY=your_clerk_publishable_key_here

npm install
npm run dev
```
App runs at `http://localhost:5173`.
