GOAL (non-negotiable): Edit the existing question so the student integrates e^(a·x) with respect to x, for a negative whole number a, keeping the 1/a factor and giving an antiderivative with a constant. Fix the grading so that correct answers are no longer marked wrong because the model answer used for grading contained +c.

STRUCTURE (non-negotiable): Single part with one algebraic input (ans1) and one grading tree (prt1). The question text, input name and tree name stay as they are. The title changes from "Evaluate the Integral by Power Rule" to "Evaluate the Integral of an Exponential (e^(ax))".

RANDOMIZATION (negotiable): The variable stays x. The multiple a (rdm) is drawn as a distinct negative integer from -2 to -7 (previously -3 to -6), so p = e^(a·x). This was my choice and the user hasn't confirmed it.

ANSWER TESTS (negotiable): The grading target (ta1) becomes the plain antiderivative int(p,v) with NO +c. The input's model answer (tans) stays int(p,v)+c so students are shown it. Node 0 uses the Int test with respect to x: any equivalent antiderivative with any constant letter scores 1. If node 0 fails, check whether ans1 is a correct antiderivative with the constant missing (the derivative of ans1 equals p, and the student's answer is not an Int pass). That scores 0.5 with a hint about the constant. This is my choice (the user was asked about 0, half or full marks and didn't say). Then keep the existing wrong-answer checks for 1/a missing and for e^x. Form only: allowed is not needed.

FEEDBACK (negotiable):
- Correct: the existing green tick and "Correct answer, well done."
- Missing +c, e.g. `e^(ax)/a`: 0.5 marks, hint: "Your antiderivative is correct, but an indefinite integral needs a constant of integration, + c."
- `rdm*p`, i.e. e^(ax) with the 1/a factor missing: 0 marks, hint: the integral of e^(ax) is (1/a)e^(ax)+c; you appear to have left out the 1/a factor.
- `exp(v)`, the multiple dropped (e^x): 0 marks, hint reworded: "The integrand is {@p@}; you appear to have integrated e^x, ignoring the coefficient {@rdm@} in the exponent."
- Worked solution: keep it, name the method (by inspection: the derivative of e^(ax) is a·e^(ax), so divide by a). Display 1/a as a fraction without "1/-3", e.g. -(1/3) or \frac{1}{-3} formatted properly.
- Question note: fix the mismatched delimiters (\( ... \) throughout).

PRT/QTEST SUGGESTIONS: Give every test case an expected score. Cases: model answer with +c (score 1); the model answer with a different constant letter, e.g. +k (1); no +c (0.5); rdm*p+c (0); exp(v)+c (0); 0 (0).

REFERENCE POINTERS (optional):
Authoring/Answer_Tests/Calculus.md
Authoring/Potential_response_trees.md
Authoring/Feedback.md

ADDITIONAL LANGUAGES (optional): (none)
