# AI Case Discussion Assistant — design note (future, optional; not in v5.0)
- Separate module or page; the quiz never depends on it and works fully offline without it.
- No API key may be placed in the HTML. Any AI call must go through a small server or a user-supplied key stored only on the user's device, with clear consent.
- Needs internet, has running cost, and answers can be wrong: label every answer "AI discussion aid, not advice", never use it to mark quiz answers.
- Privacy: tell users not to type real customer or patient details; send nothing automatically; store nothing.
- Scope: help a learner talk through a case (ask clarifying questions, list options and trade-offs) using the book's cases as context.
- Decision needed from you: who hosts it and pays for it.
