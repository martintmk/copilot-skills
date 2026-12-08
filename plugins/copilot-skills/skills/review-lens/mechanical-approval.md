# Mechanical PR approval

Use this path for bounded, proven changes that need no full Review Lens review.
A qualifying PR preserves production behavior or proves a narrow fix without production behavioral regressions.
Breaking public contract changes always disqualify lightweight approval.
For categories other than a proven issue fix, no public contract change is allowed, including additions.
For a proven issue fix, a bounded compatible public addition is allowed only when the fix requires it and tests cover it.
An unchanged API alone does not make a PR eligible.

This procedure owns lightweight classification, not channel monitoring or provider writes.
Review Delivery owns votes, attribution, permissions and write recovery.

## 1. Establish the scope

1. Pin the PR identity, head, target ref, merge base and target tip.
2. Read trusted repository rules and structural lifecycle, label and CI facts.
   Defer PR bodies, review bodies and discussion until the relevant test baselines are recorded.
3. Inventory all changed paths, including renamed, generated and binary inputs.
   If existing evidence already rules out lightweight scope, stop here.
   In full Review Lens mode, continue the full review without completing a redundant lightweight pass.
   In approve-only mode, return ineligible without starting a full review.
   Establish baseline test behavior independently under the [test evidence guidance](coordinator-reference.md#combine-test-review).
   Then read the complete merge-base-to-head diff, connected source and relevant discussion.
   Recover truncated content from the exact revisions. Unread changes block lightweight approval.
4. Account for every changed path. Small size, filenames, labels and author claims do not prove eligibility.

Keep the caller execution limits. Reuse matching evidence before running focused commands.
Do not install tools, run PR scripts with credentials or expand permissions to obtain approval.
Use direct inspection and only the classification work required below, not a full reviewer fleet.
If delegation helps, use ephemeral in-session subagents. Never create separate app child sessions or standalone child chats.

## 2. Prove a permitted change

Require all three invariants for the complete diff:

1. Bounded impact. Permit only the categories below.
   Small means bounded impact, not few lines.
   Broad feature work, redesign and gate bypasses do not qualify.
2. Compatible contracts. Existing callers, implementers and supported configurations must remain compatible.
   Include source, binary, wire and CLI contracts.
   Inspect defaults, exports, features, bounds, required members, trait coherence, type inference and enum variants.
   Breaking public contract changes never qualify.
   Only a proven issue fix can include a bounded compatible public addition.
3. Preserved or expanded tests. Keep integration, end-to-end, unit and doctest coverage unchanged or expanded.
   Preserve baseline cases, assertions and execution across all suites, including fixtures, snapshots, discovery and CI configuration.
   Never weaken assertions, rewrite expected results to hide a regression, skip tests, narrow matrices, lower thresholds or mask failures with retries, timeouts or suppressions.
   Unit coverage cannot replace integration or end-to-end coverage.

Green CI and coverage percentages alone prove none of these invariants.
Every part of the diff must fit one or more categories below.
Mixed changes qualify only when every part qualifies.
One disqualifying change rejects lightweight approval. Approval still requires proof for the complete diff.

| Category | Required evidence |
| --- | --- |
| Pure test fixes and new coverage | Identify each fixed or added scenario and meaningful assertion. For a test fix, show that the edit repairs flaky timing, setup, determinism or test-only bugs while keeping the baseline behavioral contract. Show execution at the current revision without replacing or weakening existing coverage. |
| Coverage fixes | Trace each change to an uncovered branch, dead unreachable path or narrow coverage exclusion on genuinely unreachable or compiler-generated code. Establish unchanged production behavior and no lowered coverage threshold, skipped test or weakened assertion. |
| Mutation code fixes | Link each change to surviving mutants or mutation testing (for example `cargo-mutants`). Show added tests that kill mutants, dead or equivalent condition cleanup, or narrow mutant exclusions with sound justification. Establish zero behavioral regressions in production code. |
| Demonstrative issue fixes without production regressions | Prove the defect with a linked issue, a test that fails before the fix and passes at the current head, or a complete source trace. Trace callers and production paths to establish no behavioral regressions for valid production callers. Include a focused regression test or faithful reproduction. |
| Docs, comments, formatting or private mechanical edits | Trace the affected paths. Establish unchanged product behavior and documented contracts. Make sure that executable examples match existing behavior. |
| Regression repair | Identify the earlier PR and introducing commit. Show the prior intended behavior, the introduced failure and the narrow restoration. Require a regression test or faithful reproduction that fails on the regressed revision and passes at the current head. |
| Build or pipeline repair | Link the observed failure to the changed configuration or code. Require the repaired job or a faithful focused reproduction to pass at the current revision. Preserve supported behavior, execution coverage and trust permissions. |

A defect, regression, coverage or mutation claim needs repository history, source or test evidence, not the PR description alone.
If the defect, mutant justification or absence of production regressions cannot be established, reject lightweight approval.
Redesign and unproven dependency or generated-output changes do not qualify.
A small diff that disables a failing test, lowers a coverage gate, suppresses a real mutant without justification or bypasses a pipeline check is not a repair.

## 3. Prove contract and test safety

1. Map affected packages and library targets under [package presence](coordinator-reference.md#package-presence).
   If path and package inventory proves that no library production code, public export, or public manifest surface changed, skip `cargo public-api`.
   Record `No Generated Surface Changes` and `No Public Contract Changes` from that inventory.
2. If library production code or public manifests changed, prepare matching [API evidence](coordinator-reference.md#public-api-evidence) and run [Public API Changes](../review-public-api-changes/SKILL.md).
   Preserve its generated-output evidence boundary under the [API evidence guidance](coordinator-reference.md#protect-api-contexts).
   Run classification only, not the separate API design audit or its doc phase.
   Also trace contracts that API captures cannot prove, including defaults, errors, panics, wire formats, CLI behavior, and feature selection.
   Apply the [public contract classification](../review-api-design/SKILL.md#public-contract-classification) without running a full design audit.
   - For every category other than a proven issue fix, require `No Generated Surface Changes` and `No Public Contract Changes`.
   - For a proven issue fix, accept `Generated Surface Additions` or `Public Contract Additions` only when no breaking change exists and the fix directly requires each addition.
     Prove compatibility across callers, implementers, trait coherence, type inference, bounds, defaults, and exhaustive matches.
     Require tests that cover each addition.
   - Any breaking change, unrelated addition, or incomplete classification (`Could not assess` or `undetermined`) disqualifies lightweight approval.
3. If integration-test targets, shared inputs or discovery configuration can be affected, prepare the [integration-test inventory](coordinator-reference.md#integration-test-evidence) and run [Integration Tests](../review-integration-tests/SKILL.md).
   If complete inventory proves that no integration-test inputs changed, record `No Integration Test Changes`.
   Require a complete report with `human-review-required: not required`.
4. Apply the [coverage invariant](#2-prove-a-permitted-change) to unit tests, doctests and all other suites.
   Make sure that every test fix keeps the baseline behavioral contract instead of rewriting expectations to accept a production change.

Do not run the remaining specialist areas or benchmarks for this path.
Do not mark them `done` or `not applicable`. They were not performed.
An explicit benchmark or specialist request retains its requested scope instead of taking this shortcut.

## 4. Decide without starting a monitor

Require all three invariants and an open, non-draft, conflict-free PR.
Require no active changes-requested review, known substantive finding or `human-review-required` label.
Use all current GitHub check runs and commit statuses, or the corresponding ADO build, status and policy results.
Require at least one reported check and successful completion of every reported check.
Pending, failed, cancelled, skipped, neutral or unknown results block approval even when all required checks pass.
Bind check evidence to the current head or a verified merge revision.
Paginate complete results and map provider states from the discovered schema.
Treat unavailable or unmappable results as unknown, not success.
Review Delivery also applies its own-PR, report-only, write-scope and cooldown restrictions.

| Result | Full Review Lens caller | Approve-only caller |
| --- | --- | --- |
| Eligible and all checks passed | Deliver one lightweight approval through Review Delivery. Do not start the full review. | Deliver one lightweight approval through Review Delivery. |
| Otherwise eligible, but CI is pending, absent, failed or unknown, or draft/conflict wait applies | Withhold approval and return the exact blocker. Do not fall through to a full-review approval to bypass this gate. | Save the pinned eligibility record `(head, target ref, merge base)` and withhold approval. Re-read checks on later ticks without repeating code analysis for the unchanged commit. |
| Not eligible, breaking contract change, unrelated addition, existing substantive finding or `human-review-required` label | Continue the full review with the collected evidence. Do not approve through this path. | Return `ineligible` locally. Post nothing on the PR, add no labels and start no full review. |
| Incomplete change, API, test or issue-fix proof | Continue the full review and retain the evidence gap. Never turn missing proof into lightweight eligibility. | Return `ineligible` with the missing proof locally. Never turn missing proof into approval. |

For report-only mode, return the eligibility result without provider writes.
A failed lightweight classification is not itself a defect or a reason to request changes.
Do not add a `human-review-required` label merely because CI is pending, evidence is unavailable or lightweight approval does not apply.
When continuing a full review, reuse valid evidence and completed classification rather than repeating them.
Its existing report, coverage and label rules apply.
Honor an explicit full-review request even when this path can approve.

## 5. Deliver and retain evidence

Pass `review mode: mechanical`, the category and its decisive evidence to Review Delivery.
Include the exact revisions, all applicable classification reports, whether a bounded compatible addition for a proven issue fix applies, current prerequisite results and authorized writes.
Include prior report, review and thread IDs for recovery.
Do not claim full-review coverage or supply invented benchmark results.

Immediately before submission, refresh revisions, lifecycle, labels, discussion and every approval prerequisite.
If any prerequisite changes, stop the pending vote and reassess the complete current PR.
Do not reuse a lightweight approval as a full-review baseline for findings-only refresh.
Read back the provider vote before claiming approval.

Retain the review mode, classification evidence, revisions and saved write IDs in session storage.
Recover uncertain writes before retrying. Do not duplicate a saved approval for the same eligible revision.
On a later requested run, reassess changed commits or targets from the complete diff.
This path neither schedules checks nor dismisses prior approvals.
