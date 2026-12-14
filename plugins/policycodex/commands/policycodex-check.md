---
description: Check the current branch's changes against your organisation's enforced PolicyCodex standards
argument-hint: "[base-branch] [domain]"
---

Check this change against the organisation's enforced standards.

1. Base branch is `$1` if given, otherwise `main`. Find the merge base of
   HEAD and that branch with `git merge-base`, then take `git diff` from it,
   which includes uncommitted changes.
   If the diff is empty, say so and stop.
2. Get the file listing with `git ls-files`.
3. Call the policycodex `check_compliance` tool with the diff, the listing as
   `tree`, and `domain: "$2"` only if a domain was given.
4. Report findings grouped by level, MUST first, each with its statement slug,
   file and line, and a one-line fix. Say plainly whether anything blocks merge.
