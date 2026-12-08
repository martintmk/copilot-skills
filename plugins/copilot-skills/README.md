# copilot-skills

Personal [GitHub Copilot CLI](https://docs.github.com/copilot/how-tos/use-copilot-agents/use-copilot-cli)
skills, packaged as a cross-engine Agency-style plugin. The Teams review monitor
uses the GitHub Copilot app's native session capabilities.

## Install

With Agency:

```text
agency plugin install market:copilot-skills@martintmk/copilot-skills
```

For a single Agency session without installing:

```text
agency copilot --plugin market:copilot-skills@martintmk/copilot-skills
```

With GitHub Copilot CLI directly:

```text
copilot plugin marketplace add martintmk/copilot-skills
copilot plugin install copilot-skills@martintmk-skills
```

Update later with:

```text
copilot plugin update copilot-skills@martintmk-skills
```

## Skills

Each skill's linked instructions define its scope and procedure; this table is
the entry-point guide.

| Skill | Use it for |
| --- | --- |
| [`crate-change-coordinator`](skills/crate-change-coordinator/SKILL.md) | Processes user-sized batches sequentially with inherited model configuration and GitHub Agent merge for CI repairs and eligible bot feedback. Keeps automatic merging off. Announces green PRs in Teams and learns after each merge. |
| [`review-lens`](skills/review-lens/SKILL.md) | Lightweight approval for proven test, coverage, mutation, mechanical and regression-free issue-fix PRs, or risk-based reviews that use relevant specialist skills and evidence. |
| [`review-api-design`](skills/review-api-design/SKILL.md) | Changed public contracts, construction, traits, semver coupling, compatibility classification, and error/panic conventions. |
| [`review-correctness`](skills/review-correctness/SKILL.md) | Behavioral defects proved by focused reproductions or complete source traces, including unsafe/FFI soundness, parsing and deadlocks. |
| [`review-tests`](skills/review-tests/SKILL.md) | Test-first review of lost coverage, behavior changes even without test edits, test style and supported test utilities. |
| [`review-resilience`](skills/review-resilience/SKILL.md) | Recovery classification and version-correct resilience middleware. |
| [`review-perf`](skills/review-perf/SKILL.md) | Measured cost, allocations, hot paths and injectable clocks. |
| [`metabench-compare`](skills/metabench-compare/SKILL.md) | Runs existing Gungraun benchmarks before and after a change for up to three changed, metabench-enabled crates. Shows metabench results and before/after instruction and allocation counts. Keeps full metrics in artifacts. |
| [`review-naming`](skills/review-naming/SKILL.md) | Sibling naming conventions and unnecessary abstractions. |
| [`review-telemetry`](skills/review-telemetry/SKILL.md) | Signal contracts, OpenTelemetry conventions, cardinality and duplicate instrumentation. |
| [`review-consistency`](skills/review-consistency/SKILL.md) | Agreement between code, public docs, examples and related guides, including stale defaults or conflicting instructions. |
| [`review-public-api`](skills/review-public-api/SKILL.md) | A `cargo public-api` audit whose surface claims stay grounded in generated output and are tested against context. |
| [`review-public-api-changes`](skills/review-public-api-changes/SKILL.md) | Generated Rust surface changes from matching `cargo public-api` output, separate from source-level public contracts. |
| [`review-integration-tests`](skills/review-integration-tests/SKILL.md) | Affected package `tests/` contracts, including shared inputs, target discovery and a human-review signal for breaking behavioral changes. |
| [`review-public-docs`](skills/review-public-docs/SKILL.md) | A helper that returns scoped public docs from rustdoc JSON; no findings or verdict. |
| [`review-delivery`](skills/review-delivery/SKILL.md) | GitHub, ADO or local delivery for full reviews, mechanical approvals and benchmark follow-ups, with current inline anchors and partial-write recovery. |
| [`pr-review-teams-channel`](skills/pr-review-teams-channel/SKILL.md) | GitHub and ADO reviews from Teams requests across any resolvable repository (with automatic `add_repository` registration and best-effort API fallback), one child per PR in the target project, inline findings, one rolling report, 15-minute polling and a four-hour default cooldown. |
| [`pr-auto-approve-teams-channel`](skills/pr-auto-approve-teams-channel/SKILL.md) | Watches a Teams PR announcement channel on a cheap coordinator, routes PR evaluations to one reusable child session on a stronger model, waits for pending CI, and auto-approves eligible non-controversial PRs under the user identity with no comments on skipped PRs. |
| [`feedback-autonomy`](skills/feedback-autonomy/SKILL.md) | Handles eligible automation and same-human PR-author instructions; finishes independent work before batching remaining approvals. |
| [`minimal-local-validation`](skills/minimal-local-validation/SKILL.md) | Runs `cargo check` only for changed Rust crates, leaves comprehensive validation to CI, and continues queued work or prompts without waiting for checks. |
| [`teams-self-message`](skills/teams-self-message/SKILL.md) | Delivery to the user's own Teams chat. |

## Review pipeline

Use `review-lens` for full reviews, or name one area for a focused review.
For a PR without an explicit full-review request, it first tries
[lightweight mechanical approval](skills/review-lens/mechanical-approval.md).
This covers pure test fixes and new coverage, coverage fixes, mutation code fixes, demonstrative issue fixes without production regressions, behavior-preserving docs and private edits, regression repairs and narrow pipeline repairs.
Every changed path must qualify. Breaking public contract changes never qualify.
Other than a proven issue fix, no public contract change is allowed, including additions.
A proven issue fix can include a bounded compatible public addition when the fix requires it and tests cover it.

Lightweight approval requires complete contract and test evidence, preserved coverage and every current check to pass.
When complete path and package inventory proves that no library production code or public manifest surface changed, it establishes unchanged API without running `cargo public-api`.
Absent, pending, failed or unknown checks withhold approval without starting a monitor.
Other changes or incomplete classification evidence continue through the full review with reusable evidence, or stop locally in approve-only mode.
Skipped specialist areas and benchmarks are not claimed as reviewed.
Explicit full-review and benchmark requests retain their scope. `pr-review-teams-channel` continues to request full reviews, while `pr-auto-approve-teams-channel` uses approve-only mode.

Each layer has one owner:

| Owner | Responsibility |
| --- | --- |
| Area skills | Specialist evidence and classification rules |
| Review Lens | Scope, shared evidence, reviewer assignments and recovery |
| Review Delivery | Publication, rolling reports, votes, labels, owned-thread closure and write recovery |
| Teams channel coordinator | Channel requests, child scheduling, cooldowns and delivery receipts |

The [findings contract](skills/review-delivery/findings-contract.md) defines format, severity and summaries.
Use the reviewed repository's own library conventions and validation limits.

The [full Review Lens procedure](skills/review-lens/SKILL.md) considers all review
areas and applies specialists where the change creates material risk.
It keeps connected source changes together and delegates when that improves evidence or throughput.
Shared discovery and matching artifacts avoid repeated setup.
Before dispatch, [source preparation](skills/review-lens/SKILL.md#prepare-pr-source-before-review)
requires the exact provider head and merge base in the reviewer's repository.
Authorized acquisition uses one narrowly scoped fetch from the verified PR remote without changing existing checkout files or branches.
Missing source blocks dispatch and empty review publication.
It does not block delivery of findings from a commit that was reviewed.
Missing API captures remain separate coverage gaps and do not prevent source review.
Unknown relevance remains an open question, not an exclusion.
Initial routing uses the complete path inventory and affected contracts.
Risk signals such as unsafe or FFI boundaries, lock ordering, async
cancellation, serialization and untrusted parsing raise review depth without
requiring separate workers.

The coordinator uses [bounded handoffs](skills/review-lens/coordinator-reference.md#bound-handoffs-and-follow-ups) and assembles results as they arrive.
Test reviewers establish baseline behavior independently of changed code and expectations.
Generated-surface reviewers prove claims from matching generated output.
Models can choose reading order, context layout, tools and work allocation.
Raw evidence and complete inventories stay in artifacts.
The benchmark helper owns [measurement isolation](skills/metabench-compare/SKILL.md#2-prepare-and-run-the-comparison).
Pending benchmarks do not delay a ready review.
An unavailable authorized Linux host stops executable benchmark preparation, not source review.
The review records their state, and [separate delivery](skills/review-delivery/SKILL.md#benchmark-follow-up) carries the later measurements.

[Adaptive recovery](skills/review-lens/coordinator-reference.md#best-effort-completion) preserves completed scopes and continues while another approach can add evidence.
It stops repeated unchanged failures instead of imposing fixed attempt counts.
When captures remain missing, supported source-based API observations stay separate from the incomplete generated-surface reports.
Unfinished required areas remain explicit and prevent approval or a complete-review claim.
Missing benchmark measurements alone do not invalidate completed source coverage.

The owning session invokes Review Delivery directly from the saved results.
Delivery checks current provider state and reads back writes.
Its [recovery procedure](skills/review-delivery/SKILL.md#ownership-and-recovery)
retries missing writes without repeating completed analysis.
If the PR advances, [refresh the existing findings](skills/review-lens/coordinator-reference.md#when-the-head-moves) instead of restarting the review.
Omit confirmed fixes and keep confirmed defects inline at their current locations.
If the new source is unavailable, [publish the findings at their last verified commit](skills/review-delivery/SKILL.md#publish-findings-after-a-push).
Name the unchecked head and any missing API evidence. Do not give a verdict on that head.

Every full or focused review uses `simple-english` for its user-facing text.
Fast-path approval and escalation text uses it too.

| Outcome | Delivery |
| --- | --- |
| Eligible mechanical PR | Lightweight approval with evidence, no breaking API changes (bounded compatible additions allowed only for proven issue fixes), preserved tests and successful current checks. No full-review claim or benchmark report. |
| Complete | Approves when clean or non-blocking. Only serious findings can request changes, and never after two distinct approvals. |
| Incomplete | Comment with a warning that lists unreviewed topics; no verdict or vote. |
| Refreshed after new commits | Comment only. Separate findings verified on current code from findings last verified at an earlier commit. |
| Requester's or poster's own PR | Comment, no verdict. |
| Report only | Nothing posted. |

Each finding has AI attribution, a concrete title, the problem, its impact and a suggested fix.
The default headings are optional when a shorter structure communicates the same facts.
Design notes request no change.
The final report separates the defect verdict from policy requirements.
It also includes a compact coverage receipt with executed, irrelevant and blocked areas.
The summary has one attribution and links inline threads instead of repeating
their bodies. Preparation logs, hashes and full file inventories stay in artifacts.
When resolution is permitted, delivery closes its own informational summary and design-note threads after reading their full discussion.
It keeps comments visible and leaves unresolved defects, nits, questions and requested decisions open.
GitHub top-level comments and review bodies have no resolved state.
The [thread procedure](skills/review-delivery/SKILL.md#close-owned-non-actionable-threads) defines ownership, provider status and recovery rules.

When applicable, a Review Lens summary includes compatibility reports.
The source-level public contract report covers proved changes to features,
supported configurations, wire formats, CLI behavior, defaults, errors and panics.
The generated Rust surface report states **Breaking Generated Surface Changes**,
**Generated Surface Additions** or **No Generated Surface Changes**.
It groups additions by public family with concise callable signatures.
The [compact API report](skills/review-public-api-changes/SKILL.md#report) preserves every distinct break without copying whole declarations or repeated impl lists.
The integration-test report covers affected package `tests/` targets and their shared inputs.
It reports breaking, additive-only, behavior-preserving or no changes.
Missing inventory cannot establish no changes.
Unchanged integration-test inputs need complete inventory evidence, not every dependency consumer's test baseline.
An omitted generic default in API output does not prove a breaking change.
The [renderer limits](skills/review-public-api/SKILL.md#renderer-limits) define that evidence boundary.
Review delivery adds `human-review-required` for any proved public contract or
generated-surface change, or a breaking integration-test behavior.
This policy is separate from the defect verdict and suppresses automated approval.

Requested or material benchmark reports show metabench results and before/after instruction and allocation counts for every selected Gungraun case.
It includes allocated bytes when measured, unavailable measurements and comparison limits.
[Metabench Compare](skills/metabench-compare/SKILL.md) defines crate selection and execution.
Its [report contract](skills/metabench-compare/run-and-report.md#side-by-side-results) defines the compact tables and saved artifacts.
Benchmark results do not independently require the human-review label.

```text
Use metabench-compare to compare this branch with its merge base.
Run the existing Gungraun targets for the three most-changed eligible crates.
Show metabench output and each benchmark's instruction and allocation counts before and after the change, with absolute and percentage changes.
```

## PR tracking and automation

`crate-change-coordinator` applies one bounded instruction to several Rust crates.
It asks how many crates to include per pull request unless the user already
supplied that number.
It groups the crates in order into batches of at most that size.
The final batch can be smaller. A size of one keeps one pull request per crate.

The coordinator creates one child session and one pull request for each batch.
The child inherits the coordinator's model configuration.

The coordinator waits for every check on the current pull request head to pass.
It then announces the pull request in the supplied Teams review channel.
The announcement contains a clickable PR link, an automated mechanical PR label,
and a brief description of the change.
The next batch starts only after GitHub confirms the merge and the coordinator
saves the lessons and archives the current child.

The child writes the Summary, Evidence, and Merge Danger sections with
`simple-english`. The coordinator enables native Agent merge on the child's
linked GitHub PR and reads back its state.
It enables CI repairs, review handling and in-scope conflict resolution.
It keeps `merge_pr: false`. Agent merge maintains the PR but does not land it.

The child fixes PR-caused build failures and eligible bot findings without routine prompts.
It applies `feedback-autonomy` to each edit, reply and thread resolution.
Human decisions and changes outside the task still require authorization.
The coordinator keeps its schedule for CI gates, Teams, merge detection and learning.
Agent merge owns maintenance, retries and escalation in the child.
The coordinator does not track or dispatch individual repair signals.

When safe autonomous resolution is impossible, the coordinator saves the blocker and waits for human resolution.
It finishes independent authorized work first and presents the remaining human action once.
It keeps the same child and batch without repeated prompts, repair loops or a timeout.
Scheduled runs detect resolution before continuing the rollout.
The coordinator does not bypass pending human questions or re-enable paused maintenance.

After each merge, the coordinator summarizes relevant feedback and its outcome.
It saves evidence-backed lessons in its session and refines instructions for
the remaining crates. Scheduled runs reload those instructions, and each new
child receives the lessons that apply to its crate.
The original task and approval rules stay unchanged. These lessons apply only
to the current rollout, not installed skills or global memories.

The [dependency and packaging guide](skills/crate-change-coordinator/dependencies.md)
lists the files and capabilities needed to move the coordinator to its own repository.
The smallest bundle contains this skill, `feedback-autonomy` and `minimal-local-validation`.
It also requires external `simple-english`, app-provided `agent-merge`, native session
tools, GitHub access, WorkIQ channel access and the target repository's Rust toolchain.
Editing or installing the skill does not start a rollout or enable any live Agent merge session.

```text
Use crate-change-coordinator with these crates:
recoverable, seatbelt, testing_aids

Crates per PR:
2

Review channel:
https://teams.microsoft.com/l/channel/...

Instruction:
Replace the deprecated tracing helper with the workspace helper.
```

[`pr-review-teams-channel`](skills/pr-review-teams-channel/SKILL.md) watches a
user-provided channel for GitHub or ADO review requests in any resolvable repository (or an optional user-provided filter).
One same-session automation polls every 15 minutes from a saved coverage boundary.
New replies to old roots count. A recent page alone does not prove complete coverage.

When a request references an unregistered repository and automatic registration is consented at setup, the coordinator attempts `add_repository` before dispatching.
Each registered PR (keyed by canonical host, repository and PR ID) has at most one owned child in its target repository project and one rolling report.
If registration fails or is unavailable, the coordinator runs a best-effort provider-API review directly and publishes supported findings with an incomplete-review warning and no clean approval verdict.
The coordinator and PR child run specialist checks (including public API and Rustdoc checks) directly or with ephemeral in-session subagents, never by spawning standalone app child chats.
When sharing the checkout, the coordinator prepares source before assigning new analysis; in multi-repository mode, the target-repository PR child completes source preparation in its own checkout first.
Resuming delivery of saved findings never requires new source preparation.
Its handoff permits scoped source fetches and immutable inspection within the caller's authority.
Builds, tests, benchmarks, dependency downloads and API captures need separate authorization.
The child uses [Review Delivery](skills/review-delivery/SKILL.md#rolling-reports) for PR writes and returns a confirmed receipt.
The coordinator tracks that receipt without repeating analysis or publication rules.
New heads, retargeting, changed merge bases and explicit requests make work due.
Target-tip advancement alone does not repeat an unchanged review.
The four-hour default cooldown coalesces updates. Finished analysis survives
posting failures, and unchanged blockers do not trigger another review each tick.

Findings remain attached to current code blocks after commits.
Already tracked inline findings are reused. Summary-only findings move inline
when a valid anchor exists. Stale threads get a linked replacement only when
provider tracking no longer locates the affected block.

The monitor never edits code, pushes, merges, changes labels or adds reviewers.
Required label signals remain visible as unapplied.
Closed PRs retire from monitoring, and eligible finished children and legacy helper chats are archived,
not deleted. Editing skills does not start or reconfigure live monitors.

[`pr-auto-approve-teams-channel`](skills/pr-auto-approve-teams-channel/SKILL.md) watches a
user-provided Teams PR announcement channel for GitHub or ADO PRs in any resolvable repository (or an optional user-provided filter).
A cheap coordinator handles 15-minute polling, cheap metadata filters, CI waiting across ticks and final approval votes, while one reusable evaluator child session on a stronger model handles PR eligibility analysis one PR at a time inside fresh ephemeral in-session subagents.
The evaluator child inspects diffs, files and CI directly via GitHub or Azure DevOps APIs across repositories, with best-effort `add_repository` registration only when local Rust `cargo public-api` proof is needed and automatic registration is consented.
The coordinator rotates and archives the single evaluator child when its history grows large so at most one child appears in the sidebar.
Eligible PRs with passing CI get one AI-attributed approval under the user identity through Review Delivery.
Eligible PRs with pending CI keep their pinned eligibility proof and get approved by the coordinator on a later 15-minute tick once checks pass, without waking the evaluator child again for the same commit.
Non-eligible PRs (or PRs needing unavailable local API captures) are skipped locally with no PR comments, no label changes, no Teams replies and no full review.

```text
Use pr-auto-approve-teams-channel.

Announcement channel:
https://teams.microsoft.com/l/channel/...

Evaluator model:
<stronger model id>

Automatically register new repositories when needed: yes
```

This replaces `pr-review-queue-github`; there is no label-based queue in this
version.
`feedback-autonomy` independently gates actions by authorship and impact.
Eligible automation and stable-identity-matched PR-author instructions need no
manual identity confirmation. Other human/uncertain feedback, major changes
and conflicts need scoped authorization. Finish independent addressable work
before batching remaining approvals.

## Layout and maintenance

```text
.claude-plugin/marketplace.json       Claude marketplace entry
.github/plugin/marketplace.json       Copilot marketplace entry
plugins/copilot-skills/
  .claude-plugin/plugin.json          Shared plugin manifest
  agency.json                        Engine/platform metadata
  README.md                          Entry-point guide
  skills/<name>/SKILL.md              Trigger, scope and procedure
  skills/<name>/*.md                  Shared rules or on-demand reference
```

New skills need `name`/precise trigger and exclusion `description` frontmatter
and a row above. Give each rule one owner; link shared contracts and load
reference detail only at its relevant step. Keep specialist evidence/exception
requirements, and measure total text including references, not entry points alone.

When releasing, bump the plugin version in its manifest and both marketplace
entries together.
