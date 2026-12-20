# StudyFlow

StudyFlow is a responsive student productivity dashboard. It helps organize study tasks, track progress by subject, and run focused Pomodoro sessions. It uses browser `localStorage`, so no account, backend, or API key is needed.

## Features

- Dashboard with task counts, completion rate and progress overview.
- Create, edit, complete and delete study tasks.
- Subject tags, due dates and priority labels.
- Filter tasks by status and search by title or subject.
- 25-minute focus timer with pause/resume and reset.
- Browser-local persistence; data remains after refreshing.
- Responsive desktop, tablet and mobile layout.

## Requirements

- Node.js 20+ (no npm packages required)

## Run locally

```bash
git clone <repository-url>
cd studyflow
npm run dev
```

Open `http://localhost:5173` in your browser.

## Production build

```bash
npm run build
npm run preview
```

The static production files are generated in `dist/`.

## Environment variables

No environment variables are required for the current version. `.env.example` is included as a placeholder for future public configuration. Never put secrets in frontend code.

## Project structure

```text
studyflow/
├── src/
│   ├── app.js       # Application state, task management and timer
│   └── styles.css   # Responsive application styles
├── scripts/
│   └── build.mjs    # Static production build
├── server.mjs       # Dependency-free local development/preview server
├── index.html
├── .env.example
└── .gitignore
```

## Data and privacy

Tasks are stored only in this browser's `localStorage`. Clearing browser site data removes them. No task information is sent to a server.

## License

MIT
