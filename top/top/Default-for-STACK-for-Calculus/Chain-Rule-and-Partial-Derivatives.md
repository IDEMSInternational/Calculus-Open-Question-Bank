## Entry 1 — planner · plan locked (2026-12-17T10:12:36)

**Reference files fetched:**
- (none)

**Reference files recommended by Planner:**
- Authoring/Answer_Tests/Calculus.md
- Authoring/Potential_response_trees.md
- Authoring/Answer_Tests/Grading_recipes.md

```text
GOAL (non-negotiable): Edited question that still tests the multivariable chain rule: the student computes the eight elementary partial derivatives and assembles ∂w/∂t and ∂w/∂s, with the chain-rule formulas shown (guided calculation).
STRUCTURE (non-negotiable): Same ten algebraic-expression boxes in the same order (∂w/∂x, ∂x/∂p, ∂p/∂t, ∂w/∂y, ∂y/∂p, ∂y/∂t, ∂w/∂z, ∂z/∂t, then ∂w/∂t, ∂w/∂s). Boxes 1-8 are independent. Boxes 9 and 10 use follow-through: a student who assembles their own boxes 1-8 correctly by the shown formula earns full marks for 9/10; otherwise they are marked against the model answer. Change: the model answer for box 9 is corrected (term 2 must end in ∂p/∂t, i.e. diff_wy*diff_yp*diff_pt, not diff_wy), which also fixes the worked solution. Worked solution: fix typos, stray tag, use ∂p/∂t vs dp/dt consistently, name the method (chain rule).
RANDOMIZATION (negotiable): Keep the same five functions. aa drawn from 2..4 (square root stays sensible, no x^1 or negative exponents); bb, cc, dd, ee non-zero integers in -5..5, with dd and ee not equal to aa or bb in a way that makes terms cancel or coincide (my choice).
ANSWER TESTS (negotiable): Boxes 1-8: accept any algebraically equivalent expression equal to the model derivative (replace the current Diff checks whose options like "w,x" look wrong). Boxes 9-10: equivalent to the corrected model answer, or equal to the formula applied to the student's own boxes 1-8 (follow-through). Form only: allowed is not needed.
FEEDBACK (negotiable): Box 9: answer 0 (w has no t, so differentiating w directly gives 0) gets a hint to use the chain-rule formula; answer missing the ∂p/∂t factor in the x or y term gets a hint; answer dropping the ∂w/∂y·∂y/∂t term gets a hint. Box 10: answer 0 gets the same kind of hint. Box 1: forgetting the 1/2 factor in the root derivative gets a hint. Box 2: cos(cc*p) without the factor cc gets a hint. Silent marks: allowed only for other wrong answers. Fix the existing misleading message.
PRT/QTEST SUGGESTIONS: A test case with all ten model answers (all full marks); one with the corrected ta1 entered in box 9; one with box 2 = cos(cc*p).
```

