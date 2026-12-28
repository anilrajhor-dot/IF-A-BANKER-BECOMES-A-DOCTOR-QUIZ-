# QA report — If a Banker Becomes a Doctor quiz, v5.1 (28 Dec 2026)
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

## Bugs found
1. Corrupted/edited local storage crashed the app (`h.map is not a function`). Fixed.
2. Supplied question bank: 38 of 40 answers were "B". Fixed by shuffling positions.
3. Supplied Q21 was multiple-select, which the app cannot score. Adapted to single answer.
4. Supplied bank: the correct option is the longest in 35 of 40 questions (a guessing clue). **Not fixed** — needs the distractors rewritten, which I did not do without your approval.

## Not tested / not done
- Real Android or iPhone devices; live GitHub Pages; install-to-home-screen.
- Certificate image download, native share, WhatsApp share and A4 print layout were not re-tested in this release (only the earlier scorecard check). Print CSS for the dashboard was added but not inspected on paper.
- Screen reader and full keyboard-only walkthrough; contrast measurement.
- Hindi quality of the 40 new translations (needs a native reader).
- Requested but not built: Day 1 / Day 7 / Day 30 retention schedule, group quiz with a printable training report, extra Case Clinic fields (missing information, risks, consequences). Existing spaced revision (1/3/7/14 days) remains.
- Only the Analytical set (18) was judged for reasoning depth; the 40-question bank contains Easy recall items, so it is not presented as "analytical".
