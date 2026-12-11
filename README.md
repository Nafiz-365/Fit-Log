# FitLog — Workout Library

> **"TRAIN WITH INTENT. LOG EVERY SET."**

FitLog is a responsive workout library and personal exercise planner built with Next.js and React. Browse exercises, inspect form instructions and specifications, save favorites, and organize a focused workout of up to five exercises.

## Live Demo

- [Netlify](https://b14-fit-log.netlify.app/)
- [Heroku](https://fit-log-3fc26f37e1ee.herokuapp.com/)

## Features

### Workout Library

- Browse 12 fallback workouts across major muscle groups
- Search by workout name, equipment, or muscle group
- Filter by All, Chest, Arms, Back, Legs, Shoulders, Core, and Full Body
- View exercise cards with equipment, duration, calories, and rating
- See loading, no-results, route-loading, and 404 states

### Workout Details

- View detailed exercise descriptions and form instructions
- Review equipment, difficulty, sets, repetitions, duration, calories, and rating
- Add an exercise to today's plan
- Save an exercise for later
- Prevent duplicate plan entries and duplicate saved entries

### Personal Plan

- Switch between "Today's Plan" and "Saved"
- Add a maximum of five exercises to today's plan
- Mark today's exercises as completed
- Remove exercises from today's plan or saved items
- Sort the active list by duration, calories, or rating
- View live exercise, minute, and calorie totals

### Persistence

FitLog stores the following data in browser `localStorage`:

- Today's plan
- Saved exercises
- Completed exercise IDs

No account or server-side database is required. Local data remains available after refreshing the browser.

## Tech Stack

| Technology | Purpose |
| --- | --- |
| Next.js 16 App Router | Routing, layouts, server rendering, and static generation |
| React 19 | Components and client-side state |
| TypeScript | Strict typed workout and application data |
| Tailwind CSS 4 | Responsive dark interface and custom theme |
| Lucide React | Icons |
| Next Image | Optimized local and remote images |
| Inter and Oswald | Interface and display typography |

## Project Structure

```text
src/
├── app/
│   ├── exercise/[id]/page.tsx  # Dynamic workout details
│   ├── my-plan/page.tsx        # Today's Plan and Saved views
│   ├── layout.tsx              # Global layout and providers
│   ├── loading.tsx             # Route loading state
│   ├── not-found.tsx           # Custom 404 page
│   └── page.tsx                # Home page
├── components/
│   ├── homepage/               # Hero, library, and workout cards
│   └── shared/                 # Navbar and footer
├── context/
│   ├── ToastContext.tsx        # Toast notifications
│   └── WorkoutContext.tsx      # Plan, saved items, and persistence
├── data/
│   └── fallbackWorkouts.ts     # Local resilient workout dataset
└── types/
    └── workout.ts              # Workout models and shared UI types
```

## API

FitLog requests workout data from a Cloudflare Worker:

```text
GET https://api.abcz.workers.dev/api/fitlog
GET https://api.abcz.workers.dev/api/fitlog/:id
```

When the API is unavailable or returns an invalid result, the application falls back to the local workout dataset in `src/data/fallbackWorkouts.ts`.

## Getting Started

### Prerequisites

- Node.js 18 or newer
- npm

### Installation

```bash
git clone <your-repository-url>
cd fit-log
npm install
```

### Development

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

### Production

```bash
npm run build
npm start
```

## Available Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the Next.js development server |
| `npm run build` | Create an optimized production build |
| `npm start` | Serve the production build |
| `npm run lint` | Run ESLint |

## Design and Accessibility

- Mobile-first responsive layouts
- Sticky navigation
- Keyboard-focus-visible styles
- Semantic route and navigation structure
- Reduced-motion support can be added through Tailwind and CSS preferences
- Loading, empty, and 404 states prevent dead-end navigation

## Future Improvements

- Add end-to-end and component tests
- Add per-user cloud synchronization
- Add workout history and weekly activity tracking
- Add sets and reps tracking
- Add API response validation
- Add direct Saved-tab navigation
- Expand the workout library and workout categories

---

© 2026 FitLog — Train hard, log honest.
