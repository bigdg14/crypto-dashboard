# CryptoTrack (crypto-dashboard)

Crypto market dashboard: market overview, coin detail charts, portfolio, watchlist, price alerts, compare, converter, trending, news.

## Stack

- Next.js 16.1, React 19, TypeScript, Tailwind v4, shadcn/ui
- **Drizzle ORM** + **Neon** serverless Postgres (`@neondatabase/serverless`) — the only project here not on Prisma
- **NextAuth v4** + `@auth/drizzle-adapter`; Google + GitHub OAuth
- Data fetching: TanStack Query, SWR, Axios; client state: Zustand
- Recharts for charts, date-fns, sonner

## Commands

```
npm run dev
npm run build
npm run lint
npm run setup          # node scripts/init-db.js — initial DB setup
npm run db:generate    # drizzle-kit generate
npm run db:migrate     # drizzle-kit migrate
npm run db:push        # drizzle-kit push
npm run db:studio
```

## Layout

- `app/` — routes: `alerts`, `coin`, `compare`, `converter`, `news`, `portfolio`, `trending`, `watchlist`, `auth`, `api/`
- `lib/api/` — external API clients (CoinGecko, NewsAPI); `lib/db/` — Drizzle schema + client; `lib/hooks/`; `lib/auth.ts`
- `components/{crypto,portfolio,watchlist,alerts,ui}`; `providers.tsx` sets up React Query/session/theme
- `drizzle.config.ts` — Drizzle Kit config

## Notes

- External APIs: CoinGecko (`COINGECKO_API_KEY`) and NewsAPI (`NEWS_API_KEY`). CoinGecko has tight rate limits — cache/dedupe requests and keep refresh intervals ≥ 60s.
- Lots of root-level notes (`API_MIGRATION.md`, `TROUBLESHOOTING.md`, `DEPLOYMENT.md`, etc.). They may be outdated; README says "Next.js 14+" but the app is on 16.
