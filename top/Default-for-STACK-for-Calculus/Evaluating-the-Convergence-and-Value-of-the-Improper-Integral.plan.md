GOAL (non-negotiable): The student evaluates ∫ from a to ∞ of c/x^n dx exactly and says whether it converges or diverges. Behaviour unchanged; only bugs fixed.

STRUCTURE (non-negotiable): Two parts, unchanged. Part 1: value of the integral (expression). Part 2: dropdown convergent/divergent. Graded independently.

RANDOMIZATION (negotiable): Unchanged. c=1..10, n=2..6, a=1..5, upper limit infinity, dropdown order shuffled. All variants converge (left as is; bug fixes only).

ANSWER TESTS (negotiable): Unchanged. Part 1 accepts any equivalent form of the exact value. Part 2 accepts the correct option.

FEEDBACK (negotiable): Part 1 keeps its reversed-limits branch (wrong answer: integral from inf to a, i.e. the negative of the right value; score 0, existing hint). Part 2: no feedback beyond right/wrong. Silent marks: allowed. Fixes: in the worked solution replace undefined {@b@} with t; add missing braces so first integral lower limit is {{@lower_lm@}}; check it reads correctly on several variants. Correct the comment labelling the mistake check as "node 2". Fix the test case to use ta_1 and first(mcq_correct(ta_4)); it must pass. Rewrite the stored description to match the question (improper integral of c/x^n over [a, inf) with convergence judgement), removing the inverse-trig text.

PRT/QTEST SUGGESTIONS: (none)

REFERENCE POINTERS:
STACK_question_admin/Testing.md
Authoring/Question_note.md

ADDITIONAL LANGUAGES: (none)
