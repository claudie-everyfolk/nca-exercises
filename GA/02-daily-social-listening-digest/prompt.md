# Daily Social Listening Digest

I run social media and content for NCA. Every morning, before I do anything else, I'm supposed to check three separate things: what people are actually saying about crypto across platforms, what CFPA (the advocacy org we track most closely) has been posting, and what's trending in crypto-adjacent conversation generally. In practice I usually only get through one of the three before the rest of my day takes over, and I know I'm missing things worth a same-day response.

Using the attached sample data files — `social_mentions_feed.csv`, `competitor_content_tracker.csv`, and `trending_topics.md` — build me a daily digest that includes:

1. **Top items worth engaging with** — pull the mentions and trending items that actually matter today, each with its direct link, source platform, and a one-line summary of what's being said.
2. **Why it matters / suggested angle** — one line per item: why NCA should care, and what our angle should be if we respond or create content around it.
3. **Competitor snapshot** — what CFPA posted or did recently, how it performed, and where our presence is exposed or underweighted by comparison.
4. **Trending-topic tie-ins** — cross-reference the trending topics list against what we already have in flight (I'll tell you the relevant backlog topic IDs are T03, T06, T07, and T08) and flag which trends we're already positioned for versus which need something new.
5. **Risk flags** — anything where engaging directly could look like we're piling on a scandal, endorsing hype, or wandering into price/investment territory. Flag it as "monitor only, don't engage" with a reason.
6. **Today's priority ranking** — of everything surfaced, rank the top 3 that need action today versus everything else that's monitor-only.

## Why this matters

This connects three feeds I currently check in three different places into one same-day view. The point isn't a roundup of what happened — it's telling me, before 9am, exactly which conversations are worth my time today and which ones I should watch but leave alone.

## Iteration hooks

After I review the first pass, I'll want to try:
- Asking it to re-rank by "risk of us looking silent" instead of "opportunity" — some days the priority is defense, not offense.
- Pushing back on any risk flag that seems too cautious: "why shouldn't we engage with this one?"
- Asking for a shorter, links-only version I could paste straight into Slack for the team.

## Stretch goals

If I finish early, I want to try:
- Having it draft a suggested reply or comment for the single highest-priority item, in our voice (warm, plain-spoken, non-hype).
- Adding a weekly rollup version that aggregates a week's worth of daily digests into one "what mattered this week" view.
- Having it write a script that regenerates this digest automatically every morning once I drop in the day's fresh feed files.
