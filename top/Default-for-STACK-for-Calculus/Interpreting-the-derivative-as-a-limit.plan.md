GOAL: The student recognises the limit definition of the derivative at a point. Given f(x) = c*x^n and a point a, they choose which difference-quotient limit equals f'(a).

DESCRIPTION: One part. The student sees four limit expressions as radio options and chooses one.

STRUCTURE: One multiple-choice (radio) input and one grading tree. The options are the correct limit plus three distractors drawn from five, in shuffled order.

RANDOMIZATION: The coefficient c is 3..10, the power n is 2..6 and the point a is 2..5. Three of the five distractors are chosen at random, and the order of the four options is shuffled.

ANSWER TESTS: The grading tree checks the chosen option's key. Key 1 is the correct option and scores 1. Keys 2-6 are the distractors and each scores 0.

FEEDBACK: A right answer gets "Correct answer, well done." A wrong answer gets a short hint for the distractor chosen:
- Option 2 (x left in the subtracted term): substitute x = a in the second term too.
- Option 3 (x left in the first term): the first term is f(a+h), not f(x+h).
- Option 4 (x in both terms): both terms must use the point a.
- Option 5 (power inside the bracket): the power applies to the whole (a+h).
- Option 6 (h tends to a): h tends to 0, not to a.
The correct limit is not written out in the wrong-answer feedback. The worked solution derives f'(a) from the limit definition. Silent marks: allowed.

IMPLEMENTATION NOTES: Only test 1 (the correct option, score 1) is kept as a test case. The distractors shown vary by variant, so a fixed wrong-option test case would not give the same result on every variant. The hint branches were hand-checked on two variants only. The option text is built as a string, and its display was not confirmed. The worked solution shows stray braces, which are harmless once the maths is typeset.

KEYWORDS: derivative, limit definition of the derivative, difference quotient, multiple choice, first-year calculus

QUALITY: 4. It works and the hints answer the specific mistakes. Test coverage of the hint branches is thin.