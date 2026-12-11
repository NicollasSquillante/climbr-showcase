# Climbr: AI coaching for League of Legends

**Live:** [getclimbr.lol](https://getclimbr.lol)

Climbr looks at a player's recent ranked games and tells them the one thing to fix next. You paste your Riot ID, it pulls your matches, finds the mistakes that keep repeating (deaths, CS, vision) and turns them into a short plan in plain language, in English or Portuguese.

I built it alone, from the first prompt to payments, starting in April 2026. The source code is private because it's a commercial product. This repository shows what it does and how it's built.

> The live demo runs on a Riot development API key while the production key is pending, so it may be offline at times. The screenshots below show it working.

![First analysis](images/01_first_analysis.jpg)

## What it does

1. **Paste a Riot ID.** No account needed for a first analysis.
2. **Climbr reads the ranked games** through the Riot Games API: match history, timelines and every death with its time and cause.
3. **Claude reviews them** and returns one priority focus, strengths and improvements, each with a concrete fix.

![Profile and match history](images/02_profile_and_matches.jpg)

![AI coaching](images/03_ai_coaching.jpg)

*Example using the public ranked games of a professional player.*

## How it's built

![Architecture](images/architecture.png)

Each analysis runs in one serverless function on Vercel:

- **Gate:** anonymous users get a daily limit per IP, signed-in users a monthly quota.
- **Riot data:** account, summoner, rank, matches and timelines, with rate limiting and error handling for a third-party API.
- **Parsing:** raw match JSON becomes deaths, stats and patterns, aggregated across the last 5 or 10 games.
- **Cache:** if the same analysis already exists, it's reused with no AI call and no quota used.
- **AI:** two parallel calls to Claude (single match and multi-match), with structured JSON output that's validated before it reaches the page.
- **Streaming:** match data shows up first, then the AI text streams in live.

**Stack:** Next.js, TypeScript, Prisma, PostgreSQL (Neon), Anthropic API (Claude), Clerk for login, Stripe for plans, Vercel.

## What I learned

- Prompting for structured output that a page can render reliably, and validating it instead of trusting it.
- Keeping AI costs under control with caching, quotas and rate limits.
- Working with a third-party API that has strict limits and changing data.
- Shipping a whole product alone: backend, data model, payments and the user experience.

Climbr isn't endorsed by Riot Games and doesn't reflect the views or opinions of Riot Games or anyone officially involved in producing or managing League of Legends.

Nicollas Squillante dos Santos · [LinkedIn](https://www.linkedin.com/in/nicollassquillante)
