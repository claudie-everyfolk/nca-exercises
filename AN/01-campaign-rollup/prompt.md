# Weekly Campaign Performance Rollup

I'm on Marketing / Campaign Strategy at NCA. Every week I need to build our internal view of how campaigns performed across paid ads, email/social, and sponsorship placements. Right now that means pulling an ad-platform export, a separate email/social metrics sheet, and a manually-kept sponsorship log, then eyeballing all three against our quarterly targets doc to figure out what's actually working. It takes most of a morning and I still second-guess the reallocation call at the end.

I've pulled a real week of inputs: the paid ad platform export, the email + social metrics table, the sponsorship placements log, and our Q3 targets/benchmarks doc. I want you to read all four and build me one rollup I can act on - not just a summary of what happened, but a clear read on what's over- and under-performing and where I should move budget or attention next week.

Using the attached sample data files — `ad_platform_results.csv`, `email_social_metrics.csv`, `sponsorship_placements.csv`, and `campaign_targets_and_benchmarks.md` — build me a Weekly Campaign Performance Rollup that includes:

1. **Channel KPI summary table** — one row per channel (paid, email, organic social, sponsorship) with spend/cost, impressions or reach, the key metric for that channel, and a status (Over target / On track / Under target) versus the benchmarks doc.
2. **Over/under-performing call-outs** — which specific campaigns or placements beat their target and which missed, by how much, with the likely reason pulled from the data (not a guess - point to the row).
3. **Reallocation recommendation** — where I should shift budget or effort next week and why, referencing specific campaigns/placements by name.
4. **Cross-channel connections** — anywhere a sponsorship placement, an organic post, and a paid boost are clearly part of the same push (e.g. the same Real Stories feature), connect them and note whether the paid spend is actually adding anything the organic version isn't already getting for free.
5. **Top 3 things to flag to my manager this week** — the highest-signal items only, in plain language.
6. **Source trace** — a short list at the bottom confirming which file backs each major number, so I can spot-check.

## Why this matters

This replaces three separate exports and a mental model I rebuild every Monday. The reallocation call is the part I actually need help with - anyone can read a spend number, but connecting it to the benchmark, the campaign it's tied to, and what else is happening on that same content across channels is the part that currently takes me an hour of cross-referencing by hand.

## Iteration hooks

- If the reallocation call feels off, push back: "why are we pulling budget from X when its CPA is only slightly over target?" - make it justify the call against the benchmarks doc.
- Ask for a version ranked by cost-efficiency (CPA/CPC) instead of raw spend or reach, and compare the two views.
- Ask it to reformat the rollup as something I could paste directly into a Slack update to my manager versus a longer doc version.

## Stretch goals (if I finish early)

- Have it write a short script or repeatable process for regenerating this rollup next week if I hand it four new versions of these same files.
- Ask it to turn the channel KPI table into a simple, shareable web page (I don't have a dev background - I want to see how far "build me a webpage for this" gets without me writing any code).
- Add a competitive-context line comparing our pace this week to CFPA's parallel campaign push mentioned in the benchmarks doc, and flag if our organic/paid mix should shift in response.
