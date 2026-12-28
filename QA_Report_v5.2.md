# QA report — If a Banker Becomes a Doctor quiz, v5.2 (28 Dec 2026)
Environment: Playwright Chromium (headless) against a local web server, Linux. Not run on a real phone, not run on GitHub Pages. Script: `t30.py` (36 checks) plus earlier regression scripts t9, t10, t11, t13, t14, t15, t16, t20.

## Results (all executed)
| Area | Check | Result |
|---|---|---|
| Data | Counts 105 book / 143 Practical / 12 case steps / 18 Analytical / 40 Supplementary | PASS |
| Data | Unique ids; every question has 4 distinct non-empty options in EN and HI, text and explanation, valid answer index | PASS |
| Data | Book (105) and Practical (143) identical to source data files | PASS |
| Load | No JS errors on opening | PASS |
| Supplementary quiz | Opens with "Supplementary Question Bank" label; 40 distinct questions served; correct/incorrect stamps; final score equals correct picks (20/40) | PASS |
| Language | EN→HI→EN mid-feedback keeps the question and feedback | PASS |
| Dashboard | Supplementary attempts 40, correct 20, Book attempts 0 (no double counting); first-time user shows dashes, no NaN/undefined | PASS |
| Confidence | Events stored only when a choice was made (8 of 40); knowledge attempts unchanged by confidence | PASS |
| Notebook | 20 wrong answers stored; survive reload | PASS |
| Persistence | Reload and theme switch keep data | PASS |
| Backup | Download has app tag and `bdq_` keys only; reset needs two confirmations; restore returns all 40 attempts | PASS |
| Invalid backups | Wrong app tag, not JSON, foreign keys, broken value: all rejected with a message, existing data untouched | PASS |
| Corrupted storage | **FAIL on first run** (crash). Fixed in v5.1; rerun PASS (app loads, dashboard opens) | PASS after fix |
| Storage full | Quiz keeps working when writes are refused | PASS |
| Layout | No sideways scroll on Home, Studio, Analytical, Dashboard, Notebook, Trainer and quiz at 360×800, 390×844, 430×932, 768×1024, 1366×768, 1920×1080 and landscape 800×360, 844×390 | PASS |
| Offline | Service worker registered; reload works offline after a first visit; supplementary quiz plays offline (localhost only) | PASS |
| Regression | Modes, case studies, leadership quiz, Clinic Rounds, scorecard tier, praise/balloons, charts, Studio/Notebook/Trainer: no errors | PASS |

## Added in v5.2 (all executed, 21 checks, `t31.py`: 21 PASS, 0 FAIL)
| Area | Result |
|---|---|
| Mode names for modes 19–23 defined in EN and HI (a missing name was found and fixed) | PASS |
| Retention: first answers recorded; due after 2 days; retention mode serves them; Day-1 results stored; not counted twice; Day-7 stage later due; dashboard figures (60% original, 100% Day 1, kept 3, improved 2) | PASS |
| Group session: 12 participants × 10 questions; report average, gaps (5 flagged), over-limit taps blocked, personal stats untouched | PASS |
| Case decision lens: 8 prompts, EN and HI | PASS |
| End screen certificate preview present; certificate image downloads; wording has no competence claim; browser print to A4 PDF produces a PDF | PASS |
| Supplementary bank: correct option unique-longest in ≤15 of 40 (14) | PASS |
| Re-run: t30 (36), t9, t10, t11, t13, t14, t15, t16, t20 | PASS |

## Bugs found
1. Corrupted/edited local storage crashed the app (`h.map is not a function`). Fixed.
2. Supplied question bank: 38 of 40 answers were "B". Fixed by shuffling positions.
3. Supplied Q21 was multiple-select, which the app cannot score. Adapted to single answer.
4. Supplied bank: correct option longest in 35 of 40. Reduced to 14 in v5.2 by trimming and lengthening wording.
5. v5.1: Analytical mode name missing (could show "undefined"). Fixed in v5.2.

## Not tested / not done
- Real Android or iPhone devices; live GitHub Pages; install-to-home-screen.
- Printed layout on real paper and certificate appearance on phones were not inspected.
- Screen reader and full keyboard-only walkthrough; contrast measurement.
- Hindi quality of the 40 new translations (needs a native reader).
- Retention was tested by moving stored dates back, not by waiting real days. Group report was tested with scripted taps; the printed report layout was not inspected on paper. The case decision lens is generic prompts, not per-case worked answers.
- Native share and WhatsApp share not tested (not available in headless Chromium here; WhatsApp is blocked from this environment).
- Only the Analytical set (18) was judged for reasoning depth; the 40-question bank contains Easy recall items, so it is not presented as "analytical".
