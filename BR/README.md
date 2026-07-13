# BR — Facilitator Guide

## Participant Profile

- **Role:** PR / Events at NCA (National Cryptocurrency Association)
- **Stated tasks to automate** (from intake, verbatim):
  1. Drafting event submissions
  2. Synthesizing top crypto news weekly & monthly
  3. Reviewing media trends and sharing recommendations for data/stories/content NCA should provide to fill a gap
  4. Reviewing event attendees to identify how they align to target audience(s)
  5. Supporting research pipeline — producing briefs for agency partners in NCA's regular template
- **Training interest:** "How to create an NCA messaging agent within Claude"
- **Inferred pain points:** BR sits at the intersection of Events and Comms — attendee vetting, weekly news synthesis, and trend-to-content translation all currently happen in BR's head, cross-referenced against memory of past events and existing content rather than the actual underlying data. That's fine at low volume, but it's exactly the kind of judgment call that degrades under time pressure (a rushed invite decision is how the Denver event problem happened) and doesn't scale as event count or news volume grows.
- **Engagement level:** No attendance/engagement metrics were provided in intake — only the task list and training interest. Treat this as an unknown; the task list itself is specific enough to calibrate exercise domain and complexity, but ask about BR's day-to-day AI tool usage before the session starts to confirm the complexity read below is right.

## Session Build

Two exercises, both mapped directly to stated tasks. Recommended order: **01 → 02** (warm-up, then core).

### 01 — Event Audience Fit
- **Slug:** `01-event-audience-fit`
- **Maps to:** Task 4 (reviewing event attendees against target audiences)
- **Complexity:** Easy-Medium (warm-up)
- **Estimated time:** 20-25 minutes
- **Deliverable:** A ranked view of prospective event attendees scored against NCA's four target-audience profiles, with mismatches flagged (including a direct callback to a past event that went wrong when a mismatch wasn't caught) and a same-day action list.
- **Stretches:**
  1. Draft the actual outreach follow-up notes for the top 3 action-list people, in segment-appropriate tone.
  2. Generalize it into a reusable roster tool — swap in a new attendee list, same profiles/outcomes files, for any future event.
  3. Extend into a standing check for future inbound speaker pitches against the "Denver failure mode" pattern — an early piece of the messaging-agent idea BR wants to explore.

### 02 — Weekly Crypto Brief
- **Slug:** `02-weekly-crypto-brief`
- **Maps to:** Tasks 2 and 3 (weekly/monthly news synthesis; media trend review with content-gap recommendations)
- **Complexity:** Medium (core exercise)
- **Estimated time:** 30-40 minutes
- **Deliverable:** A weekly brief that fuses a week of crypto news, a media-trends tracker, and NCA's content inventory into curated top stories, a trend read (including competitor coverage), and specific, urgency-ranked content recommendations to close real gaps.
- **Stretches:**
  1. Roll it up into a monthly-cadence version and identify what changes about the analysis with four weeks of input instead of one.
  2. Reformat the top recommendation into a one-page creative brief for Northbeam Studio (NCA's agency partner) — a direct bridge to Task 5 (agency partner briefs), which isn't built as its own exercise this round but is a natural next one if BR wants a third.
  3. Ask whether this can run automatically every Monday morning against fresh files.

## Facilitator Notes

- **Support level:** Light check-ins. BR's task list is specific and self-directed in tone — likely comfortable working through the prompts solo once the first paste-and-run mechanic clicks.
- **Approach:** Start with 01 — it's the faster path to a "wow" moment (the Denver-callback flag landing correctly is the unlock) and warms BR up on paste-and-run before the denser three-file synthesis in 02. Don't over-explain the mechanics; let the first output do the selling.
- **Data confidence:** Fully synthetic, calibrated to NCA's actual mission framing (education/adoption/policy, non-hype, non-price-talk) using the shared company-facts file. No real engagement/attendance metrics were available for BR — flagged above, not fabricated.
- **Risks:**
  - BR may want to read every source file before running the prompt — encourage pasting first, then spot-checking the output against source rows.
  - In 02, BR may ask "why isn't the highest-volume story ranked first?" (the off-mission price-speculation headline has the most raw volume in the trends tracker). Good instinct to probe — the validatable answer is that NCA's mission explicitly excludes price-talk framing, and the brief should say so rather than silently dropping it.
  - Tasks 1 and 5 (event submission drafting, agency partner briefs) weren't built this round — if BR expects all five tasks covered, clarify that 2 exercises were built by design and the other three are candidates for a follow-up session.
- **If they finish early:** Push to 02's Stretch 2 (Northbeam Studio brief format) — it directly connects to Task 5, which wasn't built as a standalone exercise, so it's a natural bridge if BR wants to keep going.
- **What "good" looks like:** In 01, the output should catch the Denver-pattern risk on its own without being told to look for it. In 02, the output should recommend scam-prevention content ahead of stablecoins on urgency — not just because it's rising fastest, but because CFPA hasn't published on it yet, while they already have on stablecoins. If either output misses that reasoning, that's the moment to ask BR to push back and ask it to justify the ranking.
