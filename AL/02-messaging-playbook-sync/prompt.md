# Messaging Playbook Sync

I'm on the Communications/Policy team at NCA (National Cryptocurrency Association). I own the master messaging playbook — the FAQ answers, interview talking points, panel lines, and media pitch angles everyone on the team pulls from. The problem is it only gets updated when I remember to do it by hand, so it drifts out of sync with what's actually happening: what journalists push back on, what gets misquoted, and what's landing or dying on social. I want to stop maintaining this from memory and instead sync it against real feedback.

Using the attached sample data files — `messaging_playbook_current.md`, `media_feedback_log.csv`, and `social_engagement_log.csv` — build me an updated, aligned messaging playbook that includes:

1. **Per-message status** — for every message ID in the current playbook, a Keep / Revise / Retire flag with a one-line reason, based on how it's actually performed in media and social, not just how it reads on paper.
2. **Audience-split flags** — any message that needs a different version for policy/media audiences versus social audiences, because it's landing differently with each (name the specific tension).
3. **Stale-content flags** — any message citing outdated data or research, or any message that hasn't been used anywhere in either log in the last 90 days.
4. **Media pitch angle refresh** — 3 updated pitch angles based on what's actually getting picked up well right now, not what's in the current doc.
5. **Tension/gap report** — any message where media reaction and social reaction point in different directions, or where how it's used in the field has drifted from the written playbook text.
6. **Change log** — a short list of the exact edits to make to the playbook, each with a one-line justification and which file backs it, so I can trace every change back to a source before I touch the real document.

## Why this matters

This connects three things that currently live in three different places: the static playbook doc, how journalists actually react when we use these lines, and how our own audience responds on social. The playbook as written doesn't know any of that — it's frozen at whenever I last edited it. I need the sync to catch the gap between what we say and what's actually working, especially anywhere a line that plays well on social is quietly causing friction with media, or vice versa.

## Iteration hooks

After I review the first draft, I'll want to try:
- Asking it to weight media reaction more heavily than social engagement, since policy risk from a misquote matters more to me than a viral post
- Pushing back on one specific status flag with my own read of a message and having it justify or revise the call
- Asking for the output as a redlined version of the original playbook doc instead of a separate report

## Stretch goals

If I finish early, I want to try:
- Having it draft the actual revised text for the two lowest-performing messages, not just flag them
- Asking for a "safe to use with zero prep" cheat-sheet — the messages a spokesperson who isn't me could use in an interview with no risk
- Having it flag any current playbook language that blurs into price or investment talk rather than education — the kind of thing that shouldn't be in here regardless of how it performs
- Asking it to write a short script that reruns this comparison every month against fresh media and social exports and flags drift automatically
