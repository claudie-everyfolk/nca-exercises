# MA — Facilitator Guide

## Participant Profile

- **Function:** HR / Finance / Operations at NCA (National Cryptocurrency Association)
- **Known from intake (verbatim tasks to automate):**
  - Reviewing email for open tasks in their queue
  - Summarizing upcoming bills due each week
  - Producing regular financial summaries (budget to actuals)
  - Summarizing open action items from AI meeting notes (Granola)
  - Sending out action items for team members after team meetings
- **Training interest (verbatim):** "Using AI tools responsibly and how best to implement governance over automations (keeping skills up to date and accurate, sharing skills with team members, etc.)."
- **Inferred pain points:** MA is the connective tissue for a small nonprofit — HR, finance, and ops all route through one person. Their tasks aren't hard individually; the pain is that each one requires manually cross-referencing sources that live in different tools (inbox, a bills tracker, a budget sheet, Granola, an action-items log) with no single source of truth. They're also clearly thinking ahead about reliability — the training interest is about trusting automation over time, not just building it once.
- **Data confidence:** No engagement/attendance history or enrichment data was provided for this participant — only the function (HR/Finance/Ops) and the five stated tasks above, plus the shared NCA company-facts file. Everything here is calibrated off those two signals. Ask early in the session whether the actual task mix matches (e.g., how much of their week is HR vs. finance vs. pure ops) and adjust framing on the fly if not.

## Session Build

### 1. Weekly Ops Brief — `01-weekly-ops-brief/` (warm-up)
- **Complexity:** Easy–Medium
- **Estimated time:** 20–25 minutes
- **Deliverable:** A Monday Ops Brief that fuses an inbox export, an upcoming-bills table, and a budget-to-actuals table into one view: top-3-before-noon, a deadline-sorted action queue, bills due this week, budget over/under flags by category, and cross-signal callouts (e.g., an overdue vendor invoice + an over-budget category + a board request about that same category — one problem, three disguises).
- **Maps to:** email-triage, bills-due, and budget-to-actuals tasks from intake.
- **Stretches (don't build unless asked):**
  1. Split the action queue into an HR view and a Finance/Ops view.
  2. Generate a board-ready one-paragraph financial narrative from the budget flags.
  3. Have it describe how this would run automatically every Monday morning.

### 2. Meeting Action Router — `02-meeting-action-router/` (core exercise)
- **Complexity:** Medium
- **Estimated time:** 30–35 minutes
- **Deliverable:** Given three Granola-style meeting transcripts, a team roster, and an existing open-action-items log, extract action items (including ones only implied in prose), route them per person, flag unassigned/overdue/recurring items, reconcile against the existing log (new vs. duplicate vs. stale), and draft the post-meeting follow-up message.
- **Maps to:** the Granola-meeting-notes and team-action-item tasks from intake.
- **Stretches (don't build unless asked):**
  1. Individual per-person DMs instead of one grouped message.
  2. An "who's overloaded" view if fed a full month of notes.
  3. Escalation logic — which recurring unresolved items should go to the ED directly.

**Recommended order:** 01 then 02. The warm-up is a familiar shape (email + tables); the core exercise is the harder synthesis (unstructured meeting prose → structured, routed action items) and benefits from having just seen the pattern once.

## Facilitator Notes

- **Support level:** Light check-ins. The tasks are concrete and close to daily work, so once MA sees the first output, they should be able to self-direct. Check in around minute 5 (mechanics) and again after the first output renders.
- **Approach:** Lead with the cross-signal callout in exercise 01 — the moment where an overdue invoice, a budget flag, and a board request turn out to be the same underlying issue is the "wow." For exercise 02, the unlock is the recurring/aging items (the retreat headcount and the policy one-pager both get raised twice across meetings without anyone owning them) — that's the pattern a manual read would likely miss.
- **Data confidence:** Fully synthetic; NCA context (State of Crypto report, Northbeam Studio, CFPA, Granola) pulled from the shared company-facts file for consistency with other participants' exercises. Financials are modest and illustrative — a small nonprofit's operating costs, not NCA's real numbers.
- **Risks:**
  - MA may want to validate every number against the CSVs before trusting the brief — encourage them to paste first, skim the output, then spot-check 2–3 claims using the source-trace footer (exercise 01) or the reconciliation section (exercise 02).
  - In exercise 02, they may expect the model to assign an owner to every item — the exercise is designed so 1–2 items are genuinely ambiguous (press embargo list, CFPA response). That's intentional: the value is in catching the ambiguity, not forcing a guess.
  - Given the governance interest, MA may want to interrogate the outputs harder than a typical first-timer ("how do I know this doesn't drift next month?") — treat that as the training hook, not a distraction.
- **If they finish early:** Point them to the automation stretch on exercise 01 first (matches their explicit interest in reliable, recurring automation) before the exercise 02 stretches.
- **Governance / keeping this reliable over time:** MA's stated training interest is explicitly about responsible use and governance of automations — not just "can AI do this task" but "can we trust it every week, and can more than one person maintain it." Worth a direct callout during facilitation: encourage them to (1) treat the prompt as a living document they revise as NCA's categories/vendors/team change, not a one-time build; (2) always spot-check against the source-trace/reconciliation sections before acting on financial or people-facing output; (3) think about how a second team member (e.g., whoever backs them up on finance) would pick this up if MA is out — a prompt that only makes sense to its author isn't governed, it's a personal hack. This is a good bridge into any org-level conversation about shared skill libraries or review cadences.
