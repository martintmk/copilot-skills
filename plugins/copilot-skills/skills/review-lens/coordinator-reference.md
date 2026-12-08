# Review Lens coordinator reference

This reference gives strategies for multi-scope reviews.
It defines evidence outcomes, not one required reasoning process.
Use only the sections that help the current change.

## Evidence-led routing

Start with the complete changed-path inventory and affected contracts.
Consider every Review Lens area, then spend effort according to risk, uncertainty and user intent.
Route connected code, tests and documentation together when they need the same reasoning.
Do not invoke specialists only to fill an area ledger.
Review breadth is fixed: cover every changed path and material risk or name the gap.
Review depth scales with the claim. Strong findings need stronger proof than routing decisions or questions.

### Record coverage

Keep one coverage record. For a small direct review, a short scope note is enough.
For delegated, blocked or multi-stage work, record:

| Field | Content |
| --- | --- |
| Inputs | Exact revisions or local input digest |
| Scope | Changed paths and affected contracts |
| Evidence | Decisive source, tests, generated output or execution |
| Status | Covered, blocked or pending, with material limits |
| Owner | Only when work is delegated or resumed |

Completion requires every changed path and material risk to be covered or named as a gap.
It does not require a separate entry for every specialist area.
Missing execution limits runtime claims.
Missing source or required contract evidence prevents a clean result.
Use this record to produce the compact public coverage receipt.
Do not create a second area ledger or publish worker IDs.

### Best-effort completion

Finish independent work when another scope is blocked.
Preserve valid evidence and try another method when it can add information or resolve the cause.
Do not repeat a command, reviewer handoff or setup attempt when no relevant input changed.

| Blocker | Adaptive response | Required boundary |
| --- | --- | --- |
| Source acquisition prohibited or failed | Keep the blocker for new source analysis. [Refresh and deliver saved findings](#when-the-head-moves). | No dispatch against missing source or empty review publication |
| Tool or setup failure | Diagnose the cause, use another supported tool or repair the prerequisite within existing permissions | Keep inputs and configuration comparable |
| Reviewer or context limit | Continue directly, narrow the unfinished scope or transfer it with saved evidence | Do not repeat completed work |
| Missing API or test evidence | Finish independent source review and retain proved observations | Do not claim the missing classification |
| Benchmark unavailable | Finish source performance review and report measurement limits | Do not make measured claims |
| Partial publication | Resume through Review Delivery with confirmed write IDs | Do not repeat analysis to repair a write |

Install tools or acquire dependencies only when required and permitted.
Do not change reviewed inputs, lockfiles or requested configurations to make evidence succeed.
Stop recovery when alternatives no longer add evidence or the expected value does not justify their cost.

When generated API evidence is missing, source observations can still describe proved contract concerns.
Label them as source-based and keep the API classification incomplete.
They cannot determine a clean human-review decision.

Deliver supported findings after useful independent work and recovery finish.
Name every material gap and the smallest missing prerequisite.
An incomplete review has no clean verdict or approval.

### Establish applicability

Trace changed definitions, generated inputs, features, dependencies and shared test inputs to their consumers.
Expand scope through a concrete contract connection.
Stop where evidence shows that the selected configuration is unaffected.

| Applicability | Action |
| --- | --- |
| Relevant | Review the connected scope |
| Unknown | Resolve the question or retain a coverage gap |
| Absent with evidence | Record the boundary and skip specialist work |

Filenames, diff size and unchanged test files do not prove absence.

### Choose review owners

Review connected work directly unless delegation provides useful parallelism, isolation or specialist context.
Keep one owner for a continuous trace by default, but split or transfer work when that improves evidence quality.
Combine areas that need the same evidence and return distinct findings only when their conclusions differ.
Do not duplicate completed analysis to seek agreement.

When delegating specialist checks (such as public API, Rustdoc or test checks), use ephemeral in-session subagents.
Never call `create_session` to spawn app child sessions or standalone child chats for specialist checks, retries or newer commits.
App child sessions and standalone chats remain in the sidebar and clutter the workspace.

Inherit the session model, tools, permissions and execution limits.
Newer models can choose different decomposition and tool strategies while preserving the evidence outcomes in this file.

### Combine test review

The test contract must be established independently of the changed implementation and changed expectations.
The reviewer can choose reading order and tools.
Changed code or author rationale cannot be the sole proof of intended behavior.
Use base tests, public contracts, requirements and callers to identify preserved, removed or newly approved behavior.

Share relevant evidence between `review-tests` and `review-integration-tests`.
Return separate classifications when both skills apply.
Do not require a separate context merely because implementation was already read.
If prior context creates uncertainty, state the limit and seek independent evidence rather than restarting by default.

### Protect API contexts

Public API classification must be justified by complete, matching generated surfaces.
Source, discussion and docs can explain impact or disprove an interpretation.
They cannot replace missing generated output or turn an incomplete comparison into no change.

An isolated reviewer context is optional.
If you use an isolated context, run an ephemeral in-session subagent. Never create a standalone app child chat (`create_session` with `session_kind: "chat"`).
Track which claims come from generated output and which come from source.
When using `review-public-api`, follow its evidence rules and keep renderer limits explicit.
Docs can remove or narrow a design concern when they show intended use.

If another source disproves an output-based claim, remove or narrow the delivered claim.
Do not alter the underlying capture or hide a remaining classification gap.

### Bound handoffs and follow-ups

Give delegated work a clear objective, exact inputs, material scope, available evidence and required result.
Include repository rules and execution limits.
Keep large logs and inventories in artifacts.

Before dispatch, complete [PR source preparation](SKILL.md#prepare-pr-source-before-review) in the repository that the reviewer will use.
Pass the prepared head, target ref, merge base, repository location and verified remote identity.
Include the source-acquisition permission statement from that procedure.
Keep source acquisition separate from dependency downloads and executable evidence.
Do not turn a build or checkout-change prohibition into a fetch ban.
If the caller explicitly prohibits acquisition, retain that blocker instead of dispatching against missing source.
New commit IDs do not repair an unavailable object database or clear an unchanged prohibition.
Keep missing API captures as a coverage gap, not a prerequisite for source reviewers.

Let the receiver choose its internal method.
Request follow-up only for a precise gap, contradiction or changed input.
Reuse saved valid work and avoid sending another reviewer to repeat the same scope.

### Schedule evidence by dependency

Start work when its required inputs are available.
Handle ready results and material follow-ups before optional preparation.
Run independent work in parallel when this does not violate measurement isolation or shared-input safety.
Use completion notifications instead of progress polling.

## Shared setup and reuse

Never mutate reviewed inputs or switch a shared checkout to produce evidence.
Collect package ownership and reusable discovery once when practical.
Reuse an artifact when its inputs, scope, configuration and tool behavior match the new use.
If inputs change, rebuild only dependent evidence.

Producers own their detailed freshness rules:

- `review-public-docs` owns rustdoc JSON generation and reuse.
- `review-public-api` and `review-public-api-changes` own public-surface evidence.
- `review-integration-tests` owns integration-test inventory.
- `metabench-compare` owns benchmark setup, isolation and measurement.

## Package presence

Map affected packages and library targets at base and head.
Use available metadata, manifests and history.
Prove absence from a complete inventory, not from a failed build.
Track added, removed, renamed and moved libraries.

Include consumers only when a changed input can affect their public surface.
Unresolved connections remain coverage questions.

## Public API evidence

When a Rust library surface can change, provide complete base and head captures for each affected configuration.
Keep package, features, target, toolchain and rendering behavior comparable.
Use any supported producer that satisfies the specialist skills' evidence requirements.
Record tool identity and material renderer limits.

Do not prescribe one command in the coordinator.
If capture generation fails, continue independent work and apply [best-effort completion](#best-effort-completion).

## Integration-test evidence

When integration-test contracts can change, inventory affected targets and their shared inputs at both revisions.
Include discovery and execution configuration that can add, remove or skip a target.
Use base expectations as independent evidence.
Keep full inventories in artifacts.

## Benchmark evidence

Run benchmarks when the user asks or when measured performance evidence is material and an eligible target exists.
Give `metabench-compare` exact inputs, relevant repository rules and existing discovery.
The helper chooses commands and owns measurement isolation.

Do not delay ready review findings for pending measurements.
Record their owner, inputs and state, then use Review Delivery for an authorized follow-up.

## When the head moves

A push while a full or focused review is in progress calls for a findings refresh, not another full review.
Keep the reviewed commit, coverage gaps, finding evidence and confirmed write IDs. Use saved results even if the reviewers stopped.

1. Read the latest head for the same open PR. Compare the target ref and merge base when available.
   Record the observed head separately from the commit each finding was last verified against.
2. Compare the reviewed and latest revisions only for the existing findings.
   If local objects are missing, try the [permitted narrow fetch](SKILL.md#prepare-pr-source-before-review) or read the provider's source and diff at those commits.
   If one route fails, use the other when permitted. Neither requires switching the checkout.
   Follow each finding through changed callers, dependencies, tests and discussion that affect its evidence.
   A moved line alone proves neither a fix nor a defect.
3. Give each finding a result. A missing object or truncated diff limits only claims that need the missing evidence.

   | Result at the observed head | Evidence and delivery |
   | --- | --- |
   | Still applies | The current code still demonstrates the defect. Carry the finding to its current location. |
   | Fixed | The change removes the cause or its impact. Exclude it from current findings. Keep the evidence in the review record. |
   | Not verified | The available evidence proves neither outcome. Deliver the finding at its last verified commit, not as a current defect. |

4. Send the results to [Review Delivery](../review-delivery/SKILL.md#publish-findings-after-a-push) in the same run.
   If the head moves again during publication, do not wait for a stable branch.
   Keep confirmed writes and deliver unchecked findings in the revision-qualified report.
   Leave new-finding review of later commits for a separately due or requested review.

For a retarget, rebase, force push or changed merge base, use the new cumulative PR diff to establish scope.
Do not assume the old commit is an ancestor or the defect still belongs to this PR.
Rebuild coverage before giving a new verdict, not before delivering qualified findings.
If only the target tip changed and the diff is unchanged, refresh integration and CI claims.
For changed local inputs, review the changed inputs before reporting them as current.

This refresh does not renew [mechanical eligibility](mechanical-approval.md#5-deliver-and-retain-evidence) or make old benchmark measurements current.
