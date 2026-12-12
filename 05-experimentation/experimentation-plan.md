# Experimentation Plan

> **Module 5 · ★ Deliverable 5.** Repo file `05-experimentation/experimentation-plan.md` — part of your submission.
> Do the lab in the **Module 5 · Exercise Guide** (linked from the Module 5 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It becomes the **Experimentation Plan** slide of your Module 6 final deck.

## Overview

A driver-randomized A/B test of One-Click Compliance Checklist v1 (B1a) in the 3 pilot accounts, run for one quarter from launch. It tests whether replacing the multi-screen compliance close-out with one pre-filled screen that confirms every save gets drivers to complete compliance in the app instead of re-entering it in the finance Google Sheet. B1a is tested alone: the B6a nudge and the Dispatch Board badge stay off in both arms until after the final readout.

## What you're testing

| Element | Detail |
|---|---|
| Hypothesis under test | We believe that replacing the multi-screen compliance close-out with a single pre-filled screen that confirms every save (B1a) will lead drivers on long, high-volume routes to complete compliance in the app instead of skipping it and re-entering it in the finance Google Sheet. We'll know it worked when in-app compliance completion by end of shift rises by at least 5 pp vs a randomized control (baseline 48%), without lowering the audit pass rate by more than 2 pp. Final decision one quarter after launch. |
| Experiment design (A/B, etc.) | A/B, 50/50, randomized by driver within the 3 pilot accounts (assumed ~300 drivers, ~150 per arm); assignment fixed for the whole quarter. **A (control):** today's multi-screen flow. **B (variant):** B1a only: single compliance screen, cost and invoice pre-filled, one-tap checks, one-action save with "Saved" / "Not saved, retry" (PRD screens 1–3, FR1–FR6). Two-sided α = 0.05, 80% power, MDE +5 pp. |
| Primary metric | % of closed deliveries with compliance completed in the app by the end of the same shift, variant vs control. Baseline 48%. |
| Guardrail metric | 1) Audit pass rate on a fixed random audit sample of closed deliveries per arm: variant no more than 2 pp below control. 2) 0 false "Saved" confirmations (save logs vs stored records, checked daily). 3) Dispatch Board / Route Optimizer task time no more than +5% vs control. Any breach pauses the flag. |
| Decision rule (ship / kill / pivot) | Evaluated one quarter after launch, driver-level analysis. **Scale** to full rollout (B1) if the lift is ≥ +12 pp vs control (≈60%) with the 95% CI excluding 0, variant median step time is ≤ 5 min, and every guardrail holds. **Iterate** if the lift is significant and between +4 and +12 pp, with every guardrail holding. **Kill / pivot** if the lift is < +4 pp or not significant, or any guardrail is breached. |

## Details

**Timeline (counted from launch = pilot day 1).**
- **Pilot week 1:** CS-lead audit spot-check sets the audit baseline in both arms.
- **Pilot week 4, early check:** confirm instrumentation (group and events present on ≥98% of deliveries) and guardrails. Stop early only for a guardrail breach or broken instrumentation, never for a positive result.
- **Pilot week 6, checkpoint:** if the lift vs control is below +4 pp (variant at or under ~52%), start redesign work. The live variant stays unchanged until the final readout, so the test stays valid.
- **End of quarter:** final readout and decision.

**Sample and power.**
- Randomization and analysis unit: the driver. Assumption: ~300 drivers across the 3 accounts (~150 per arm); the exercise gives no driver count.
- With 150 drivers per arm, and driver-level completion rates varying by 15–20 points, the test detects about +5 to +6.5 pp. Using each driver's pre-launch completion rate as a covariate (CUPED) brings this to +5 pp or lower.
- The 1,569 deliveries per arm that independent deliveries would need are reached within the first days; drivers, not deliveries, limit this test.
- If the pilot accounts have fewer drivers, the MDE rises to about +8–10 pp. In that case, add pilot accounts rather than run a test that can't detect the effect.

**Secondary metrics.**
- Median compliance step time, from first open to confirmed save, including return visits (baseline 11.3 min, target ≤5 min). Part of the Scale rule.
- % of closed deliveries that also appear in the finance Google Sheet (from finance).
- Deliveries closed in the app per driver per day, to check the denominator doesn't shift.
- Segment: drivers with the longest routes or most deliveries per shift (the M2 persona).
- Early warning for rushed submits: % of submits with every pre-filled value untouched, completed in under 20 seconds (proposed threshold).

**Held constant in both arms.** Same build (only the B1a flag differs); same 3 accounts and weeks; same compliance rules; same delivery records; no B6a nudge and no Dispatch Board badge; Route Optimizer and Dispatch Board unchanged; "Close delivery" flow unchanged; no extra training; finance Google Sheet still available; mid-route crash unchanged; the same instrumentation in both arms.

**Known risks.**
- Drivers and dispatchers are shared across arms (the drivers' WhatsApp group, the same dispatchers), so some control drivers will hear about B1a. This shrinks the measured difference, so a significant result is conservative.
- The mid-route crash still loses unsaved answers for long-route drivers, the persona most likely to benefit.

## Findings & decision _(after running it)_

_Not run yet._
