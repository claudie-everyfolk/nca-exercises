# Where Are We Losing People? — Engagement Analysis + Dashboard

I work at NCA. Every month we get a pile of numbers about how our website and content are doing, but they live in different places and nobody has time to connect them — so we react to whatever spiked instead of seeing what's actually working. I want to fix that in one build.

There are four files in this folder:

- `nca_monthly_engagement.xlsx` — monthly engagement by content area (Visitors → New Signups → Course Starts → Completions → Return Visitors), Jan–Sep 2026
- `crypto_news_events.csv` — external crypto news events by date, with coverage intensity and a search-interest index
- `social_posts.csv` — our own social posts with reach, engagement rate, and comment sentiment
- `nca_brand_kit.md` — our colors and fonts for the dashboard

Read all four and build me a single-screen HTML dashboard called `engagement-dashboard.html` that answers one question: **where are we losing people, and where should we double down?** It should include:

1. **The headline** — the single most important thing happening in this data, stated plainly at the top.
2. **Funnel by content area** — how visitors flow through to signups, course completions, and return visits for each area; flag where the drop-off is worst.
3. **Anomaly callout** — any month that breaks the pattern. Explain it by cross-referencing the news-events and social files — don't just say "traffic spiked," say *why*, and whether it was the right audience.
4. **The under-invested winner** — the content area with the best engagement quality relative to how little volume and attention it gets.
5. **What to do next** — 3 concrete recommendations, each tied to a specific number in the data.

Style it with the colors and fonts in `nca_brand_kit.md`. Use the positive/alert colors so the healthy vs. bleeding areas are obvious at a glance. Keep every label plain-spoken — no jargon, no price or hype framing.

## Why this matters

This is three tools' worth of work — a spreadsheet, a news tracker, and a social report — that I currently stitch together by hand, badly. The value isn't any single number; it's connecting the traffic spike to the news event to the social posts, so I can tell the difference between "we're winning" and "the wrong people showed up."

## Iteration hooks

- If the anomaly explanation feels like a guess, push it: "which specific news event and which posts support that? Point to the rows."
- Ask it to re-rank the recommendations by effort vs. impact.
- Ask for a phone-sized version that shows only the top 3 findings.

## Stretch goals (if you finish early)

- Have it write a short script that regenerates the dashboard next month from refreshed versions of these same four files.
- Ask it to draft the Slack message announcing the findings to the team — plain-spoken, leads with the headline.
- Turn it into a proactive check: "each month, if course completion or return rate drops, flag it and tell me why" — the jump from a tool you run to a teammate that comes to you.
