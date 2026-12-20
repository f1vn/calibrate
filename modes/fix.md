# Mode: fix

`/calibrate fix [screen, component, folder]`: audit, then change the code so the problems go away. Fix the issues users hit, not the ones that only look wrong.

## Before you edit

1. Run the audit procedure in SKILL.md on the target and keep the findings list. If the user already has an audit from this session, reuse it.
2. Read the code that renders the target and find where its tokens live (theme, design-system file, styles). A fix belongs in the token or the shared component when the problem repeats; a one-off fix belongs in the screen.
3. Sort the findings into three groups and fix them in this order:
   - **Blockers:** the user cannot finish the task, or a WCAG A/AA failure. Typical: targets under 24 CSS px / 24 pt (TT-02), text contrast under 4.5:1 (AX-01), icon buttons with no accessible name (AX-04), a gesture with no tap alternative (NG-08, AX-10), Back that does not close an overlay (NG-09), text that clips at 200% (AX-06), a placeholder used as the only label (FI-01).
   - **Major:** the task works but costs effort or errors. Typical: primary targets under 44 pt / 48 dp (TT-03), wrong keyboard type (FI-06), validation while typing (FI-07), vague error text (FI-08), no tap feedback within 100 ms (PF-04), layout shift under the finger (PF-17), hidden navigation (NG-01), unlabelled nav icons (NG-07).
   - **Minor:** everything else the evidence supports.
4. Leave out anything graded D or F as a reason to change code. If a finding rests only on taste or on an Impeccable taste rule, move it to `polish` and do not touch it here.

## While you edit

- Change the smallest thing that fixes the finding. Do not restyle, rename, reorder or refactor around it.
- Keep platform controls native (rule 13). Never replace a system control with a custom one to fix a problem.
- Grow the hit area before moving things apart (TT-05): padding, `minHeight`/`minWidth`, `hitSlop` or a larger touchable around the same visual.
- Fix contrast by changing the token value, and check both light and dark themes. Re-measure; do not eyeball.
- Do not change behaviour the user did not ask about: data, network calls, navigation structure, analytics.
- If a fix needs a product decision (removing a field, changing a flow, changing copy meaning), do not make it. List it under "Needs a decision".
- Run the project's type check, lint and tests after editing, if they exist. Report failures; do not hide them.

## Report

```
CALIBRATE // FIX
Fixed
- [Blocker] <what was wrong> → <what changed> (<file:line>) · <ID>, grade <X>
- [Major] …
Needs a decision
- <finding> · why it needs the user · <ID>
Not fixed
- <finding> · reason (needs device, needs design input, out of scope)
Checks run: <typecheck / lint / tests and their result>
```

Then show the scorecard from the audit, before and after, counting only checks you actually re-made after the edit.
