GOAL (non-negotiable): Bug-fix edit of an existing question. The student evaluates an improper integral of c/x^n from a to infinity (exact value) and says whether it converges or diverges. The question's behaviour does not change.
STRUCTURE (non-negotiable): Unchanged: two parts on one screen, graded independently. Part 1 is the exact value, part 2 is a dropdown (Convergent / Divergent / "Divergent and convergent").
RANDOMIZATION (negotiable): Unchanged: numerator 1..10, exponent 2..6, lower limit 1..5, upper limit infinity, dropdown order shuffled. (Every variant converges; accepted for this round.)
ANSWER TESTS (negotiable): Unchanged. Part 1: equivalent to the exact value; reversed-limits mistake (value of the integral from infinity to a) scores 0 with the existing hint. Part 2: chosen option equals the correct one.
FEEDBACK (negotiable): Keep the reversed-limits hint. Fixes to the worked solution: replace the undefined {@b@} with t, and add the missing braces in the first integral's lower limit so it renders correctly. Fix the test case so it uses the real variables (ta_1 and the correct option from ta_4) and passes. Correct the mistaken comment in the feedback variables ("node 2" should be node 1). Replace the stored description, which wrongly talks about inverse trig and substitution, with one matching the question. Keep the inf/minf note: it lets a student who wrongly thinks the integral diverges type inf. Silent marks: allowed.
PRT/QTEST SUGGESTIONS: (none)
REFERENCE POINTERS (optional): Authoring/Potential_response_trees.md
ADDITIONAL LANGUAGES (optional): (none)
