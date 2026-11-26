# 🌍 Good News

> *"Because good things deserve headlines too."*

[![Next.js](https://img.shields.io/badge/Next.js-16-black?logo=next.js)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-v4-06B6D4?logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![Supabase](https://img.shields.io/badge/Supabase-PostgreSQL-3ECF8E?logo=supabase&logoColor=white)](https://supabase.com/)
[![Google Gemini](https://img.shields.io/badge/AI-Google_Gemini-8E75B2?logo=googlegemini&logoColor=white)](https://ai.google.dev/)

**Good News** (*Güzel Haberler*) is an AI-powered, bilingual positive news platform that curates uplifting, hopeful, and inspiring stories from around the world. Built as an antidote to doomscrolling, it combines an autonomous Gemini AI editorial pipeline with a calm, modern reading experience.

🌐 **Live Site:** [guzelhaberler.net](https://guzelhaberler.net)

---

## ✨ Key Features

| Feature | Description |
| :--- | :--- |
| 🤖 **AI Gatekeeper & Bilingual Pipeline** | Autonomous RSS aggregation across 21 curated feeds paired with a two-stage Google Gemini pipeline (with multi-model fallback). Scores stories 1–10 for positivity (rejecting `< 7`), filters out politics, tragedy, and negative content, and rewrites approved articles into concise 3-paragraph summaries in **both English and Turkish** in a single API call. |
| 📍 **Smart Geo-Routing & Regional Feeds** | Next.js Proxy (`src/proxy.ts`) reads Vercel's `x-vercel-ip-country` header to silently route visitors to `/tr` or `/en` and tailor the feed (`TR_LOCAL` + `UNIVERSAL` for Turkey, `UNIVERSAL` globally). |
| 🌍 **Full i18n & Dark/Light Mode** | End-to-end Server and Client internationalization (`en` / `tr`) backed by single-row dual-language storage, paired with system-aware Light/Dark mode via `next-themes`. |
| 📊 **Live Positive Impact & Presence** | Real-time active reader counter powered by **Supabase Realtime Presence** alongside a live-ticking *"Today in the World"* positive impact bar (trees planted, renewable energy, pets adopted, ocean plastic cleaned, meals rescued). |
| 🏆 **Goodness Streak Tracker** | Gamified daily reading counter stored in `localStorage` that celebrates milestones at 3, 5, and 10 positive stories with motivational `sonner` toast notifications. |
| 💬 **Interactive Reactions & Moderation** | Optimistic-UI emoji reactions (*Inspiring*, *Innovative*, *Heartwarming*, *Promising*) with toggle/swap support and content reporting powered by race-safe PostgreSQL RPC functions. |
| 🎧 **Time-of-Day Ambient Audio** | Optional desktop ambient soundscape player that adapts to the reader's local time of day (morning, afternoon, and night tracks). |
| 📚 **Modern Feed UX, SEO & PWA** | Featured stories slider, breaking good news banner, 11 topic categories, Server Action *"Load More"* pagination with deduplication, dynamic OpenGraph/Twitter metadata, dynamic `sitemap.xml` & `robots.txt`, Web Share API support, and PWA manifest. |

---

## 🧠 How the AI Editorial Pipeline Works

The scheduled endpoint `GET /api/cron/fetch-news` keeps the platform fresh automatically:

1. **Aggregate & Shuffle** — Fetches up to 50 items per source from 21 curated good-news, Turkish, and global RSS feeds (`src/lib/rss.ts`), then applies a Fisher–Yates shuffle for source diversity.
2. **Pre-Filter & Validate** — Skips articles older than 24 hours, existing `source_url` duplicates, items without images, and dead image URLs (verified via `HEAD` requests with a 5s timeout).
3. **Positivity Gatekeeper** — Scores each article from 1 to 10 via `rateNewsPositivity()`; only stories scoring **7 or higher** proceed.
4. **Dual-Language Rewrite & Classification** — `analyzeAndRewriteNews()` filters out prohibited/negative topics and generates structured JSON containing both `tr_*` and `en_*` titles and 3-paragraph (150–250 word) summaries, category (`11` supported categories), `audience_type` (`TR_LOCAL` or `UNIVERSAL`), and `is_breaking` flag — backed by an automatic Gemini model fallback cascade.
5. **Persist & Retain** — Inserts up to 30 approved articles per run into Supabase and deletes records older than 7 days to keep the feed current.

---

## 🛠 Tech Stack

- **Framework:** [Next.js 16](https://nextjs.org/) (App Router, Server Actions, Proxy)
- **Library & Language:** [React 19](https://react.dev/), [TypeScript 5](https://www.typescriptlang.org/)
- **Styling & UI:** [Tailwind CSS v4](https://tailwindcss.com/) (`@tailwindcss/typography`), [Lucide React](https://lucide.dev/), [next-themes](https://github.com/pacocoursey/next-themes)
- **Database & Realtime:** [Supabase](https://supabase.com/) (PostgreSQL, Row Level Security, RPC Functions, Realtime Presence)
- **AI Engine:** [Google Gemini](https://ai.google.dev/) (`@google/genai`)
- **Utilities:** `rss-parser`, `react-markdown`, `sonner`
- **Deployment & Cron:** [Vercel](https://vercel.com/) (`vercel.json`)

---

## 📁 Project Structure

```text
goodnews/
├── public/
│   ├── audio/                    # Time-of-day ambient tracks (morning, afternoon, night)
│   ├── site.webmanifest          # PWA manifest and app icons
│   └── logo-*.png                # Brand assets (EN & TR)
├── src/
│   ├── app/
│   │   ├── [lang]/               # Localized routes (/tr, /en) and article detail pages
│   │   ├── api/
│   │   │   ├── cron/
│   │   │   │   ├── fetch-news/   # Autonomous RSS + Gemini AI ingestion pipeline
│   │   │   │   └── fetch-stats/  # Daily global positive stats updater
│   │   │   └── news/[id]/
│   │   │       ├── react/        # Toggle/swap article reactions (Supabase RPC)
│   │   │       └── report/       # Toggle inaccurate content reports (Supabase RPC)
│   │   ├── actions.ts            # Server Actions (region-aware pagination)
│   │   ├── robots.ts             # Dynamic robots.txt
│   │   └── sitemap.ts            # Dynamic multilingual sitemap.xml
│   ├── components/               # UI components (Slider, Grid, StatsBar, Presence, Audio, Streak, Reactions)
│   ├── lib/
│   │   ├── i18n/                 # Dictionary loader and tr.json / en.json translations
│   │   ├── gemini.ts             # Gemini AI positivity scoring, rewriting & fallback cascade
│   │   ├── rss.ts                # Curated RSS feeds and image extraction
│   │   └── supabase.ts           # Server/public Supabase clients and localized queries
│   └── proxy.ts                  # Geo-IP locale redirection and region header/cookie injection
├── supabase/
│   └── schema.sql                # Tables, indexes, RLS policies, and PostgreSQL RPC functions
├── test-supabase.mjs             # Helper script to seed sample bilingual articles
└── vercel.json                   # Vercel Cron schedule
```

---

## 🚀 Getting Started

### Prerequisites

- **Node.js** 20+ and **npm**
- A [Supabase](https://supabase.com/) project
- A [Google Gemini API](https://aistudio.google.com/) key

### 1. Clone the Repository & Install Dependencies

```bash
git clone https://github.com/dogncankrkc/goodnews.git
cd goodnews
npm install
```

### 2. Configure Environment Variables

Create a `.env.local` file in the project root:

```env
# Supabase
NEXT_PUBLIC_SUPABASE_URL=your_supabase_project_url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key
SUPABASE_SERVICE_ROLE_KEY=your_supabase_service_role_key

# Google Gemini AI
GEMINI_API_KEY=your_gemini_api_key

# Cron Endpoint Authorization
CRON_SECRET=your_random_cron_secret
```

### 3. Initialize the Database

Open your Supabase project's **SQL Editor** and execute the contents of [`supabase/schema.sql`](./supabase/schema.sql). This creates:

- Tables: `news`, `global_stats`, and `daily_stats`
- Indexes and Row Level Security (RLS) policies
- PostgreSQL RPC functions: `handle_reaction`, `report_news`, and `increment_daily_read`

*(Optional)* You can verify your database connection and seed 3 sample bilingual articles using:

```bash
node --env-file=.env.local test-supabase.mjs
```

### 4. Run the Development Server

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser. In development mode, `src/proxy.ts` defaults the region to `TR` and redirects `/` to `/tr` (you can switch to `/en` anytime via the navbar switcher).

### 5. Trigger News & Stats Ingestion Locally

In development mode, cron endpoints can be triggered directly from your browser or terminal:

```bash
curl http://localhost:3000/api/cron/fetch-news
curl http://localhost:3000/api/cron/fetch-stats
```

---

## 🔌 API & Cron Endpoints

| Method | Endpoint | Description | Auth |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/cron/fetch-news` | Fetches RSS feeds, filters & rewrites via Gemini AI, saves up to 30 articles, and prunes items > 7 days old. | `Authorization: Bearer <CRON_SECRET>` or `?key=<CRON_SECRET>` (open in dev) |
| `GET` | `/api/cron/fetch-stats` | Upserts daily `global_stats` counters in Supabase. | `Authorization: Bearer <CRON_SECRET>` (enforced in prod) |
| `POST` | `/api/news/[id]/react` | Toggles or swaps a reader reaction (`inspiring`, `innovative`, `heartwarming`, `promising`). | Public |
| `POST` | `/api/news/[id]/report` | Toggles an inaccuracy report flag on a news item. | Public |

---

## 📜 Available Scripts

| Command | Description |
| :--- | :--- |
| `npm run dev` | Starts the Next.js development server |
| `npm run build` | Creates an optimized production build |
| `npm run start` | Runs the production server |
| `npm run lint` | Runs ESLint across the codebase |

---

## ☁️ Deployment

This project is designed for zero-config deployment on **Vercel**:

1. Push the repository to GitHub and import it into Vercel.
2. Add all variables from `.env.local` in **Project Settings → Environment Variables**.
3. `vercel.json` automatically configures a daily Vercel Cron job (`0 0 * * *`) targeting `/api/cron/fetch-news`.

---

## 🤝 Contributing

Contributions, issues, and feature requests are welcome! Feel free to open an issue or submit a pull request to help spread more good news.
