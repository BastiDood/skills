<!-- Fill the placeholders and omit all comments from the response. -->

<!-- Give a brief, high-level account of what changed and why it was necessary. Base it only on the staged diff. This is reviewer context, not the commit body. -->

{{SUMMARY}}

Shall I commit the staged changes on your behalf?

<!--
Replace the example below with the complete proposed message. Base it only on the staged diff. Do not repeat the title elsewhere in the response.

Always wrap every notable identifier in backticks in both the title and the body (e.g., functions, types, files, commands, packages, config keys, etc.).

Title:
- Imperative, lowercase (except for proper nouns), no period, max 50 characters
- Scope: optional, feature affected
- Type:
  - feat: New feature
  - fix: Bug fix
  - chore: Maintenance (tooling, deps)
  - docs: Documentation changes
  - refactor: Code restructure (no behavior change)
  - test: Adding or refactoring tests
  - style: Code formatting (no logic change)
  - perf: Performance improvements

Body:
- Optional if commit is straightforward + self-explanatory
- Must explain _why_ (not just _what_), can be in prose or bullet points (concise and high-level)
- Must disclaim breaking changes if applicable
- Should include issue references if applicable

Footer:
- Omit when unnecessary
-->

```git-commit
feat(scope)!: replace `oldName` with `newName`

- Adds `newName` so that callers can handle the new case
- Removes `oldName`, which is a breaking change for existing callers
- Closes #123

Signed-Off-By: Example <user@example.com>
Co-Authored-By: Author <author@example.com>
```

## Deferred

<!-- List every remaining change in planned commit order with one bullet per change. Name the exact change and the later slice that resolves it. Omit this section when nothing remains. -->

1. **{{LATER_SLICE}}:** {{EXACT_CHANGE}}
