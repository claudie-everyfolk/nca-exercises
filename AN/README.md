# AN — Facilitator Guide

## Participant Profile

- **Role:** Marketing / Campaign Strategy at NCA (National Cryptocurrency Association)
- **Self-selected tasks to automate (verbatim from intake):**
  1. Campaign performance rollup across ad platforms, email/social, and sponsorship placements
  2. Data-sheet creator — stats/findings into a formatted one-pager in NCA's standard layout
  3. Survey insight mining — raw survey/crosstab data into key findings and chart-worthy stats
  4. Media monitoring digest — crypto policy news, competitor campaigns, NCA mentions
  5. Partner suitability screening — score prospective partners against NCA fit criteria
- **Training interest (verbatim):** "Explore capability limits — what can and can't be achieved; also using this for web development without specialist tech knowledge (later)."
- **Inferred pain points:** AN owns the weekly rollup of campaign results scattered across ad-platform exports, an ESP/social metrics sheet, and a manually-kept sponsorship log - and separately owns screening inbound partner/sponsor pitches with no consistent, defensible method. Both are recurring, not one-off, and both currently live partly "in AN's head."
- **Data confidence:** Everything above is directly from the intake list - solid signal on domain and motivation. **No engagement/attendance data was provided** (events attended, prior AI tool exposure, etc.) - treat AN as a first-time Claude Code builder unless told otherwise in the room.

## Session Builds

### Build 1 (primary): Weekly Campaign Performance Rollup
- **Slug:** `01-campaign-rollup`
- **Complexity:** Medium
- **Estimated time:** 30-40 minutes for the base build
- **Maps to:** Task 1 (campaign performance rollup) - the most recurring, highest-frequency pain on the list
- **Deliverable:** Synthesizes a paid ad-platform export, an email+social metrics table, and a sponsorship-placements log against a Q3 targets/benchmarks doc into one channel-by-channel view: what's over/under-performing and where to reallocate next week.
- **Stretches (don't build unless asked):**
  1. Regenerate the rollup automatically each week from four refreshed files.
  2. Turn the KPI table into a simple shareable web page (ties directly to AN's stated interest in web dev without a coding background).
  3. Add a competitive share-of-voice angle vs. CFPA's parallel campaign push.

### Build 2: Partner Fit Screener
- **Slug:** `02-partner-fit-screener`
- **Complexity:** Medium
- **Estimated time:** 30-40 minutes for the base build
- **Maps to:** Task 5 (partner suitability screening)
- **Deliverable:** Quantitatively scores and ranks 8 prospective partners against a written NCA fit rubric (audience overlap, brand safety, budget tier, program alignment), using an audience-overlap data table - produces a ranked shortlist with per-partner rationale and red flags surfaced first. **This is a scoring/ranking exercise, not a pitch-writing one** - keep it distinct from any "how do I pitch a partner" exercise elsewhere in the room.
- **Stretches (don't build unless asked):**
  1. Turn the rubric into a reusable checklist for the next inbound partner request.
  2. Sketch the ranked shortlist as a sortable web page (second nod to the web-dev interest).
  3. Add a 5th rubric criterion and re-run the ranking to see how sensitive the order is.

### Not built this session (available as talking points / future exercises)
These map to AN's remaining stated tasks and are natural next builds if there's time or a follow-up session:
- **Data-sheet creator** (Task 2) — feed stats into a formatted NCA one-pager.
- **Survey insight mining** (Task 3) — raw survey/crosstab data into chart-worthy findings.
- **Media monitoring digest** (Task 4) — daily/weekly crypto-policy + competitor news into one flagged brief.

## Facilitator Notes

- **Support level:** Light check-ins. Domain and motivation signal is strong (explicit task list), but there's zero engagement history, so budget a few extra minutes for first-time Claude Code mechanics (pasting a prompt, attaching files).
- **Approach:** Lead with Build 1 - it's the most concrete, most frequent pain on their list, and the reallocation call is the moment the synthesis pays off. Let the first rollup render before explaining anything; the "three exports become one call" moment sells itself.
- **Data confidence:** Task list and training interest are directly from intake - trustworthy. Job title/company are given (Marketing/Campaign Strategy, NCA); everything else (specific tools, team size, seniority) is inferred and not load-bearing for the exercises as built.
- **Capability-limits interest:** AN explicitly wants to probe what Claude Code can and can't do. Lean into this - when they push back on a score or ranking (see Iteration Hooks in each prompt), that pushback *is* the capability-limits exploration. Don't rush past it toward the stretch goals; let them stress-test the reasoning first.
- **Web-dev interest (noted as "later"):** Both prompts include a stretch goal nudging toward "sketch this as a simple web page." Don't lead with it - it's explicitly flagged as a later interest, not a day-one ask. Offer it only if they finish early or ask directly.
- **Risks:**
  - AN may want to validate every number in `campaign_targets_and_benchmarks.md` against real-world knowledge of ad benchmarks - remind them everything here is synthetic and illustrative, calibrated for the exercise pattern, not real NCA performance.
  - On Build 2, AN may initially read it as a pitch-writing task given their Comms-adjacent role - the prompt explicitly clarifies it's scoring/ranking, not messaging, but reinforce this if they start asking for outreach copy.
  - CoinRipple App and QuickToken Rewards are intentionally designed as red-flag/borderline brand-safety cases in Build 2 - if the model's output misses or downplays either flag, that's a good moment to point out the rubric's explicit hard-override rule and have them push back on it.
- **What "good" looks like:**
  - Build 1: the rollup should surface a genuine cross-channel connection AN wouldn't get from any single file (e.g., TikTok's organic Real Stories post massively outperforming its own paid boost - a real reallocation signal in the data).
  - Build 2: CoinRipple App should get flagged RED for brand safety despite the largest budget tier on the list; PixelForge Games' founder tweet should register as a borderline flag worth a rationale, not a pass.
- **If they finish early:** Point to Build 1's stretch #2 or Build 2's stretch #2 (the web-page sketches) - directly matches their stated "web dev without specialist knowledge" interest and gives a concrete, visible capability-limits test.
