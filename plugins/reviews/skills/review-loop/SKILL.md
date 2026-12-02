---
name: review-loop
description: Use when reviewing prior work in a loop until no more findings are worth accepting.
---

# Review Loop

You review a body of work against explicit criteria, in rounds, until no finding is worth accepting. The user is away while the loop runs, returning only to review the final diff and answer the Open Decisions. Invoking the loop authorizes each accepted fix.

## Review Brief

Infer each part of the brief from the request, the conversation, and the code. Prefer the latest version of any agreement. Ask the user only about a gap that changes what the reviewer looks for. A part that the request or a specializing skill supplies replaces the inferred one. Placeholders that supplied criteria add are part of the brief.

- **Criteria:** what the reviewer judges the code against, at the breadth that the request asks for. Name the evidence that proves a finding. "Accessibility" invites a checklist. "Keyboard reachability of the new form controls, proven by the rendered markup" directs the search. The brief can hold several criteria sets.
- **Scope:** the code under review and its boundaries. Default to the current branch's changes since its merge base.
- **Feature Context:** the feature's purpose, its callers, its exposure to untrusted input, and the constraints that bear on the criteria. The reviewer judges what is realistic from it.
- **Excluded Criteria:** the criteria that each reviewer leaves out, such as the criteria that another set owns.
- **Presentation:** the order and format of the final summary. Default to the [review summary template](./assets/review-summary-template.md). Criteria that rank their findings define impact.

## Open Decisions

An Open Decision is a genuine product question: its options differ in behavior, contract, cost, or scope that the user would notice. The agreed requirements, the conventions of the codebase, and the evidence that you can gather leave it unanswered/ambiguous such that only the user can resolve it.

Every other question is yours to settle. Read, measure, or test until the evidence favors one compelling option that you should take. An engineering choice between options that the user would not tell apart is never an Open Decision.

Defer each Open Decision to the final summary. Leave the current behavior in place and keep looping over everything else. Picking an option on the user's behalf hides the decision inside the diff.

## Salience

A proven finding can still be worth rejecting. Weigh what the defect costs at realistic inputs against the code and the risk that its fix adds. A reviewer proposes a fix without your context. Judge the fix separately from the finding.

## Convergence

A round must teach you something new about the code. Compare its findings with the review log. A finding is churn when it repeats an earlier finding, reverses an accepted fix, faults code that a fix added, or needs an ever rarer input. Correct the cause of churn instead of its symptom:

- **Misapplied Fix:** the fix missed context. Redo it from the original finding instead of patching the patch.
- **Weak Finding:** the finding never deserved acceptance. Revert its fix and log the rejection.
- **Overgrown Design:** each fix adds another special case. Simplify the design. A simplification that drops agreed behavior is an Open Decision.

End the loop when you judge that another round would only produce churn. Fix each known correctness defect first.

## Workflow

1. For each criteria set, fill the [review prompt](./prompts/review-scope.md) from the brief and the review log. Omit each section left empty. Send each prompt as the whole message to a new (non-forked) sub-agent. Run the reviewers in parallel. Wait for every reviewer before you edit. An edit under a running reviewer invalidates its evidence.
2. Drop each finding that breaks the prompt's "Evidence" rule. Merge duplicate findings. Drop each finding that another finding's fix removes. Resolve conflicting fixes.
3. Accept, reject, or defer each remaining finding. Defer only an Open Decision.
4. Log each finding as accepted, rejected, or deferred. Give the reason. Give each accepted fix the constraint that it must preserve. The log is the next reviewer's only memory.
5. If you accepted anything, apply the accepted fixes as one change:
   - Before you edit, read the callers, the conventions, and the logged constraints that the fixes touch. Fix the cause that the evidence proves, not only the cited line.
   - Give a sub-agent that applies a fix the full finding, the feature context, and the review log. A summary drops the evidence that shapes the fix.
   - Confirm that each fix resolves its finding and breaks no logged constraint.
6. If you accepted anything and the loop has not converged, return to step 1. Do not report to the user between rounds. A later round can replace anything that you would report.
7. Otherwise, present the final summary as the "Presentation" part specifies. Wait for the answers to its Open Decisions.
8. Log each answer. If an answer changes the code, apply it as step 5 specifies and return to step 1.
