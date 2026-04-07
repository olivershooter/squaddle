<p align="center">
  <img src="assets/squaddle-icon.svg" alt="Squaddle" width="120" />
</p>

<h1 align="center">Squaddle</h1>

<p align="center">
  <strong>Daily football match guessing game.</strong><br/>
  Read the commentary, study the clues, name the match. Six guesses. One match per day.<br/><br/>
  <a href="https://squaddle.io">squaddle.io</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/react-18-61DAFB?logo=react&logoColor=white" alt="React" />
  <img src="https://img.shields.io/badge/typescript-5-3178C6?logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/express-4-000000?logo=express&logoColor=white" alt="Express" />
  <img src="https://img.shields.io/badge/postgres-16-4169E1?logo=postgresql&logoColor=white" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/vite-5-646CFF?logo=vite&logoColor=white" alt="Vite" />
</p>

---

## How it works

Each day there's a mystery football match. You start with a commentary quote — team names blanked out, just enough to set the scene. Guess wrong and the next clue unlocks:

| Guess | Clue revealed |
|:-----:|---------------|
| **1** | Commentary quote (names redacted) |
| **2** | Competition logo + stage |
| **3** | Goalscorer nationality + shirt number |
| **4** | Half-time score |
| **5** | Home team badge |
| **X** | Full match revealed |

Every wrong guess also returns a comparison grid showing how your guess relates to the answer (year, competition, stage, total goals, continent, comeback, extra time/penalties).

## Stack

| Layer | Tech |
|-------|------|
| Frontend | React, TypeScript, Vite |
| Backend | Express, TypeScript |
| Database | PostgreSQL + `pg_trgm` fuzzy search |
| Shared | Monorepo workspace — types & constants |
| Infra | Docker, npm workspaces |

Game progress lives in `localStorage` — no user accounts.

## Running locally

```bash
npm install
docker compose up -d          # postgres
npm run db:migrate
npm run db:seed               # loads match data
npm run dev                   # frontend + backend
```

<details>
<summary><strong>Environment variables</strong></summary>

Copy `.env.example` to `.env` in the project root:

```
DATABASE_URL=postgresql://squaddle:squaddle@localhost:5433/squaddle
PORT=3000
CORS_ORIGIN=https://squaddle.io
SENTRY_DSN=your_sentry_dsn
UMAMI_DOMAIN=https://your-umami-instance.com
```

</details>

## Other commands

| Command | What it does |
|---------|-------------|
| `npm run build` | Build all packages |
| `npm run test` | Run all tests |
| `npm run typecheck` | Type-check all packages |
| `npm run db:migrate` | Run migrations |
| `npm run db:seed` | Seed the match pool |

## License

All rights reserved. This software is proprietary and may not be copied, modified, or distributed without explicit permission.
