# GA — Social Media / Content

## Profile

- **Role:** Social Media / Content at NCA
- **Function:** Owns content across X, LinkedIn, TikTok, Instagram, and YouTube — from leveling and framing topics (Crypto Basics 101/102/201) to daily monitoring of platform conversation and competitor activity.
- **Documented pain (verbatim from intake):**
  1. Content planning — generating topic outlines and talking points tailored to learning level, plus per-platform framing and visual direction.
  2. Social listening & competitive tracking — daily monitoring across platforms, tracking competitor content, delivering a daily report with direct links to what's worth attention.
  3. Influencer & partner targeting — recommending high-impact, brand-safe partners aligned with NCA's mission.
- **Inferred pain:** The leveling/framing/visual-outline work is currently three separate mental steps repeated per topic, with no systematic link back to what's actually performed on each platform — so platform bets are made on instinct, not on the performance data that already exists. The listening side is worse: three feeds (mentions, competitor activity, trending topics) live in three places, so most days only one gets checked, and same-day-relevant conversations get missed until they're no longer same-day-relevant.
- **Engagement / AI maturity:** Not indicated in intake — treat as first-time or early with Claude Code unless the facilitator learns otherwise in the room.

## Session Build

Two exercises, both scoped to documented tasks 1 and 2 from intake. Task 3 (influencer/partner targeting) is not built — flag it as a natural third exercise if GA wants a stretch beyond these two (see Facilitator Notes).

### 01 — Content Plan Builder (core exercise)

- **Slug:** `01-content-plan-builder`
- **Complexity:** Medium
- **Estimated time:** 30-40 minutes for the base build
- **Deliverable:** A structured content plan that levels each backlog topic (101/102/201), frames it per platform with talking points, outlines the visual per platform, and recommends where to place production effort first based on recent performance data.
- **Maps to:** Task 1 (content planning)

**Stretches:**
1. Add a "counter-programming" column that flags which of our topics to accelerate if CFPA looks likely to publish something adjacent.
2. Turn the two-week publishing order into a day-by-day content calendar.
3. Write a script that regenerates the plan automatically the next time a fresh backlog CSV is dropped in.

### 02 — Daily Social Listening Digest

- **Slug:** `02-daily-social-listening-digest`
- **Complexity:** Easy-Medium
- **Estimated time:** 20-30 minutes for the base build
- **Deliverable:** A same-day digest that synthesizes social mentions, competitor (CFPA) activity, and trending topics into a ranked list of what's worth engaging with, why, and what to do about the ones that need caution.
- **Maps to:** Task 2 (social listening & competitive tracking)

**Stretches:**
1. Draft a suggested reply/comment in NCA's voice for the single highest-priority item.
2. Add a weekly rollup that aggregates a week of daily digests.
3. Write a script that regenerates the digest each morning from fresh feed files.

**Recommended order:** Run 01 first — it's the meatier build and gives the bigger "wow" moment (a messy backlog collapsing into a full plan). If time allows, 02 is a faster second build using the same voice and mission constraints, so it should feel familiar rather than like starting over.

## Facilitator Notes

- **Support level:** Light check-ins. Both exercises use small, clearly-labeled files and a straightforward ask — GA shouldn't need hands-on support once the first output renders, but confirm she knows where to paste the prompt and attach files if this is her first Claude Code session.
- **Approach:** Lead with the platform-bet synthesis in exercise 01 — the moment where performance data from a totally separate file changes which platform gets recommended for a topic is the unlock. Don't explain it up front; let her notice it in the output.
- **Data confidence:** Role and three task areas are directly from intake (high confidence). AI maturity/engagement level was not provided — ask at the start of the session rather than assuming either way.
- **Risks:**
  - She may want to jump straight to task 3 (influencer targeting) since it's listed first in her own head — it's not built here; if she asks, offer it as a natural next exercise rather than building it live unscoped.
  - Watch for the "is this leveling right?" instinct on exercise 01 — that's the validatable moment. She has the domain judgment to say whether 101 vs. 102 is correct; encourage her to push back on any assignment that feels off, same as the iteration hooks suggest.
  - On exercise 02, she may want to actually click the links out of habit — remind her they're placeholders (`example.com`), the exercise is about the synthesis pattern, not real posts.
- **If she finishes early:** Push her to Stretch 3 on exercise 01 (the automation script) — it's the most direct answer to "can this become a standing weekly habit," which is the real end state of task 1. If she's more energized by 02, its Stretch 1 (drafting a suggested reply in voice) is the faster, more visceral "it gets our tone" moment.
