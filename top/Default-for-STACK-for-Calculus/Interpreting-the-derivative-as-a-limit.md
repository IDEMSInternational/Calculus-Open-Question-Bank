# Metadata — Default-for-STACK-for-Calculus/Interpreting-the-derivative-as-a-limit.xml

Running record of every agent (and user) action on this question that
isn't the XML itself: the reasoning, findings, improvement notes, and
reference lookups behind each change. Entries are appended in order,
newest at the bottom. The XML changes themselves are recorded by git —
this file holds the substance and meaning behind them, not the diffs.

## Entry 1 — concierge (2026-12-18T10:49:41)

**Issue:**
- #1

**Reference files fetched:**
- (none)

```text
Reserved as part of issue #1.
```

## Entry 2 — planner · plan locked (2026-12-18T10:55:20)

**Reference files fetched:**
- (none)

**Reference files recommended by Planner:**
- Authoring/Inputs/Multiple_choice_input.md
- STACK_question_admin/Testing.md

```text
GOAL (non-negotiable): Edited question: the student recognises the limit definition of the derivative at a point. Given f(x) = c*x^n and a point a, they choose which difference-quotient limit equals f'(a). The change is a rebuild that checks and fixes the tests; the maths and pedagogy stay the same.

STRUCTURE (non-negotiable): One part with one multiple-choice (radio) input and one grading tree. The student chooses one of four limit expressions: the correct one plus three distractors drawn from five. The question text, options, distractor set and worked solution are unchanged.

RANDOMIZATION (negotiable): Unchanged. The coefficient c is 3..10, the power n is 2..6 and the point a is 2..5. Three of the five distractors are chosen at random, and the order of the four options is shuffled.

ANSWER TESTS (negotiable): Unchanged. The check compares the chosen option's key with the key of the correct option, and a right answer scores 1. Keep the existing test 1, where the student picks the correct option, expecting score 1 and the correct outcome. Add test 2, where the student picks a wrong option that is always shown on the variant (for example first(mcq_incorrect(ta))), expecting score 0 and the wrong outcome. Do not use a fixed distractor key, because the distractors shown vary by variant. Run all tests on every deployed seed and report any failure message exactly.

FEEDBACK (negotiable): Unchanged. A right answer gets "Correct answer, well done." A wrong answer gets the existing generic feedback, which restates the definition and shows the correct limit. Silent marks: allowed. The worked solution is unchanged. If the tests show a problem, fix the minimum needed and say what was fixed.

PRT/QTEST SUGGESTIONS: Test 2: pick an incorrect option that is shown, expecting score 0 and the wrong outcome note.
```

## Entry 3 — author · build round 1 (2026-12-18T10:56:22)

**Reference files fetched:**
- (none)

```text
STACK API check: PASSED after 1 attempt(s).
Retriever gave the Author: Authoring/Inputs/Multiple_choice_input.md, STACK_question_admin/Testing.md, Authoring/Potential_response_trees.md, CAS/Random.md, Authoring/Variables.md
Deviations reported: ANSWER TESTS: the existing test 1 used `ta`, which is not defined in this question, so it would fail on every seed. I changed it to `ma`, the real option list, and the test still expects the correct outcome. I also added the "Correct answer, well done." true-branch feedback, which the plan describes but the draft lacked. I did not run the tests, so there are no failure messages to report.
```

## Entry 4 — planner · review (2026-12-18T10:59:10)

**Reference files fetched:**
- (none)

```text
Review decision: REJECT (keep_draft=True, plan_changed=True)
Feedback to Author: Add a short hint per distractor key (2-6), shown only when that option is chosen, and remove the correct limit from the wrong-answer feedback. Keep the draft's other parts. Keep test 2 using first(mcq_incorrect(ma)) expecting score 0; since the distractor shown varies by variant, check score 0 and a wrong outcome (not a fixed key).
Revised plan:
GOAL (non-negotiable): Edited question: the student recognises the limit definition of the derivative at a point. Given f(x) = c*x^n and a point a, they choose which difference-quotient limit equals f'(a). This round adds a short hint for each distractor.

STRUCTURE (non-negotiable): One part with one multiple-choice (radio) input and one grading tree. The student chooses one of four limit expressions: the correct one plus three distractors drawn from five. Question text, options, distractor set and worked solution are unchanged.

RANDOMIZATION (negotiable): Unchanged. The coefficient c is 3..10, the power n is 2..6 and the point a is 2..5. Three of the five distractors are chosen at random, and the order of the four options is shuffled.

ANSWER TESTS (negotiable): The correct option scores 1; any other scores 0. Each distractor is recognised by its own key (2-6) so it can get its own hint. All wrong options score 0.

FEEDBACK (negotiable): Right: "Correct answer, well done." Wrong: one short hint per distractor, shown only for the option chosen, and the correct limit is no longer written out in the wrong-answer feedback. Hints: option 2 (x left in the subtracted term): "Substitute x = a in the second term too: it should be the number f(a), not a function of x." Option 3 (x left in the first term): "The first term should be f(a+h), with x replaced by a+h, not x+h." Option 4 (x in both terms): "Both terms must use the point a: f(a+h) and f(a)." Option 5 (power moved inside the bracket): "The power applies to the whole (a+h), not only to h: it is (a+h)^n." Option 6 (h tends to the point): "In the definition h tends to 0, not to a." Each hint may also briefly restate the definition f'(a) = lim_{h->0} (f(a+h)-f(a))/h. Worked solution unchanged. Silent marks: allowed.

PRT/QTEST SUGGESTIONS: Keep test 1 (correct option, score 1). Test 2: pick first(mcq_incorrect(ma)), expecting score 0 and a wrong outcome (not a fixed distractor key, as the distractors shown vary by variant). Optionally test 3: last(mcq_incorrect(ma)), score 0.

REFERENCE POINTERS (optional):
Authoring/Inputs/Multiple_choice_input.md
Authoring/Potential_response_trees.md
STACK_question_admin/Testing.md

ADDITIONAL LANGUAGES (optional): (none)
```

## Entry 5 — planner · plan locked (2026-12-18T10:59:15)

**Reference files fetched:**
- (none)

**Reference files recommended by Planner:**
- Authoring/Inputs/Multiple_choice_input.md
- Authoring/Potential_response_trees.md
- STACK_question_admin/Testing.md

```text
GOAL (non-negotiable): Edited question: the student recognises the limit definition of the derivative at a point. Given f(x) = c*x^n and a point a, they choose which difference-quotient limit equals f'(a). This round adds a short hint for each distractor.

STRUCTURE (non-negotiable): One part with one multiple-choice (radio) input and one grading tree. The student chooses one of four limit expressions: the correct one plus three distractors drawn from five. Question text, options, distractor set and worked solution are unchanged.

RANDOMIZATION (negotiable): Unchanged. The coefficient c is 3..10, the power n is 2..6 and the point a is 2..5. Three of the five distractors are chosen at random, and the order of the four options is shuffled.

ANSWER TESTS (negotiable): The correct option scores 1; any other scores 0. Each distractor is recognised by its own key (2-6) so it can get its own hint. All wrong options score 0.

FEEDBACK (negotiable): Right: "Correct answer, well done." Wrong: one short hint per distractor, shown only for the option chosen, and the correct limit is no longer written out in the wrong-answer feedback. Hints: option 2 (x left in the subtracted term): "Substitute x = a in the second term too: it should be the number f(a), not a function of x." Option 3 (x left in the first term): "The first term should be f(a+h), with x replaced by a+h, not x+h." Option 4 (x in both terms): "Both terms must use the point a: f(a+h) and f(a)." Option 5 (power moved inside the bracket): "The power applies to the whole (a+h), not only to h: it is (a+h)^n." Option 6 (h tends to the point): "In the definition h tends to 0, not to a." Each hint may also briefly restate the definition f'(a) = lim_{h->0} (f(a+h)-f(a))/h. Worked solution unchanged. Silent marks: allowed.

PRT/QTEST SUGGESTIONS: Keep test 1 (correct option, score 1). Test 2: pick first(mcq_incorrect(ma)), expecting score 0 and a wrong outcome (not a fixed distractor key, as the distractors shown vary by variant). Optionally test 3: last(mcq_incorrect(ma)), score 0.
```

## Entry 6 — author · build round 2 (2026-12-18T11:00:13)

**Reference files fetched:**
- (none)

```text
STACK API check: PASSED after 1 attempt(s).
Retriever gave the Author: Authoring/Inputs/Multiple_choice_input.md, STACK_question_admin/Testing.md, Authoring/Potential_response_trees.md, CAS/Random.md, Authoring/Variables.md
```

## Entry 7 — planner · review (2026-12-18T11:03:07)

**Reference files fetched:**
- (none)

```text
Review decision: APPROVE (keep_draft=True, plan_changed=False)
```

## Entry 8 — planner (2026-12-18T11:03:08)

**Reference files fetched:**
- (none)

```text
Wrote the current-state plan description for the approved, merged question.
```

