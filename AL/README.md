# AL — Communications / Policy

## Participant Profile

- **Function:** Communications / Policy at NCA (National Cryptocurrency Association)
- **Known:** Function/role only (from company facts sheet). No title, tenure, engagement history, or prior event attendance was provided — flagged below.
- **Stated tasks to automate** (verbatim from intake):
  1. Fundraising pitch customization — tailor pitch scripts, pre-read emails, leave-behinds, and partnership-proposal collateral, grounded in past conversations plus media/social audits of a partner org.
  2. Master messaging playbook — keep FAQ, interview responses, panel talking points, and media pitches aligned based on feedback, reactions, and what's resonating in media/social.
  3. Integrated research campaigns — maintain alignment across processes, briefs, plans, and workflows; surface tension points or connections across past research, including unpublished data.
- **Training interest:** What's appropriate to lean on AI for vs. what should stay entirely human-produced; effective prompting for Claude; watch-outs like privacy considerations.
- **Inferred pain:** AL sits at the intersection of comms and policy, which means every external-facing line carries legal/reputational weight that a pure marketing role wouldn't have. The actual bottleneck isn't writing — it's reconciling three things that live in different places (what a partner says privately, what's happening publicly, and what NCA's own playbook currently says) before anything goes out the door. Right now that reconciliation happens in AL's head, under time pressure, right before a meeting or an interview.
- **Engagement level:** Not provided. Treat as unknown rather than assuming low — the stated tasks are specific and workflow-shaped (not exploratory), which suggests someone who already does this work manually and wants it automated, not someone browsing for a demo.

## Session Builds

### 1. Partner Pitch Prep (`01-partner-pitch-prep/`) — recommended first
- **Complexity:** Medium
- **Estimated time:** 30–40 minutes
- **Deliverable:** A tailored pitch-meeting script, pre-read email, 5 leave-behind talking points, and partnership-proposal outline for a real-feeling funding conversation with CFPA (a fictional consumer-protection advocacy org) — built from call notes, a media audit, and a social-signals snapshot that all point toward the same non-obvious insight: CFPA's private ask and their public posture require the same protection-first framing, and the pitch has to address CFPA's own Executive Director's public caution head-on rather than ignore it.
- Maps to stated task 1.

### 2. Messaging Playbook Sync (`02-messaging-playbook-sync/`)
- **Complexity:** Medium
- **Estimated time:** 30–40 minutes
- **Deliverable:** An updated, status-flagged messaging playbook — which FAQ answers, talking points, and pitch angles to keep, revise, or retire — synthesized from the current playbook doc, a media feedback log, and a social engagement log, each keyed to the same message IDs so the tool can catch where media and social reactions disagree.
- Maps to stated task 2.

### Stretch ideas (not built — offer if time allows)
- **Cross-file tension finder:** Point Claude Code at both exercises' outputs together and ask it to find any place the pitch framing and the playbook status flags contradict each other — a light version of stated task 3 (integrated research campaigns / cross-source tension points).
- **Recurring automation:** Either exercise's stretch goals already ask for a script that reruns the synthesis on a schedule (new call notes weekly, new media/social exports monthly) — worth pointing back to if AL asks "can this just run itself."
- **Unpublished-data angle:** If AL wants to go further on task 3, have them describe (verbally, not in synthetic data) one internal research finding that's never been published, and ask Claude Code to find where it would strengthen or contradict a claim already in the playbook or pitch.

## Facilitator Notes

- **Support level:** Light check-ins. The exercises are workflow-shaped and grounded in AL's actual stated tasks, so once the first output lands, momentum should carry.
- **Approach:** Start with Exercise 1 — the CFPA tension (private ask vs. public caution from their own ED) is the clearest "wow" moment and mirrors real partnership work. Let AL spot the tension in the output before pointing it out.
- **Data confidence:** Function/role is known; everything else (title specifics, tenure, prior AI exposure) is inferred from the stated tasks and training interest. Ask AL directly about their day-to-day and how much they've used Claude or similar tools before the session, since no engagement signal was provided.
- **What to keep human vs. lean on AI** (ties directly to AL's stated training interest): The synthesis — connecting scattered private notes, public coverage, and social reaction into one view, and flagging tensions — is exactly what Claude Code should do; that's the exercise. What should stay entirely human: the actual send/approval of anything external (pitch email, partnership terms, any public statement), any final call on tone toward a sensitive stakeholder (e.g., how directly to address Renata Voss's public caution), and verifying every number before it reaches a partner or reporter — the synthetic files include one deliberately dated statistic and one deliberately murky claim so AL can practice catching them rather than trusting the output. Flag the built-in `[needs source]` convention in `nca_pitch_assets.md` as the pattern to reuse in real work.
- **Privacy watch-out to raise:** Since this exercise uses call notes and audience-reaction data, use it as the natural moment to talk about what's safe to paste into Claude Code in real life — internal call notes and partner names carry more sensitivity than public media coverage, and AL's policy background means they'll likely want the actual guardrails, not just a reassurance.
- **Risks:** AL's comms/policy instinct may lead them to over-scrutinize the synthetic data's realism before running the prompt at all — encourage pasting first, then spot-checking specific claims against the source-trace section, same as the built-in iteration hook suggests.
- **If they finish early:** Move to the cross-file tension finder stretch above — it's the most direct bridge to their stated task 3 and doesn't require new files, just pointing Claude Code at both exercise outputs at once.
