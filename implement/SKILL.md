---
name: implement
description: "Implement a piece of work based on a spec or set of tickets."
disable-model-invocation: true
---

Implement the work described by the user in the spec or tickets.

Use TDD when requested or when a behavioral regression benefits from it. Reuse existing test interfaces and any seams already agreed in the task; choose routine test placement without another approval step.

Run the relevant build/typecheck and focused tests according to the repository guidance. Use the full suite only for broad integration risk or an explicit requirement. After appropriate checks pass, repeat or broaden them only for new changes, failures, or unresolved concerns.

Once done, conclude in this order. Scope every step to the entire branch: the merge-base with the PR base (or `origin/main`) plus uncommitted changes.

1. Run /code-simplifier.
2. Run /code-review on the simplified code. Review after simplifying, never before, so the review sees the final code.
3. Apply /verify-and-fix to each finding. Fix the confirmed ones and note the false positives.
4. If step 3 changed code, run /code-review once more, on the fix diff only, and apply /verify-and-fix to its findings. Stop there: two review rounds is the maximum. Check any final fixes with focused tests, and report findings that remain open and fixes that were not re-reviewed.

Do not commit unless the user has requested it. Complete the authorized implementation without stopping for routine design approvals.
