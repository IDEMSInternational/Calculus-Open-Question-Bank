GOAL: The student evaluates the improper integral of c/x^n from a to infinity, giving the exact value, and says whether it converges or diverges.

DESCRIPTION: The student sees one integral with limits a to ∞ and the integrand c/x^n. It has two parts on one screen.
- Part 1 is an algebraic input for the exact value. A note tells students to type ∞ as inf and -∞ as minf.
- Part 2 is a dropdown to complete "Therefore, the integral is …". The options are Convergent, Divergent and "Divergent and convergent", in shuffled order.

STRUCTURE: Two independent parts, each with its own grading tree and no follow-through. Part 1 is the exact value. Part 2 is the convergence verdict.

RANDOMIZATION: The numerator c is 1..10, the exponent n is 2..6 and the lower limit a is 1..5. The upper limit is always infinity. The order of the dropdown options is shuffled. Every variant converges, so the correct verdict is always "Convergent". The worked solution is the same for every variant.

ANSWER TESTS:
- Part 1 accepts any form equivalent to the exact value, which is the limit as t→∞ of F(t)-F(a). If the answer is not equivalent, a second check compares it with the reversed-limits value, which is the negative of the model answer. A match scores 0 and gets a hint.
- Part 2 checks that the chosen option equals the correct option.

FEEDBACK:
- Correct answers on either part get "Correct answer, well done."
- Part 1: the answer -(model answer), meaning F(a)-F(b) instead of F(b)-F(a), scores 0. It is told this is the wrong order and is pointed to the worked solution.
- Part 1: any other wrong answer gets only the generic "Incorrect answer". Silent marks are allowed.
- Part 2: a wrong option gets only the generic "Incorrect answer". Silent marks are allowed.
- The worked solution replaces ∞ with a parameter t. It then gives the antiderivative, evaluates it from a to t, takes the limit, and states the verdict and the exact value.

IMPLEMENTATION NOTES:
- The worked solution had an undefined {@b@}, which is now t. A missing brace in the first integral's lower limit was also fixed.
- The reversed-limits mistake is now `mistake_1: -ta_1`, which is simpler than the earlier `int(fx, upper_lm, lower_lm)`. The feedback-variable comment now says node 1.
- The first node-1 version used `+`/`-` score modes, which meant the build could not derive an expected score and its qtest for this route failed. Node 1 now uses plain scores of 0.
- The qtests use the real variables ta_1 and the dropdown correct value via mcq_correct(ta_4). There is also a test for the reversed-limits route.
- The stored question description (the "inverse trigonometric/substitution" text) could not be changed by the Author because it has no field for it. It is still wrong and should be replaced by hand with: "Improper integral of c/x^n from a to infinity: exact value and convergence verdict."
- The students' findings ask for more specific hints, for example for a forgotten 1/(n-1) factor or for typing inf. These are outside the unchanged-behaviour scope and were not added.

KEYWORDS: improper integral, convergence, divergence, p-integral, power function, integration, calculus, first-year university

QUALITY: 3. It works and every variant grades correctly, but only one mistake has a hint and the stored description is still wrong.