---
name: git-commit
description: Use when committing changes or incrementally organizing the Git staging area into cohesive conventional commits ordered + optimized for ease of review.
compatibility: Requires Git (`git`).
---

# Smart Commit

Stage one independently understandable slice at a time. Isolate easy-to-verify changes first so reviewers can focus on behavior and integration in later diffs.

## Workflow

1. Inspect all staged and unstaged changes. Identify the cohesive slices of work that belong in separate commits.
   - Keep a cohesive change in one commit. Split it only when reviewing the parts separately makes the work easier to understand.
   - Identify dependencies between slices. Intermediate commits may break the build or fail tests when separating the changes simplifies review. Verify the combined result at the end.
2. Select the next slice and stage all files and relevant subsets or hunks that belong to it.
   - Prefer the lowest review effort. Use dependencies and narrative clarity to break ties when slices require comparable effort.
   - Include the complete slice, including its tests and documentation when applicable.
   - Use partial-file staging when a file contains changes for more than one slice.
   - Review the staged diff and confirm that it contains the intended slice and no unrelated changes.
3. Strictly comply with the [handoff template](./references/handoff-template.md) and present it with the placeholders filled. If the commit temporarily breaks something, flag the failure and identify the change that resolves it under "Deferred".
4. Stop and wait for the user's answer. Run `git commit` once the user accepts.
   - An acceptance covers only the offered commit unless the user explicitly delegates the remaining ones.
   - Do not work around a failed commit (e.g., by skipping hooks or signing). Report the failure and wait for the user.
   - Expect follow-up edits and feedback before the commit. Whenever those edits affect staged files, always restage the affected changes unless instructed otherwise. Preserve partial-file staging boundaries, review the updated staged diff, and present the refreshed handoff.
5. Once the slice is committed by you or the user, proceed without prompting: inspect the remaining changes, update dependencies and review-effort estimates, and return to Step 2. Continue until no pending changes remain.

## Review Effort

Estimate each slice's review effort from its behavioral complexity, required context, affected boundaries, and validation burden. Diff size alone does not determine review effort.

Decompose mixed changes in this order, skipping stages that do not apply.

1. **Low risk, low complexity.** Isolate formatting, mechanical lint fixes, unchanged hunks moved between files, and preparatory file moves or renames.
2. **Low risk, medium complexity.** Separate structural refactors that require tracing existing logic, such as moving a large module and splitting it into smaller files without changing behavior.
3. **Medium risk.** Introduce new functionality in isolation (i.e., with its own tests) before connecting it to existing flows.
4. **High risk.** Wire the pieces together. Keep changes to interactions between components and their integration tests visible in the same diff.

Classify documentation, internal fixes, and dev tooling fixes by the review effort they require rather than assigning them fixed levels. A documentation typo or formatter setting usually requires little context while an architectural documentation or a build-pipeline fix may require substantial context. An internal fix confined to one function may be easier to review than a fix that changes interactions across existing functionality.

## General Guidelines

- Do not add advertisements or promotional footers.
- Keep titles focused and specific. Avoid vague titles such as "update" or "fix stuff".
- Respect the pre-existing commit title conventions and scopes.
