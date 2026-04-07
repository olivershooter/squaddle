<p align="center">
  <img src="assets/squaddle-icon.svg" alt="Squaddle" width="120" />
</p>

<h1 align="center">Squaddle</h1>

<p align="center">
  <strong>Daily football match guessing game.</strong><br/>
  Get a clue, guess the match, unlock the next hint. Five guesses. One match per day.<br/><br/>
  <a href="https://squaddle.io">squaddle.io</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/react-19-61DAFB?logo=react&logoColor=white" alt="React" />
  <img src="https://img.shields.io/badge/typescript-5-3178C6?logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/express-5-000000?logo=express&logoColor=white" alt="Express" />
  <img src="https://img.shields.io/badge/postgres-16-4169E1?logo=postgresql&logoColor=white" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/vite-6-646CFF?logo=vite&logoColor=white" alt="Vite" />
</p>

---

## How it works

Each day there's a new mystery football match. You start with just the competition logo. Guess wrong and you unlock the next clue:

| Guess | Clue revealed |
|:-----:|---------------|
| **1** | Competition logo |
| **2** | Commentary quote (names redacted) |
| **3** | Goalscorer shirt number + nationality |
| **4** | Half-time score |
| **5** | Home team badge + name |
| **X** | Answer revealed with full match card |

Each wrong guess also shows a comparison grid telling you whether the answer is earlier/later, same competition, more/fewer goals, etc.

Matches are drawn from a pool of 700+ iconic games spanning World Cups, Champions League finals, Premier League classics, and more.

## Stack

| Layer | Tech |
|-------|------|
| Frontend | React 19, TypeScript, Vite, Tailwind CSS v4 |
| Backend | Express 5, TypeScript |
| Database | PostgreSQL + `pg_trgm` fuzzy search |
| Data | 700+ hand-curated matches with competition logos and team badges |
| Infra | npm workspaces monorepo, self-hosted via Coolify |

Game progress lives in `localStorage` — no user accounts.

## Running locally

```bash
npm install
docker compose up -d          # postgres
npm run db:migrate
npm run db:seed               # loads 700+ matches
npm run dev                   # frontend + backend
```

<details>
<summary><strong>Environment variables</strong></summary>

Create a `.env` in the project root:

```
DATABASE_URL=postgresql://squaddle:squaddle@localhost:5432/squaddle
CORS_ORIGIN=https://your-domain.com
```

</details>

## Other commands

| Command | What it does |
|---------|-------------|
| `npm run build` | Build all packages |
| `npm run test` | Run all tests |
| `npm run typecheck` | TypeScript check across all packages |
| `npm run db:migrate` | Run migrations |
| `npm run db:seed` | Seed the match pool |

## License

All rights reserved. This software is proprietary and may not be copied, modified, or distributed without explicit permission.
