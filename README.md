# Agenda Mover

A lightweight React + TypeScript web app for planning and adjusting daily agendas. Enter activities (with owner, slide number, duration, files, details, notes), set day start/end, and the app computes start/end times per activity. It supports drag-and-drop reordering across sections and auto-inserts breaks and lunch according to your settings.

## Features

- Sections (e.g., "Day 1: Morning", "Day 1: Afternoon")
- Activities with inline editing in a table format
- Day config: start/end time, break interval/duration, lunch target/duration
- Auto-calculated start/end times; auto-inserted Break/Lunch rows
- Drag and drop activities within and across sections

## Quick start

```powershell
npm install
npm run dev
```

Open the local URL printed by Vite (usually http://localhost:5173).

## Using the app

- **Sections:** Use the Sections panel to add, rename, order, and assign a day (1–10) to each section. Sections are shown in ascending `order`.
- **Activities:** Add rows in the agenda table with title, owner, slide number, duration (minutes), files, details, and notes.
- **Reorder:** Drag and drop activities within and across sections (powered by `@dnd-kit`).
- **Day config:** Set start/end, break interval/duration, lunch target/duration. The schedule engine auto-inserts Break/Lunch rows and warns about end-of-day overflow.
- **Print:** Use the Print View button in the Data panel to open a clean, monochrome layout that auto-opens the system print dialog.

## Build

```powershell
npm run build
npm run preview
```

## Deployment (GitHub Pages)

- URL: https://kiki-lee.github.io/agenda_mover/
- Deploys: automatically on every push to `main` via GitHub Actions.
- Vite base: configured as `/agenda_mover/` in `vite.config.ts` for correct asset paths.

### How it works
- Workflow: see .github/workflows/deploy.yml — it builds the app and publishes the `dist` folder to GitHub Pages.
- First deployment can take 1–2 minutes after a push; check the Actions tab for status.

### Local tips
- Dev: `npm run dev` then visit http://localhost:5173/agenda_mover/
- Preview prod: `npm run build && npm run preview`

## Data: export, import, CSV

- **Export JSON:** Downloads a shareable snapshot: sections, activities, config, and computed injections.
- **Export CSV:** Saves activities with their section names (no computed rows). Columns:
	- `Section, Title, Owner, SlideNumber, DurationMin, Files, Details, Notes`
- **Import JSON/CSV:** Accepts a previously exported JSON or a CSV with the columns above. Unknown sections in CSV are created automatically.
- **Storage:** State and preferences persist in `localStorage` under versioned keys.

## Print view

- Opens a dedicated page and triggers print automatically.
- Columns: Time, Slides, Item, Description. Break/Lunch/Overflow are rendered as computed rows.
- To print only a subset, filter or adjust sections before opening Print View.

## Fork/Branch (kiki-atmosera)

- Remote fork: `atmosera` → https://github.com/kiki-atmosera/agenda_mover.git
- Branch: `feature/kiki-atmosera-pages` (tracks `atmosera/feature/kiki-atmosera-pages`)

### Enable Pages on your fork
- In the fork (GitHub → Settings → Pages), set Build & deployment to “GitHub Actions”.
- The workflow at `.github/workflows/deploy.yml` will publish on pushes to the branch’s repo when Actions are enabled.
- Expected URL: `https://kiki-atmosera.github.io/agenda_mover/` after first successful run.

### Create a PR back to the source repo
- Use GitHub’s prompt or visit:
	- https://github.com/kiki-atmosera/agenda_mover/pull/new/feature/kiki-atmosera-pages

## Notes

- Break and Lunch rows are computed from settings and are not draggable. Change the break/lunch settings to see them move.
- If the plan exceeds end-of-day, an overflow indicator appears.
