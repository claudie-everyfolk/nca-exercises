# Meeting Action Router

Beyond finance and bills, I sit in on a lot of team meetings across NCA — research, comms, ops, whatever needs an HR/finance/ops read in the room. After each one, I'm supposed to make sure action items actually get to the right person and get logged so they don't disappear. The problem is Granola gives me flowing notes, not a task list — items get mentioned in the middle of a paragraph, sometimes with an owner and a deadline, sometimes without either. I also already have a tracker of open items from previous meetings, and it doesn't automatically pick up anything new. Every week something falls through: an item gets raised again in a new meeting because nobody logged it the first time, or an old item just sits there overdue and nobody notices because it isn't being talked about anymore.

Using the attached sample data files — `meeting_notes.md` (this week's three meetings), `team_roster.csv`, and `open_action_items_log.csv` — build me a post-meeting action router that includes:

1. **Extracted action items** — pull every action item out of the meeting notes, even the ones that aren't stated as a clean task. For each: who it's for (or "unassigned" if genuinely unclear from context), what needs to happen, the meeting it came from, and a deadline if one was implied.
2. **Routed by owner** — group all action items (new ones from this week plus still-open ones from the log) by person, cross-referenced against `team_roster.csv` so I know their role and who to loop in if they're overloaded.
3. **Flags** — call out anything unassigned, anything overdue, and anything that's been raised in more than one meeting (across this week's notes or against the existing log) without getting resolved.
4. **Reconciliation against the log** — tell me which of this week's items are genuinely new (not yet in `open_action_items_log.csv`), which are duplicates of something already logged, and which logged items look stale enough to close out or escalate.
5. **Draft follow-up message** — write the message I'd send after these meetings, organized by person, in plain, direct language ("Jordan — still need your review on the policy one-pager, this is the third time it's come up"). Ready to paste into Slack.
6. **Overload check** — flag anyone carrying 3 or more open items across sources so I know who's stretched thin.

## Why this matters

This connects three things that currently live in three separate places: what actually got said in a meeting, who's on the team and what they own, and what's already logged as open. Without the reconciliation step, I either double-log things or let stale items quietly age out — and the recurring items (raised twice, still nobody's job) are exactly the ones that turn into real problems if I don't catch the pattern.

## Iteration hooks

After I review the first output, I'll want to try:
- Push back on an ownership call: "Why did you assign this to Dana and not Jordan?" — make it justify the routing from the notes.
- Ask for a version of the follow-up message that's one message per person instead of one combined message.
- Ask it to re-flag urgency based on "how many times has this come up" instead of due date.

## Stretch goals

If I finish early, I want to try:
- Have it draft individual DMs instead of one grouped message, in a tone appropriate to how many times each item has been raised.
- Build a simple "who's overloaded this month" view if I fed it a full month of meeting notes instead of one week.
- Ask it to flag which recurring unresolved items should probably get escalated to Corinne directly instead of staying in the team's queue.
- Have it describe how this would work if it ran automatically every time I dropped a new Granola export into a folder after a meeting.
