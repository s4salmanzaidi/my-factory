# M1: three-agent team

## Why three agents
Spec, Builder and Reviewer are a miniature BA, Developer and Tester pipeline. I kept it at three on purpose. The value is in the handoffs, and a fourth agent would hide them.

## Handoff contracts
| From -> To | Artifact | Signal that it can't proceed |
|---|---|---|
| Spec -> Builder | `specs/<slug>.md` | `Status: NEEDS_ANSWERS`, a missing `Check:`, or contradictory ACs. Builder replies `BLOCKED`. |
| Builder -> Reviewer | `specs/<slug>.build.md` | `Status: NOT_MET`. Reviewer replies `BLOCKED`. |
| Reviewer -> human | Verdict report | `FAIL` plus concrete fix requests. |

## Artifact choices (decision test applied in order)
- `rules/pipeline-rules.md` is a **rule**. Every line is a refusal that must always hold, with no exceptions.
- `skills/acceptance-criteria.md` is a **skill**. It's reusable procedure for writing checkable criteria, and it names no feature.
- Playbook: none yet. Nothing here is a scripted response to a known failure. I'll add one when a failure repeats.
- One-off prompts, such as the feature request itself, are not filed.

## Known weak points
- Rules 1, 3, 4 and 5 are enforced by instruction, not by a compiler. The Reviewer's re-run and `git diff` comparison is the only real check.
- Rule 6 depends on me being honest.

## Run notes
Not run yet. After the end-to-end run, add the specific moment where a handoff went wrong, or didn't, in this feature.
