# Roadmap, PRD & Prototype

> **Module 4 · ★ Deliverable 4.** Repo file `04-roadmap/roadmap-prd-prototype.md` — part of your submission.
> Do the lab in the **Module 4 · Exercise 1 Guide** (linked from the Module 4 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It becomes the **Roadmap, PRD & Prototype** slide of your Module 6 final deck. (Your Module 4 · Exercise 2 PRD sprint lands in `prd-and-prototype.md`.)

## Roadmap

_StreamLine Spotlight · Persona: The Discerning Long-Time Viewer · Primary metric: session-to-play rate (% of sessions with a title started within 10 min) · Guardrails: weekly watch time per active subscriber; completion rate of Spotlight starts · Team: 2 engineers + 1 designer, 3-week sprint._

Quadrant rule: Value 4–5 = high, Effort 1–2 = low. Quick Win = high value / low effort · Major Project = high value / high effort · Fill-In = low value / low effort · Time Sinker = low value / high effort.

### Scoring

| ID | Feature | Value (1–5) | Effort (1–5) | Quadrant | Bucket | Lane | Rationale |
|---|---|---|---|---|---|---|---|
| A1a | Spotlight Curated Rail (v1) | 5 | 3 | Major Project | 70 Core | Now | Moves session-to-play directly: a short, trusted, hand-picked rail replaces the moment of misery, 20 minutes of scrolling past repetitive "Because you watched" picks (BUG-1091, UXR-01, 04). |
| A1 | Spotlight Curated Rail (full rollout) | 5 | 4 | Major Project | 70 Core | Next | Scales v1 to every subscriber with a weekly refresh and per-region picks, once session-to-play shows v1 works. |
| A2 | "Why You'll Love This" Label | 4 | 2 | Quick Win | 70 Core | Now | A one-line reason on each Spotlight card lets the viewer trust a pick without leaving StreamLine to check it (UXR-10), which lifts session-to-play by cutting time to first play. |
| A3 | Hidden Gem Badge | 3 | 1 | Fill-In | 70 Core | Later | Fits a quality-focused viewer but adds little to session-to-play on its own. It is a distraction this quarter. |
| A4a | Mood-Based Entry Point (v1: mood chips on the Spotlight rail) | 4 | 3 | Major Project | 70 Core | Next | Lifts session-to-play for viewers who know their mood but not a title: covers the mood searches that fail today (BUG-1080, UXR-07) inside the rail, without adding a step at login. |
| A4 | Mood-Based Entry Point (full: mood picker at login + catalog-wide) | 4 | 4 | Major Project | 70 Core | Later | Only worth it if A4a shows mood picks lead to plays. A step at login could slow time to first play. |
| A5 | Personalized Spotlight Queue | 4 | 5 | Major Project | 10 Explore | Later | An AI taste-profile list is an unproven bet, and the persona distrusts the algorithm (UXR-10). Earn trust with editorial picks first. |
| A6 | Spotlight Digest Email | 3 | 2 | Fill-In | 20 Adjacent | Later | Copies the competitor's weekly two-film email (UXR-04) but works outside the app session the primary metric measures. |
| A7 | Curator Profiles | 4 | 4 | Major Project | 10 Explore | Later | Named curators could deepen trust in Spotlight (UXR-04, 10), but the bet only makes sense after the rail proves itself. |
| A8 | Watch Party (Spotlight) | 1 | 5 | Time Sinker | 10 Explore | Cut | No evidence asks for it. The persona's problem is choosing alone for an evening, not watching together. |
| A9 | Advanced Filter Engine | 3 | 3 | Time Sinker | 70 Core | Cut | More filters over 15,000 titles mean more browsing, which works against session-to-play. Mood (A4a) covers the real need. |
| A10 | Offline Download | 1 | 4 | Time Sinker | 20 Adjacent | Cut | A mobile, on-the-go use case with no research behind it. It does nothing for the "nothing played tonight" problem. |

### Now

_This cycle (one 3-week sprint, 2 engineers + 1 designer): one major project v1 plus one quick win, both aimed at session-to-play rate._

| ID | Feature | What ships | Done when |
|---|---|---|---|
| A1a | Spotlight Curated Rail (v1) | One editorial rail of 8–10 hand-picked titles at the top of the TV and web home screens, set by hand in a simple admin list. It ignores "Because you watched" logic. It also ships the event tracking for session-to-play, time to first play, and sessions that end with nothing played, since no baseline exists yet. | End of week 3. The rail is live behind a flag for 50% of subscribers (the rest are the control), events show up in the dashboard, and watch time and Spotlight completion are tracked as guardrails. |
| A2 | "Why You'll Love This" Label | A one-line reason on every Spotlight rail card, shown on focus/hover (editor-written for v1, matched to the viewer's last genre watched). | End of week 2. Labels show on 100% of rail cards in the 50% group, and taps on the reason are logged against plays. |

### Next

_The next 1–2 cycles. Scoping has started._

| ID | Feature | Scope (one line) |
|---|---|---|
| A1 | Spotlight Curated Rail (full rollout) | Roll out to 100%, refresh weekly, add per-region picks, and hand curation to an editorial calendar once v1 lifts session-to-play without hurting watch time. |
| A4a | Mood-Based Entry Point (v1) | 4–6 mood chips (e.g. "slow and quiet", "funny", "edge of my seat") that filter the Spotlight rail in place, with no login step. |

### Later

_Explore bets and the rest of the backlog. Fill-Ins are distractions this quarter._

| ID | Feature | Outcome (one line) | Where the request came from |
|---|---|---|---|
| A4 | Mood-Based Entry Point (full) | Viewers who know their mood but not the title find a match anywhere in the catalog in under 2 minutes. | UXR-07, BUG-1080 (search only matches exact titles), UXR-09 |
| A5 | Personalized Spotlight Queue | Each viewer gets a "Your Spotlight" list they trust as much as the editorial rail. | Backlog/AI roadmap idea. The research points the other way (UXR-10, distrust of the algorithm) |
| A7 | Curator Profiles | Viewers follow curators whose taste they trust, so they come back to Spotlight every week. | UXR-04 (competitor that hand-picks films), UXR-10 |
| A3 | Hidden Gem Badge | Quality-focused viewers spot strong low-viewcount titles at a glance. | Backlog idea, loosely tied to UXR-02 (tired of "three more action sequels") |
| A6 | Spotlight Digest Email | Lapsed and light viewers come back to the app with three picks already chosen. | UXR-04 (the competitor's weekly email with two hand-picked films) |

### Cut List

| ID | Feature | Reason |
|---|---|---|
| A8 | Watch Party (Spotlight) | Time Sinker (V1/E5): sync and chat infrastructure would take the whole team for more than a cycle, with no research behind it and no link to the solo "what do I watch tonight" problem. |
| A9 | Advanced Filter Engine | Time Sinker (V3/E3): more ways to browse 15,000 titles lengthens the scroll we are trying to end. A4a covers the real need (mood). |
| A10 | Offline Download | Time Sinker (V1/E4): it needs DRM and licensing work, serves a mobile travel case, and does nothing for sessions that end with nothing played. |

### Now lane mix (70 / 20 / 10)

**Now: 100 / 0 / 0.** Both items (A1a, A2) are 70 Core, and neither 10 Explore bet is cheap enough to take the second slot. A5 and A7 are high value (4) but effort 4–5, too big for this cycle's capacity.

Whole roadmap without the cuts (9 rows: Now + Next + Later): 67 / 11 / 22 (6 Core, 1 Adjacent, 2 Explore). This quarter is about fixing the core experience first. Adjacent and explore bets wait in Later until session-to-play has a baseline and v1 shows a lift.

## PRD snippets

_The key elements of your simplified PRD._

_____

## Wireframes / prototype

_A visual or interactive model of your proposed solution._

_[screenshot or link to your prototype]_
