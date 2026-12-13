---
name: acceptance-criteria
description: How to write acceptance criteria that an agent or a person can check mechanically. Load when writing or reviewing a spec.
---

# Writing checkable acceptance criteria

Agent output is probabilistic, so a criterion has to settle pass or fail without interpretation.

## Format
```
AC-3: Running `tool --json` on an empty input prints `[]` and exits 0.
Check: `echo -n "" | tool --json; echo $?`  ->  `[]` then `0`
```

## Rules of thumb
- One behavior per AC. If it has "and", split it.
- The Check is a command, a test name or a specific observable state. It is never "looks right".
- Cover the unhappy path: empty input, bad input, missing file.
- Prefer an existing test command in the repo over a new bespoke check.
- Ban vague words: properly, robust, clean, intuitive, handles.
- If you cannot write the Check, the requirement is not understood yet. Add it to `Open questions`.
