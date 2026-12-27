# Changelog

## v4.5.3 (27 December 2026) — service worker cache `bdq-v4-11`
- `financial-calculator.html` v8.24: new "🔠 Figures" button next to Dark mode cycles Normal, Large and Extra large for the result figures, table figures and the simple-calculator display. The choice is remembered on the device and works in dark mode.
- No quiz question, answer or calculation changed; no calculation changed in the calculator.


## v4.5.2 (27 December 2026) — service worker cache `bdq-v4-10`
- `financial-calculator.html` updated from v8.22 to **v8.23** after a calculation audit (see Financial_Calculator_Calculation_Audit.md):
  - Recurring Deposit: each instalment now earns interest only for the months it is held in the quarter (was a full quarter for every instalment, overstating maturity by about 0.6%; e.g. ₹1,000 x 12 months at 7% now ₹12,462.41, was ₹12,534.27).
  - FD simple interest for tenures in months: now uses months/12 (was 30.4368-day months, overstating by about 0.07%).
  - Age calculator: month-end dates no longer give a negative day (31 Jan to 1 Mar now 1 month 1 day).
- No quiz question, answer or calculation changed.


## v4.5.1 (27 December 2026) — service worker cache `bdq-v4-9`
- The Financial Calculator (your v8.22 file, unchanged) is now part of the repo as `financial-calculator.html`; the home-screen and Calculation Lab buttons open it from the same site instead of the old external link. It needs internet for Chart.js, SheetJS, PDF.js and Google Fonts, so it is not available offline. Its own saved data uses different storage names from the quiz.
- No question, answer or calculation changed.


## v4.5 (27 December 2026) — service worker cache `bdq-v4-8`
- New: link to the companion "Financial Calculator" app (Loan/EMI, FD/RD/SIP, bank statement interest check, bank reconciliation, SHG grading) on the home screen and at the bottom of the Calculation Lab, English and Hindi. It opens in a new tab and needs internet; it is not copied into this app and not cached offline.
- No question, answer or calculation changed.


## v4.4 (27 December 2026) — service worker cache `bdq-v4-7`
- Result screen: score ring (green correct, red wrong, grey skipped) with a legend.
- Dashboard: chapter map (35 coloured tiles: not tried, below 60%, 60% or more; book questions), Book vs Practical accuracy bars, and a 7-day activity chart of questions answered.
- All new graphics are drawn in-app (no images, no internet), English and Hindi, and fit a 360 px phone.
- No question, answer or calculation changed.


## v4.3.1 (27 December 2026) — service worker cache `bdq-v4-6`
- Correct answer now also shows a praise badge ("Excellent!", "Well done!", "Correct!", "Brilliant!", "Spot on!"; Hindi: शाबाश!, बहुत बढ़िया! and others) along with the floating balloons. The first question of a quiz always says "Excellent!".
- Phones set to "reduce motion" get the praise badge without the moving balloons.
- New home-screen button "Celebration: On/Off" to switch the effect off.
- No question, answer or calculation changed.

## v4.3 (27 December 2026) — cache `bdq-v4-5`
- Coloured balloons float up after every correct answer (skipped on "reduce motion").

## v4.2.1 (27 December 2026) — service worker cache `bdq-v4-4`
- Case Studies: the "only/केवल" cue removed from 11 wrong options (options only; questions, answers and calculations unchanged).
- Calculation Lab: drawing-power note added (before deducting unpaid stock creditors, as per bank policy; may overstate).
- Dashboard strong/needs-improvement/chart labels and Revision "Previously completed" now say "book questions" (they count the 105 book questions only).
- README cache name corrected; Practical PDF cover and review sheet dated 27 December 2026, Version 4.2.1.
- No question, answer letter or calculation changed.

## v4.2 (27 December 2026) — service worker cache `bdq-v4-3`
- Version number now shown in the footer ("Updated 27 December 2026 · Version 4.2"), in the feedback report header and in the PDFs.
- New: Calculation Lab (sliders for MPBF Methods I and II, DSCR with a fall-in-cash test, drawing power, seasonal cash-budget peak, turnover method). Marked illustrative; real limits follow the bank's current policy and RBI instructions.
- New: Prescription Pad on the result screen (weak chapters as diagnosis, three actions, review date; shareable or downloadable image).
- New: Clinic Rounds (mode 18): the same 10 questions (5 book + 5 practical) for everyone in a given ISO week; best score kept on the phone.
- Daily 5 is now 4 book + 1 practical. Weak chapters and the Weak-topic quiz now count Practical items too.
- Certificate and scorecard show a tier: OPD (up to 10 questions), Ward Round (11 to 50), Full Clinic (more than 50).
- Timer label now says 45 seconds, 90 for calculation questions.
- Practical options: "only/केवल" cue removed from wrong options (one natural "only" remains in a correct option; four Hindi meaning-critical "not just" forms).
- Not done: Borrower's Mirror; Hindi Doctor's Prescriptions after wrong practical answers; chapter titles (these wait for K. K. Gupta).

# Change log
## 26 December 2026 (v4) — SUPERSEDED: the count of 114 below is out of date; current build is 143 practical + 12 case steps (see v4.1 and v4.2)
- Home screen, dashboard, revision due list, feedback, help, About the authors, font-size control, install button.
- Practical Clinic: 114 situations (89 practical + 25 leadership/empathy), spoken correct answer and reason after a wrong answer.
- Calculation questions: MPBF Methods I and II, turnover method, DSCR, TOL/TNW, cash budget, drawing power, project cost.
- Three Case Studies with linked questions.
- "From the book" Doctor's Prescription shown after a wrong practical answer.
- Hero banner, certificate with QR, scorecard image, offline support.
- Tested on desktop Chromium at phone size only. Not tested on real phones.
## Open items
Author review of all practical situations; eBook price and ISBN; permission for named quotations; phone tests.
## 27 December 2026 (v4.1, after audit)
- Counts stated everywhere as 105 book + 143 Practical Clinic = 248, plus 3 Case Studies of 4 steps (12 playable steps).
- Cueing repair: filler clauses removed from wrong options; correct options shortened so they are no longer the longest answer; Case Study answers now use A, B, C and D three times each.
- Wording fixes: turnover-method items marked indicative and subject to current policy; drawing power uses eligible stock/receivables; moratorium interest stated; securitisation recycles capital; Udyam items tell the reader to check the official portal; UPI fraud item names 1930 and cybercrime.gov.in.
- Hindi fixes: limitation period term, truncated option in one item, conformity wording.
- About the authors: K. K. Gupta's line now follows the book's author page (General Manager (Credit), Central Office). Please confirm with him.
- Timer is 90 seconds for calculation questions; Report-a-question accepts Practical and Case IDs.
- Service-worker cache name raised to bdq-v4-2 so phones fetch the new files.
- Case Studies added to the Part II PDF and to the author review sheet.
