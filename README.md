# TaskFlow ✦

A modern, feature-rich task manager built with Next.js. All data persists in `localStorage` — no backend, no database, no auth required.

## Features

- **Task management** — create, edit, delete tasks with rich metadata
- **Priorities** — Critical / High / Medium / Low with color coding
- **Subtasks** — nested checklists with progress rings
- **Categories** — Work, Personal, Health, Learning, Other
- **Tags** — free-form labels for flexible organization
- **Due dates** — overdue detection, today highlighting
- **Repeat intervals** — daily / weekly / monthly
- **Search & filter** — live search + priority filter + sort
- **Analytics** — 6 charts: trend, priority pie, category bar, radar, workload, status donut
- **Dark / Light mode** — persisted preference
- **Pinned tasks** — float to top
- **localStorage persistence** — survives tab close, refresh, and browser restart

## Quick Start

```bash
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

## Folder Structure

```
taskflow/
├── src/
│   ├── components/
│   │   ├── charts/
│   │   │   └── AnalyticsCharts.tsx   # All recharts visualizations
│   │   ├── layout/
│   │   │   └── Sidebar.tsx           # Navigation sidebar
│   │   ├── tasks/
│   │   │   ├── TaskCard.tsx          # Individual task card
│   │   │   ├── TaskForm.tsx          # Add/edit form (inside modal)
│   │   │   ├── TaskList.tsx          # List + filters + toolbar
│   │   │   └── StatsBar.tsx          # Summary numbers at top
│   │   └── ui/
│   │       └── index.tsx             # Button, Badge, Modal, Input, Select, ProgressRing
│   ├── hooks/
│   │   ├── useLocalStorage.ts        # Core persistence hook
│   │   └── useStore.ts               # App-wide state + actions
│   ├── lib/
│   │   ├── types.ts                  # TypeScript interfaces
│   │   └── utils.ts                  # Helpers, config maps, sort/filter logic
│   ├── pages/
│   │   ├── _app.tsx                  # App wrapper
│   │   ├── index.tsx                 # Main tasks page
│   │   └── analytics.tsx             # Charts page
│   └── styles/
│       └── globals.css               # CSS variables + Tailwind base
├── package.json
├── tailwind.config.js
├── tsconfig.json
├── postcss.config.js
└── next.config.js
```

## How Data Persists

Everything is stored under the key `taskflow-v1` in `localStorage`. The `useLocalStorage` hook:
1. Reads from `localStorage` on first render (using a lazy initializer so it only runs in the browser)
2. Writes on every state change via `useEffect`
3. Syncs across browser tabs via the `storage` event

## Upgrading to a Real Database

When you outgrow `localStorage`, swap `useStore.ts` to call an API instead of `useLocalStorage`. The rest of the codebase — all components, types, utils — stays unchanged.

## Tech Stack

| Layer | Choice |
|---|---|
| Framework | Next.js 14 (Pages Router) |
| Language | TypeScript |
| Styling | Tailwind CSS + CSS variables |
| Charts | Recharts |
| Dates | date-fns |
| Persistence | localStorage |
