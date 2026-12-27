# Financial Calculator: calculation audit
27 December 2026. File audited: v8.22 as uploaded. Corrected file: v8.23 (`financial-calculator.html`, quiz bundle v4.5.2). Method: each calculation function was run in a browser with fixed inputs and compared with an independent formula. This is a logic check of the code; the screen layout, file import (CSV/XLSX/PDF) and voice features were not tested because the test workspace blocks the online libraries they need.

## Checked and correct (matched the reference to the paisa)
- Standard EMI, monthly and quarterly (₹10 lakh, 9%, 60 months: ₹20,758.36; closing balance 0, principal repaid sums to the loan).
- Equal-principal repayment (first and last instalment).
- Moratorium, interest accrued (capitalised: ₹10,61,520.15 after 6 months at 12%) and interest paid (₹60,000), with the EMI re-computed on the right balance.
- Slab-wise EMI (first-month interest ₹3,833.33 on ₹6 lakh across 7%/8%/9% slabs; closing balance 0).
- Quarterly/half-yearly principal schedule with actual-day interest (four quarters matched to the paisa), and the equated-instalment solver (closing balance 0).
- Reverse solvers: EMI for a balance, tenure for an EMI (60 months returned for the 60-month case).
- FD cumulative monthly, quarterly, half-yearly and yearly (₹1 lakh at 8%: ₹1,48,594.74 for 5 years quarterly), quarterly payout (₹2,000) and monthly payout (discounted rate, ₹653.59).
- SIP (₹5,000 for 60 months at 12%: ₹4,12,431.83; matches the annuity-due formula).
- Bank statement interest, deposit and loan accounts (daily product x slab rate / 365; ₹251.23 and ₹3,808.22 matched), slab allocation, and monthly slab breakdown adding up to the month's interest.
- Bank reconciliation statement formula and the two-pass matching.
- SHG grading: Grading I and II each total 100 marks; grade bands A 80+, B 70+, C 60+.
- Ask-me EMI helper (same figure as the EMI calculator).

## Errors found and fixed in v8.23
1. **Recurring Deposit overstated.** Every instalment in a quarter earned a full quarter's interest. Now an instalment earns for the months it is held (3, 2, 1), compounded quarterly. ₹1,000 x 12 months at 7%: was ₹12,534.27, now ₹12,462.41 (textbook formula ₹12,462.13). Five more cases are within 0.01% of the textbook formula.
2. **FD simple interest in months** used 30.4368-day months. 12 months at 8% on ₹1 lakh gave ₹8,005.30; now ₹8,000.00.
3. **Age calculator** gave a negative day for some month-end dates (31 Jan 2024 to 1 Mar 2024 showed 1 month, -1 days). Now 1 month 1 day. Other dates unchanged (for example 15 May 1990 to 27 Dec 2026 still 36 y 7 m 12 d).

## Left as is: please decide
- **Simple calculator percent.** "200+10%" returns 200.1 and "100-20%" returns 99.8 (the % is treated as 0.10 / 0.20). Pocket calculators return 220 and 80. "200*10%" = 20 is right. Tell me if you want the pocket-calculator behaviour.
- **Prepayment (reduce tenure) and floating-rate scenario B.** Interest still to pay is instalment x whole instalments less the balance, so it is overstated by up to one instalment, because the last instalment would be smaller. Labelled "approximately" on screen.
- **Bank statement interest divides by 365 even in a leap year.** This is stated in the app, but a bank using 366 will show a small difference.
- **Slab interest is progressive** (each slice of the balance at its own rate), not the whole balance at one rate. This is how the app describes it; make sure it matches the bank's practice for the account.
- **SHG lending velocity** gives top marks only when the ratio is strictly above 1.5 (exactly 1.5 gets 15 of 20). Confirm against the NABARD/NRLM wording.
- **FD in days with compounding:** the last part-period earns simple interest (₹1,09,073.57 against ₹1,09,068.51 if compounded continuously for 400 days). Normal bank practice.
