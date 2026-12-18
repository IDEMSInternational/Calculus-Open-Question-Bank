GOAL (non-negotiable): Same as before: tests the multivariable chain rule (eight elementary partial derivatives, then dw/dt and dw/ds). This edit only repairs the failing built-in tests; student-facing content and grading are unchanged.

STRUCTURE (non-negotiable): Unchanged. Ten expression parts. Parts 1-8 independent; parts 9 and 10 graded with follow-through from the student's own earlier answers.

RANDOMIZATION (negotiable): Unchanged. aa, bb, cc, dd, ee non-zero integers in -5..5.

ANSWER TESTS (negotiable): Unchanged. Every part checks equivalence with the model answer; parts 9 and 10 also check follow-through.

FEEDBACK (negotiable): Unchanged.

PRT/QTEST SUGGESTIONS:
- Rewrite test 1 so each input is the model-answer variable itself (ans1=diff_wx ... ans9=ta1, ans10=ta2), not the CT:{#...#} text; all ten parts score 1.
- Rewrite test 2 likewise for parts 1-8, with ans9=zero_t and ans10=zero_s; expected score 0, notes prt9-4-T and prt10-3-T.
- Add test 3 for follow-through: a wrong ans4, with ans9 built from it (ans4*diff_yp*diff_pt+ans4*diff_yt+diff_wx*diff_xp*diff_pt+diff_wz*diff_zt); parts 9 and 10 score 1 via prt9-2-T and prt10-2-T.
- If tests still fail once valid, investigate the question itself.

REFERENCE POINTERS:
- STACK_question_admin/Testing.md
- Authoring/Potential_response_trees.md

ADDITIONAL LANGUAGES: (none)
