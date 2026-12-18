GOAL (non-negotiable): Edited question: the student recognises the limit definition of the derivative at a point. Given f(x) = c*x^n and a point a, they choose which difference-quotient limit equals f'(a). The change is a rebuild that checks and fixes the tests; the maths and pedagogy stay the same.

STRUCTURE (non-negotiable): One part with one multiple-choice (radio) input and one grading tree. The student chooses one of four limit expressions: the correct one plus three distractors drawn from five. The question text, options, distractor set and worked solution are unchanged.

RANDOMIZATION (negotiable): Unchanged. The coefficient c is 3..10, the power n is 2..6 and the point a is 2..5. Three of the five distractors are chosen at random, and the order of the four options is shuffled.

ANSWER TESTS (negotiable): Unchanged. The check compares the chosen option's key with the key of the correct option, and a right answer scores 1. Keep the existing test 1, where the student picks the correct option, expecting score 1 and the correct outcome. Add test 2, where the student picks a wrong option that is always shown on the variant (for example first(mcq_incorrect(ta))), expecting score 0 and the wrong outcome. Do not use a fixed distractor key, because the distractors shown vary by variant. Run all tests on every deployed seed and report any failure message exactly.

FEEDBACK (negotiable): Unchanged. A right answer gets "Correct answer, well done." A wrong answer gets the existing generic feedback, which restates the definition and shows the correct limit. Silent marks: allowed. The worked solution is unchanged. If the tests show a problem, fix the minimum needed and say what was fixed.

PRT/QTEST SUGGESTIONS: Test 2: pick an incorrect option that is shown, expecting score 0 and the wrong outcome note.

REFERENCE POINTERS (optional):
Authoring/Inputs/Multiple_choice_input.md
STACK_question_admin/Testing.md

ADDITIONAL LANGUAGES (optional): (none)
