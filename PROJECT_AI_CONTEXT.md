# DevArena — AI Project Context & Living Roadmap

> **Purpose:** This file is the single source of truth for any AI assistant (or human contributor) working on **DevArena**. Read this file first before making any changes.

---

## 🤖 Auto-Update Protocol (READ FIRST)

Whenever the user proposes a **new idea**, **feature request**, **design tweak**, **bug fix**, or **architecture decision**:
1. **Update this file immediately** in the same turn/commit as the change.
2. Add new ideas under **Backlog / User Ideas** with status `[Proposed]`, `[Planned]`, `[In Progress]`, or `[Done]`.
3. When a feature is completed, move it into **Completed Milestones** and append one concise line to **Changelog**.
4. Never delete past architectural decisions without marking them `[Superseded]` and noting why.
5. Keep the **Question JSON Schema** and **v3 API Contract** sections strictly in sync with actual code.

---

## 1. Project Overview

- **App Name:** DevArena
- **Goal:** A personal, mobile-first **PWA (Progressive Web App)** for daily full-stack coding games—playable **solo** or **head-to-head with a friend**.
- **Core Stack Covered:**
  - `React` (hooks, rendering, Server Components, state batching)
  - `.NET / C#` (records, async/await, DI lifetimes, LINQ, EF Core)
  - `SQL` (NULL traps, window functions, joins, indexing/SARGability, aggregations)
  - `JavaScript` (event loop, closures, floating point, shallow vs deep copy)
  - `TypeScript` (unknown vs any, utility types, type assertions, `keyof`, `satisfies`)
  - `Modern Tech` (Docker caching, OpenTelemetry, OWASP, Git safety, idempotency)
- **All 5 Game Formats:**
  1. `MCQ` — Quick-fire concepts & modern tools
  2. `Predict Output` — Trace snippet and pick exact output
  3. `Spot the Bug` — Identify realistic production bug
  4. `Code Challenge` — 10–20 line snippet with self-check + reference solution
  5. `SQL / Arch Puzzle` — Practical query or system-design scenario
- **Difficulty Progression:** `1` (Warm-up) → `2` (Mid-level) → `3` (Senior), ramping gradually within sessions.

---

## 2. Current Architecture (v1 — Static PWA)

```
daily-coding-games-repo/
├── index.html                        # Complete self-contained UI + logic + v1 bank
├── manifest.webmanifest              # PWA metadata for Android/iOS Add to Home Screen
├── sw.js                             # Service Worker for offline caching
├── icon.svg                          # Custom Full-Stack Layers SVG app icon (v1.0.1)
├── README.md                         # Setup, GitHub Pages deploy & phone install guide
├── PROJECT_AI_CONTEXT.md             # This living AI context & roadmap file
├── questions/
│   └── v1-starter-bank.json          # Extracted v1 bank (30 questions) for editing/seeding
└── .github/
    └── workflows/
        └── deploy-pages.yml          # Auto-deploy to GitHub Pages on push to main
```

### Key Technical Details (v1)
- **Zero-backend architecture:** Runs fully client-side (ideal for GitHub Pages).
- **Daily Shared Sync:** Uses a deterministic **Mulberry32 PRNG** seeded by `devarena-daily-YYYY-MM-DD`, so both players get the exact same 5 daily questions without a server.
- **Persistence:** `localStorage` keys (`devarena_v1_stats`, `devarena_v1_custom_pack`, `devarena_v1_theme`, `devarena_v1_sound`), wrapped in `try/catch`.
- **Styling:** Tailwind CSS CDN (`3.4.17`), dark mode default + light mode toggle.
- **Audio:** Lightweight synthesized Web Audio API feedback (mute toggle in header).

---

## 3. Question JSON Schema (Canonical)

Every question in `BASE_QUESTIONS`, custom imported packs, and future **v3 AI-generated sets** must conform to this schema:

```json
{
  "id": "string (unique, e.g., 'react-1' or 'ai-2026-12-25-1')",
  "topic": "React | .NET / C# | SQL | JavaScript | TypeScript | Modern Tech",
  "format": "MCQ | Predict Output | Spot the Bug | Code Challenge | SQL / Arch Puzzle",
  "difficulty": 1,
  "prompt": "Clear question statement",
  "lang": "jsx | csharp | sql | js | ts | dockerfile | ''",
  "code": "Optional code snippet string",
  "hint": "Optional one-line hint",
  "options": ["Option A", "Option B", "Option C", "Option D"],
  "answerIndex": 0,
  "refSolution": "Required for 'Code Challenge' format (omit options/answerIndex)",
  "explanation": "Concise, accurate explanation shown after answering"
}
```

---

## 4. Roadmap

### Completed Milestones
- [x] **v1.0 — Core Static PWA**
  - Daily Shared Challenge (date-seeded 5-round Wordle-style mode + emoji scorecard sharing).
  - Single Player Custom Practice (topic, difficulty ramp, 5 or 10 rounds).
  - 2P Pass & Play Duel (same phone, privacy handoff, head-to-head winner screen with time tie-breaker).
  - 30 curated, verified questions across all 6 topics and 5 formats.
  - Local streak, XP, accuracy-by-topic bars, and recent session history.
  - Custom JSON Question Pack importer & dark/light theme toggle.
  - GitHub Pages deployment workflow + PWA manifest & offline service worker.

### v2 — Content & Polish (Next)
- [ ] **v2.1 — Expanded Question Bank:** Grow starter bank from 30 → 100+ questions (including React 19, .NET 9/10 Minimal APIs & Aspire, SQL CTEs/query plans, TypeScript 5.x, Playwright/Vitest).
- [ ] **v2.2 — Syntax Highlighting:** Add lightweight syntax highlighting (e.g., Prism/Highlight.js) inside code blocks.
- [ ] **v2.3 — Shareable 1v1 Seed Link:** Encode a custom challenge seed + optional friend challenge score into URL query params (`?seed=...&p1=...`).
- [ ] **v2.4 — Configurable Daily Reminder / Review Wrong Answers:** Add a "Retry Missed Questions" practice mode backed by `localStorage`.

### v3 — Live AI-Generated Questions & Real-Time Multiplayer (Target)
- [ ] **v3.1 — Serverless Daily Generator (`api/daily.js`):**
  - Host a lightweight serverless function (Cloudflare Worker or Vercel Function) with `GEMINI_API_KEY` stored securely as an environment secret (never in client code).
  - Cron runs once daily to ask Gemini for 5 brand-new, schema-validated JSON questions covering the rotating stack + current dev tooling updates.
- [ ] **v3.2 — Shared Database (Supabase or Firebase):**
  - Table `daily_sets`: `{ date_key PRIMARY KEY, questions_json JSONB, created_at }`
  - Client fetches `/api/daily?date=YYYY-MM-DD`, falling back cleanly to the local v1 bank if offline.
- [ ] **v3.3 — Live 2P Room Codes:**
  - Table `rooms`: `{ code, host_name, guest_name, questions_json, host_score, guest_score, host_done, guest_done, updated_at }`
  - Realtime subscription (Supabase Realtime / Firebase RTDB) lets two phones play simultaneously and watch each other's progress bars live.

---

## 5. Backlog / User Ideas

*(Add every new user idea here with date & status per the Auto-Update Protocol.)*

- `[Proposed]` *(Future)* Add custom friend avatars/badges and weekly leaderboard chart.

---

## 6. Changelog

- **2026-12-24 (v1.0.0):** Initial release with Single Player, Daily Shared Challenge, 2P Pass & Play, 30-question curated bank, custom JSON pack importer, PWA manifest, GitHub Pages workflow, and this AI context file.
- **2026-12-25 (v1.0.1):** Updated app logo and PWA `icon.svg` to the custom watermark-free **Full-Stack Layers** isometric SVG (cyan/indigo palette).
- **2026-12-25 (v1.0.2):** Fixed iOS PWA header overlap under the notch/Dynamic Island by adding `env(safe-area-inset-*)` padding, changing status-bar style to `default`, and bumping service worker cache to `devarena-v1-0-2`.
