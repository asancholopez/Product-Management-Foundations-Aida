# GTM Strategy & Success Dashboard

> **Module 6 · ★ Deliverable 6.** Repo file `06-launch/gtm-and-dashboard.md` — part of your submission.
> Do the lab in the **Module 6 · Exercise Guide** (linked from the Module 6 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It becomes the **GTM Strategy & Success Dashboard** slide of your Module 6 final deck.

## Go-to-market summary

**RouteLogic (B2B) · One-click compliance checks for fleet drivers.** An engagement launch to fix check drop-off, so drivers start and complete compliance checks in the app.

- **Launch size:** Tier M, Targeted. 25 existing accounts, about 500 active drivers. No direct revenue; the value is less compliance-gap risk at renewal for 10 named accounts. Earned activity is deferred to a Tier S proof-point push after 30 days of results.
- **Audience:** fleet drivers (primary, they act). Ops teams: fleet managers, dispatchers and supervisors (secondary, they get drivers to act). Finance and Audit are informed only, at the end of week 4.
- **Channels:** all owned, in this order:
  1. CS/Support enablement (week 1)
  2. Ops email, web console banner and "Tell your drivers" message, plus CSM 1:1 calls to the 10 renewal accounts (week 2 Mon)
  3. Driver in-app prompt on the check screen after a delivery, never while the vehicle is moving (week 2 Wed)
- **Strategy:** reach drivers through the people who direct their work, then prompt them at the moment of the check. Hold the launch to before/after metrics with pre-agreed actions and a feature-flag pause.

## Success dashboard

| KPI | Baseline | Target | Measurement window |
|---|---|---|---|
| Check completion rate (completed ÷ started) | 48% | 53% (+5 pp) | Day 14 after launch |
| Deliveries closed in-app with a completed check | 18% | 33% (+15 pp) | Day 14 after launch |
| Check start rate (share of deliveries with a check started) | ≈38% | ≈62% | Day 14 after launch |
| Completion rate, 10 renewal accounts | per account | ≥53% | Day 14 after launch |
| Drivers who used one-click at least once (leading) | 0% | ≥20% | Day 3 |
| Median time to complete a check (leading) | [X] s | ≤10 s | Day 3 |
| Guardrail: delivery close time | current | rises no more than 5% | Days 1–14 |
| Guardrail: flagged-check rate | [X]% | stays ≥50% of baseline | Days 1–14 |
| Guardrail: feature support tickets | 0 | <35 in total, ≤10 a day | Days 1–14 |

---

## Full launch plan

### Goal

Engagement. More drivers start and complete compliance checks in the app.

### Audience

- **Primary:** fleet drivers at 25 existing accounts (500 active drivers) who complete deliveries in the app.
- **Secondary:** Ops teams (fleet managers, dispatchers, supervisors) at those accounts, who tell drivers to use one-click checks and follow up on incomplete ones.
- **Informed only:** Finance and Audit, who get a note with the day-14 results at the end of week 4.

### Launch tier

Tier M, Targeted. Existing customers only. No direct revenue.

Expected value: less compliance-gap risk at renewal for 10 named accounts, chosen as those renewing within 6 months that either have check drop-off above 60% or have raised a compliance gap (list owned by [CS lead]). Success for these accounts: completion rate at or above 53% by day 14, which becomes a talking point for the CSM at renewal.

### Owners

Each activity has one owner.

- **Mary (PM):** the plan, go/no-go, in-app trigger spec and copy, CS/Support enablement session, metric review, pause decision (within 24h), week-4 readout.
- **John (Eng):** build, feature flag, rollback, tracking, data pulls on days 3, 7 and 14.
- **Victoria (PMM):** Ops email, web console banner, "Tell your drivers" message, help article and FAQ, Finance/Audit note.
- **[CS lead]:** the 10-account list and the CSM 1:1 outreach.

### Budget

$0 in cash, owned channels only. Time: about [X] days each from Victoria and John, plus CSM time for 10 accounts.

### Timeline

| When | What | Owner |
|---|---|---|
| Week 1 Wed | Tracking confirmed. Baselines recorded: 48% completion and 18% closed with a check (last 30 days, 25 accounts), plus flagged-check rate and median check time | John |
| Week 1 Thu | CS/Support enablement session, help article and FAQ shared | Mary, Victoria |
| Week 1 Fri | Go/no-go. If QA isn't signed off, the whole launch slips one week | Mary |
| Week 2 Mon | Ops email, web console banner and "Tell your drivers" message sent. CSMs call the Ops lead at each of the 10 accounts | Victoria, [CS lead] |
| Week 2 Wed | Feature on and driver prompt live. The prompt shows only on the check screen after a delivery, never while the vehicle is moving | John |
| Weeks 3–4 | Monitoring: day 3, 7 and 14 checks | Mary, John |
| Week 4 Fri | Readout (before/after comparison, no control group), post-launch decision, Finance/Audit note | Mary, Victoria |

### Early warning and actions

- **First use by day 3:**
  - 10–19%: CSMs nudge the Ops leads at the bottom 5 accounts.
  - Under 10%: change the in-app trigger or copy, and CS escalates to all Ops leads.
- **Completion under +1 pp versus baseline by day 7:** it's a usability problem, not awareness. Find the step where drivers drop off in the check and fix it.
- **Any guardrail breach:** Mary decides within 24h whether to pause, and John switches off the feature flag.
  - Flagged-check breach: the rate falls below 50% of its own baseline for 2 days in a row (a sign of rubber-stamping).
  - Support breach: more than 10 feature tickets in any single day.

### Open values to fill before go/no-go

- Flagged-check baseline rate: [X]%
- Today's median check time: [X] s
- People-days for Victoria and John: [X]
- [CS lead] name and the 10-account list
