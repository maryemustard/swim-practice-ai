# Wavelength

A team management platform for club swim teams, starting with practices written in the real voice and style of the coach.

**Live app:** https://web-production-203bb3.up.railway.app

## The problem

Swimming is a traditional sport, but coaches come from a wide range of backgrounds — different clubs growing up, different levels of competitive experience, some with college swimming backgrounds and some without. That diversity is valuable, but it also means a club's coaches often end up teaching the same drills and technique differently from group to group, with no shared standard.

This was validated through real interviews with coaches at Athens Bulldog Swim Club (ABSC): five coaches, across different groups, independently and unprompted named the same issue — no consistent drill and technique progression across the club.

## What's built

- **AI-generated practices** — written in each coach's own voice and notation (not a generic template), personalized to every swimmer's own pace using their current times.
- **Attendance tracking** — replacing an ad hoc paper/spreadsheet process, with a per-practice roster and a rolled-up attendance/yardage view per swimmer.
- **The Standard** — a shared drill and technique progression, organized by stroke and by skill stage (Foundation / Development / Advanced), with cues, the purpose behind each drill, and optional reference video.
- **The standard feeds generation** — a group's level scopes which stage of the standard applies to it, and the generator is instructed to teach matching skills using the standard's exact names and cues rather than inventing its own.
- **The loop closes** — a generated practice links its drill mentions straight back to the exact card on the Standard page they came from.
- **Team calendar, goal meets, and a per-group "train the generator" field** so a coach can steer generation without touching code.

## Tech stack

- [Next.js](https://nextjs.org) (App Router, Turbopack) + TypeScript + React
- [Prisma ORM](https://www.prisma.io) with Postgres, hosted on [Railway](https://railway.app)
- [Claude](https://www.anthropic.com/claude) (Anthropic API) for practice generation

## Running locally

```bash
npm install
npx prisma generate
npm run dev
```

Needs a `.env` with `DATABASE_URL` (Postgres) and `ANTHROPIC_API_KEY`.

## Evidence and process

The interview transcripts, evidence briefs, and build journal behind this project are under [`journal/mary-mustard/sprint-3/`](journal/mary-mustard/sprint-3/), including a [quote reference](journal/mary-mustard/sprint-3/quote-reference.md) pulled from the real interviews.
