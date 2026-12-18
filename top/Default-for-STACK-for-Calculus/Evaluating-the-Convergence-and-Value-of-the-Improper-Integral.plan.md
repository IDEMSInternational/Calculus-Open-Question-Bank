GOAL (non-negotiable): The student evaluates the improper integral of c/x^n from a to infinity (exact value) and says whether it converges or diverges. This edit changes no behaviour: it fixes bugs only.

STRUCTURE (non-negotiable): Unchanged. Two parts on one screen, graded independently: (1) algebraic input for the exact value, (2) dropdown Convergent / Divergent / "Divergent and convergent".

RANDOMIZATION (negotiable): Unchanged. Numerator 1..10, exponent 2..6, lower limit 1..5, upper limit infinity, dropdown order shuffled. Every variant converges (left as is by choice).

ANSWER TESTS (negotiable): Unchanged. Part 1: equivalent to the exact value (inf/minf stay in the note for students who think it diverges). Part 2: chosen option equals the correct one.

FEEDBACK (negotiable): Unchanged in behaviour. Part 1 keeps the reversed-limits branch (the value of the integral with the limits swapped, i.e. the negative of the answer, score 0, hint to see the worked solution). Silent marks: allowed. Fixes:
1. Worked solution: replace the undefined {@b@} with t.
2. Worked solution: add the missing braces in the first integral's lower limit ({{@lower_lm@}}).
3. Test case: use the real variables ta_1 and ta_2, and a correct dropdown answer, so it passes.
4. Feedback variables comment: the reversed-limits check is labelled node 2 but is node 1; correct it.
5. Question description: replace the inverse-trig/substitution text with one matching this question (improper integral of c/x^n over [a, infinity), value and convergence).

PRT/QTEST SUGGESTIONS: (none)

REFERENCE POINTERS (optional):
Authoring/Inputs/Multiple_choice_input.md
Authoring/Question_note.md

ADDITIONAL LANGUAGES (optional): (none)
