# FundFlow AI

A website for exploring Indian mutual funds, trying out a portfolio and asking an AI about how funds work.

> For learning and research. It does not give financial advice.

## What it does

- **Explore:** browse and search funds.
- **Fund page:** charts, key numbers and risk for one fund.
- **Simulator:** build a pretend portfolio and see how it could grow.
- **Advisor:** ask questions about funds, SIPs, risk and tax. It explains options and is told not to recommend specific buys or sells.

## Stack

Next.js, React, TypeScript, Tailwind CSS, Recharts, Drizzle with PostgreSQL, and OpenAI for the advisor.

## Run it

```bash
npm install
npm run dev      # http://localhost:3000
```

| Variable | What it is |
|---|---|
| `OPENAI_API_KEY` | For the advisor. Without it, the advisor gives sample answers |
| `DATABASE_URL` | PostgreSQL address, needed for `npm run db:push` |

## Where things are

- `src/app/`: the current Next.js app.
- `client/`, `server/` and `replit.md`: the earlier Vite and Express version, kept for reference.
