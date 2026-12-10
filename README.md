<div align="center">

# Valentin Tenev

**Software Engineer · Full-stack TypeScript · React, Next.js, Node.js**

Sofia, Bulgaria · Software Engineer at [Accedia](https://accedia.com)

[![LinkedIn](https://img.shields.io/badge/LinkedIn-valentin--tenev-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://linkedin.com/in/valentin-tenev)
[![Email](https://img.shields.io/badge/Email-v.tenev10%40gmail.com-EA4335?style=flat&logo=gmail&logoColor=white)](mailto:v.tenev10@gmail.com)

</div>

---

## About

I build full-stack web applications with TypeScript, React and Next.js, from the database schema and API to a tested, accessible UI. I have 2+ years of industry experience delivering production work for clients in media, renewable energy and manufacturing. Right now I build internal tools for a US media company at Accedia.

I care about software that is easy to change: strict types and validation at every boundary, business logic kept pure and unit-tested, and end-to-end tests plus CI on every project. I also work heavily with AI coding agents: I plan with specs and `CLAUDE.md`/`AGENTS.md` files, delegate to sub-agents, and review and test every result before it ships.

---

## Featured projects

### [Pulse](https://github.com/Valentin2333/Pulse) · Partner health dashboard for B2B account management

An internal tool for Account Managers at a stablecoin card-issuing platform. It turns a book of B2B partners (neobanks, fintechs, wallets, marketplaces) into one ranked list of next actions across health scores, renewals, follow-ups, stakeholders and email, and explains every number it shows.

**[Live demo](https://pulse-partner-health-dashboard.vercel.app/)** · [Source](https://github.com/Valentin2333/Pulse)

<a href="https://pulse-partner-health-dashboard.vercel.app/"><img src="https://raw.githubusercontent.com/Valentin2333/Pulse/main/docs/screenshots/my-day-light.png" alt="Pulse – My Day view" width="720"></a>

- Next.js 16 App Router with Server Components; React 19 `useOptimistic` and `useTransition` make actions feel instant
- Health, risk, forecast and renewal-playbook logic written as pure, deterministic functions with full unit-test coverage
- Repository pattern with two interchangeable data sources: an in-memory seed, or Supabase Postgres with row-level security
- zod validation on every boundary (env, params, forms, server actions, CSV import, REST ingestion API)
- Playwright E2E on desktop and mobile with an axe WCAG 2.1 AA scan on every page; strict TypeScript, no `any`

`Next.js 16` `React 19` `TypeScript` `Tailwind CSS 4` `Radix UI` `Recharts` `zod` `Supabase` `Vitest` `Playwright` `Biome` `Vercel`

---

### [Tickmora](https://github.com/Valentin2333/Tickmora) · AI trading workstation

A Bloomberg-style trading terminal with live streaming prices, a simulated $10k portfolio, and an AI assistant that analyses your positions and places trades from natural-language chat.

**[Live demo](https://tickmora-trading.vercel.app/)** · [Source](https://github.com/Valentin2333/Tickmora)

- Real-time price streaming over Server-Sent Events, with a geometric Brownian motion simulator or a real market-data API
- LLM integration through LiteLLM and OpenRouter, using structured outputs so the assistant returns typed trade and watchlist actions
- Portfolio heatmap (treemap), P&L chart and positions table; responsive layouts for desktop, tablet and mobile
- Ships as a single Docker container (Next.js static export served by FastAPI), with Playwright E2E tests running against the container

`Next.js` `TypeScript` `Tailwind CSS` `FastAPI` `SSE` `SQLite` `LiteLLM` `OpenRouter` `Docker` `Playwright` `Vercel`

---

### [MarketPlace](https://github.com/Valentin2333/MarketPlace) + [MarketPlace iOS](https://github.com/Valentin2333/MarketPlace-iOS) · Full-stack C2C marketplace

A secondhand marketplace with real-time buyer–seller chat, image uploads, Google sign-in and an admin moderation panel. I first built it on Supabase, then migrated it step by step to my own Node/Express/Postgres backend. The iOS project grows it into a monorepo with a native app.

**[Live demo](https://marketplacec2c.netlify.app/)** (test login: `test@test.com` / `12345678`) · [Web source](https://github.com/Valentin2333/MarketPlace) · [iOS source](https://github.com/Valentin2333/MarketPlace-iOS)

- Custom auth: bcrypt, JWT access tokens with rotating refresh tokens, Google ID-token verification, email password reset
- Raw `ws` WebSocket server for live chat, unread counts, read receipts and new-listing notices, with client reconnect logic
- Images compressed on the client and stored in Cloudflare R2; Turnstile bot protection verified on the server
- iOS app (in progress): Expo and React Native in a pnpm + Turborepo monorepo with shared types and a typed API client, TanStack Query offline cache, documented ADRs
- GitHub Actions CI for lint, typecheck, unit and API integration tests (Vitest + Supertest) and Playwright smoke tests

`React 19` `TypeScript` `Vite` `Node.js` `Express 5` `PostgreSQL (Neon)` `WebSockets` `JWT` `OAuth` `Cloudflare R2` `Expo` `React Native` `Turborepo` `Vitest`

---

### More projects

| Project | Description | Stack |
| --- | --- | --- |
| [Threadline](https://github.com/Valentin2333/Threadline) · [demo](https://threadl.netlify.app/) | Reddit-style community forum with real-time notifications, voting, reporting and an admin dashboard | React 19, Supabase (Auth, Realtime, Storage, RLS), Vitest |
| [Weather App](https://github.com/Valentin2333/Weather-App-React) | City search, 5-day forecast, map preview, favourites and °C/°F toggle | React, Vite, OpenWeather API |
| [PokéBattle](https://github.com/Valentin2333/PokeBattle) | Type-effectiveness battle arena, tuned with `useMemo`, `useCallback` and `React.memo` | React, Vitest, React Testing Library |

---

## Tech stack

| Area | Technologies |
| --- | --- |
| **Languages** | TypeScript, JavaScript (ES2022+), SQL, HTML, CSS, Python |
| **Frontend** | React 19, Next.js (App Router, Server Components), React Router, Vite, Tailwind CSS, Radix UI, Material UI, React Hook Form, TanStack Query |
| **Mobile** | React Native, Expo |
| **Backend** | Node.js, Express, REST APIs, WebSockets, Server-Sent Events, JWT, OAuth 2.0, FastAPI |
| **Data** | PostgreSQL, Supabase (RLS, Realtime, Edge Functions), SQLite, zod |
| **Testing** | Vitest, Jest, React Testing Library, Supertest, Playwright, axe |
| **DevOps & cloud** | Docker, GitHub Actions, Turborepo, pnpm, Vercel, Netlify, Render, Neon, Cloudflare R2 |
| **AI engineering** | Claude Code (multi-agent workflows, MCP servers, Skills, Hooks), LiteLLM, OpenRouter, structured outputs |
| **Tooling** | Git, Biome, ESLint, Prettier, Figma, Jira, Linear |

---

## Experience

**Software Engineer · Accedia** · May 2026 – present
Internal tools for a US media company: reusable React + TypeScript components and responsive interfaces for business workflows.

**Software Engineer · BN Soft** · Feb 2023 – Apr 2025
Frontend delivery for several clients, including a corporate website for a German solar energy company. Turned Figma designs into mobile-first React + TypeScript interfaces and set up ESLint, Prettier and a feature-branch PR workflow.

**Automation Engineer · Cycle Gets** · May 2025 – May 2026
Ran robotic welding and laser-cutting automation in a bicycle frame factory, programming robots in FANUC Roboguide and leading the robot operators.

Full CV on [LinkedIn](https://linkedin.com/in/valentin-tenev).

---

<div align="center">

Open to interesting product work and collaborations. Reach me at **[v.tenev10@gmail.com](mailto:v.tenev10@gmail.com)**.

</div>
