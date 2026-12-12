# PRD & Prototype Sprint

> **Module 4 · Lab 2.** Repo file `04-roadmap/prd-and-prototype.md` — part of your submission.
> Do the lab in the **Module 4 · Exercise 2 Guide** (linked from the Module 4 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It deepens the top feature from your `roadmap-prd-prototype.md` and feeds the **Roadmap, PRD & Prototype** slide of your Module 6 deck.

## Responses

- **The "Now" feature I'm scoping (name + one-line core description):** **B1a · One-Click Compliance Checklist v1.** Closing a delivery opens a single compliance screen, with cost and invoice pre-filled from the delivery record, one-tap checks, one button to complete, and a definite "Saved" or "Not saved, retry". It goes behind a flag for a random half of drivers in the 3 pilot accounts; the other half is the control group.
- **My finalized Must-Haves (after overriding the AI):** 
  1. One compliance screen per delivery, with no steps or screens in between.
  2. Opens directly from delivery close-out, no menus.
  3. Cost and invoice pre-filled from the delivery record, and editable.
  4. Compliance checks as one-tap Yes/No toggles.
  5. Save in one action, with errors shown next to the field on the same screen.
  6. A visible "saved" confirmation on every submit, and a clear "not saved" plus "retry" if it fails. *My override:* the AI had this as a Should; I promoted it.

  Launch conditions (kept outside the Must list): feature flag with drivers randomly split 50/50 into variant and control in the 3 pilot accounts, and per-delivery tracking of in-app completion and step time for both groups. My second override: I moved a compliance badge on the Dispatch Board from Won't to Should, so dispatchers can chase missing compliance before finance has to. The badge stays off during the A/B test, because dispatchers see both groups' deliveries.
- **What I demoted from Must → Should/Won't, and why:** The test was: if I remove it, can the driver still complete compliance in the app in ≤5 min? If yes, it's not a Must.
  - **End-of-shift list of incomplete deliveries → Should.** Drivers can complete each delivery from close-out; the list only speeds up catching up.
  - **Marker on untouched pre-filled vs edited fields → Should.** It protects the audit guardrail, not the primary metric.
  - **Feature flag and tracking → launch conditions.** They're needed to run and measure the pilot, but give the driver nothing.
  - **Offline queue → Could.** Must 6 (a visible "not saved" with retry) already stops silent data loss.
  - **Smart/AI pre-fill → Won't.** It aims at the 3.0-min benchmark, not my ≤5-min target, and it's B1b/B1x in the roadmap.
  - **Approving several deliveries at once → Won't.** It invites confirming without checking and puts the audit pass rate at risk.
- **One thing my PRD makes explicit that a vague brief would have missed:** "One-click" only counts if the driver knows it worked. A brief like "make compliance one-click" only measures speed. But M2 shows uploads fail silently on weak signal, so a failed save looks like success: the in-app completion % undercounts, finance finds gaps, and drivers go back to the Google Sheet as a backup. My PRD makes confirming the save part of the core feature (Must 6 and FR6, with 0 false "Saved" as an eval), not polish.
- **Where the prototype revealed a gap in my PRD logic (what I updated):** The step timer. My first PRD measured step time from "screen open → saved", per visit. In the prototype, tapping "Later" or failing a save and coming back restarted the timer at 0, so the slowest deliveries looked fastest: the opposite of what the 11.3 → ≤5 min metric needs. I updated FR7 so step time adds up across every visit from first open to the confirmed save, and added a `save_failures` count. The prototype now does the same.
- **My shareable prototype URL:** https://github.com/asancholopez/Product-Management-Foundations-Aida/blob/main/04-roadmap/prototype.html (download the file and open it in any browser).
