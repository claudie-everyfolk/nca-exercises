# GROUP — Where Are We Losing People?

The shared exercise everyone builds together. One dataset, one question: **where is NCA losing people, and where should we double down?**

## How to run it

1. Open Claude Code in this `GROUP/` folder.
2. Paste `prompt.md` as your first message. The four data files are referenced by name — no editing needed.
3. Review the first output, then use the iteration hooks at the bottom of the prompt.

## The files

| File | What it is |
|------|-----------|
| `nca_monthly_engagement.xlsx` | Monthly engagement funnel by content area (Jan–Sep 2026) |
| `crypto_news_events.csv` | External crypto news events, coverage intensity, search interest |
| `social_posts.csv` | NCA's own social posts — reach, engagement, sentiment |
| `nca_brand_kit.md` | Colors and fonts for styling the dashboard |

## The same task across all four levels

This is the demo that scales through the workshop's four levels — same data, escalating capability:

1. **Claude.ai (chat)** — upload the spreadsheet, ask "where are we losing people?" and get a solid read in the chat.
2. **Claude in Excel** — ask inside the sheet; watch it reason against the cells and catch errors live.
3. **Claude Code / cowork (this folder)** — hand it all four files and it builds the branded `engagement-dashboard.html`, connecting the spreadsheet to the news and social data.
4. **Proactive agent** — stand it up as a teammate that Slacks you when completion or return rate slips, and can watch it every month.

## What's in the data (facilitator note)

Three connected insights are discoverable, not obvious:

- **The May spike is the wrong audience.** A Bitcoin price-crash news cycle triples 101 traffic and doubles Policy, but signup conversion and completion crater — panicked price-checkers, not learners. The news and social files confirm it.
- **The 201 course is quietly bleeding out.** Completion slides from ~24% to ~5% across the year, accelerating after the April report funneled beginners into advanced content.
- **Real Stories is the under-invested winner.** Fastest-growing, highest conversion and return rate — the real engagement engine, getting the least attention.

All data is synthetic and illustrative. The brand kit is a placeholder palette — swap NCA's real one if available.
