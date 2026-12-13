# Pipeline rules

Constraints that always hold. Each one is a refusal, not a procedure. Procedures live in `skills/`.

1. The Builder never edits the spec.
2. The Reviewer never edits source code.
3. No change outside the spec's scope goes unlisted under `Deviations`.
4. No AC is reported as met without output from a command that was actually run.
5. A stage never proceeds on an input whose status is not READY. Open questions and NOT MET both count as not READY.
6. No human hand-edit of agent output goes unrecorded in `design/m1-observations.md`.

## Enforcement
- Rule 2 is enforced by the Reviewer's tool list, which has no Edit or Write.
- Rules 1, 3, 4 and 5 are enforced by instruction, plus the Reviewer's re-run of the checks and its `git diff` comparison. They are only as strong as that comparison.
- Rule 6 is enforced by the human only. Nothing detects an unlogged edit.
