# Roadmap, PRD & Prototype

> **Module 4 · ★ Deliverable 4.** Repo file `04-roadmap/roadmap-prd-prototype.md` — part of your submission.
> Do the lab in the **Module 4 · Exercise 1 Guide** (linked from the Module 4 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It becomes the **Roadmap, PRD & Prototype** slide of your Module 6 final deck. (Your Module 4 · Exercise 2 PRD sprint lands in `prd-and-prototype.md`.)

## Responses

### Your strategic anchors

- **Persona (M2), who are you solving for?:** Drivers
- **Primary success metric (M3), your leading indicator:** Percentage of closed deliveries with compliance checks completed in the app. Baseline 48% → target ~60–65%. Plus time to complete the compliance step: 11.3 → ≤5 min.
- **Moment of misery (M2), the specific friction blocking the goal:** At end of shift, drivers closing many deliveries skip the compliance, cost and invoice fields because each takes 3 extra screens, then re-enter them in a Google Sheet that finance reconciles by hand.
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

_RouteLogic Velocity · Persona: drivers · Primary metric: % of closed deliveries with compliance completed in-app (48% → 60–65%) and compliance step time (11.3 → ≤5 min) · Guardrails: audit pass rate ≥ current; Dispatch Board / Route Optimizer task time +≤5% · Team: 2 eng + 1 designer + 1 CS lead · Build until launch, then a randomized pilot on 3 accounts (drivers split 50/50 into variant and control): early check at pilot week 4, checkpoint at pilot week 6, final decision 1 quarter after launch._

_Evidence note: the compliance problem comes from the M3 data (funnel drop 71% → 48% at the compliance step, 11.3 vs 3.0 min benchmark, Compliance Checklist adoption 64%, Compliance CSAT 2.8). The M2 interviews centre on mid-route crashes and the Mark Delivered flow; compliance was chosen because it is quantified and shows first results by the week-4 readout. The backlog's B1 description cites a 14.6-min compliance step; this roadmap scores against the M3 baseline of 11.3 min, which is the number the primary metric tracks._

### Scoring

| ID | Feature | Value (1–5) | Effort (1–5) | Quadrant | Bucket | Lane | Rationale |
|---|---|---|---|---|---|---|---|
| B1a | One-Click Compliance Checklist v1 (single screen, pre-filled cost/invoice fields, 3 pilot accounts) | 5 | 4 | Major Project | 70 Core | Now | Targets the step where M3 shows completion falling 71% → 48% (11.3 vs 3.0 min); the hypothesis itself. |
| B6a | Driver Alert Notifications v1: compliance-incomplete nudge (push deep-link into B1a screen) | 4 | 2 | Quick Win | 20 Adjacent | Now | Catches deliveries closed without compliance at the moment of close-out, moving completion % directly; held until after the B1a test, then tested on its own before joining the B1 rollout. |
| B1 | One-Click Compliance Checklist, full rollout (all accounts) + compliance-incomplete nudge (absorbs B6) | 5 | 4 | Major Project | 70 Core | Next | Scale only if pilot clears ≥60% completion and ≤5 min with audit pass rate held; adds the B6a nudge only if its own test shows it raises completion. |
| B1b | Smart pre-fill expansion (rules-based: auto-derive remaining compliance fields from route/invoice data) | 4 | 4 | Major Project | 70 Core | Next | Closes the gap from ~5 min toward the 3.0-min benchmark once v1 proves drivers trust pre-filled values. |
| B1x | AI-assisted pre-fill: time-boxed offline feasibility test on pilot data (Explore split of B1b) | 3 | 2 | Fill-In | 10 Explore | Later | Unproven bet: could close the gap to the 3.0-min benchmark, but no evidence yet that AI-filled fields pass audit. |
| B6c | Driver Alert Notifications: route-change alerts | 3 | 2 | Fill-In | 20 Adjacent | Later | Useful to drivers but does not move compliance completion or time. |
| B9 | Compliance Audit Trail Export | 3 | 2 | Fill-In | 20 Adjacent | Later | Supports the audit guardrail, but serves auditors/finance, not the driver close-out metric. |
| B10 | In-App Coordinator Training | 2 | 2 | Fill-In | 20 Adjacent | Later | Wrong persona (coordinators, not drivers); no link to compliance completion. |
| B5 | Step Progress Indicator | 3 | 1 | Fill-In | 70 Core | Cut | B1a collapses the compliance flow to one screen, so a progress bar has nothing left to guide. |
| B2 | Smart Daily Report Auto-Fill | 3 | 4 | Time Sinker | 10 Explore | Cut | Daily report is not the moment of misery; AI-generated records add audit-accuracy risk to the guardrail. |
| B3 | Shift Handoff Wizard | 3 | 3 | Time Sinker | 70 Core | Cut | Saves 6.8 min/day but on handoff, not compliance; would split a 2-engineer team. |
| B4 | Mobile-First Coordinator Dashboard | 2 | 5 | Time Sinker | 20 Adjacent | Cut | Coordinator persona and a full platform rebuild; at Effort 5 it would tie up the 2-engineer team far longer than B1a. |
| B7 | Contextual AI ETA Display | 2 | 3 | Time Sinker | 10 Explore | Cut | 11% adoption signals low pull; ETA does not touch compliance completion or time. |
| B8 | Fleet Analytics Manager View | 2 | 4 | Time Sinker | 20 Adjacent | Cut | Exec persona; does nothing for drivers' close-out friction. |

_Quadrant rule: Value 4–5 = high; Effort 1–2 = low. Quick Win = high value / low effort · Major Project = high value / high effort · Fill-In = low value / low effort · Time Sinker = low value / high effort._

### Now

_Capacity: 2 eng + 1 designer + 1 CS lead. The build has no fixed length and ends when B1a launches to the variant drivers in the 3 pilot accounts. B6a is built in the same period but stays off until after the final readout. The pilot runs from launch until the end-of-quarter decision, with an early check at pilot week 4. One major project v1 + one quick win that moves the primary metric._

- **B1a · One-Click Compliance Checklist v1 (Major Project, 70 Core)**
  - **What ships:** a single-screen compliance close-out that replaces the current multi-screen flow, with cost and invoice fields pre-filled from the delivery record and editable by the driver; behind a feature flag for a random half of drivers in the 3 pilot accounts (the other half is the control group and keeps today's flow); completion % and step time are logged for both groups.
  - **When it is done:** build is done when B1a is live for the variant drivers in the 3 pilot accounts (pilot day 1); early-check readout at end of pilot week 4 (see Decision timeline) showing completion %, median step time, and a CS-lead audit spot-check of pilot records against the finance Google Sheet.
- **B6a · Compliance-incomplete nudge (Quick Win, 20 Adjacent)**
  - **What ships:** a push alert sent when a driver closes a delivery with compliance incomplete, deep-linking straight into the B1a screen; compliance flags only (route-change alerts stay in B6c).
  - **When it is done:** built during Now but held off for all drivers until the B1a final readout, so the test measures B1a alone. After the readout it gets its own test on drivers who have B1a (alert → completed-compliance conversion; Dispatch Board task time ≤ +5%), and joins the B1 rollout only if it raises completion. If B1a slips, B6a is the first thing cut, not the instrumentation.

### Next

- **B1 · Compliance Checklist full rollout (absorbs B6):** extend B1a to all accounts if the pilot clears ≥60% completion and ≤5 min with audit pass rate held, adding the B6a nudge if its own test after the pilot shows it raises completion.
- **B1b · Smart pre-fill expansion:** auto-derive the remaining compliance fields from route and invoice data (rules-based) to push step time toward the 3.0-min benchmark.

_There is no separate quick win in Next: the backlog's only Quick Win (B6a) is built in Now, tested after the B1a pilot, and its rollout is folded into B1._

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
| B4 | Mobile-First Coordinator Dashboard | Time Sinker: wrong persona (coordinators) and Effort 5, a rebuild that would tie up the 2-engineer team far longer than B1a. |
| B7 | Contextual AI ETA Display | Time Sinker: 11% adoption shows low demand, and ETA has no path to compliance completion or time. |
| B8 | Fleet Analytics Manager View | Time Sinker: exec persona; adds nothing to driver close-out and competes for the same 2 engineers. |

### Now lane mix (70 / 20 / 10)

**Now lane mix: 67% Core / 33% Adjacent / 0% Explore by effort (B1a = 4, B6a = 2); 50 / 50 / 0 by item count.** This is the closest the lane rules allow: Now holds at most two items, so it can cover at most two buckets. The 10% Explore allocation is deferred, not dropped: no Explore item reached Value 4, so the Explore bet (B1x) sits in Later and is decided at the week-4 pilot readout.

## PRD snippets

_The key elements of your simplified PRD._

### B1a · One-Click Compliance Checklist v1

**Author:** Me · **Status:** Draft · **Target:** High-Fidelity Prototype

> **Design principle:** "One-click" only counts if the driver *knows* it worked. Confirming the save is part of the core feature, not polish.

#### 1. The big picture

**Vision.** Every RouteLogic driver closes a delivery's compliance in the app, on one screen, and knows it was saved.

**Press release.**

*RouteLogic drivers close compliance in one screen.* Today a driver closing a delivery at the end of a shift faces 3 extra screens for every compliance field. So they skip the checks (cost and invoice included) and re-enter them later in a Google Sheet that finance reconciles by hand. Only 48% of closed deliveries reach a completed compliance record in the app, and the step takes 11.3 minutes against a 3.0-minute best-in-class benchmark. From this pilot, closing a delivery opens a single compliance screen with cost and invoice already filled in from the delivery record. Every check is one tap, and one button completes it.

*No more "did it save?"* On weak signal, uploads used to fail silently, which is why drivers kept a paper or spreadsheet backup. Now every submit ends in a clear "Saved" or a clear "Not saved, retry", and the driver's answers are never lost. At the end of the shift the driver sees exactly which deliveries still need compliance and clears them before leaving. Finance gets complete records instead of a sheet to reconcile.

**Success metrics.**

| Type | Metric | Baseline → target | Decision rule (final decision after 1 quarter) |
|---|---|---|---|
| Primary | % of closed deliveries with compliance completed in the app | 48% → 60–65% | ≥60% and ≤5 min: scale (B1) · 52–60%: iterate · <52% or any accuracy drop: kill/pivot |
| Primary (time) | Median compliance step time (screen open → saved) | 11.3 min → ≤5 min | Same rule as above |
| Guardrail | Compliance record accuracy: audit pass rate | ≥ current rate (baseline not given in the exercise; set it from the pilot week-1 CS-lead spot-check) | Any drop: pause the flag and review pre-fill |

**Comparison:** every metric is measured for variant and control drivers in the same 3 accounts over the same period, and results are read as variant vs control.

**Decision timeline.**
- **Pilot week 4, early check** (4 weeks of live data). Confirm tracking works: completion %, step time and save failures are logged for every delivery. Confirm guardrails hold: the CS-lead audit spot-check passes, and Dispatch Board / Route Optimizer task time is up by no more than 5%. Stop the pilot early only if a guardrail breaks or completion is still at or below the 48% baseline. Otherwise keep it running: 4 weeks of data is too little for the final call.
- **Pilot week 6 checkpoint.** If completion has not moved above 52%, revisit the full design of the workflow and iterate.
- **End of quarter (counted from launch), final decision.** Apply the rule in the table above: ≥60% and ≤5 min → scale (B1); 52–60% → iterate; <52% or any accuracy drop → kill/pivot.

#### 2. The details

**User stories.**

1. **As a** driver closing a delivery, **I want** the compliance checks to open right there with cost and invoice already filled in, **so that** I finish them in one go instead of 3 extra screens per field.
   - The compliance screen opens on "Close delivery", with no menu in between.
   - Cost and invoice show the delivery record's values and are editable.
   - All checks and fields fit on one scrollable screen; there is no "Next" button.
   - Pilot median step time is ≤5 min (baseline 11.3).
2. **As a** driver on weak signal, **I want** to know for certain whether my compliance was saved, **so that** I don't keep a Google Sheet "just in case".
   - "Saved" appears only after the record is stored, with the time it was saved.
   - If saving fails, "Not saved" and a "Retry" button appear on the same screen, and every answer stays filled in.
   - An unsaved delivery stays in the pending list.
3. **As a** driver at the end of my shift, **I want** to see which of today's deliveries still need compliance, **so that** I clear them before I leave instead of reconstructing them later.
   - The list shows today's deliveries with a counter ("3 of 12 pending").
   - One tap on a pending delivery opens its compliance screen.
   - When the counter reaches 0, the list says the shift is complete.

**Screens to build (exactly 3).**

| # | Screen | UI elements |
|---|---|---|
| 1 | **Entry point: Today's deliveries** | Header with driver and date · pending counter ("3 of 12 pending") · delivery rows (ID, address, status chip: *Open*, *Compliance missing*, *Complete*) · "Close delivery" button on open rows · "Complete compliance" button on *Compliance missing* rows · "all done" state when the counter is 0 |
| 2 | **Feature core: Compliance (one screen)** | Back ("Later", leaves the delivery pending) · delivery ID and address · Yes/No toggles for each check · Cost field (pre-filled, labelled *From delivery record* or *Edited*) · Invoice number field (same labels; *Missing from record* when empty) · inline error under any field left unanswered or invalid · step timer · one "Complete compliance" button with a "Saving…" state · "Not saved, retry" banner on failure |
| 3 | **Success: Saved confirmation** | ✓ "Saved to RouteLogic at HH:MM" · delivery summary (ID, cost, invoice, checks answered) · step time against the ≤5-min target · remaining counter · "Next pending delivery" button · "Back to today's list" button |

**Functional requirements (from Must have).**

1. **FR1. Entry:** the compliance screen opens in 0 extra taps from "Close delivery" (no menus).
2. **FR2. One screen:** every check plus the cost and invoice fields are completed on a single screen, with 0 navigations to other screens.
3. **FR3. Pre-fill:** cost and invoice are copied from the delivery record for 100% of deliveries where the value exists. They stay editable. A missing value is left empty and flagged, never estimated.
4. **FR4. One tap per check:** each check is answered with 1 tap (Yes or No).
5. **FR5. One action to complete:** a single "Complete compliance" button. A missing or invalid field shows an inline error under that field on the same screen, with 0 new screens.
6. **FR6. Saved means saved:** "Saved" is shown only after the record is stored. A failure shows "Not saved" plus "Retry", keeps every answer, and allows 0 false "Saved" confirmations. The button is disabled while saving, so a double tap creates one record.
7. **FR7. Instrumentation:** every delivery in both groups (variant and control) logs `compliance_completed_in_app` (true/false) and `compliance_step_seconds`, plus which group the driver is in. Step time adds up the time across every visit to the compliance screen, from first open to the confirmed save, so it doesn't restart after "Later" or a failed save. It also logs `save_failures` (count).
8. **FR8. Flag and randomization:** within the 3 pilot accounts, each driver is randomly assigned 50/50 to variant (feature on) or control (today's flow). Assignment is fixed for the whole pilot. Outside the 3 pilot accounts the feature is off.

**Smart behaviors.**

| Situation (if…) | Outcome (then…) |
|---|---|
| The driver taps "Close delivery" | The compliance screen opens with cost and invoice pre-filled and the step timer started |
| A value is missing from the delivery record | The field is empty and labelled *Missing from record*; the driver must type it in. Nothing is guessed |
| The driver changes a pre-filled value | The label switches from *From delivery record* to *Edited* (for audit review) |
| The driver taps Complete with a check unanswered, cost ≤0 or invoice empty | An inline error appears under that field; the screen doesn't change and nothing is saved |
| The save succeeds | Screen 3 shows "Saved to RouteLogic at HH:MM", and the pending counter drops by 1 |
| The save fails (no signal) | A "Not saved" banner and "Retry" appear; answers stay on screen and the delivery stays pending. "Saved" is never shown |
| The driver taps "Later" | The delivery stays *Compliance missing* in the list; partial answers are kept for this session, and the step timer pauses (it doesn't reset) |
| The last pending delivery is saved | The list shows "All 12 deliveries complete, you're done" |
| Compliance is saved for a closed delivery | *(Should 4)* Its "Compliance missing" badge on the Dispatch Board clears, with no added load time or steps. Off during the A/B test (dispatchers see both groups); switched on after the final readout. |

**Technical constraints (what not to build).**

- No external APIs or network calls; the save and its failure are simulated, with a "weak signal" switch.
- No login and no user accounts; one hard-coded driver and their 12 deliveries for today.
- In-memory state only: one state object, the plain-JS equivalent of `useState`. No backend, database or `localStorage`.
- One self-contained HTML file with inline CSS and JS and no libraries.

#### 3. The logistics

**Features out (from Won't have).**

- Smart or AI pre-fill of the other compliance fields (B1b / B1x).
- Approving several deliveries at once.
- The compliance-incomplete push nudge (B6a is held until after the A/B test).
- Step progress indicator (B5, cut).
- Any other change to Dispatch Board or Route Optimizer besides the badge (which stays off during the A/B test).
- Finance export or audit trail (B9).
- Admins editing which checks make up compliance.
- Fixing the mid-route crash from M2.
- Rollout beyond the 3 pilot accounts.

**Edge cases.**

- **Weak or no signal at submit:** "Not saved", Retry, answers kept, delivery stays pending (FR6).
- **Double tap on Complete:** the button is disabled during "Saving…", so only one record is created.
- **Value missing from the delivery record:** the field is empty and labelled; the driver must type it in.
- **Implausible edit (cost ≤0 or not a number):** inline error, no save.
- **Driver leaves mid-screen ("Later"):** the delivery stays pending and the answers are kept for the session; the B6a nudge is out of scope here.
- **App crash before saving:** unsaved answers are lost (the mid-route crash is out of scope). The delivery stays pending, so it's never silently counted as complete.
- **Safety and hallucination guard:** pre-fill only *copies* values that exist in the delivery record. It never infers, estimates or generates a value, and an untouched pre-filled value is labelled as such for audit. "Saved" is only ever shown after a confirmed write.

**Decision log.**

1. **Pre-fill copies the delivery record and nothing more; no smart or AI pre-fill in v1.** This keeps the build small enough for 2 engineers and protects the audit pass rate guardrail. Deriving values is B1b/B1x, and only once the pilot shows drivers trust pre-filled values.
2. **Save confirmation is a Must, not polish.** M2 showed uploads fail silently on weak signal. Without a reliable "Saved / Not saved", a failed submit looks like success, the in-app completion % undercounts, and drivers go back to the Google Sheet as a backup. That's the workaround this feature exists to remove.

**Evals.**

| # | Type | Target | How it's checked |
|---|---|---|---|
| 1 | Accuracy (safety trigger) | 0 false "Saved" confirmations: 100% of "Saved" messages match a stored record | Prototype: submit 10 times with weak signal on and off; pilot: compare save logs with records daily. Any mismatch pauses the flag |
| 2 | Time-on-task | Median compliance step ≤5 min in the pilot (baseline 11.3); in prototype tests, a driver completes one delivery unaided without asking for help | `compliance_step_seconds`; prototype step timer |
| 3 | Pre-fill accuracy (guardrail) | Audit pass rate ≥ current; pre-filled values that fail the CS-lead spot-check stay ≤2% *(proposed threshold, no baseline in the exercise)* | Week-4 CS-lead spot-check of pilot records against the finance Google Sheet |

## Wireframes / prototype

_A visual or interactive model of your proposed solution._

**Prototype:** [`04-roadmap/prototype.html`](prototype.html) (a single self-contained file; open it in any browser).

It shows a driver closing a delivery, completing compliance on one screen with cost and invoice pre-filled, and getting a definite "Saved" or a "Not saved, retry" (use the "Weak signal" switch).
