# Weekly Website Performance Brief

I'm on the Marketing/Website team at NCA (National Cryptocurrency Association). Every week I'm supposed to know how the site is doing — but that means logging into Google Analytics for traffic, into Mux for video engagement on our course content, and into a separate funnel export for how people are actually moving through Crypto Basics 101 → 102 → 201. By the time I've cross-checked all three, half the week is gone and I've usually missed the moment where I should have reacted.

I've pulled a typical two-week snapshot (last week vs. this week) from each source. I want one brief that tells me what actually changed and what to do about it — not three dashboards I have to mentally merge myself.

Using the attached sample data files — `web_traffic_weekly.csv`, `mux_video_engagement.csv`, and `funnel_conversion.csv` — build me a one-page Weekly Website Performance Brief that includes:

1. **Week-over-week traffic movers** — the pages and sources that moved the most (up or down, in absolute sessions and percent), pulled from `web_traffic_weekly.csv`.
2. **Video engagement scorecard** — for each video in `mux_video_engagement.csv`, how completion rate and plays changed week over week, tied back to the page it lives on.
3. **Funnel health check** — which stage in `funnel_conversion.csv` improved or worsened the most WoW, with the actual numbers, not just "conversion went up."
4. **Cross-source callouts** — this is the important part. Where do traffic, video, and funnel signals point at the same story? (For example: a page's sessions spiked — does the video on that page show more completions, and did that translate into more people entering the funnel below it?)
5. **What to respond to this week** — 3-5 concrete action items, each tagged with which file(s) it's grounded in, split into "double down on this" vs. "investigate this drop."
6. **Source trace** — a short line at the bottom confirming which file each major claim traces back to, so I can spot-check before I forward this anywhere.

## Why this matters

This isn't a traffic summary — I need you to connect the dots between what people saw (traffic), what they watched (video), and what they actually did (funnel). A page spike that doesn't move the funnel is just noise; a funnel stage that jumped without a traffic explanation is worth digging into. Right now I do that stitching in my head, badly, usually on a Friday. I want this to be the thing I run every Monday before I decide what to escalate and what to leave alone.

## Iteration hooks

- If a callout feels like a stretch, push back: "What's the actual evidence connecting these two signals?" and make it point to specific rows.
- Ask for a version that's short enough to paste directly into an email to my team.
- Ask it to redo the ranking by "biggest surprise vs. what I'd have expected" instead of raw magnitude.

## Stretch goals

- Ask it to sketch a prompt template I could reuse every week just by swapping in new export files — this is the "train it once" workflow I actually want.
- Have it flag which of this week's moves are worth mentioning in NCA's next quarterly email, and to whom (this connects to the audience-segmentation email work on my plate).
- Ask: "If I ran this every Monday morning automatically, what would you need from me to make that work?" — good prep for the automation conversation later.
- Add a device-type cut (mobile vs. desktop) if you had to guess where the story might differ.
