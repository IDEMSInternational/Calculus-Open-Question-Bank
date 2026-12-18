GOAL: Tests the multivariable chain rule. The student computes the elementary partial derivatives, then assembles dw/dt and dw/ds. This is an edited version of an existing question: the model answer for dw/dt is fixed and feedback is added.

DESCRIPTION: Ten parts, each an algebraic expression input. Parts 1-8 are the elementary derivatives dw/dx, dx/dp, dp/dt, dw/dy, dy/dp, dy/dt, dw/dz, dz/dt. Part 9 is dw/dt and part 10 is dw/ds.

STRUCTURE: Parts 1-8 are independent. Parts 9 and 10 are graded with follow-through. They get full marks if they are correct from the student's own answers to parts 1-8 (part 10 uses parts 4 and 7). The chain-rule formula is shown in the question text. Parts 9 and 10 are only graded when the earlier parts are answered; the teacher accepted this.

RANDOMIZATION: aa, bb, cc, dd, ee are non-zero integers in -5..5, drawn with rand_with_prohib. The function shapes are fixed: w=sqrt(x^aa+y^aa)+bb*z/y, x=sin(cc*p), y=bb*p+dd*t-ee*s, z=t^dd/s^aa, p=bb-aa*t.

ANSWER TESTS: Every part checks algebraic equivalence with the model answer. Parts 9 and 10 also check equivalence with the follow-through expression. The model answer for dw/dt has the second term dw/dy*dy/dp*dp/dt.

FEEDBACK: Parts 1-8 give a hint when the answer is 0. Parts 1, 4 and 7 give a hint when the answer is a different derivative. Each part also has a final hint that names the drawn function. Part 9 has a branch for a missing dp/dt factor in the second term, and a hint for the direct derivative diff(w,t). Part 10 has a hint for the direct derivative diff(w,s). The worked solution names the method: chain rule, summing over all paths.

IMPLEMENTATION NOTES: The follow-through and missing-dp/dt branches were not reached by the build's test cases. Parts 9 and 10 are not graded if parts 1-8 are blank.

KEYWORDS: chain rule, partial derivatives, multivariable calculus, first-year university calculus

QUALITY: 4. It works and teaches the chain rule with follow-through. Parts 9 and 10 depend on parts 1-8 being answered.