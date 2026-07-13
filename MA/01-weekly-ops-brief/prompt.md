# Monday Ops Brief

I run HR, finance, and day-to-day operations for NCA. Every Monday I start the week the same way: I go through my inbox looking for anything I need to act on, I check what vendor bills are coming due, and I pull together where we stand against budget so I'm not caught flat-footed if someone (usually our ED) asks. Right now those three things live in three different places — my inbox, a bills tracker, and a budget spreadsheet — and stitching them into "what do I actually need to do this week" happens in my head, usually while I'm already behind.

The annoying part isn't any one of these tasks — it's that they're connected and nothing shows me the connections. An overdue vendor invoice, a budget category running hot, and an email asking me to explain that same category to the board are three signals about the same problem, sitting in three files I have to cross-reference myself.

Using the attached sample data files — `inbox_export.csv`, `upcoming_bills.csv`, and `budget_actuals.csv` — build me a Monday Ops Brief that includes:

1. **Top 3 before noon** — the three things across all sources I most need to handle before midday Monday, one line each, with why.
2. **Action-required queue** — every email that implies something I need to do, sorted by deadline. Columns: sender, category (HR / Finance / Ops), what they need from me, deadline, suggested next step. Leave out anything that's genuinely FYI-only (call those out separately, don't just drop them).
3. **Bills due this week** — vendor, amount, due date, approver, category, and a clear flag on anything already overdue.
4. **Budget flags by category** — which categories are over or under their prorated month-to-date budget, by how much, and what's actually driving the variance (tie it to a specific bill or email where you can, don't just repeat the number).
5. **Cross-signal callouts** — anywhere an email, a bill, and a budget flag all point at the same underlying issue. That's the thing I'd miss if I only looked at one file.
6. **Source trace** — a short footer confirming which file each claim in the brief came from, so I can spot-check fast.

## Why this matters

This replaces three separate Monday-morning habits — reading email top to bottom, checking the bills tracker, and eyeballing the budget sheet — with one view that tells me what's connected and what's actually urgent versus just due. The cross-signal callouts are the real unlock: if a vendor is overdue AND that category is over budget AND someone's asking me to explain the category, that's one problem wearing three disguises, not three separate to-dos.

## Iteration hooks

After I review the first output, I'll want to try:
- Ask it to justify the "Top 3" pick — why those three and not others further down the queue.
- Push back on a budget flag: "Why is Office & Admin only 'slightly over' when two invoices hit it the same week?"
- Ask for a version that fits in a Slack message instead of a full brief.

## Stretch goals

If I finish early, I want to try:
- Split the action queue into an HR-specific view and a Finance/Ops view, since I sometimes need to hand the HR half to someone else.
- Add a one-paragraph, board-ready financial narrative I could paste straight into Corinne's deck.
- Ask it to flag which vendors have a pattern of running close to (or past) their due date, based on what's in the data.
- Have it write out how this would run automatically every Monday morning if I dropped in fresh versions of these three files.
