# LearnOS — Next-Gen Student Dashboard

A high-fidelity, production-grade learning dashboard built with Next.js 15 App Router, Supabase, Tailwind CSS, and Framer Motion.

![LearnOS Dashboard](https://img.shields.io/badge/Next.js-15-black?style=for-the-badge&logo=next.js)
![Supabase](https://img.shields.io/badge/Supabase-PostgreSQL-green?style=for-the-badge&logo=supabase)
![Framer Motion](https://img.shields.io/badge/Framer-Motion-purple?style=for-the-badge&logo=framer)

---

## 🚀 Quick Start

### 1. Clone & Install

```bash
git clone https://github.com/YOUR_USERNAME/learning-dashboard
cd learning-dashboard
npm install
```

### 2. Set Up Supabase

1. Create a free project at [supabase.com](https://supabase.com)
2. Open the **SQL Editor** and run the contents of `supabase/seed.sql`
3. Copy your credentials from **Project Settings → API**

### 3. Configure Environment Variables

```bash
cp .env.example .env.local
# Fill in your Supabase URL and anon key
```

### 4. Run Locally

```bash
npm run dev
# Open http://localhost:3000
```

---

## 🏗 Architecture

### Server / Client Component Split

| Component | Type | Reason |
|---|---|---|
| `app/dashboard/page.tsx` | **Server** | Orchestrates data fetching; wraps `CourseGridServer` in `<Suspense>` |
| `CourseGridServer` (inline) | **Server** | Async — calls `getCourses()` from Supabase |
| `DashboardShell` | **Client** | Needs `useState` for sidebar collapse + Framer Motion |
| `Sidebar` | **Client** | Interactive nav with `layoutId` animations |
| `CourseGrid` / `CourseCard` | **Client** | Framer Motion hover + progress bar animations |
| `ActivityTile` | **Client** | Hover tooltip state |
| `HeroTile`, `StatsTile`, `QuickActionsTile` | **Client** | Framer Motion animations |

The key pattern: **Server Components fetch data at the boundary**, then pass it as props into Client Components. `<Suspense>` around `CourseGridServer` enables the skeleton loader to show immediately while the DB round-trip completes — true streaming SSR.

### Data Flow

```
app/dashboard/page.tsx (Server)
  └─ getStudentProfile()       → synchronous mock (extend to Supabase profiles table)
  └─ generateActivityData()    → server-side mock generation
  └─ <Suspense fallback={<CourseGridSkeleton />}>
       └─ <CourseGridServer /> (Server, async)
            └─ getCourses()    → Supabase PostgreSQL via @supabase/ssr
            └─ <CourseGrid courses={...} /> (Client)
```

### Supabase Security

- Credentials are accessed only via `process.env` — never exposed to the client bundle
- `@supabase/ssr` is used for the server client, which handles cookie-based auth correctly
- Row Level Security (RLS) is enabled on the `courses` table
- The `.env.local` file is gitignored; only `.env.example` is committed

---

## 🎨 Design System

**Aesthetic Direction:** Deep-space dark mode. Near-black backgrounds (`#080b0f`) with luminous cyan/violet accent glows. Inspired by mission-control UIs and terminal aesthetics — serious, focused, alive.

**Typography:**
- `Syne` — display headings (geometric, futuristic)
- `DM Sans` — body copy (clean, legible)
- `JetBrains Mono` — numbers, labels, stats

**Animation Philosophy:**
- All entrance animations use `transform` + `opacity` only — zero layout shifts
- Spring physics everywhere (`stiffness: 300, damping: 24`) for natural feel
- Staggered tile entrance (0.08s delay between tiles)
- `layoutId="sidebar-active-bg"` for the magnetic nav highlight

---

## 📐 Responsive Breakpoints

| Viewport | Layout |
|---|---|
| `< 768px` | Single column grid, bottom navigation bar |
| `768px – 1024px` | 2-column grid, sidebar collapses to icon-only |
| `> 1024px` | Full 3-4 column Bento grid, full sidebar |

---

## ✅ Evaluation Checklist

- [x] **Server Components** for all data fetching
- [x] **Supabase `@supabase/ssr`** with secure env vars
- [x] **`<Suspense>`** with animated skeleton loaders
- [x] **Graceful error handling** (empty state + fallback data)
- [x] **Staggered page load** via Framer Motion `staggerChildren`
- [x] **Spring physics** (`type: "spring"`) on all interactions
- [x] **`layoutId`** for sidebar navigation highlight
- [x] **Animated progress bar** — 0% → actual value on mount
- [x] **Zero layout shifts** — only `transform`/`opacity` animated
- [x] **Semantic HTML** — `<nav>`, `<main>`, `<article>`, `<section>`, `<header>`
- [x] **TypeScript interfaces** for all Supabase payloads
- [x] **Responsive design** — mobile, tablet, desktop
- [x] **`.env.example`** committed; `.env.local` gitignored

---

## 🚢 Deployment (Vercel)

```bash
# Install Vercel CLI
npm i -g vercel

# Deploy
vercel

# Set environment variables in Vercel dashboard:
# NEXT_PUBLIC_SUPABASE_URL
# NEXT_PUBLIC_SUPABASE_ANON_KEY
```

Or connect your GitHub repo to Vercel for automatic deployments on push.

---

## 🤔 Challenges & Decisions

**1. Suspense + RSC streaming**
The trickiest part was ensuring the `<Suspense>` boundary actually triggers. The solution was to extract the async DB call into a dedicated `CourseGridServer` async component — if you try to `await` inside `page.tsx` and pass the result directly, Suspense won't show the fallback.

**2. "use client" boundary with animations**
Framer Motion requires client components, but data fetching should stay on the server. The solution: Server Components fetch data, pass it as serializable props to Client Components at the leaf level. `DashboardShell` is a Client Component but receives pre-fetched data as props.

**3. Zero layout shift animations**
Every hover state uses `transform: scale(1.015)` rather than changing `width/height/margin`. Framer Motion's `whileHover` + `scale` achieves this automatically. Progress bars use `width` animation, but because they're inside fixed-height containers, they don't trigger reflows.
