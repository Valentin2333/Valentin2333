<div align="center">

# Valentin Tenev

**Software Engineer · Full-stack TypeScript · React, Next.js, Node.js**

Sofia, Bulgaria

[![LinkedIn](https://img.shields.io/badge/LinkedIn-valentin--tenev-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://linkedin.com/in/valentin-tenev)
[![Email](https://img.shields.io/badge/Email-v.tenev10%40gmail.com-EA4335?style=flat&logo=gmail&logoColor=white)](https://mail.google.com/mail/?view=cm&fs=1&to=v.tenev10@gmail.com)

`v.tenev10@gmail.com`

</div>

---

## Hi, I'm Valentin

I'm a software engineer from Sofia. I've spent the last couple of years building web apps for clients in media, solar energy and manufacturing. At Accedia I've built internal tools for a media company in the US, and in my own time I keep shipping side projects to try out new tools and ideas.

I like owning a feature end to end: the database, the API and the UI. I also care a lot about code that's still easy to change six months later. In practice that means strict types, validating data wherever it comes in, keeping business logic separate from the UI so it's easy to test, and writing tests before I call something done.

I use AI coding agents every day, mostly Claude Code. My workflow is to write a clear spec first, let the agents do the heavy lifting, then read and test everything myself before it ships. It's made me faster, and I think it's made me a more careful reviewer too.

Outside of code you'll usually find me on a downhill bike, skiing or climbing.

---

## Projects I'm proud of

### [AI Support Copilot](https://github.com/Valentin2333/AI-support-copilot): an AI agent that drafts customer support replies

A small online store gets a customer email. An AI agent reads it, works out what the customer wants, looks up their order, finds the store policies that apply and drafts a reply that cites them. If the customer attached an invoice or a receipt, the agent reads that too. A person still has the final say: anything involving money, and anything that looks suspicious, waits in a dashboard for an operator to approve, edit or reject.

**[Try the live demo](https://support-copilot-demo.westus2.cloudapp.azure.com)** (the password is on the sign-in page) · [Source code](https://github.com/Valentin2333/AI-support-copilot)

<a href="https://support-copilot-demo.westus2.cloudapp.azure.com"><img src="https://raw.githubusercontent.com/Valentin2333/AI-support-copilot/main/docs/screenshots/readme/inbox-light-1440.png" alt="AI Support Copilot – the approval queue with a refund request open" width="720"></a>

What's inside:
- **An agent with fixed steps.** Built with LangGraph: read attachments, classify, look up the order, search policies, draft. Its state is saved in Postgres after every step, so a ticket can wait for a person even across restarts.
- **Answers grounded in policy.** Store policies are split by heading and searched with pgvector, and every citation in a draft is stored with a hash of the text it quotes.
- **Invoices and receipts read into checked fields.** PDFs are read from their text, scans and photos with a vision model. Code then checks the order number, total, currency and date against the real order, and anything that doesn't match is flagged for a person.
- **A trace for every ticket.** Each step of the agent is shown on a timeline with its time, tokens, retries and cost.
- **A dashboard for operators** in Next.js 16, with light and dark themes, keyboard shortcuts and a form for sending test emails.

How I built it:
- **The model can't approve anything.** Whether a reply needs a person is decided by plain code, not the LLM. A reply only goes out on its own if code built it from verified facts. Every draft the model writes is reviewed.
- **Customer text is treated as untrusted.** Emails and documents go into escaped data blocks, never into instructions, and a prompt-injection check runs on both.
- **Measured, not guessed.** An eval suite of 120 labelled emails, 56 of them adversarial, runs in CI and fails the build if a single unsafe reply would be sent. I also checked the LLM judge against two other models before trusting its scores. It turned out to be too generous on whether replies were grounded, so I don't quote those scores yet.
- **Cost under control.** Every LLM call is logged with tokens, cost and latency, and a daily budget is checked before each real call. The public demo has a $1 daily cap and resets every night.
- **Safe to wire up to email.** n8n handles incoming mail and sending through signed, replay-resistant webhooks, and an outbox makes sure a reply is never sent twice by accident.
- **Built with a team of AI agents.** Claude orchestrated the work, and every change went through a pull request with CI, a code review agent and, for the dashboard, an independent design review. The main decisions are written down as ADRs.

`Python` `FastAPI` `LangGraph` `LiteLLM` `OpenRouter` `PostgreSQL` `pgvector` `Next.js 16` `React 19` `TypeScript` `Tailwind CSS 4` `n8n` `Docker` `Caddy` `Azure` `GitHub Actions`

---

### [Pulse](https://github.com/Valentin2333/Pulse): a daily dashboard for account managers

Account managers at B2B companies have their day spread across a CRM, a BI tool, a support desk, their inbox and a renewals spreadsheet. Pulse brings it into one place. You open it in the morning and get a ranked list of what to do today, and every item tells you *why* it's on the list. I set it at a stablecoin card-issuing company whose partners are neobanks, fintechs, wallets and marketplaces.

**[Try the live demo](https://pulse-partner-health-dashboard.vercel.app/)** · [Source code](https://github.com/Valentin2333/Pulse)

<a href="https://pulse-partner-health-dashboard.vercel.app/"><img src="https://raw.githubusercontent.com/Valentin2333/Pulse/main/docs/screenshots/my-day-light.png" alt="Pulse – My Day view" width="720"></a>

What's inside:
- **My Day:** a ranked queue of overdue tasks, reminders, alerts and renewal milestones, each with the reason it's there.
- **Account 360:** a health score you can explain, 12-month trends, a stakeholder map that flags coverage gaps, and a one-page brief you can print before a quarterly review.
- **Renewals:** a pipeline board, a 120-day forecast, and a playbook that runs every day and creates prep tasks 120, 90, 60, 30 and 14 days before each renewal.
- **Data hub:** a CSV import that validates every row, a REST API for pulling data in, and email templates filled with live account numbers.
- Plus a command palette, six user personas, light and dark mode, and layouts that work from phone to desktop.

How I built it:
- **Logic you can trust.** The health score is five weighted parts that always add up to 100, so you can see exactly why an account is at risk. That logic, along with forecasts and the playbook, is written as plain functions with no side effects, and all of it is unit tested.
- **Fast-feeling UI.** Next.js 16 with Server Components, plus React 19's `useOptimistic` so actions show up on screen straight away.
- **Swappable data layer.** Out of the box it runs on generated demo data. Add Supabase and everything is saved in Postgres with row-level security, without changing the app code.
- **Validation everywhere.** zod checks every input: environment variables, URL params, forms, server actions, CSV rows and API requests.
- **Runs on Vercel or Kubernetes.** The live demo is on Vercel, with a daily cron job for the playbook. I also wrote a multi-stage Dockerfile and Kubernetes manifests (Deployment, Service, CronJob, ConfigMap, Secret) to run the same app on a local kind cluster.
- **Accessibility checked by tests.** Playwright runs every page on desktop and mobile, and scans each one against WCAG 2.1 AA.

`Next.js 16` `React 19` `TypeScript` `Tailwind CSS 4` `Radix UI` `Recharts` `zod` `Supabase` `PostgreSQL` `Vitest` `Playwright` `Biome` `Docker` `Kubernetes` `Vercel`

---

### [Tickmora](https://github.com/Valentin2333/Tickmora): a trading terminal with an AI assistant

A Bloomberg-style trading screen with live prices, a $10k practice portfolio, and an AI assistant you can just talk to. Ask "how's my portfolio looking?" or tell it "buy 5 shares of Apple", and it'll analyse your positions or place the trade.

**[Try the live demo](https://tickmora-trading.vercel.app/)** · [Source code](https://github.com/Valentin2333/Tickmora)

What I focused on:
- **Live prices** streamed from the server with Server-Sent Events. The default feed is a built-in market simulator, and you can switch to real market data if you add an API key.
- **An AI that acts, not just chats.** The model (via LiteLLM and OpenRouter) replies with structured output, so the app can read its trades and watchlist changes reliably instead of guessing from free text.
- **Simple to run.** The whole app ships as one Docker container, and the end-to-end tests run against that same container.

`Next.js` `TypeScript` `Tailwind CSS` `FastAPI` `SSE` `SQLite` `LiteLLM` `OpenRouter` `Docker` `Playwright` `Vercel`

---

### [MarketPlace](https://github.com/Valentin2333/MarketPlace) and [MarketPlace iOS](https://github.com/Valentin2333/MarketPlace-iOS): a secondhand marketplace

A place to buy and sell used stuff, with live chat between buyers and sellers, photo uploads, Google sign-in and an admin panel for moderation. I started it on Supabase. Then I wanted to understand what Supabase was doing for me, so I replaced it piece by piece with my own Node, Express and Postgres backend. Now I'm building a native iOS app on top of it.

**[Try the live demo](https://marketplacec2c.netlify.app/)** (log in with `test@test.com` / `12345678`) · [Web source](https://github.com/Valentin2333/MarketPlace) · [iOS source](https://github.com/Valentin2333/MarketPlace-iOS)

What I focused on:
- **Auth built from scratch:** hashed passwords, short-lived tokens that refresh automatically, Google sign-in and password reset by email.
- **Real-time chat** on a WebSocket server I wrote myself. It handles live unread counts and read receipts, and reconnects when your connection drops.
- **Practical details:** images are compressed in the browser before upload to Cloudflare R2, and bot protection is checked on the server so it can't be skipped.
- **The iOS app (in progress)** uses Expo and React Native. It sits in a monorepo with the web app and API, and they share types, so all three stay in sync. I've written down the main design decisions as ADRs.
- **CI on every push:** linting, type checks, unit tests, API tests and browser smoke tests.

`React 19` `TypeScript` `Vite` `Node.js` `Express 5` `PostgreSQL` `WebSockets` `JWT` `OAuth` `Cloudflare R2` `Expo` `React Native` `Turborepo` `Vitest`

---

### A few more

| Project | What it is | Built with |
| --- | --- | --- |
| [Threadline](https://github.com/Valentin2333/Threadline) · [demo](https://threadl.netlify.app/) | A Reddit-style forum with communities, voting, live notifications and an admin dashboard | React 19, Supabase, Vitest |
| [Weather App](https://github.com/Valentin2333/Weather-App-React) | Search any city for current weather, a 5-day forecast and a map | React, Vite, OpenWeather API |
| [Sell Your Phone](https://github.com/Valentin2333/Sell-Your-Phone) | A classifieds site for used phones with listings, search, likes, comments and user profiles | Python, Django, PostgreSQL |

---

## What I work with

| | |
| --- | --- |
| **Languages** | TypeScript, JavaScript, SQL, HTML, CSS, Python |
| **Frontend** | React, Next.js, React Router, Vite, Tailwind CSS, Radix UI, Material UI, React Hook Form, TanStack Query |
| **Mobile** | React Native, Expo |
| **Backend** | Node.js, Express, REST, WebSockets, Server-Sent Events, JWT, OAuth, FastAPI |
| **Data** | PostgreSQL, pgvector, Supabase, SQLite, zod |
| **Testing** | Vitest, Jest, React Testing Library, Supertest, Playwright |
| **DevOps** | Docker, Kubernetes (kind), GitHub Actions, Turborepo, Vercel (incl. Cron), Netlify, Render, Azure, Caddy, Cloudflare R2 |
| **AI** | Claude Code (sub-agents, MCP, Skills, Hooks), LangGraph, RAG, LLM evals, LiteLLM, OpenRouter, n8n |
| **Tools** | Git, Biome, ESLint, Prettier, Figma, Jira, Linear |

---

## Where I've worked

**Software Engineer at Accedia** · 2026
Built internal tools for a media company in the US: reusable React components and interfaces for the workflows their teams use every day.

**Automation Engineer at Cycle Gets** · 2025 – 2026
A year away from the browser. I ran the robotic welding and laser cutting in a bicycle frame factory, programmed the robots and led the operators. It taught me a lot about precision and about what happens when a bug ends up in physical steel.

**Software Engineer at BN Soft** · 2023 – 2025
Frontend work for several clients, including a corporate website for a German solar energy company. I worked closely with a designer to turn Figma designs into mobile-first React and TypeScript, and I set up our linting and pull-request workflow.

---

<div align="center">

If you're working on something interesting, I'd love to hear about it. Email me at **v.tenev10@gmail.com** or find me on [LinkedIn](https://linkedin.com/in/valentin-tenev).

</div>

If you're working on something interesting, I'd love to hear about it. Email me at **v.tenev10@gmail.com** or find me on [LinkedIn](https://linkedin.com/in/valentin-tenev).

</div>
