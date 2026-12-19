---
name: clean-dependencies
description: Use when pruning unused, deprecated, superseded, misplaced, or duplicated dependencies and stale package-manager configuration from a project.
compatibility: Requires the selected package managers and the GitHub CLI (`gh`).
---

# Clean Dependencies

Apply settled, behavior-preserving cleanup within scope. Honor explicit review checkpoints. For an audit or proposal alone, keep the working tree unchanged and report proposed edits and checks.

## Workflow

1. Resolve the scope from the request: package managers, workspace members, any package allowlist, any packages to keep at their versions, any constraints to preserve, and any uncommitted changes to expect. When the working tree has other uncommitted changes, stop and ask before changing anything. Without named package managers, cover every manager that the repository tracks.
2. Load `Skill(dependabump:dependency-resolution-commands)`.
3. Collect candidates with the playbook commands.
   - **Unused:** flag declarations with no clear need in the declaring member. Include ambiguous signals such as documentation mentions, command names, plugin conventions, and matching peer ranges. A confirmed use can still justify a move or replacement.
   - **Deprecated:** declared dependencies with a registry deprecation notice, a yanked locked version, an unmaintained advisory, or an end-of-life image ("Deprecated").
   - **Superseded:** packages whose job the declared runtime or another existing dependency already does, such as a polyfill for a feature that the declared engine ships, two libraries that serve the same purpose, or a package whose deprecation notice names a successor. For JavaScript, check the [e18e module-replacements](https://github.com/e18e/module-replacements) manifests.
   - **Misplaced:** a runtime import declared only as a development dependency, a build-only tool declared as a runtime dependency, or a package that only another workspace member uses ("Unused").
   - **Duplicated:** packages that resolve to more than one version ("Duplicates"). Trace each extra version to the package that pins it ("Dependents").
   - **Stale Configuration:** overrides with no effect, patches for versions no longer locked, and "Hygiene" entries that the lockfile no longer references. Keep "Hygiene" items that need judgment, overrides that cap a package below the newest version its dependents' ranges allow ("Inspect"), and entries whose removal would move a version, a policy, or a file format. Skip lists that the manager already prunes automatically.
4. Settle a package directly only when evidence establishes whether the member needs that declaration, where it belongs, and whether any other finding applies. Check required and optional peers against actual providers and supported features. Preserve public consumer contracts, including exported types, even when the project never loads the package at runtime. Use the playbook's resolution tests for duplicates and stale configuration.
5. Exclude edits that would remove or change protected declarations, versions, or constraints. Group unresolved candidates that must change together, such as a library and its type definitions or a host and its plugins. Record the link.
6. For each unresolved group, fill every placeholder in the [candidate investigation prompt](./prompts/investigate-candidates.md) and spawn one sub-agent with the filled prompt as its whole message. Launch every group at once and wait for all of them. When an investigator corrects its grouping, regroup and investigate the changed groups again.
7. Resolve remaining uncertainty yourself. Inspect locked source and peer graphs, then compare a baseline with the proposed change in an isolated fixture when needed. Match project versions, manager settings, and enabled features. Verify what each importer actually resolves and rule out hoisting, auto-installed peers, or ambient tools masking absence. Test strict installation separately from the affected command, runtime path, or downstream consumer. Record what each test establishes. Discard the fixture.
8. Classify each candidate yourself. For an audit or proposal, go directly to step 10. Otherwise apply "Remove", "Replace", "Move", and "Dedupe" for "Trivial" or "Mechanical" changes and for "Disruptive" changes with a setting that preserves behavior. Use "Add", "Remove", scoped "Duplicates", "Override", "Patch", and "Hygiene". Delete only proven stale entries, using the "Override" redundancy test for matching packages. Update affected code and correct directly related stale comments and documentation even for "Keep".
9. Install as "Update" directs. Compare the diff and duplicate counts with the baseline. Verify protected constraints, unchanged kept versions, no new duplicates, and no increase above each package's highest previously locked version. Run existing type checks, lint, tests, and affected build, runtime, and consumer checks. Diagnose failures and scope violations, fix or revert only the responsible edits, and recheck. Leave commits to the user.
10. Fill the [cleanup report](./assets/report-template.md). Return findings to a caller requesting a combined report, otherwise present it once. Keep unresolved candidates unchanged. Report evidence gaps and failed checks. Ask only for consequential choices that require the user, such as accepting a behavior change.

## Peer Investigation

<peer_example>

All seven enabled Oxlint rules from `@tanstack/eslint-plugin-query` ran without TypeScript in an isolated test. The resolved `@typescript-eslint/utils` still required TypeScript as a peer for strict installs. Keep the declaration and correct the documentation to explain the install requirement. The experiment covers only those rules.

</peer_example>

## Classification

### Risk

Rate what the change does to our code:

| Level      | Codebase Impact                                     | Breakage Detection              | Fix                                                          |
| ---------- | --------------------------------------------------- | ------------------------------- | ------------------------------------------------------------ |
| Trivial    | Nothing changes                                     | Nothing to catch                | Delete the declaration                                       |
| Mechanical | Stops compiling or linting until imports move       | Type checker, linter, tests     | Rote edits (import swaps, renamed calls)                     |
| Disruptive | Still runs, but the replacement behaves differently | Usually nothing                 | A setting that keeps current behavior, or a product decision |
| Breaking   | The replacement lacks a contract that we use        | Type checker or runtime failure | A redesign that needs engineering judgment                   |
| Unknown    | The evidence left gaps                              | Not applicable                  | Investigate, then record any remaining gap                   |

### Impact

Rate the blast radius: "None" (nothing that the project owns references the package), "Local" (one module), or "Broad" (several modules or shared configuration).

### Verdict

Choose the action:

- **Remove:** the declaring member can drop the declaration while preserving supported installs, behavior, and consumer contracts.
- **Replace:** a maintained successor, an existing dependency, or the declared runtime covers the package's use.
- **Move:** the package belongs in another dependency section or group.
- **Dedupe:** the package resolves to more than one version. A scoped "Duplicates" command collapses every copy onto the highest locked version that all its dependents' ranges admit, without adding an override, changing any declared range, or lowering any declared dependency.
- **Keep:** the declaration is necessary and correctly placed, evidence remains inconclusive, or deduplication would require a range change or override.

<cleanup_classification_examples>

| Scenario                                                                                                                                        | Verdict | Risk       | Impact | Rationale                                                                                                                                                          |
| ----------------------------------------------------------------------------------------------------------------------------------------------- | ------- | ---------- | ------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| No supported path or consumer needs a date library, and the install succeeds without it.                                                        | Remove  | Trivial    | None   | Deleting the declaration changes nothing and needs no fix.                                                                                                         |
| A deprecated HTTP client names a successor that keeps the same request API under a new import path. Three modules import the deprecated client. | Replace | Mechanical | Broad  | The type checker catches every old import, each fixed by a rote swap across several modules.                                                                       |
| A polyfill for an API that the declared engine ships has a subtly different timeout default.                                                    | Replace | Disruptive | Local  | The code keeps running, but requests time out at a different moment. Keep the old default explicitly. Without such a setting, this becomes a "Decisions" question. |
| Two versions of a URL parser are locked, and both dependents' ranges admit the newer one.                                                       | Dedupe  | Trivial    | None   | The scoped "Duplicates" command collapses both versions without changing a declared range. No project code imports the parser.                                     |
| An assertion library is declared in `dependencies`, but only test files import it.                                                              | Move    | Trivial    | None   | Moving it to the development section changes no runtime import.                                                                                                    |
| A deprecated ORM's successor drops the raw-query builder that one repository module calls.                                                      | Replace | Breaking   | Local  | Keep the current client until the user chooses whether to give up raw queries.                                                                                     |
| A host computes a plugin name from unavailable deployment settings.                                                                             | Keep    | Unknown    | Broad  | Local source and a fixture cannot establish the deployed selection. Record the missing evidence.                                                                   |
| CI invokes the declared development tool's binary in its owning workspace.                                                                      | Keep    | Trivial    | Local  | CI needs the command and the declaration already belongs to that workspace.                                                                                        |

</cleanup_classification_examples>
