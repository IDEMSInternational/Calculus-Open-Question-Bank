GOAL (non-negotiable): Edited question: the student evaluates the improper integral of c/x^n from a to infinity (exact value) and says whether it converges or diverges. Change = bug fixes only; behaviour unchanged.

STRUCTURE (non-negotiable): Two parts on one screen, graded independently: part 1 an algebraic input for the exact value (inf/minf may be typed by students who think it diverges; keep that note); part 2 a dropdown Convergent / Divergent / "Divergent and convergent" (shuffled).

RANDOMIZATION (negotiable): Unchanged: numerator 1..10, exponent 2..6, lower limit 1..5, upper limit infinity, dropdown order shuffled. Every variant converges; leave as is.

ANSWER TESTS (negotiable): Unchanged. Part 1: equivalent to the exact value; if not, check the reversed-limits value (integral from infinity to a), score 0 with hint. Part 2: chosen option equals the correct one.

FEEDBACK (negotiable): Unchanged feedback. Fixes:
1. Worked solution: replace undefined {@b@} with t.
2. Worked solution: fix missing braces in the first integral's lower limit, i.e. \int_{{@lower_lm@}}.
3. Test case: use the real variables ta_1 and ta_2 and the correct dropdown value (mcq_correct(ta_4)[1] style) so it passes with full marks on both parts.
4. Correct the feedback-variable comment "node 2" to node 1.
5. Replace the stored description (inverse trig/substitution) with one matching the question: improper integral c/x^n from a to infinity, value and convergence verdict.
Silent marks: allowed.

PRT/QTEST SUGGESTIONS: (none)

REFERENCE POINTERS (optional):
Authoring/Inputs/Multiple_choice_input.md
STACK_question_admin/Testing.md

ADDITIONAL LANGUAGES (optional): (none)
