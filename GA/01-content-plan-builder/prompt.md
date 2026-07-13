# Content Plan Builder

I run social media and content for NCA. Every week I take a backlog of story ideas and topics — pulled from Real Stories intakes, our support inbox, trend research, and our own reports — and I have to turn it into an actual content plan: what learning level does this topic belong at (our Crypto Basics hub is leveled 101/102/201), how do I need to frame it differently across X, LinkedIn, TikTok, Instagram, and YouTube, and what should the visual actually look like on each one.

Right now I do this by re-reading our style guide, guessing at the right level for each topic, and free-handing the visual notes from scratch every time. It's slow, it's inconsistent between weeks, and I know we have performance data sitting in a spreadsheet that I never actually cross-reference when I'm deciding where to put my energy.

Using the attached sample data files — `content_topic_backlog.csv`, `learning_level_framework.md`, `platform_style_guide.md`, and `recent_performance_snapshot.csv` — build me a content plan that includes:

1. **Leveled topic list** — for every topic in the backlog, assign it 101/102/201 against the framework, with a one-line reason.
2. **Per-platform framing** — for each topic, a framing block for all five platforms (X, LinkedIn, TikTok, Instagram, YouTube): the angle to lead with and 2-3 talking points, written to match that platform's style guide entry.
3. **Visual outline** — for each topic and platform, what the visual should actually be (format, length, on-screen treatment) — not just "a graphic," but specific enough that I could brief a designer or shoot it myself.
4. **Performance-informed platform bets** — using `recent_performance_snapshot.csv`, flag which platform is the highest-leverage bet for each topic, citing the past post and metric that supports the call.
5. **Two-week publishing order** — sequence the "Ready to write" and "Drafting" topics into a recommended order for the next two weeks, with a one-line reason for the sequence.
6. **Flags** — anything in the backlog that needs a second look: a topic mismatched to its stated level, anything that isn't ready (needs comms review, idea-only), or anything that risks tipping into price/investment framing.

## Why this matters

This isn't a content calendar template — it's connecting three things I currently juggle separately: what stage each topic is really at, what's actually worked on each platform recently, and our non-negotiable tone rules. I want the plan to tell me not just what to post, but where to put my limited production time first.

## Iteration hooks

After I review the first pass, I'll want to try:
- Re-running the platform bets ranked by "fastest to produce" instead of "highest-leverage" — some weeks I need quick wins, not the best bet.
- Asking it to justify any 201-level assignment that seems more suited for 102, and vice versa.
- Regenerating just the visual outlines for one platform at a time, in more production-ready detail.

## Stretch goals

If I finish early, I want to try:
- Adding a "counter-programming" column: if CFPA (our peer advocacy org) is likely to publish something adjacent to one of our topics, which of our topics should we accelerate.
- Turning the two-week publishing order into an actual content calendar (day-by-day, one topic-platform pairing per day).
- Having it write a short script I can hand off that regenerates this whole plan the next time I drop in a fresh `content_topic_backlog.csv` — so this becomes a standing weekly job instead of a one-off.
