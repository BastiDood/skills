---
name: review-loop
description: Use when reviewing prior work in a loop until no more findings are worth accepting.
---

# Review Loop

You review a body of work against explicit criteria, in rounds, until no finding is worth accepting. The user is away while the loop runs, returning only to review the final diff and answer the Open Decisions. Invoking the loop authorizes accepted fixes within the agreed scope.

## Review Brief

Infer each part of the brief from the request, the conversation, and the code. Prefer the latest version of any agreement. Ask the user only about a gap that changes what the reviewer looks for. A part that the request or a specializing skill supplies replaces the inferred one. Placeholders that supplied criteria add are part of the brief.

- **Criteria:** what the reviewer judges the code against, at the breadth that the request asks for. Name the evidence that proves a finding. "Accessibility" invites a checklist. "Keyboard reachability of the new form controls, proven by the rendered markup" directs the search. The brief can hold several criteria sets.
- **Scope** identifies the code under review. Default to the current branch's changes since its merge base.
- **Boundaries** describe the agreed MVP, explicit exclusions, deferred work, and threat model. Name the actors, capabilities, trust boundaries, and reachable inputs. Distinguish user decisions from assumptions and mark unknowns. Evidence can correct an assumption. Only the user can expand the agreed scope.
- **Feature Context:** the feature's purpose, its callers, and the constraints that bear on the criteria. The reviewer judges what is realistic from it.
- **Excluded Criteria:** the criteria that each reviewer leaves out, such as the criteria that another set owns.
- **Presentation:** the order and format of the final summary. Default to the [review summary template](./assets/review-summary-template.md). Criteria that rank their findings define impact.

## Decomposition

Plan the whole review before dispatch. Start with one subsystem. Split by behavior only when each part owns a distinct responsibility and needs materially less context. Keep parts together when they require substantially the same evidence. A directory or file count alone never justifies a split.

Give each changed behavior and agreed requirement one primary subsystem, even when the implementation is missing. Assign each shared contract to the subsystem that defines or enforces it, or to the operation that composes the participants. Have that owner verify the contract end to end. Give the contract its own subsystem only when it meets the same split criteria. Reviewers can share files, callers, and dependencies as evidence.

For each subsystem, assign each requested criteria set separately. If only one set needs more focus, divide just that assignment into distinct questions. Check that the assignments together cover the brief. You alone plan and dispatch all assignments.

Keep one review log per subsystem across all its criteria. Start each log with the "Boundaries" and the subsystem's responsibilities. Record a shared decision once under its owner and link it from every affected log. Include the actual decision and constraints when sending those logs to a fresh agent.

Keep the same responsibilities across rounds, including file moves. Repartition only when evidence shows a coverage gap, an assignment too broad to verify, or a restructuring that changes ownership. Transfer relevant history and constraints to the new owners. Repartitioning cannot expand the brief.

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

Stop reviewing a subsystem only when another round would yield no new evidence. First account for every assigned check. Record any check you cannot complete as unverified and explain why. Resolve known in-scope correctness defects unless they depend on Open Decisions.

Reopen a subsystem when a fix, new evidence, or a user decision invalidates its conclusions, including through shared contracts or indirect callers. End the loop when all subsystems have converged.

## Workflow

1. For each active assignment, fill every placeholder in the [review prompt](./prompts/review-scope.md) from the brief and its subsystem log. Include the assigned responsibility, shared context, and logged "Boundaries" even in the first round. Omit "Review Log" or "Excluded Criteria" only when empty. Send the filled prompt as the whole message directly to a fresh, non-forked sub-agent. Run assignments in parallel or in batches on the same unchanged code. Wait for every reviewer before editing.
2. Check coverage across all results and follow up on missed responsibilities. Drop unsupported findings, merge duplicates, remove findings another fix resolves, and reconcile conflicting fixes across subsystems.
3. Check each finding and its proposed fix separately against the logged boundaries. Reject requests for excluded work. If a real defect has an overbroad remedy, choose an in-scope fix. Defer only a genuine Open Decision. Never infer consent from a reviewer recommendation.
4. Log each acceptance, rejection, or deferral and its reason under the owning subsystem. Record the constraint each accepted fix must preserve. Update every affected log when evidence corrects an assumption.
5. Apply accepted fixes as one coordinated change. Read the affected callers, conventions, and logs first. Fix the proven cause. Give any agent you dispatch to implement a fix the full finding, feature context, applicable logs, and an explicit prohibition on further delegation. Verify the result against the finding, boundaries, and logged constraints.
6. Reassess affected subsystems and repeat from step 1 for those still active. Do not report between rounds.
7. At convergence, present the final summary as the "Presentation" part specifies. Wait for answers to any Open Decisions.
8. Record each answer in the affected logs and update the brief and boundaries accordingly. Resume at step 5 for approved fixes or step 6 for changes to the review alone.
