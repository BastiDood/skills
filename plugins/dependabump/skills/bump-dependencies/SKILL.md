---
name: bump-dependencies
description: Use when upgrading project dependencies to their latest compatible versions with researched changelogs, duplicate checks, and "Safe" or "Hold" verdicts.
compatibility: Requires the selected package managers and the GitHub CLI (`gh`).
---

# Bump Dependencies

Apply every "Safe" group in scope, verify the migrations, and clean up in the same run. Honor explicit review checkpoints at the requested stage. For a proposal or review alone, stay read-only. Leave commits to the user.

## Workflow

1. Resolve the scope from the user's request: package managers (every manager that the repository tracks unless the user names some), workspace members, the severity filter, and any package allowlist. A severity filter and an allowlist intersect. Without a severity filter, select minor and patch bumps only. `0.x` minor releases may break. Treat a minor bump of a `0.x` package as major. Record the production version of any container image in scope when the user gives one. Confirm that the working tree has no uncommitted changes to let Git restore it. If it has any, stop and ask.
2. Load `Skill(dependabump:dependency-resolution-commands)`. During discovery, use commands labeled `# Mutates: nothing`. Isolate unavoidable writes identified by the playbook from the working tree. Discover outdated direct dependencies with "Detect" and "Outdated". Use "Inspect" to choose the newest release within scope, the project's release-age policy ("Hygiene"), and any explicit upper bound (a comparator, hyphen range, or X-range). A `^`, `~`, or `~=` ceiling follows the new floor and does not cap the target. For each release-age exclusion, record its eligibility time and any eligible fallback. Record the distinct resolved versions of each package as the duplicate baseline. Use the lockfile or equivalent resolution record, with "Duplicates" and "Dependents" where applicable.
3. Group the packages that must move together. A package with no link forms its own group. For each group, name the member whose versions bound the others, choose the other members' targets to match it, and record the linking constraint:
   - **Release Set:** packages published together at matched versions from one repository, such as a framework's scoped packages.
   - **Peer Pair:** one package declares a peer range on the other, or pins a version of a runtime that the other ships, such as a browser automation library and the browser build it drives.
   - **Pin Owner:** one package pins another exactly, letting the pinned package move only when its owner allows it.
4. For each group, fill every placeholder in the [group research prompt](./prompts/research-group.md) and spawn one sub-agent with the filled prompt as its whole message. Launch every group at once and wait for all of them. When a researcher corrects its grouping, regroup the declared packages and research the changed groups again.
5. Check each group against the lockfile with the playbook's "Dependents" and "Inspect" commands:
   - **Shared ranges:** check each changed dependency or peer range and the ranges that locked dependents declare for each group member. Project the distinct resolved versions under the combined targets. A new duplicate is a count greater than both one and that package's starting count.
   - **Overrides and patches:** list every override and patch that targets a member, one of its dependencies, or one of its dependents ("Override", "Patch"). Note any that the target version breaks.
6. Classify every group with the "Classification" criteria. Assign every label yourself to have one judge calibrate every row.
7. Check the combined resolution for the selected "Safe" groups. Preserve held and unselected versions, protected constraints, and release policies. If the selection changes, repeat this check. Hold only the groups that cannot meet these conditions together. Ask only about consequential choices the evidence cannot settle, such as changing public behavior or relaxing a protected constraint. Continue independent work. For a proposal or review alone, return the [bump report](./assets/report-template.md) with projected changes and planned checks here. If the user requested approval before edits, present that plan and wait.
8. Apply the selected groups without routine approval.
   - Make the smallest necessary in-scope range, override, and patch edits ("Constrain", "Override", "Patch"). Use the ordinary range-respecting "Update" only when its selectors and constraints enforce the plan. Otherwise use the targeted procedure. If the user requires an ordinary update that would exceed scope, hold the affected groups and explain the conflict.
   - Before migrating code, use scoped "Duplicates" commands without new overrides to collapse any new duplicates from a targeted update. Compare each member's direct resolutions with its exact targets or starting versions. Recheck duplicate counts, peers, patches, and protected constraints. Trace transitive changes to selected groups and inspect the diff for scope.
   - Install from the checked resolution as "Update" requires. Make behavior-preserving migrations, remove obsolete workarounds, and correct directly affected documentation. Exercise each changed contract, including defaults and runtime behavior. Run existing type checks, lint, tests, and relevant builds.
   - Investigate failures, unexpected changes, and new duplicates. Fix and recheck within scope. If a group fails or the user rejects it at a requested checkpoint, undo only that group's changes, including files the run created, and revalidate the remaining selection. Stop before cleanup if installation, resolution, or verification remains broken.
9. Immediately invoke `Skill(dependabump:clean-dependencies)` unless the user excluded cleanup. Include runs with no outdated or selected groups. Pass the original scope, exact applied, held, and excluded direct versions, protected constraints, expected diff, and migration checks to repeat if affected. Merge the cleanup findings into the bump report and present it once.

## Classification

### Risk

Rate what the bump does to our code:

| Level      | Codebase Impact                                                 | Breakage Detection                                      | Fix                                                                 |
| ---------- | --------------------------------------------------------------- | ------------------------------------------------------- | ------------------------------------------------------------------- |
| Trivial    | Nothing changes                                                 | Nothing to catch                                        | None                                                                |
| Mechanical | Requires rote edits to keep current behavior                    | Type checker, linter, tests                             | Renames, new signatures, lint fixes                                 |
| Disruptive | Still runs, but behaves differently                             | Usually nothing. Tests that mock the dependency miss it | A setting or pin that keeps current behavior, or a product decision |
| Breaking   | A used contract changes and the migration needs a design choice | Type checker or runtime failure                         | A redesign or replacement that needs engineering judgment           |
| Unknown    | Evidence leaves the local effect unresolved                     | Not applicable                                          | Research the missing evidence                                       |

### Impact

Rate the blast radius: "None" (only transitive or unused code paths), "Local" (one module), or "Broad" (several modules, shared configuration, or the runtime version).

<impact_examples>

| Scenario                                                                                                   | Impact | Rationale                                           |
| ---------------------------------------------------------------------------------------------------------- | ------ | --------------------------------------------------- |
| A bumped package reaches the project only through another dependency, and no finding touches project code. | None   | Nothing that the project owns changes.              |
| Every affected call site sits in one feature module.                                                       | Local  | One module contains the change and its review.      |
| A repo-wide lint rule or a runtime bump changes every module.                                              | Broad  | Shared configuration carries the change everywhere. |

</impact_examples>

<risk_examples>

| Scenario                                                                                                                 | Risk       | Rationale                                                                                                         |
| ------------------------------------------------------------------------------------------------------------------------ | ---------- | ----------------------------------------------------------------------------------------------------------------- |
| A patch release fixes a parser bug in a function that the code calls without changing any API or default.                | Trivial    | The project can take the fix as-is.                                                                               |
| A type-stub release tightens a return type, breaking type checks at eighteen call sites.                                 | Mechanical | Routing each read through an existing helper fixes every site without changing runtime behavior.                  |
| A runtime upgrade stops populating an HTTP status text that the UI displays, with no setting to restore it.              | Disruptive | The UI still runs and loses the text. Keeping the upgrade requires a product decision about what the UI displays. |
| A client library removes the upload helper that the code calls. Its replacement requires restructuring how files stream. | Breaking   | The replacement requires a new buffering strategy.                                                                |
| A release has no changelog or release notes, and the diff between tags is too large to audit.                            | Unknown    | The evidence cannot support any other level.                                                                      |

</risk_examples>

### Verdict

| Verdict | Criteria                                                                                                                                                                                                                                         |
| ------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Safe    | Bump now. The group fits the requested scope, release policy, and dependency constraints. The project can take it as-is, with a mechanical edit, or with a setting that preserves behavior.                                                      |
| Hold    | Bump later. The group needs a product or engineering decision, has a material evidence gap, exceeds scope or release policy, adds a duplicate, or conflicts with a peer, override, patch, engine, runtime, or recorded production image version. |

<verdict_examples>

| Scenario                                                                                                                                       | Verdict | Rationale                                                                                                                    |
| ---------------------------------------------------------------------------------------------------------------------------------------------- | ------- | ---------------------------------------------------------------------------------------------------------------------------- |
| A major upgrade in scope renames a helper used in one module. Its replacement takes the same arguments and returns the same result.            | Safe    | Rename the local call and run the module's tests. All changed dependency ranges admit the locked versions.                   |
| A minor upgrade of an import linter moves its lexer range from `^2.0.0` to `^3.0.0`. The test runner still requires `^2.0.0`.                  | Hold    | Only lexer `2.3.2` is locked. The linter would add 3.x alongside the test runner's 2.x. Revisit when the runner accepts 3.x. |
| An SDK release changes its default API version and offers a setting that restores the old one.                                                 | Safe    | Set the API version explicitly to preserve the client's behavior.                                                            |
| A client removes an upload helper that the project uses. The new streaming API adds retry control and requires choosing how to buffer uploads. | Hold    | Retry control is useful for large files. Choose the buffering behavior and verify retries and memory use before bumping.     |

</verdict_examples>
