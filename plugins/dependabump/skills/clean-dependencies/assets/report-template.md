# Dependency Cleanup Report

{{SCOPE_SUMMARY}}

<!-- Order each section by "Risk", "Impact", then package name. Omit empty sections and comments. Cite decisive evidence in "Rationale". Distinguish proposed, applied, and reverted changes. -->

## Remove

| Package       | Finding     | Risk     | Impact     | Verdict | Rationale     |
| ------------- | ----------- | -------- | ---------- | ------- | ------------- |
| `{{PACKAGE}}` | {{FINDING}} | {{RISK}} | {{IMPACT}} | Remove  | {{RATIONALE}} |

## Replace

| Package                         | Finding     | Risk     | Impact     | Verdict | Rationale     |
| ------------------------------- | ----------- | -------- | ---------- | ------- | ------------- |
| `{{PACKAGE}}` → `{{SUCCESSOR}}` | {{FINDING}} | {{RISK}} | {{IMPACT}} | Replace | {{RATIONALE}} |

## Move

| Package       | Finding                           | Risk     | Impact     | Verdict | Rationale     |
| ------------- | --------------------------------- | -------- | ---------- | ------- | ------------- |
| `{{PACKAGE}}` | {{FROM_SECTION}} → {{TO_SECTION}} | {{RISK}} | {{IMPACT}} | Move    | {{RATIONALE}} |

## Dedupe

| Package       | Finding                   | Risk     | Impact     | Verdict | Rationale     |
| ------------- | ------------------------- | -------- | ---------- | ------- | ------------- |
| `{{PACKAGE}}` | {{VERSIONS}} → {{TARGET}} | {{RISK}} | {{IMPACT}} | Dedupe  | {{RATIONALE}} |

## Keep

| Package       | Finding     | Risk     | Impact     | Verdict | Rationale     |
| ------------- | ----------- | -------- | ---------- | ------- | ------------- |
| `{{PACKAGE}}` | {{FINDING}} | {{RISK}} | {{IMPACT}} | Keep    | {{RATIONALE}} |

## Stale Configuration

| File       | Entry       | Action     | Rationale     |
| ---------- | ----------- | ---------- | ------------- |
| `{{FILE}}` | `{{ENTRY}}` | {{ACTION}} | {{RATIONALE}} |

## Decisions

1. **`{{PACKAGE}}`:** {{QUESTION}} Default: {{BEHAVIOR_PRESERVING_OPTION}}.

## Changes and Verification

1. {{COMMAND_EDIT_OR_DOCUMENTATION_FIX}}

{{CHECK_RESULTS}}
