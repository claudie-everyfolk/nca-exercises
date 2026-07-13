# Website Optimization Recommendations

I'm on the Marketing/Website team at NCA, and I own ongoing UX/UI recommendations for our site. This is a non-profit educational site — no ecommerce, no paid ads — so my "conversion funnel" is really about course completion, repeat visits, and getting people to engage with more than one learning product (Crypto Basics 101 → 102 → 201, State of Crypto 2026, Real Stories). Standard ecommerce CRO advice doesn't really apply here.

The problem is I've got three things scattered across different places: our agency partner's UX audit notes, our actual funnel numbers over time, and a log of everything we've already tried (so I don't accidentally re-test something that already failed, or forget to follow up on something that half-worked). I want these synthesized into one ranked set of recommendations I can actually act on — and I want the historical log updated so the next person doesn't have to start from scratch either.

Using the attached sample data files — `ux_audit_notes.md`, `funnel_conversion_history.csv`, and `changes_tests_log.csv` — build me:

1. **Ranked optimization recommendations (top 5-7)** — for each: the specific page or flow, the problem (grounded in the audit notes and the funnel data, not just opinion), the recommended test, the expected effect (which metric should move and roughly how much), and how I'd measure it (which existing metric/file to check next).
2. **Quick wins vs. bigger bets** — split the ranked list into things shippable in under a week vs. things that need real design/dev time.
3. **Conflict check against the historical log** — flag anywhere a recommendation from the audit notes overlaps with something in `changes_tests_log.csv` that was already tried, reverted, or is still "Testing" — so I don't waste a cycle re-running a losing idea, and call out anything worth revisiting given the newer funnel data.
4. **Log entries to append** — for each new recommendation, a row in the exact same format as `changes_tests_log.csv` (date = today, page_or_flow, change_tested, hypothesis, result = "N/A - planned only", status = "Planned"), ready to paste onto the end of the log.
5. **Education-funnel sanity check** — a one-line confirmation that every recommendation is framed around completion, repeat visits, or multi-course engagement, not ecommerce-style conversion language.

## Why this matters

Right now the audit notes, the funnel trend, and the test history live in three different places, and nothing forces them to talk to each other before I decide what to prioritize. I need recommendations that are actually grounded in what the data says is broken, not just whatever the audit happened to mention first — and I need the historical record to keep growing so we stop rediscovering the same findings every quarter.

## Iteration hooks

- If the ranking feels off, push back: "Why is this ranked above [X] when the funnel data shows [X] moved more this month?"
- Ask for a version re-ranked by effort-to-ship instead of expected impact.
- Ask it to narrow to just the 102 → 201 handoff and go deeper on that one flow.

## Stretch goals

- Ask it to draft the actual one-page test brief for Northbeam Studio for the top-ranked recommendation.
- Ask it to sketch a reusable prompt template for this whole exercise, so next quarter I just swap in the updated audit notes and log file and rerun it.
- Have it segment the recommendations by device type (mobile vs. desktop), based on what's plausible given the mobile nav test already in the log.
- Ask: "What would this look like as a quarterly optimization report I could hand to leadership?"
