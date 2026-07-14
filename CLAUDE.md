# Workshop Exercises — AI for NCA

Public tutorial: hands-on Claude Code exercises for an in-person AI training day. Each participant has a folder (by initials) with **two** self-contained exercises. Each exercise takes 20–45 minutes and turns scattered, synthetic source data into one actionable view.

## How to use this

1. Pick your folder by your initials (e.g., `AN/`, `EL/`).
2. Open an exercise folder inside it (e.g., `AN/01-campaign-rollup/`). Start with `01`, then `02`.
3. Read `prompt.md` and the sample data files. Open Claude Code in that folder.
4. Paste `prompt.md` into Claude Code as your first message — the sample data files are referenced by name in the prompt, no editing needed.
5. Review the first output. Each prompt has iteration hooks and stretch goals at the bottom for round 2.

## Folder structure

```
{INITIALS}/
├── README.md               # Profile, complexity, facilitator notes (both exercises)
├── email.md                # The outreach email (preview of the exercise)
├── 01-{exercise-slug}/
│   ├── prompt.md           # Paste this into Claude Code
│   └── [sample data]       # CSV / JSON / Markdown files referenced by the prompt
└── 02-{exercise-slug}/
    ├── prompt.md
    └── [sample data]
```

## Exercises in this repo

| Initials | Function | Exercise 1 | Exercise 2 |
|----------|----------|-----------|-----------|
| BR | PR / Events | Event audience-fit screener | Weekly crypto brief |
| EL | Marketing / Website | Weekly website performance brief | Website optimization recommendations |
| AL | Communications / Policy | Partner pitch-prep brief | Messaging playbook sync |
| GA | Social Media / Content | Content plan builder | Daily social listening digest |
| MA | HR / Finance / Operations | Weekly ops brief | Meeting action-item router |
| AN | Marketing / Campaign Strategy | Weekly campaign performance rollup | Partner fit screener |

Plus a shared **`GROUP/`** exercise everyone builds together — *"Where are we losing people?"* — an engagement analysis that turns a spreadsheet, a news log, and a social report into one branded dashboard. Same task scales across all four workshop levels (chat → Excel → cowork → proactive agent).

## Design principle

Every exercise embodies **"synthesize my chaos"** — the participant's real workflow involves scattered information across multiple sources, and the exercise shows Claude pulling it together into one actionable view. Not "draft an email" or "summarize a doc."

## Data

All data is fully synthetic. Names, metrics, links, and events are invented. No real people, no real partner or competitor organizations, no real PII, and no real NCA performance figures — every number is illustrative and calibrated for the exercise, not reporting.
