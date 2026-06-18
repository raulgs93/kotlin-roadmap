# Career Comeback Roadmap

An interactive, trackable learning roadmap for relearning **Kotlin + Spring + Hexagonal Architecture / DDD / TDD** by building two real projects (a Game Backlog Tracker and a TTRPG Campaign Manager).

This is the runnable app version of the original `roadmap.jsx`.

## What it does

- **Progress tracking** — check off tasks as you complete them. Progress is saved in your browser (`localStorage`), per task, with progress bars per phase, per project, and overall. A **"YOU ARE HERE"** marker always points at your next unfinished task.
- **Guidance on every step** — click any task to reveal a *What & Why* note. It tells you what you're doing and why it matters, then leaves the *how* for you to discover.
- **References & docs** — every task and every phase links out to official docs, guides, and articles.
- **Daily streak** 🔥 — complete at least one task a day to build a streak (with a "best" record). It decays if you skip a day.
- **Milestones** 🎉 — a celebration toast fires when you finish a phase or cross 25 / 50 / 75 / 100% of a project.

## Run it locally

```bash
npm install
npm run dev      # open the printed http://localhost:5173 URL
```

## Build / host it

```bash
npm run build    # outputs static files to dist/
npm run preview  # preview the production build locally
```

`dist/` is a fully static site — drop it on **GitHub Pages, Netlify, Vercel, Cloudflare Pages**, or any static host. `vite.config.js` sets `base: "./"` so it also works from a subfolder or `file://`.

### Zero-install single file

```bash
npm run build:single   # outputs dist-single/index.html — one self-contained file
```

`dist-single/index.html` has all JS/CSS inlined. **Double-click it to open in any browser** — no server, no `npm`, nothing else needed. Easy to email yourself or stash in a Drive folder.

## Where things live

| Path | What |
| --- | --- |
| `src/data/roadmap.js` | All roadmap content — phases, tasks, the *why* notes, and links. Edit here to tweak content. |
| `src/hooks/useProgress.js` | localStorage-backed progress tracking. |
| `src/hooks/useStreak.js` | Daily streak logic. |
| `src/hooks/useMilestones.js` | One-time milestone celebrations. |
| `src/App.jsx` | The UI. |
| `roadmap.jsx` | The original single-file component (kept for reference). |

## Notes

- State is stored only in your browser, under `roadmap-progress-v1` (tasks), `roadmap-streak-v1` (streak), and `roadmap-milestones-v1` (celebrated milestones). Clearing site data resets everything; the header's "Reset progress" button does the same on demand.
- No backend, no account, no network calls — it's a single-page static app.
# kotlin-roadmap
