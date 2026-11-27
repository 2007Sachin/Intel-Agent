# Intel-Agent

Automated competitive intelligence: mention competitors in Slack, and an agent researches them, scores what changed, and files it on a dashboard.

**Live demo:** [intel-agent-alpha.vercel.app](https://intel-agent-alpha.vercel.app) (shows sample data until the workflow writes rows)

![Intel-Agent dashboard](docs/dashboard.png)

## Problem

Keeping up with competitors means checking the same sites, blogs and feeds every week, then separating real product moves from marketing noise. It is slow, it gets skipped, and by the time it reaches a planning meeting it is stale.

## Approach

Make the research a side effect of a message the team already sends, and force every finding into the same structure so updates can be compared and counted.

```mermaid
flowchart LR
    A[Slack message<br/>naming competitors] --> B[n8n workflow]
    B --> C[Loop one competitor<br/>at a time]
    C --> D[Perplexity sonar-pro<br/>recent news]
    D --> E[LLM agent - Groq / Gemini<br/>structured output]
    E --> F[(Supabase<br/>competitor_updates)]
    F --> G[React dashboard]
```

## How the workflow runs

| Step | What it does |
| --- | --- |
| Slack trigger | Listens to a competitor-intel channel |
| Parse | Pulls competitor names out of the message |
| Loop (SplitInBatches) | Processes competitors one by one, so one failure does not sink the batch and rate limits hold |
| Perplexity | Web search for the latest news on that competitor |
| Analysis agent | Summarises, assigns a category, a sentiment score from -1 to 1, and a significance flag |
| Structured output parser | Enforces the JSON shape before anything is written |
| Supabase insert | Stores the row; a short wait between calls avoids 429s |

## Dashboard

- Totals: number of updates, average sentiment, high-impact count.
- Category chart: product launch, pricing, M&A, marketing, leadership and others.
- Update cards with a sentiment badge: positive above 0.5, negative below 0, neutral in between.
- Falls back to sample data when the database is empty or unreachable, so the UI can be demoed on its own.

## Tech stack

React 19, Vite, Tailwind CSS, Recharts · Supabase (Postgres with row-level security) · n8n · Perplexity API · Groq / Gemini

## Run locally

```bash
npm install
cp .env.example .env    # add Supabase URL and anon key
npm run dev             # http://localhost:5173
```

Create the table by running `setup_db.sql` in the Supabase SQL editor (`competitor_updates`: competitor name, summary, sentiment, category, significance, timestamp; public read policy).

The n8n workflow additionally needs a Perplexity key, a Groq or Gemini key, and a Supabase key with insert rights. Those live in n8n credentials, not in this repo.

## Product notes

- Sequential looping trades speed for reliability: a slower run that always finishes beats a fast one that fails halfway.
- A fixed schema (category, sentiment, significance) turns free-text news into something a team can filter and trend.
