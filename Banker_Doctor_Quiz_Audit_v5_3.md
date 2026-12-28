# Audit: If a Banker Becomes a Doctor – Book Quiz (live v5.2 → v5.3)

28 December 2026 · for Anil Sharma (not for the repository)

Checked against: the attached book file IF_A_BANKER_BECOMES_A_DOCTOR_V70.pdf (367 pages) and the live repository as uploaded at 10:45 IST today (v5.2).

## 1. Content check against the V70 book

| Bank | Items | Result |
|---|---|---|
| Book questions | 105 (3 per chapter) | Every answer key and every explanation found in the V70 text. No error. |
| Doctor's Prescriptions | 35 | All match the book word for word. |
| Practical Clinic | 143 | All 33 calculation items recomputed (MPBF Methods I and II, DSCR, current ratio, TOL/TNW, turnover method, drawing power, cash budget, operating cycle, project cost): all correct and consistent with Chapters 7 and 8. Not book text; still awaiting K. K. Gupta's review. |
| Case Studies | 3 cases, 12 steps | Figures correct (cost ₹100 lakh, DSCR 1.28, peak deficit ₹65 lakh at end of June). |
| Analytical Thinking | 18 | Keys sound. Supplementary, awaiting review. |
| Supplementary Question Bank | 40 | **7 wrong correct-answer texts (fixed in v5.3, see below).** |

## 2. Bug found and fixed

**Supplementary questions 4029–4035 showed the wrong correct answer.** When v5.2 shortened the correct options, the new wording for these seven slipped by one question. Example: 4031 (a customer asks for an unsuitable product) showed "Validate the data and investigate before using judgement", which is the answer to 4032. The letter of the answer was right, so the score counted, but the text a learner saw as "correct" was nonsense for that question, in English and Hindi. v5.3 restores each question's own answer in shortened form.

## 3. Improvements in v5.3

1. **Book page on every book question:** after answering, the reference line now reads, for example, "Reference: Chapter 8 · The Right Dose… · book page 67". The Doctor's Prescription shown after a wrong Practical answer gives its page too.
2. **Chapter titles:** the chapter list and the question screen show each chapter's title exactly as in the V70 contents page. English titles are shown in Hindi mode too, since there are no verified Hindi titles.
3. **Read aloud in short parts:** long answers are spoken sentence by sentence, so phones don't stop half-way.
4. **Q&A PDF rebuilt** (Version 5.3, 44 pages) with chapter titles and the book page beside every answer.

No book question, explanation, Practical item, case step or Analytical item was changed (checked by comparing the data in v5.2 and v5.3).

Two choices I made that you can reverse: chapter titles were earlier held back "until verified titles are supplied"; I took them from the V70 contents. Page numbers assume the printed book has the same pages as the V70 file.

## 4. Tests run (headless Chromium, local server)

- Every mode, English and Hindi: Quick, Chapter (all 35), Full test, Daily 5, Doctor's Diagnosis, Practical (10 / 35 / all), Mixed (10 / all 248), Leadership, three Case Studies, Clinic Rounds, Analytical (all levels), Supplementary (all levels), Weak-area, Notebook practice, Previously answered. Choosing every keyed answer scored full marks in all 127 runs; the correct answer appeared in the feedback every time.
- Wrong answers: correct answer and reason spoken, in English (en-IN) and Hindi (hi-IN), now in short parts.
- Upgrade: progress made in v5.2 (stats, notebook, history, supplementary attempts) carried into v5.3 on the same site. A v5.2 backup file restores into v5.3.
- Offline: after a first visit, the app reloaded and a quiz played with the network switched off.
- Layout: no sideways scrolling on any screen, both languages, at 320, 360, 390, 430, 768, 1366 wide and landscape 844×390.
- No JavaScript errors.

**Not tested:** real Android or iPhone, the live GitHub Pages site after upload, install to home screen, real phone voices, printing on paper.

## 5. Possible errors in the book (nothing changed; for you to decide)

1. **ISBN on the copyright page (p. 2 of the V70 file):** it gives 978-81-6744-794-4. You confirmed on 28 December 2026 that the correct ISBN is 978-81-6297-786-6, which the quiz, its PDFs and the README already use. The book file is the one to correct.
2. **Case study number, p. 77:** Chapter 9's case study is numbered "Case Study 7.1".
3. **About the Co-author, p. 34:** says "Anil Sharma is a retired General Manager of Central Bank of India". You prefer "Former General Manager", which is the wording the book uses for K. K. Gupta in the Concluding Message (p. 28).

## 6. Suggestions not done

- Case 1, Step 3: wrong option A reads "0.90, since profit alone is 10 against debt service of 11"; the 11 does not come from the case. It is a wrong option, so the score is right, but "0.50, since profit after tax alone is 10 against debt service of 20" would read better. Changing it also means updating the Practical PDF and the review sheet.
- Practical Clinic: the correct option is the longest one in 54 of 143 items (chance would be about 36). This can let a reader guess.

## 7. Files for the repository (v5.3)

Replace: `index.html`, `sw.js`, `CHANGELOG.md`, `README.md`, `Book_Quiz_Questions_and_Answers.pdf`. All other repo files stay as they are.
