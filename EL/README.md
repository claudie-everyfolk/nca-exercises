# EL — Facilitator Guide

## Participant Profile

- **Function:** Marketing / Website at NCA (National Cryptocurrency Association)
- **Source:** Role/function description + a short list of self-stated tasks to automate (no participant CSV/enrichment data — no job title beyond "Marketing/Website," no company tenure, no event-attendance history). Generated per the hyper-personalization spec's Option B (role description), calibrated against the specific tasks provided.
- **Stated tasks (verbatim, ranked as given):**
  1. Website performance tracking — connect GA + Mux + other sources into weekly/monthly reports on behavior/performance changes; ideal state auto-emails weekly to catch drops or double down on wins.
  2. Website optimization recommendations — ongoing UX/UI analysis for a non-profit educational site (no ecommerce, no paid ads), producing clear test/optimization recs that push the learning funnel (repeat visits, multi-product engagement, course completion), with a historical record of changes/tests.
  3. Email trigger/automation — quarterly emails, audience segmentation (explicitly lower priority; not built as a standalone exercise here).
- **Training interest (verbatim):** "Just the tips and tricks for prompting to get what you need; how to 'train' etc." — reads as someone new to agentic tools who wants practical, reusable prompting technique more than a single one-off output.
- **Inferred pain:** Traffic, video, and funnel data live in separate tools (GA, Mux, a funnel export) and get reconciled by hand, reactively, after something's already slipped. On the optimization side, UX findings, funnel trends, and past test results aren't in one place, so it's easy to re-test something that already failed or lose track of what's still "in flight."
- **Engagement level:** No event-attendance or activity data provided — flagged heavily per spec. Treat as first-time-with-Claude-Code unless the facilitator learns otherwise in the room.

## Session Builds

Both exercises map directly to EL's top two stated tasks and are built at the same complexity (per the brief — not a warm-up/stretch pairing). Recommend running **01 first** (closer to a single clean synthesis, slightly more visceral "wow" from the traffic spike), then **02** (adds a conflict-check step against a historical log, which is a bit more reasoning-heavy).

### 01 — Weekly Website Brief
- **Slug:** `01-weekly-website-brief`
- **Complexity:** Medium
- **Estimated time:** 30–40 minutes for the base build
- **Maps to:** Task 1 (website performance tracking)
- **Deliverable:** A one-page weekly brief that fuses a GA-style traffic export, a Mux-style video engagement export, and a funnel export into WoW movers, cross-source callouts, and a ranked "what to respond to" list.
- **Stretch ideas:**
  1. Reusable prompt template — swap in next week's three files and rerun without rewriting the prompt (directly serves her "how to train it" interest).
  2. Flag which WoW moves are worth surfacing in the next quarterly email / to which audience segment (bridges to her lower-priority Task 3).
  3. Add a device-type (mobile vs. desktop) cut.

### 02 — Website Optimization Recommendations
- **Slug:** `02-website-optimization-recs`
- **Complexity:** Medium
- **Estimated time:** 30–40 minutes for the base build
- **Maps to:** Task 2 (website optimization recommendations)
- **Deliverable:** A ranked, effort-tagged list of optimization recommendations synthesized from an agency UX audit doc, a funnel-trend CSV, and a historical changes/tests log — with new entries formatted to append to that same log.
- **Stretch ideas:**
  1. Draft the actual one-page test brief for the agency partner (Northbeam Studio) on the top recommendation.
  2. Sketch a reusable prompt template for a quarterly rerun.
  3. Turn the output into a leadership-ready quarterly optimization report.

## Facilitator Notes

- **Support level:** Needs hands-on support, at least for the first few minutes. No signal she's used Claude Code before, and her stated training interest ("tips and tricks for prompting... how to train it") confirms she wants technique, not just output — treat the paste-and-run mechanics as part of the lesson, not just a means to the deliverable.
- **Approach:** Let the first brief render before explaining anything. The moment three flat exports collapse into one ranked view with a real signal (the Maria story page traffic/video/social spike, or the 102→201 funnel jump) is the unlock — point at it explicitly once it appears, since she'll want to understand *why* that's more useful than what she does today. Since she explicitly asked about prompting technique, use the iteration hooks in each prompt.md as your live teaching moment: have her try one, and narrate what changed in the prompt that changed the output.
- **Data confidence:** Fully synthetic, built from the shared NCA company-facts file (Crypto Basics 101/102/201, State of Crypto 2026, Real Stories, ~180K monthly visitors). No real GA/Mux/NCA data used or needed. Nothing about EL's actual title, tenure, or engagement history is known — everything in "Participant Profile" beyond the three stated tasks and the training-interest quote is inferred from the Marketing/Website function.
- **Risks:**
  - She may try to manually reconcile the CSVs before running the prompt (common for detail-oriented marketing/analytics people) — encourage pasting first, spot-checking after, using the source-trace/log-append sections as the verification path.
  - Because her ask was explicitly about prompting technique, she may want to stop and ask "why did you phrase it that way?" mid-exercise — that's a good sign, not a derail. Budget time for it.
  - Exercise 02's "conflict check against the historical log" step is the most reasoning-heavy ask in either exercise — if she stalls there, suggest she ask Claude to just list what's in the log first, then layer the conflict check on top.
- **If she finishes early:** Point her to Stretch 1 on whichever exercise she finished (the reusable-prompt-template stretch) — it's the most direct answer to her stated training interest, and sets up exercise 3 (email automation, not built here) as a natural "what's next" conversation if time allows.
