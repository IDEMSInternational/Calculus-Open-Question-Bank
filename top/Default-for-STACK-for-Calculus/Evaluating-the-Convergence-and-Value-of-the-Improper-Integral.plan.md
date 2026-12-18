GOAL (non-negotiable): The edited question still has the student evaluate ∫ from a to ∞ of c/x^n dx (exact value) and say whether it converges or diverges. This change fixes bugs only; behaviour stays the same.

STRUCTURE (non-negotiable): Two parts on one screen, graded independently: part 1 an algebraic input for the exact value; part 2 a dropdown (Convergent / Divergent / "Divergent and convergent", order shuffled). No follow-through.

RANDOMIZATION (negotiable): Unchanged: numerator c = 1..10, exponent n = 2..6, lower limit a = 1..5, upper limit always ∞, dropdown order shuffled. Every variant converges (known, left as is).

ANSWER TESTS (negotiable): Unchanged. Part 1: equivalent to the exact value; otherwise check for the reversed-limits value (∫ from ∞ to a), 0 marks plus hint. Part 2: chosen option equals the correct one. Keep the inf/minf note in the question text: it is there for students who wrongly think the integral diverges.

FEEDBACK (negotiable): Unchanged feedback behaviour (reversed-limits hint on part 1; nothing more on part 2). Silent marks: allowed. Fixes:
1. Worked solution: replace the undefined {@b@} with t.
2. Worked solution: add the missing braces in the first integral's lower limit, \int_{{@lower_lm@}}^{{@upper_lm@}}.
3. Test case: use the real variables ta_1 and ta_2 (not ta1/ta2) and the correct dropdown value (mcq_correct(ta_4)[1]), so it passes as expected.
4. Feedback variables comment: relabel the reversed-limits check from "node 2" to the right node.
5. Question description: replace the inverse-trig/substitution text with one that matches this question (improper integral of c/x^n, convergence and value).

PRT/QTEST SUGGESTIONS: (none)

REFERENCE POINTERS (optional):
Authoring/Question_note.md
Authoring/Potential_response_trees.md

ADDITIONAL LANGUAGES (optional): (none)
