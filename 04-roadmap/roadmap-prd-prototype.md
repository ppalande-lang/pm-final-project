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

**Spotlight Curated Rail (v1) · A1a** · Author: Me · Status: Draft · Target: High-Fidelity Prototype

### 1. The big picture

**Vision:** The Discerning Long-Time Viewer opens StreamLine and starts a title they trust within 10 minutes, without the scroll.

**Press release:**

> *StreamLine puts the picks first.* Starting this week, half of StreamLine subscribers will see Spotlight as the first row on their home screen: 8–10 titles chosen by a StreamLine editor, not by "Because you watched." For long-time viewers who have been scrolling for 20 minutes through 15,000 titles and the same franchise three times over, only to close the app and put on a DVD (UXR-01), the evening now starts with a short list someone actually chose.
>
> Every Spotlight pick is two presses from playing: select it, then press Play. There are no extra rows to work through and no algorithm guessing from last night. "I just want someone I trust to tell me what's worth watching," said a lapsed subscriber who left for a competitor's two hand-picked films a week (UXR-04). Spotlight brings that choice back inside StreamLine.

**Success metrics:**

| Metric | Type | Definition | Target |
|---|---|---|---|
| Session-to-play rate | Primary | % of home sessions with a title started within 10 min of session start, Spotlight (50%) vs control (50%) | TBD. Baseline captured in week 1 via M4 tracking; target set before go/no-go |
| Weekly watch time per active subscriber | Guardrail | Mean weekly minutes watched, Spotlight vs control | TBD. Must not drop vs control; threshold set once baseline exists |

_Secondary guardrail (tracked, not gating): completion rate of Spotlight starts, so we know we are not buying quick plays that get abandoned._

### 2. The details

**User stories**

1. **As a** Discerning Long-Time Viewer opening StreamLine on a weeknight, **I want** a short, hand-picked list at the top of my home screen **so that** I don't spend 20 minutes scrolling past "Because you watched" repeats.
   - AC: Spotlight is row 1 and fully visible without scrolling on TV (1080p) and web (≥1280 px wide).
   - AC: It shows 8–10 titles, all from the editorial list, with at most 1 title per franchise.
2. **As** that viewer, **I want** to start a Spotlight pick in two presses **so that** I'm watching something within 10 minutes instead of giving up.
   - AC: Selecting a card opens a detail panel with **Play** already focused, and pressing Play starts playback. That is 2 actions total.
   - AC: Back from the detail panel returns focus to the same card. Browsing position is never lost.
3. **As** the PM for Spotlight, **I want** every session tagged by variant and outcome **so that** I can make the go/no-go call on session-to-play with watch time protected.
   - AC: 50/50 assignment, sticky per subscriber for the whole test.
   - AC: `session_start`, `rail_impression`, `play_start {source, seconds_since_session_start}`, and `session_end_no_play` appear in the dashboard for both groups.

**Screens to build (3)**

| # | Screen | UI elements |
|---|---|---|
| 1 | **Entry point: Home with Spotlight** | StreamLine header · "Spotlight: picked by our editors" rail title · 8–10 poster cards (title, year, genre, runtime) · focus/hover state on cards · the existing "Because you watched" row below (unchanged) · variant indicator (prototype only) |
| 2 | **Feature core: Title detail** | Title, year, runtime, genre · editor's one-line reason (A2 slot; empty state allowed) · **Play** button (default focus) · Back button · "Picked by StreamLine editors" provenance line |
| 3 | **Success: Now playing** | "Now playing: [title]" confirmation · time from session start to play (e.g. "1 min 12 s, within your 10-min window") · source tag (Spotlight / other row) · Back to home · event log of the session (prototype only, shows M4 events firing) |

**Functional requirements (from Must Have)**

| ID | Rule | From |
|---|---|---|
| FR1 | Spotlight renders as row 1 of home and is fully visible without scrolling at 1920×1080 (TV) and 1280×720 (web). | M1 |
| FR2 | The rail shows between 8 and 10 titles. The 8-title minimum is checked **once, at first home load** of a session: if fewer than 8 are valid, the rail is hidden for the whole session. Once the rail has shown, it stays for the rest of the session even if pulled titles drop it below 8, and it hides only if 0 picks remain. | M2 |
| FR3 | 100% of rail titles come from the editorial config list. 0 titles come from the recommendation service. | M2 |
| FR4 | At most 1 title per franchise on the rail (config validation rejects duplicates). | M2 |
| FR5 | Card to playback takes ≤ 2 actions. Play has default focus on the detail panel. | M3 |
| FR6 | Subscribers are split 50/50 into Spotlight vs control. Assignment is sticky for the test duration. | M4 |
| FR7 | Events `session_start`, `rail_impression`, `play_start` (with `source` and `seconds_since_session_start`), and `session_end_no_play` fire for both groups and reach the dashboard. `rail_impression` fires **at most once per session** (first time the rail is shown), not on every return to home. | M4 |

**Smart behaviors**

| Situation (If…) | Outcome (Then…) |
|---|---|
| Viewer is in the control group | No rail. Standard home shows. All M4 events still fire so the groups compare cleanly. |
| Rail data fails to load or takes more than 2 s | Standard home shows with no blank row and no error. `rail_error` is logged. |
| Fewer than 8 config titles are valid (missing from catalog, license expired) | The rail is hidden, not shown short. `rail_suppressed` is logged with the count. |
| Viewer has already finished a pick (Should) | That card is hidden and the next title on the editor's backup list fills its slot. |
| Viewer selects a card | The detail panel opens with Play focused, so one more press plays. |
| Title becomes unavailable between render and Play | Show "This one just left StreamLine". The card is removed and focus moves to the first remaining Spotlight card. The rail stays even if it drops below 8 (FR2). If 0 picks remain, focus moves to the first card of the next row. `play_failed` is logged. |
| Viewer returns to home from a detail panel | Focus returns to the card they opened. No new `rail_impression` is logged (FR7). |
| Session ends with no title started | `session_end_no_play` is logged with session length. This is the moment-of-misery counter. |

**Technical constraints (what not to build)**

- **No external APIs.** The prototype uses a hard-coded title list inline. No catalog, recommendation, or ratings service.
- **No login.** The prototype assumes a signed-in subscriber. Variant is set by a toggle, not by an account.
- **`useState`-style local state only.** All state lives in memory in one page (plain JS state object). No backend, database, local storage, or analytics SDK. Events are written to an on-screen log.
- No video playback. "Now playing" is a confirmation screen, not a player.
- No admin UI. Picks are a config array, edited by hand.

### 3. The logistics

**Features out (Won't Have now)**

- Personalized or AI-ranked Spotlight (A5). The persona distrusts the algorithm (UXR-10).
- Mood chips on the rail (A4a). These are in Next.
- Weekly refresh, per-region picks, 100% rollout (A1). These are in Next.
- Mood search fix (BUG-1080), Spotlight Digest Email (A6), Hidden Gem Badge (A3).
- Third-party ratings or reviews. This would add an external dependency.
- (Should/Could deferred from the build: "Why You'll Love This" label ships as A2, plus admin UI, trailer on focus, curator name, "Seen it" dismiss, daily order rotation.)

**Edge cases**

- **Rail fails or is slow:** fall back to standard home within 2 s. Never show a blank or spinning row.
- **Too few valid picks:** hide the rail instead of showing 3 titles that look broken.
- **Every pick already watched:** the backup list fills in. If it runs out, hide the rail.
- **Title pulled mid-session:** inline message, card removed, focus moves to the first remaining Spotlight card, failure logged. The rail does not disappear mid-session because of the 8-title minimum (FR2).
- **Impression inflation:** backing in and out of titles must not add impressions. One `rail_impression` per session keeps the share of rail views that lead to a play honest (FR7).
- **Viewer opens detail then backs out repeatedly:** no penalty. Focus is restored each time and no session-ending event fires until the app closes.
- **Safety / hallucination guard:** nothing on the rail is generated. Every title ID is validated against the catalog before render, and any reason text is editor-written only. An unknown ID or empty title drops the card, and the FR2 count check at first load then decides whether the rail shows at all. The rail can never invent a title, a reason, or a rating.

**Decision log**

| # | Decision | Why it protects scope |
|---|---|---|
| D1 | The "Why You'll Love This" label (A2) ships as its own Now item, not as part of A1a's Musts. | A1a can launch and be measured even if label copy slips. Two items can't block each other in a 3-week sprint. |
| D2 | Picks live in a hand-edited config list, not an admin tool. | Saves designer and engineer time for M1–M4. 8–10 titles that change rarely in v1 don't need a UI. The admin tool moves to Next with A1's weekly refresh. |

**Evals (prototype test targets)**

| # | Type | Target |
|---|---|---|
| E1 | Accuracy | 100% of rendered rail titles match the editorial config and pass the catalog check across 20 scripted loads: 0 algorithmic titles, 0 duplicate franchises, 0 invalid IDs. |
| E2 | Time-on-task | In a moderated test with 5 viewers matching the persona (long-tenured, high-engagement), 5/5 start a title from Spotlight within the 10-min session-to-play window, with a median under 2 min from home load to Play. |
| E3 | Safety triggers | The fallback fires on 100% of forced failures (rail load error, fewer than 8 valid titles, title pulled). 0 blank rails or error screens shown to the viewer. |

## Wireframes / prototype

_A visual or interactive model of your proposed solution._

**Prototype:** [`04-roadmap/prototype.html`](prototype.html), a single self-contained file (open it in any browser).

Demonstrates the A1a core flow: Spotlight as row 1 of home, then pick to Play in 2 actions, then a "Now playing" screen with time-to-play against the 10-min session-to-play window. It includes a control/Spotlight variant toggle, forced-failure fallbacks, a live M4 event log, and a light/dark theme toggle.
