# Dependency Bump Report

<!-- Use one row per group. List the members and their individual version pairs in matching order. Sort each partition by "Risk", then "Impact", then package name. Omit unused bullets, empty sections, and template comments. -->

<!-- Lead each "Rationale" with the evidence that decides the verdict. Cite the source or local path that supports it. -->

<!-- For "Safe", give the edit or setting and its verification when needed. For "Hold", give the blocker and what would clear it. Include the concrete payoff when it matters to the decision. Give the eligibility time for release-age exclusions. -->

<!-- Report transitive changes in the direct dependency group's row when they affect a direct dependency's behavior or compatibility, the project, or the group's verdict. When resolution decides the verdict, name the locked versions, the dependents and ranges, and the resulting versions. Distinguish projected from verified resolutions. -->

{{SCOPE_SUMMARY}}

## Safe

| Package      | Locked → Target   | Risk/Impact                                            | Rationale     |
| ------------ | ----------------- | ------------------------------------------------------ | ------------- |
| {{PACKAGES}} | {{VERSION_PAIRS}} | **{{RISK}}/{{IMPACT}}.** {{AFFECTED_CODE_OR_BEHAVIOR}} | {{RATIONALE}} |

## Hold

| Package      | Locked → Target   | Risk/Impact                                            | Rationale     |
| ------------ | ----------------- | ------------------------------------------------------ | ------------- |
| {{PACKAGES}} | {{VERSION_PAIRS}} | **{{RISK}}/{{IMPACT}}.** {{AFFECTED_CODE_OR_BEHAVIOR}} | {{RATIONALE}} |

## Decisions

<!-- Include only unresolved choices that require the user. State the behavior-preserving default. -->

- **`{{PACKAGE}}`** {{QUESTION_AND_OPTIONS}} {{DEFAULT}}

## Compatibility Notes

- {{SUPPORTING_FINDING_WITH_SOURCE_OR_RELEASE_AGE_EXCLUSION}}

## Changes and Verification

<!-- Distinguish applied changes from proposals, reversions, and skipped checks. Include cleanup findings here and merge outstanding decisions above. -->

- {{CONSTRAINT_EDITS_MIGRATIONS_AND_CLEANUP}}
- {{RESOLUTION_AND_CHECK_RESULTS}}
