# Changelog

## v5.3 (28 December 2026) — service worker cache `bdq-v5-3`
- **Bug fix (Supplementary Question Bank):** in v5.2 the shortened correct answers of questions 4029–4035 had slipped one place, so each showed the next question's answer (for example, 4031 on product suitability showed "Validate the data…"). All seven now show their own answer again, in English and Hindi. Answer letters were not affected.
- **Book references from the V70 book:** each of the 105 book questions now shows its book page after the answer (for example "Reference: Chapter 8 · The Right Dose… · book page 67"), and the Doctor's Prescription shown after a wrong Practical answer gives its page.
- **Chapter titles:** the chapter list and the question screen now show each chapter's title as printed in the book's contents (English in both languages).
- **Read aloud:** long answers and explanations are spoken in short parts, so phones no longer stop half-way through a long passage.
- `Book_Quiz_Questions_and_Answers.pdf` rebuilt as Version 5.3 with chapter titles and a book page for every answer.
- All 105 book questions and 35 Doctor's Prescriptions were checked against the V70 book: no answer or explanation changed. No Practical item, case step or Analytical item changed.

## v5.2 (28 December 2026) — service worker cache `bdq-v5-2`
- **Bug fix:** the Analytical Thinking mode name was missing in v5.1 (it could show as "undefined" in results and history). Fixed and tested.
- **Retention check (Day 1, Day 7, Day 30):** each question's first answer is remembered; after 1, 7 and 30 days it becomes due again. A reminder card in the Learning Studio and the dashboard counts what is due, and "Retention Check" (new mode 23) serves up to 10 due questions. Dashboard shows original accuracy, accuracy at each stage, kept / declined / improved counts and chapters to revise. Reminders are inside the app only; no notifications.
- **Group quiz and training report** (Trainer mode, new): pick a set, enter the number of participants, tap how many chose each option for each question, then get a report with group average, scores by area, chapter-wise results, learning gaps (under 50%) with the most common wrong answer, and Print. Stored separately (`bdq_grp`, `bdq_gpeople`) and never added to personal progress. Individual names are not collected.
- **Case Clinic decision lens:** after each case-study answer, an expandable list of eight reflection prompts (problem, facts, missing information, alternatives, risks, consequences, prudent approach, lesson) with a note that many decisions have no single perfect answer. Generic prompts, not new case content.
- **Supplementary bank wording:** the correct option was the longest in 35 of 40 questions. Correct options were shortened and some wrong options lengthened (meaning unchanged; English and Hindi). Now 14 of 40 in English.
- No book question, Practical item, case step, answer or explanation changed.

## v5.1 (28 December 2026) — service worker cache `bdq-v5-1`
- **Supplementary Question Bank**: the 40 questions from the supplied developer document (ids 4001–4040, source labels Q01–Q40 kept), English and Hindi, shown on the Analytical Thinking screen as a separate section with Easy / Medium / Advanced filters, Trainer mode set, dashboard bar and notebook support. Labelled supplementary, not book text.
  - Answer keys: the supplied document had 38 of 40 correct answers in position B. Option positions were shuffled once (now A 11, B 11, C 9, D 9); True/False items keep their order.
  - Q21 was multiple-select; the app supports single answers, so it was reworded to "Which does NOT, by itself, help…" (answer D) and is marked adapted.
  - Hindi translations were written for this release and need a native-speaker check.
- **Confidence analysis**: share of correct answers given confidently / with uncertainty, confident and uncertain errors, overconfidence and underconfidence rates, an earlier-vs-recent trend, and a one-line revision hint (needs 10 answers with a confidence choice).
- **Bug fix (found by testing)**: corrupted or hand-edited browser storage (for example a damaged progress or history entry) stopped the app with a JavaScript error. Stored data is now type-checked and cleaned on start; invalid entries are ignored instead of crashing.
- No book question, Practical item, case step, option, answer or explanation changed (checked against the source data files).

## v5.0 (28 December 2026) — service worker cache `bdq-v5-0`
Phase 1 of the "Interactive Learning and Analytical Platform" upgrade. No book question, Practical item, case, answer or explanation changed.
- **Learning Studio** (new home button): 12 cards (Book Quiz, Practical Clinic, Analytical Thinking, Case Study and Decision Clinic, Chapter-wise Learning, Learning Intelligence Dashboard, Wrong Answer Notebook, Confidence Assessment, Revision and Mastery, Final Assessment, Trainer and Group Mode, About the Book), **Case of the Day**, role and level settings.
- **Analytical Thinking Challenge**: 18 new supplementary items (6 Basic, 6 Advanced, 6 Expert), English and Hindi, each with an explanation of why the other options are weaker and a takeaway. Clearly labelled supplementary and awaiting K. K. Gupta's review. Roles only reorder them; nothing is locked.
- **Confidence check** (Confident / Fairly confident / Unsure), optional and switchable; four groups: Strong understanding, Needs reinforcement, Possible misconception, Learning gap. Uncertainty is never penalised.
- **Wrong Answer Notebook**: question, your answer, correct answer, explanation, confidence, wrong attempts; leaves after two correct answers; "Practise these" quiz.
- **My Learning Intelligence Dashboard**: totals, accuracy, Book / Practical / Analytical / Decision scores, radar, confidence accuracy, chapter map, strong and weak chapters, trend, revision need, progress, print. Marked as measured on this device, not real-life competence.
- **Backup, restore and reset** of all progress (JSON file, validated before restore).
- **Trainer and Group Learning Mode**: large-text presentation with reveal-answer, no scoring, arrow-key navigation.
- Language switch keeps the current question and feedback. New modes 19 (Analytical), 20 (Trainer), 21 (Notebook practice).
- Deferred to later phases: full redesign of the home page into 12 cards, Final Exam variants, group quiz scoring, per-question enrichment for book questions (the book has one explanation per question), AI Case Discussion Assistant (design note only).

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
