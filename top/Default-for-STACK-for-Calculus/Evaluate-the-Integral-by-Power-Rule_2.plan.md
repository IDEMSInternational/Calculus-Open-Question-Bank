GOAL: Integrate e^(a·x) with respect to x for a negative whole number a. The student keeps the 1/a factor and gives an antiderivative with a constant of integration. Correct answers must not be marked wrong because the model answer contained +c.

DESCRIPTION: The student sees "Evaluate the Integral ∫ e^(a·x) dx" and one algebraic input (ans1). The input expects an expression, such as e^(a·x)/a + c. The input checks that the answer is in lowest terms and refuses decimals. There is one part only.

STRUCTURE: Single part with one algebraic input (ans1) graded by one tree (prt1). The title is still "Evaluate the Integral by Power Rule". It was meant to become "Evaluate the Integral of an Exponential (e^(ax))", but the Author could not change it. Edit it by hand.

RANDOMIZATION: The variable is x (v). The multiple a (rdm) is a negative integer drawn as -2-rand(6), so -2 to -7. p = e^(rdm·v). The worked solution is the same for every variant.

ANSWER TESTS:
- The grading target ta1 is int(p,v) with NO +c. The input's model answer tans is int(p,v)+c, so students are shown the constant.
- Node 0 uses the Int test with respect to x. Any equivalent antiderivative with any constant letter scores 1.
- Node 1 runs if node 0 fails. It checks whether diff(ans1,v) equals p, using the feedback variable noconst. If so, the antiderivative is correct but the constant is missing, and the answer scores 0.5.
- Node 2 checks whether diff(ans1,v) equals rdm·p (1/a missing). It scores 0.
- Node 3 checks whether diff(ans1,v) equals exp(v) (the coefficient dropped). It scores 0.
- Any other answer scores 0 with a generic hint.
- The nodes' AlgEquiv tests are in the XML but the plan did not name them.

FEEDBACK:
- Correct (1): "Correct answer, well done."
- Missing +c (0.5), e.g. e^(ax)/a: "Your antiderivative is correct, but an indefinite integral needs a constant of integration, + c."
- rdm·p + c (0): the integral of e^(ax) is (1/a)e^(ax)+c, and the 1/a factor was left out.
- exp(v) + c (0): the student integrated e^x and ignored the coefficient in the exponent. The hint shows the integrand.
- Any other wrong answer (0): "Not quite. Differentiate your answer and compare it with the integrand…" It says to divide by a and add a constant.
- The worked solution names the method: the derivative of e^(ax) is a·e^(ax), so divide by a. It shows the factor 1/a and the result.
- Each wrong answer carries the question's 0.1 penalty.

IMPLEMENTATION NOTES:
- Grading against a model answer with +c marked correct answers wrong. This is why ta1 (no constant) and tans (with constant) are separate variables.
- The Int test accepts any constant letter. Qtests 2, 7, 8 and 10 confirm that other letters and other forms keep full marks.
- Node numbering: node 2 is "1/a missing" and node 3 is "e^x". The reviewer's note prt1-3-T therefore means the 1/a-missing branch. Qtest 4 uses p+c, because rdm·p is a different expression from the one the review had in mind.
- The question note and the worked solution use consistent \( \) delimiters.
- The worked solution shows 1/rdm with {@1/rdm@} in parentheses. Check how it displays for negative a.
- Qtest observation, test 4: an earlier round entered c-7·e^(-7x), which STACK graded 0 through the final fall-through, not through node 2. It was meant as an example of "factor missing" but was not that mistake for this variant. Round 2 replaced it with p+c, which is the right case.
- Qtest 9 (answer times w) and qtest 6 (zero) both end at prt1-4-F, scoring 0.

KEYWORDS: indefinite integral, antiderivative, exponential function, e^(ax), constant of integration, integration by inspection, first-year calculus

QUALITY: 4. It works and tests its point, with targeted feedback for the common mistakes. The title is still the old one, and the 1/a display for negative a should be checked.