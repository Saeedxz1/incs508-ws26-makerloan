**Prototype demo video:** https://drive.google.com/file/d/1GqbxKwm0p1fjLY-Ck0aq07g7uncu3NhY/view?usp=drivesdk
# incs508-ws26-makerloan

**Course:** INCS508 Requirements Engineering, Winter 2026 — German International University
**Assigned case:** **MakerLoan** — Equipment Loans for a University Makerspace
**Milestone:** 1 (Iteration 1, branch `Itr1`) — SRS and vibe-coded prototype

## Team members

| # | Student ID | Full name | GitHub username |
|---|---|---|---|
| 1 | 10004611 | Ahmed Mohamed | Askary1 |
| 2 | 10000885 | Saeed Mahmoud | Saeedxz1 |
| 3 | 10003458 | Ahmed Walid | AhmedWalid778 |
| 4 | 10001636 | Jana Harfouche | janaharfoucheee |

## Contents of this submission

```
README.md              this file (case and team)
AI-USE.md              log of AI usage (SRS and prototype)
M1/
  SRS.md               Software Requirements Specification: 5 features (F1–F5), 15 requirements (R01–R15), PDRE
  prototype/           vibe-coded prototype (index.html, styles.css, app.js, README.md)
```

## What was built
- **`M1/SRS.md`** follows the IEEE-830-based template (Week 7) and applies PDRE (Week 8). It has exactly **5 features** (F1–F5) and **15 requirements** (R01–R15). Each requirement has a unique ID, one feature, a classification (FR / NFR / C), traceability to the MakerLoan case description (Section 7.1) and to the prototype (Section 7.2). Appendix D documents the PDRE checks.
- **`M1/prototype/`** is a no-build web prototype that demonstrates all five features and all fifteen requirements, with a "Show requirement tags" switch that labels each UI element with its requirement ID.

## How to run the prototype
```bash
cd M1/prototype
python3 -m http.server 8000     # then open http://localhost:8000
```
(or double-click `M1/prototype/index.html`). The full demonstration script, the list of demo accounts and the requirement-by-requirement walkthrough are in [`M1/prototype/README.md`](M1/prototype/README.md).

## Feature overview
| Feature | Requirements |
|---|---|
| F1 Equipment Catalog and Availability | R01, R02, R03 |
| F2 Reservations | R04, R05, R06 |
| F3 Desk Check-out and Check-in | R07, R08, R09 |
| F4 Safety Briefing and Access Control | R10, R11, R12 |
| F5 Overdue Follow-up and Manager Reporting | R13, R14, R15 |

## Team review (Milestone 1)
Each member reviews one or two features: reads each feature's section of `M1/SRS.md` against the case description, runs its demo steps from `M1/prototype/README.md`, then fills in their own row(s) below and commits it from their own GitHub account. "Findings" records anything wrong or unclear, or "none".

| Member | Feature | SRS section | Demo steps | Reviewed on | Findings |
|---|---|---|---|---|---|
| Saeed Mahmoud | F1 (R01–R03) | 4.1 | 2, 3, 16 | 2026-11-28 | R01–R03 trace to the case (CX1, CX2, PR1, PR2, IS1, IS2); each states one need and has a testable fit criterion. Demo steps 2, 3 and 16 pass in an automated browser run. Minor: in R03, "any other user" should read "other borrowers", since borrowers see their own loans. R02 is shown only between tabs of one browser (prototype limit, noted in the prototype README). |
| Ahmed Mohamed | F2 (R04–R06) | 4.2 | 4, 6, 12 | 2026-11-30 | R04–R06 trace to the case (PR2, IS3, DLO3, DLO6, CX4, SH3, Q2) and support BG2. Minor: R04's fit criterion does not test the return-date limit (BR-02/BR-01), an overlap with a loan (only with a reservation) or the 14-day boundary, and it expects "the reason shown" although the statement does not require a reason. R05 says "one reservation" but its fit criterion says "creates 5 reservations"; the fit criterion expects "3 available" but the prototype shows "Only 3 units are available in … Nothing was reserved."; R05 does not state that the BR-02 window and the briefing check apply, although the prototype applies both and Appendix D.2 says R04 and R05 share BR-02. R06 notifies the borrower but Section 7.1 does not cite DLO9; its fit criterion does not test that a reservation is not released before 24 h and does not name the notification channel. Demo step 4 reserves ML-0011 for Mona, which makes the step 7 check-out of ML-0011 to l3001 fail unless the demo data is reset. |
| Saeed Mahmoud | F3 (R07–R09) | 4.3 | 7, 8, 11 | 2026-11-30 | Demo steps 7, 8 and 11 pass as described. R07–R09 trace to the case (PR0, PR1, CX3, SH2, IS4, DLO2, DLO10, Q2, Q3); each has a testable fit criterion. Minor: R07's fit criterion covers students, lecturers and in-makerspace items but not staff (14 days, BR-01). R07 does not say that an item already on loan or waiting for inspection is refused, although the prototype refuses it. R08 says "a staff member" clears the inspection flag without naming the roles (the prototype allows assistants and the manager). |
| Ahmed Walid | F4 (R10–R12) | 4.4 | 1, 5, 9, 10 | 2026-11-30 | Demo steps 1, 5, 9 and 10 pass as described. R10–R12 trace to the case (PR4, SH4, DLO5, Q4; K1, SH7, DLO8). Minor: R10 combines three needs (record a briefing, who may record, validity period), and no requirement says how the safety officer designates assistants. R11's fit criterion expects the message "no valid briefing for Power tools" but the prototype shows "has no valid safety briefing for Power tools", and it does not test VR headsets. R12's "a disabled account cannot sign in" cannot be shown in the simulated prototype. Demo step 5 should name the drill ML-0023, since reserving ML-0022 would block the check-out in steps 9–10. |
| Jana Harfouche | F5 (R13–R15) | 4.5 | 13, 14, 15 | 2026-11-28 | Demo steps 13, 14 and 15 pass as described. R13-R15 trace to the case (PR3, IS5, IS6, DLO4, DLO7, Q3, Q6). Minor: R13's fit criterion repeats the BR-05 numbers and omits the no-reminder case for loans under 24 h; R14 does not say how the manager is notified or how part days overdue are counted; R15 does not define which loans count as "returned late" for a chosen period. |

**Follow-up (2026-11-30):** the findings above were addressed in `M1/SRS.md` (R03–R08, R10, R11, R13–R15, BR-04, Section 7.1, new open point T8 in Appendix C, Appendix D.2) and in the demo script `M1/prototype/README.md` (steps 5 and 7, list of prototype limits). Two points stay as limits of the simulated prototype and are listed there: R02 is shown only between tabs of one browser, and a disabled university account (R12) cannot be shown.
