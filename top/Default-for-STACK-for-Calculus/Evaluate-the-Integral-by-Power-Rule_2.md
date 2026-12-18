# Metadata — Default-for-STACK-for-Calculus/Evaluate-the-Integral-by-Power-Rule_2.xml

Running record of every agent (and user) action on this question that
isn't the XML itself: the reasoning, findings, improvement notes, and
reference lookups behind each change. Entries are appended in order,
newest at the bottom. The XML changes themselves are recorded by git —
this file holds the substance and meaning behind them, not the diffs.

## Entry 1 — concierge (2026-12-18T09:43:05)

**Issue:**
- #1

**Reference files fetched:**
- (none)

```text
Reserved as part of issue #1.
```

## Entry 2 — planner · started from (2026-12-18T09:47:57)

**Reference files fetched:**
- (none)

````text
Started from CR-Int-10-basic-2.g, from the open bank (Calculus-Refresher/CR_Int_10/CR-Int-10-basic-2-g.xml, CC BY-SA 4.0).

```json
{
 "id": "library:Calculus-Refresher/CR_Int_10/CR-Int-10-basic-2-g",
 "kind": "library",
 "title": "CR-Int-10-basic-2.g",
 "source": "Calculus-Refresher/CR_Int_10/CR-Int-10-basic-2-g.xml",
 "path": "Calculus-Refresher/CR_Int_10/CR-Int-10-basic-2-g",
 "where": "the open bank (Calculus-Refresher/CR_Int_10/CR-Int-10-basic-2-g.xml, CC BY-SA 4.0)",
 "plan": "GOAL: Integrate exp(ax) for a negative whole number a, keeping the factor 1/a.\nDESCRIPTION: One part. The student integrates e^(ax) with respect to x, a negative, and types an antiderivative with a constant c in one box `ans1`.\nSTRUCTURE: A single part with one input `ans1` and one tree `Result`.\nRANDOMIZATION: The multiple a (`rdm`) is drawn from -3 to -6.\nANSWER TESTS: Node 0 uses the Int test against `ta1`, e^(ax)/a + c, with respect to x; any correct antiderivative with an arbitrary constant scores 1, while a missing constant fails.\nFEEDBACK: Two nodes score 0 with a hint: an answer whose derivative is a e^(ax) (1/a missing); an answer whose derivative is e^x, held in `q` (the multiple dropped). The worked solution notes the derivative of e^(ax) and divides by a.\nKEYWORDS: indefinite integral, integral of exponential, exponential decay, e to the ax, integration by inspection, constant of integration, calculus refresher, first-year university calculus\n\n<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->",
 "community": ""
}
```

(Kept by code: the draft was taken from it.)
````

## Entry 3 — planner · plan locked (2026-12-18T09:50:26)

**Reference files fetched:**
- Authoring/Answer_Tests/Calculus.md

**Reference files recommended by Planner:**
- Authoring/Answer_Tests/Calculus.md
- Authoring/Potential_response_trees.md
- Authoring/Feedback.md

```text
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
```

## Entry 4 — author · build round 1 (2026-12-18T09:51:42)

**Reference files fetched:**
- (none)

```text
STACK API check: PASSED after 2 attempt(s).
Retriever gave the Author: Authoring/Answer_Tests/Calculus.md, Authoring/Potential_response_trees.md, Authoring/Answer_Tests/Grading_recipes.md, open:calculus/Default-for-STACK-for-Calculus/Find-the-antiderivative-of-a-Exponential-function, open:calculus/Default-for-STACK-for-Calculus/Iterated-Integrals-Question-1
```

## Entry 5 — planner · review (2026-12-18T09:52:27)

**Reference files fetched:**
- (none)

```text
Review decision: REJECT (keep_draft=True, plan_changed=False)
Qtest observation verdicts: test case 4 / PRT prt1: bug
Feedback to Author: Grading is right (I checked e^(ax)+c ends on node 2, e^x+c on node 3, model answer and other forms score 1). Two fixes: (1) the title is still "Evaluate the Integral by Power Rule"; the plan says "Evaluate the Integral of an Exponential (e^(ax))". (2) Test case 4 enters rdm*p+c, which is the wrong input: its derivative is a²e^(ax), so it correctly falls through to the generic wrong-answer branch. The mistake "1/a missing" is p+c (e^(ax)+c), whose derivative is rdm*p. Change test 4's input to ev(p+c,simp), expecting score 0 and note prt1-3-T.
```

## Entry 6 — author · build round 2 (2026-12-18T09:53:09)

**Reference files fetched:**
- (none)

```text
STACK API check: PASSED after 1 attempt(s).
Retriever gave the Author: Authoring/Answer_Tests/Calculus.md, Authoring/Potential_response_trees.md, Authoring/Feedback.md, Authoring/Answer_Tests/Grading_recipes.md, STACK_question_admin/Testing.md
Deviations reported: The title isn't one of the fields I can output, so I couldn't change it. It needs to become "Evaluate the Integral of an Exponential (e^(ax))" by hand or in the build. In test 4 I expect NODE2-T, not the reviewer's prt1-3-T. In these fields the "1/a missing" check is node 2, and node 3 is the e^x check.
```

## Entry 7 — planner · review (2026-12-18T09:57:35)

**Reference files fetched:**
- (none)

```text
Review decision: APPROVE (keep_draft=True, plan_changed=False)
```

## Entry 8 — planner (2026-12-18T09:57:47)

**Reference files fetched:**
- (none)

```text
Wrote the current-state plan description for the approved, merged question.
```

