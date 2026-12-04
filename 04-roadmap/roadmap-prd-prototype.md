# Roadmap, PRD & Prototype

> **Module 4 · ★ Deliverable 4.** Repo file `04-roadmap/roadmap-prd-prototype.md` — part of your submission.
> Do the lab in the **Module 4 · Exercise 1 Guide** (linked from the Module 4 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It becomes the **Roadmap, PRD & Prototype** slide of your Module 6 final deck. (Your Module 4 · Exercise 2 PRD sprint lands in `prd-and-prototype.md`.)

## Responses

### Your strategic anchors

- **Persona (M2), who are you solving for?:** Dispatch drivers
- **Primary success metric (M3), your leading indicator:** Percentage of closed deliveries with compliance checks completed in the app. Baseline 48% → target ~60–65%. Plus time to complete the compliance step: 11.3 → ≤5 min.
- **Moment of misery (M2), the specific friction blocking the goal:** Percentage of closed deliveries with compliance checks completed in the app. Baseline 48% → target ~60–65%. Plus time to complete the compliance step: 11.3 → ≤5 min.
- **Guardrail metric (M3), what must not drop or break:** Compliance record accuracy: audit pass rate is equal or higher than current rate. We do not have such number in the exercise. Completion time on core dispatch flows (Dispatch Board, Route Optimizer): Dispatch Board / Route Optimizer task time does not increase more than 5%.

### Scan the backlog & set a human baseline

- **My instinctive highest-impact picks before Claude (2 to 3 feature IDs + why they move my M3 metric):** My picks:
  - **B1) One-click compliance Checklist.** This will shorten the process and the time that fleet drivers need to complete the compliance checks.
  - **B4) Core dispatch/compliance/handoff in 2 taps.** This will streamline coordinators workflow, that will result in a cleaner flow for fleet drivers. The easier it is for drivers to complete their job in the app, the higher the adoption will be.

### Override with your evidence

- **Where did you override Claude? (feature + old vs. new score or lane + why):** I moved B5 (Step Progress Indicator) from Later to Kill, because it doesn't add to the goal we are trying to accomplish, which is to shorten the time it takes drivers to complete compliance checks. I also moved B6 (Driver Alert Notifications, compliance nudge to all accounts), to keep the balance on the mix line to 70/20/10.
- **Did Claude over-value a Sales/Eng request your M2 interviews don't support?:** Smart pre-fill has been over valued. It is not mentioned in the evidence, although it looks attractive for an easy-looking solution.
- **Did it underweight something your M3 cohort/funnel data strongly supports?:** No

### Check the roadmap before you ship

- **My Now lane: one major project + one quick win, and what each ships:** One click compliance checklist. B1. Quick win B6a
- **My 70 / 20 / 10 check: mix reported in the file matches what I intend to ship:** My mix is 67 / 33 / 0.
- **What I cut, and the "no" I'm protecting the scope from:** B5, B2, B7, B5, B3, B4
- **My Later backlog: explore bets and requests I'm parking, and where each came from:** Features that will not move my metrics immediately but that will be required for a consistent UX. As in:

## Roadmap

_RouteLogic Velocity · Persona: drivers · Primary metric: % of closed deliveries with compliance completed in-app (48% → 60–65%) and compliance step time (11.3 → ≤5 min) · Guardrails: audit pass rate ≥ current; Dispatch Board / Route Optimizer task time +≤5% · Team: 2 eng + 1 designer + 1 CS lead · 4-week pilot, 3 accounts._

_Evidence note: the compliance problem comes from the M3 data (funnel drop 71% → 48% at the compliance step, 11.3 vs 3.0 min benchmark, Compliance Checklist adoption 64%, Compliance CSAT 2.8). The M2 interviews centre on mid-route crashes and the Mark Delivered flow; compliance was chosen because it is quantified and can be measured inside a 4-week pilot. The backlog's B1 description cites a 14.6-min compliance step; this roadmap scores against the M3 baseline of 11.3 min, which is the number the primary metric tracks._

### Scoring

| ID | Feature | Value (1–5) | Effort (1–5) | Quadrant | Bucket | Lane | Rationale |
|---|---|---|---|---|---|---|---|
| B1a | One-Click Compliance Checklist v1 (single screen, pre-filled cost/invoice fields, 3 pilot accounts) | 5 | 4 | Major Project | 70 Core | Now | Targets the step where M3 shows completion falling 71% → 48% (11.3 vs 3.0 min); the hypothesis itself. |
| B6a | Driver Alert Notifications v1: compliance-incomplete nudge (push deep-link into B1a screen) | 4 | 2 | Quick Win | 20 Adjacent | Now | Catches deliveries closed without compliance at the moment of close-out, moving completion % directly; piloting it de-risks the B1 rollout. |
| B1 | One-Click Compliance Checklist, full rollout (all accounts) + compliance-incomplete nudge (absorbs B6) | 5 | 4 | Major Project | 70 Core | Next | Scale only if pilot clears ≥60% completion and ≤5 min with audit pass rate held; rolls out the nudge B6a piloted. |
| B1b | Smart pre-fill expansion (rules-based: auto-derive remaining compliance fields from route/invoice data) | 4 | 4 | Major Project | 70 Core | Next | Closes the gap from ~5 min toward the 3.0-min benchmark once v1 proves drivers trust pre-filled values. |
| B1x | AI-assisted pre-fill: time-boxed offline feasibility test on pilot data (Explore split of B1b) | 3 | 2 | Fill-In | 10 Explore | Later | Unproven bet: could close the gap to the 3.0-min benchmark, but no evidence yet that AI-filled fields pass audit. |
| B6c | Driver Alert Notifications: route-change alerts | 3 | 2 | Fill-In | 20 Adjacent | Later | Useful to drivers but does not move compliance completion or time. |
| B9 | Compliance Audit Trail Export | 3 | 2 | Fill-In | 20 Adjacent | Later | Supports the audit guardrail, but serves auditors/finance, not the driver close-out metric. |
| B10 | In-App Coordinator Training | 2 | 2 | Fill-In | 20 Adjacent | Later | Wrong persona (coordinators, not drivers); no link to compliance completion. |
| B5 | Step Progress Indicator | 3 | 1 | Fill-In | 70 Core | Cut | B1a collapses the compliance flow to one screen, so a progress bar has nothing left to guide. |
| B2 | Smart Daily Report Auto-Fill | 3 | 4 | Time Sinker | 10 Explore | Cut | Daily report is not the moment of misery; AI-generated records add audit-accuracy risk to the guardrail. |
| B3 | Shift Handoff Wizard | 3 | 3 | Time Sinker | 70 Core | Cut | Saves 6.8 min/day but on handoff, not compliance; would split a 2-engineer team. |
| B4 | Mobile-First Coordinator Dashboard | 2 | 5 | Time Sinker | 20 Adjacent | Cut | Coordinator persona and a full platform rebuild; exceeds the 4-week pilot many times over. |
| B7 | Contextual AI ETA Display | 2 | 3 | Time Sinker | 10 Explore | Cut | 11% adoption signals low pull; ETA does not touch compliance completion or time. |
| B8 | Fleet Analytics Manager View | 2 | 4 | Time Sinker | 20 Adjacent | Cut | Exec persona; does nothing for drivers' close-out friction. |

_Quadrant rule: Value 4–5 = high; Effort 1–2 = low. Quick Win = high value / low effort · Major Project = high value / high effort · Fill-In = low value / low effort · Time Sinker = low value / high effort._

### Now

_Capacity: 2 eng + 1 designer + 1 CS lead, 4-week pilot on 3 accounts. One major project v1 + one quick win that moves the primary metric._

- **B1a · One-Click Compliance Checklist v1 (Major Project, 70 Core)**
  - **What ships:** a single-screen compliance close-out that replaces the current multi-screen flow, with cost and invoice fields pre-filled from the delivery record and editable by the driver; behind a feature flag for the 3 pilot accounts; instrumented for completion % and step time.
  - **When it is done:** live for all drivers in the 3 pilot accounts by end of week 2 (design week 1, build weeks 1–2); pilot readout at end of week 4 showing completion %, median step time, and a CS-lead audit spot-check of pilot records against the finance Google Sheet.
- **B6a · Compliance-incomplete nudge (Quick Win, 20 Adjacent)**
  - **What ships:** a push alert sent when a driver closes a delivery with compliance incomplete, deep-linking straight into the B1a screen; compliance flags only (route-change alerts stay in B6c).
  - **When it is done:** firing in the 3 pilot accounts by end of week 3; done when the week-4 readout reports alert → completed-compliance conversion and confirms no measurable increase in Dispatch Board task time (guardrail ≤ +5%). If B1a slips, B6a is the first thing cut, not the instrumentation.

### Next

- **B1 · Compliance Checklist full rollout (absorbs B6):** extend B1a to all accounts if the pilot clears ≥60% completion and ≤5 min with audit pass rate held, rolling out the B6a nudge in the same release, tuned on pilot conversion data.
- **B1b · Smart pre-fill expansion:** auto-derive the remaining compliance fields from route and invoice data (rules-based) to push step time toward the 3.0-min benchmark.

_There is no separate quick win in Next: the backlog's only Quick Win (B6a) ships in Now and its rollout is folded into B1._

### Later

- **B1x · AI-assisted pre-fill (10% Explore bet)** — Outcome: learn whether AI can pre-fill compliance fields accurately enough to reach the 3.0-min benchmark without lowering the audit pass rate. Request source: pilot learnings (Explore split of B1b), not the original backlog.
- **B6c · Route-change alerts** — Outcome: drivers learn about route changes without checking the Dispatch Board. Request source: drivers (original B6 backlog request).
- **B9 · Compliance Audit Trail Export** — Outcome: compliance and finance teams produce regulator-ready audit evidence in one click. Request source: customer compliance/finance teams.
- **B10 · In-App Coordinator Training** — Outcome: new coordinators reach proficiency without CS hand-holding. Request source: CS / onboarding team.

### Cut List

| ID | Feature | Reason |
|---|---|---|
| B5 | Step Progress Indicator | Fill-In, cut by product decision: B1a collapses the compliance flow to a single screen, so a progress indicator guides nothing on the metric path, and touching the dispatch workflow risks the Dispatch Board task-time guardrail. |
| B2 | Smart Daily Report Auto-Fill | Time Sinker: reporting is not the driver's moment of misery, and AI-written records put the audit-accuracy guardrail at risk with no baseline to detect it. |
| B3 | Shift Handoff Wizard | Time Sinker: real time savings (6.8 min/day) but on handoff, not compliance; building it would split a 2-engineer team away from B1a. |
| B4 | Mobile-First Coordinator Dashboard | Time Sinker: wrong persona (coordinators) and Effort 5, a rebuild that cannot fit a 4-week pilot. |
| B7 | Contextual AI ETA Display | Time Sinker: 11% adoption shows low demand, and ETA has no path to compliance completion or time. |
| B8 | Fleet Analytics Manager View | Time Sinker: exec persona; adds nothing to driver close-out and competes for the same 2 engineers. |

### Now lane mix (70 / 20 / 10)

**Now lane mix: 67% Core / 33% Adjacent / 0% Explore by effort (B1a = 4, B6a = 2); 50 / 50 / 0 by item count.** This is the closest the lane rules allow: Now holds at most two items, so it can cover at most two buckets. The 10% Explore allocation is deferred, not dropped: no Explore item reached Value 4, so the Explore bet (B1x) sits in Later and is decided at the week-4 pilot readout.

## PRD snippets

_The key elements of your simplified PRD._

_____

## Wireframes / prototype

_A visual or interactive model of your proposed solution._

_[screenshot or link to your prototype]_
