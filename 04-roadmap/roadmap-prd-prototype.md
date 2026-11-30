# Roadmap, PRD & Prototype

> **Module 4 · ★ Deliverable 4.** Repo file `04-roadmap/roadmap-prd-prototype.md` — part of your submission.
> Do the lab in the **Module 4 · Exercise 1 Guide** (linked from the Module 4 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It becomes the **Roadmap, PRD & Prototype** slide of your Module 6 final deck. (Your Module 4 · Exercise 2 PRD sprint lands in `prd-and-prototype.md`.)

## Roadmap

_RouteLogic Velocity · Persona: dispatch drivers · Primary metric: % of closed deliveries with compliance completed in-app (48% → 60–65%) and compliance step time (11.3 → ≤5 min) · Guardrails: audit pass rate ≥ current; Dispatch Board / Route Optimizer task time +≤5% · Team: 2 eng + 1 designer + 1 CS lead · 4-week pilot, 3 accounts._

### Scoring

| ID | Feature | Value (1–5) | Effort (1–5) | Quadrant | Bucket | Lane | Rationale |
|---|---|---|---|---|---|---|---|
| B1a | One-Click Compliance Checklist v1 (single screen, pre-filled cost/invoice fields, 3 pilot accounts) | 5 | 4 | Major Project | 70 Core | Now | Directly removes the 3-extra-screens friction that drops completion 71% → 48%; the hypothesis itself. |
| B1 | One-Click Compliance Checklist, full rollout (all accounts) | 5 | 4 | Major Project | 70 Core | Next | Scale only if pilot clears ≥60% completion and ≤5 min with audit pass rate held. |
| B1b | Smart pre-fill expansion (auto-derive remaining compliance fields from route/invoice data) | 4 | 4 | Major Project | 70 Core | Next | Closes the gap from ~5 min toward the 3.0-min benchmark once v1 proves drivers trust pre-filled values. |
| B6a | Driver Alert Notifications v1: compliance-incomplete nudge (push deep-link into B1a screen) | 4 | 2 | Quick Win | 20 Adjacent | Now | Catches deliveries closed without compliance at the moment of close-out, moving completion % directly. |
| B6 | Driver Alert Notifications, compliance nudge to all accounts | 4 | 2 | Quick Win | 20 Adjacent | Next | Scoped quick win: roll out the nudge with B1 once pilot open→complete rate is known. |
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
  - **What ships:** a single-screen compliance close-out that replaces the 3 extra screens, with cost and invoice fields pre-filled from the delivery record and editable by the driver; behind a feature flag for the 3 pilot accounts; instrumented for completion % and step time.
  - **When it is done:** live for all drivers in the 3 pilot accounts by end of week 2 (design week 1, build weeks 1–2); pilot readout at end of week 4 showing completion %, median step time, and a CS-lead audit spot-check of pilot records against the finance Google Sheet.
- **B6a · Compliance-incomplete nudge (Quick Win, 20 Adjacent)**
  - **What ships:** a push alert sent when a driver closes a delivery with compliance incomplete, deep-linking straight into the B1a screen; compliance flags only (route-change alerts deferred to B6c).
  - **When it is done:** firing in the 3 pilot accounts by end of week 3; done when the week-4 readout reports alert → completed-compliance conversion and confirms no measurable increase in Dispatch Board task time (guardrail ≤ +5%).

### Next

- **B1 · Compliance Checklist full rollout:** extend B1a to all accounts if the pilot clears ≥60% completion and ≤5 min with audit pass rate held.
- **B1b · Smart pre-fill expansion:** auto-derive the remaining compliance fields from route and invoice data to push step time toward the 3.0-min benchmark.
- **B6 · Compliance nudge rollout:** ship the B6a alert to all accounts alongside B1, tuned on pilot conversion data.

### Later

- **B6c · Route-change alerts** — Outcome: drivers learn about route changes without checking the Dispatch Board. Request source: drivers (original B6 backlog request).
- **B9 · Compliance Audit Trail Export** — Outcome: compliance and finance teams produce regulator-ready audit evidence in one click. Request source: customer compliance/finance teams.
- **B10 · In-App Coordinator Training** — Outcome: new coordinators reach proficiency without CS hand-holding. Request source: CS / onboarding team.
- **10% Explore bets:** none earned a slot. Both Explore candidates (B2, B7) scored Value 2–3 and are cut below; the next Explore bet should come from pilot learnings (e.g., AI-assisted pre-fill inside B1b) rather than from the current backlog.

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

**Now lane mix: 50% Core / 50% Adjacent / 0% Explore by item count (B1a = Core, B6a = Adjacent). Weighted by effort (B1a 4, B6a 2): ~67% Core / ~33% Adjacent / 0% Explore.** The 0% Explore is deliberate: no Explore item reached Value 4, so none qualifies for the second Now slot under the lane rules.

## PRD snippets

_The key elements of your simplified PRD._

_____

## Wireframes / prototype

_A visual or interactive model of your proposed solution._

_[screenshot or link to your prototype]_
