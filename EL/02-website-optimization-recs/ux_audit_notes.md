# NCA Website UX Notes — Quarterly Pass
**From:** Northbeam Studio (creative/research partner) · **Date:** 2026-07-01 · **Scope:** Crypto Basics learning flow, State of Crypto 2026 report page, Real Stories

Quick notes from this quarter's walkthrough. Not a formal report — flagging what we saw so the team can prioritize before the next design sprint. Remember: this is an education site, not ecommerce — we're optimizing for course completion, repeat visits, and people engaging multiple learning products, not "add to cart" style conversion. Standard CRO playbooks don't map cleanly here.

## Crypto Basics 101 → 102 → 201 flow

- The inline "Continue to 102" nudge shipped in May is clearly working — starts are up, no complaints. Good pattern, worth reusing.
- 102 → 201 is still the softest link in the chain. Watched five session recordings: people finish 102, land on a "Course Complete" screen with no clear next step, and a lot of them just leave. There's no equivalent of the inline nudge here yet.
- 201's video still loses a chunk of viewers right around the 1:20 mark — the regulatory glossary section. The June 8 simplification helped a little but people are still bailing there. This reads as a jargon/pacing problem, not a length problem.
- Nobody on the team has tested whether a short "why this matters to you" framing before the glossary would reduce the drop-off. Worth trying before touching the glossary copy again.

## State of Crypto 2026 report page

- Report page traffic is naturally front-loaded around launch and fading now — expected, not a UX problem on its own.
- The PDF download button (shipped April) gets solid use. We don't have a good read on what happens *after* someone downloads — no path back to Crypto Basics or Real Stories from the PDF itself. That's a dead end we're creating.

## Real Stories

- The card redesign (photo + quote) and the share buttons on individual story pages are both clearly paying off — Maria's story is proof this format travels. Recommend rolling the share-button treatment out to every story page, not just hers.
- The series hub page (`/real-stories`) hasn't been touched and still uses the old generic-icon pattern for stories that aren't yet redesigned. Inconsistent experience between the hub and the individual pages we have redesigned.

## Site-wide

- Mobile nav simplification (4 items instead of 7) just went live June 30 — too early to read, but keep an eye on it next cycle.
- The newsletter signup modal timing change (trigger after course completion instead of on page load) is a good model for "intent-based" prompts generally. Same logic could apply to a "start your next course" prompt.
- No page currently prompts a returning visitor who already completed 101 to jump straight to 102 — every returning visitor re-lands on the same generic homepage regardless of where they left off.
