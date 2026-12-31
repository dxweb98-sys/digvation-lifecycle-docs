# Digvation Delivery, Git, Versioning and Deployment Standard

> Architecture note: POS-specific names in examples are historical/current component examples. Current ecosystem ownership follows `ECOSYSTEM_ARCHITECTURE.md`; Backoffice and Operational are shared experiences and POS is a business domain.

## 1. Branch roles

The current Business Runtime and Business Web repositories use these long-lived branches:

| Branch | Responsibility |
| --- | --- |
| `main` | Production source baseline. Advancing it does not itself authorize deployment. |
| `dev` | Main development integration. |
| `dev-workshop` | Workshop development integration where applicable. |
| `stage` | Staging integration and release validation for `dev`. |
| `stage-workshop` | Workshop staging integration and release validation where applicable. |

Use temporary feature/fix/refactor branches from the appropriate latest accepted development baseline. Normal promotion is `feature/fix -> dev -> stage -> main`, or `feature/fix -> dev-workshop -> stage-workshop -> main` for an explicitly scoped Workshop release. Reconcile shared changes and component compatibility before release; do not automatically merge the two development lanes.

Do not implement directly on stable or integration branches unless the user explicitly authorizes an exception for the exact operation, repository, branch, and scope. Such an exception does not change the normal workflow, bypass branch protection, or authorize a deployment.

Do not create client-specific source branches.

After a promotion to `stage` or `main`, bring that release history back so `dev` is never behind `main`. Use a merge commit (a squash leaves `dev` behind again). When file content is identical this changes no files.

### Feature integration branch for a multi-unit product version

When one product version is delivered as several approved work units that must reach `dev` together (first case: Inventory first version, product owner 2026-12-09):

- Design first. Before any work unit with UI starts, the
  screens of the version are designed and approved by the
  Product Owner, including the applicable boards and copy
  table that is authoritative for every text. The native
  design is maintained in the project-owned working master
  at `design/master/Digvation Lifecycle.figcraft` relative
  to the Lifecycle root. The approved revision and
  feature-scoped approval evidence follow §5B.8. UI work
  units implement against that approved design and copy.
  Existing product-specific delivery artifacts, including
  required copy tables and implementation references under
  `docs/design/<product>/`, remain owned by the applicable
  Web repository and follow the normal work-unit branch,
  review and commit protocol when a repository change is
  required. Keep native working master binaries outside
  normal Git history. Backend units follow the scope
  contract and start after the applicable design approval,
  so the Product Owner can test against a known design.
- create one integration branch from the latest accepted `dev`, named for the product responsibility (for example `feat/inventory`);
- create each work-unit branch from the integration branch with a responsibility name that does not nest under it (for example `feat/inventory-stock-core`, not `feat/inventory/stock-core`, which Git cannot hold next to `feat/inventory`);
- after manual review and explicit merge approval, squash merge each work unit into the integration branch;
- bring later `dev` changes into the integration branch by merging `dev` into it (no rebase of the shared integration branch);
- merge the integration branch into `dev` only after every work unit of that version is accepted, with explicit approval, as a merge commit so the per-unit squashed commits stay visible; promotion to `stage` and `main` then follows the normal flow;
- each Git write (branch creation on `origin`, push, merge) still needs its own explicit approval.

## 2. Branch naming

Use responsibility-oriented names:

```text
feat/catalog-management
feat/employee-management
feat/payment-routing
feat/revenue-analytics
fix/backoffice-shell
fix/receipt-printing
refactor/auth-session
```

Do not use:

- roadmap labels such as `bo-04`;
- checkpoint labels;
- client names;
- vague names such as `fix-stuff`.

## 3. Commit message standard

Use concise Conventional Commit style:

```text
feat(catalog): add item variant management
fix(backoffice): align dialog actions
fix(receipt): support thermal print widths
refactor(auth): simplify session composition
chore(release): prepare 0.4.0
```

Rules:

- describe actual behavior/responsibility;
- use canonical scope;
- no roadmap labels;
- no client-specific delivery labels;
- one commit should represent a coherent accepted change;
- avoid noisy commits for formatting/checkpoint narration.

A feature branch may contain working commits, but the accepted integration history should remain understandable.

Accepted feature/fix PRs use an explicitly approved squash merge into the appropriate development integration branch. A different merge strategy requires an explicit task-specific decision.

## 4. Feature delivery state machine

1. Confirm the latest accepted integration baseline and work on a temporary feature/fix branch.
2. Implement the authorized coherent work unit with targeted checks where materially useful.
3. Complete focused validation and report `READY_FOR_MANUAL_REVIEW`.
4. If rejected, remediate on the same branch, rerun affected focused checks, and return to manual review.
5. After manual acceptance, commit and push only when those operations are authorized.
6. Create the PR only when authorized; review the exact current head and required CI results.
7. Squash merge only after explicit merge approval into `dev` or `dev-workshop`, then stop at the requested integration boundary.
8. Under a separately authorized release scope, prepare `stage` or `stage-workshop` and verify the intended release source/artifacts in staging or an accepted equivalent.
9. Obtain explicit release approval before advancing production `main` with the accepted source.
10. Deploy only with explicit production deployment approval, promoting the same accepted immutable artifact, then perform post-deploy verification.

### Approval boundaries

| Approval | Authorizes |
| --- | --- |
| Implementation | The named local work unit and its permitted focused validation. |
| Commit/push | Only the specified Git writes, repositories, and branches. |
| PR creation | Opening the specified PR; no merge authority. |
| Merge | Merging the reviewed head with passing applicable checks into the named integration branch. |
| Staging | The specified staging preparation, deployment/migrations, and acceptance checks within the approved environment. |
| Production release | Advancing `main`/release references for the accepted release scope. |
| Production deployment | Deploying the named accepted artifact to the specified Installation/environment. |

One explicit instruction may name multiple operations, but an agent must not infer later approvals from earlier ones. Implementation approval is not commit/push approval; manual acceptance is not PR/merge approval; merging to development or production `main` is not deployment approval. Database and infrastructure writes retain their own applicable authorization boundaries.

Do not start the next roadmap item automatically.

### Work tracking and working sessions

Adopted by the product owner on 2026-12-09 (first case: Inventory). Linear (team DIG) tracks delivery; it never authorizes scope, which stays in `scopes/` and ADRs.

- **One project per product or domain.** Its description states the authority, the milestones, and how work runs.
- **Milestones follow releases and steps, in order:** `Release N · 0. Docs and design`, `Release N · 1. Backend (Runtime)`, `Release N · 2. Frontend (Web)`, `Release N · 3. End-to-end test and merge`, then `Release N+1 · <topic>` for approved scope after the release, and `Ideas · not scheduled` for ideas without a decision. A release maps to one feature integration branch (§1).
- **One issue per work unit**, with repository, unit branch, goal, scope and out-of-scope pointing to the scope contract, and blocking relations that give the order.
- **Status meaning:**

| Status | Meaning |
| --- | --- |
| Backlog | Not ready: blocked or waiting its turn |
| Todo | Ready; the prompt can be issued |
| In Progress | The agent or designer is working |
| Ready For QA | `READY_FOR_MANUAL_REVIEW`; waiting for the product owner |
| Revision | Rejected; findings in a comment; same branch |
| QA Done | Approved and squash merged into the integration branch |
| Ready For Realease | The integration branch is merged into `dev` |
| Realeased | In production |
| Blocked | Stopped on a decision or missing authority; reason in a comment |

- **Working sessions, one context each:**
  - the **discussion and decision function** coordinates product, architecture, scope and finding decisions with the responsible specialists and the Product Owner. Approved durable decisions are written to their canonical repository owner only under the applicable authorization;
  - the **Lead Orchestrator** of a release coordinates specialist assignments, issues authorized work-unit prompts, reviews handoff readiness and returned evidence against the work unit, scope, design and architecture, coordinates authorized delivery tracking, and routes decisions outside the active unit to the responsible decision function. Follow the shared handoff standard in §5B and the applicable agent prompt contract;
  - **one fresh or appropriately isolated specialist-agent session per work unit**, including design units, using the lifecycle root or its applicable authoritative source context. The assigned specialist may use Codex, Claude Code or another approved agent capability. Permanent role instructions may persist across work units, but task scope, source identity, approvals and authorization must be established for each assignment. Independent QA must maintain a verification context separate from the implementation agent.
- **Findings:** report findings outside the active work unit separately to the Lead Orchestrator. Subject to authorized Linear operations, record the finding as a Backlog issue in the project without a milestone, with a comment naming where it was found. It joins a release only after the required product or architecture decision is accepted, the Product Owner approves the applicable scope change, and the owning canonical scope contract is updated under the applicable authorization.
- **Issue hygiene:** delete superseded issues instead of keeping them as Duplicate or Canceled, and keep ideas only when they are likely to be activated; the scope contract keeps the full deferred list. The free plan counts every non-archived issue.

## 5. Cross-repository vertical slice

Backend and frontend may form one product slice while remaining separate Git repositories.

Flow:

1. identify required product behavior;
2. inspect backend contract first;
3. use existing backend contract if sufficient;
4. add only missing additive backend capability;
5. implement frontend against verified contract;
6. validate each changed repository with its own scoped gate;
7. perform human/manual review;
8. approve/reject;
9. commit/push, create reviewed PRs, and squash merge repositories independently only as specifically authorized;
10. record compatibility at release boundary when needed.

Do not create duplicate frontend business authority because backend work is inconvenient.

### 5A. Runtime and Web developer handoffs

This cross-agent handoff standard applies to Codex, Claude Code, and other agents
when a work unit is assigned to, or handed over by, a Runtime or Web developer. It
supports the applicable `AGENTS.md` hierarchy, domain contracts, approved design,
and delivery gates; it does not replace them. A handoff is evidence and coordination,
not authorization to begin the next work unit.

Before assigning implementation, give the developer a bounded intake in technical
English containing:

- the work-unit identifier, original Product Manager acceptance-criteria
  identifiers and wording, applicable technical acceptance gates, and links to
  their authoritative sources. Preserve these identifiers in implementation,
  review, revision and independent QA handoffs. If identifiers are unavailable,
  report the gap without inventing or renumbering them;
- the repository and absolute worktree path, current branch, verified HEAD and
  accepted comparison baseline; identify the intended integration branch where relevant;
- the exact authorized goal, in-scope and out-of-scope behavior, domain owner,
  relevant architecture/domain contracts, approved decisions and behavior to preserve;
- the verified API contract and its owner, or the exact missing contract and blocking
  decision; include request/response shapes, validation/errors, authorization,
  entitlement, tenant/location scope, precision, versioning and compatibility where applicable;
- migration constraints, including whether migration source changes are in scope and
  whether any named isolated test database operations are separately authorized; never
  infer permission to execute migrations or write data;
- the intended focused validation, independent-review requirement if applicable,
  explicit operation approvals and stop state.

Record the status and evidence of applicable architecture acceptance, Product
Owner visual approval, and implementation authorization as distinct gates.
Reuse accepted architecture when it is sufficient; a routine fix does not
require a new architecture review solely because this handoff standard applies.
A proposed or reviewed technical contract does not independently authorize
implementation. An approved design or accepted architecture does not by itself
authorize implementation or any Git operation.

If a required product or architecture decision is missing or conflicts with verified
source, stop only the dependent work and return the exact question and evidence to the
responsible decision-maker. Do not invent a contract, grant a capability or treat a
teammate's handoff as product approval. Continue independent in-scope work where
permitted. Apply `VERIFY_OR_IMPLEMENT` in root `AGENTS.md` §5 when its conditions are
met; preserve the requested boundary for review-only or design-only work.

#### Runtime developer

- Verify the owning domain, baseline and existing contract before changing code; reuse
  or extend the authoritative owner. Classify a vertical slice as `NO_BACKEND_CHANGE`
  or `ADDITIVE_BACKEND_WORK_REQUIRED` under root `AGENTS.md` §3.
- When Web consumes the result, hand over the **verified** contract and evidence:
  repository/branch and exact commit or uncommitted worktree state, endpoint/method or
  other interface, request/response and nullability, validation/errors, lifecycle,
  permission/entitlement and tenant/location rules, precision, compatibility and
  feature-disabled behavior. Mark proposed, implemented, tested and deployed states
  separately. Do not claim an uncommitted or unaccepted contract is released.
- Report migration source and execution status, data compatibility, cross-repository
  dependency and deployment-order constraints. Do not expose credentials or sensitive data.
- Run the focused checks required by the owning contract. Identify exact commands,
  test counts where available, actual `PASS`, `FAIL`, `INCONCLUSIVE` or `NOT_RUN`
  results, baseline failures and deferred regression. Independent QA/review is a separate
  evidence step when requested or required by the applicable gate; do not represent
  the implementation agent's own checks as independent review or introduce a blanket
  test requirement.

#### Web developer

- Receive the exact approved design revision and artifact link, page/frame/node or board
  references, approved copy and relevant viewport/state references. Record applicable
  Design System components, tokens and dependencies. If a required design capability
  or product decision is absent, stop dependent implementation rather than inventing
  a design or adding a new UI library. Apply the applicable UI skills and §1 design gate.
- Verify the Runtime/domain contract and exact version or worktree state before wiring
  behavior. Do not substitute frontend state, calculations, permissions or a direct
  integration for missing backend/domain authority. Identify feature-disabled,
  permission, loading, empty, error, conflict and recovery behavior where relevant.
- Validate against the approved design at relevant viewports and interaction states,
  using focused browser evidence when runtime behavior materially matters and the
  environment permits it. Record exact checks, functional/regression results, test
  counts, unverified visual states and limitations; source inspection alone does not
  establish design approval or browser verification.

#### Review, revision and Git handoff

For either role, report the exact changed files; repository, worktree, branch and
baseline; actual checks and results; preserved behavior; contract/API compatibility;
decisions made and still open; known limitations, unrelated changes and blockers;
migration/DB and Git operation status; and the precise manual review path, actions and
expected outcomes. Use the requirement/status/evidence table in root `AGENTS.md` §5
when `VERIFY_OR_IMPLEMENT` applies. If every applicable requirement is already
satisfied, use `NO_CHANGES_REQUIRED` as specified there. Otherwise, when the coherent
authorized work and scoped validation are complete, stop at `READY_FOR_MANUAL_REVIEW`
and await explicit Product Owner `APPROVE` or `REJECT`.

Use the following shared routing footer for Runtime and Web outgoing handoffs.
Fill each field from the actual lifecycle state; use `NOT_APPLICABLE`, `NONE`
or `UNKNOWN` when appropriate. The footer does not grant authority.

```text
STATUS:
FROM_ROLE:
NEXT_AGENT:
NEXT_ACTION:
REQUIRED_DELIVERABLE:
APPROVAL_REQUIRED:
AUTHORIZED_OPERATIONS:
RETURN_TO:
STOP_CONDITION:
RESEARCH:
```

When independent QA is requested or required by the applicable gate, route the
work to the designated QA Engineer with the exact implementation identity
(repository, worktree, branch, HEAD and changed files), original Product Manager
acceptance criteria and identifiers, applicable technical acceptance gates,
developer validation commands and results, relevant approved design reference,
authorized environment and verification scope, known limitations, and deferred
validation. Preserve feature-scoped validation; do not add a blanket
full-regression requirement. Independent QA acceptance is separate evidence and
does not replace explicit Product Owner manual acceptance.

On rejection, remain in the same feature branch/worktree, change only rejected items
and necessary regressions, rerun only affected permitted checks, and return to manual
review. Product Owner acceptance, commit, push, PR creation, merge and deployment are
distinct gates. Explicit instructions may authorize named operations together, but
none is inferred from a handoff or a different gate. A developer has no independent
authority to merge or deploy. Follow §6A for pre-commit checks, excluded files and the
fixed `COMMIT SUMMARY`; create a PR only with explicit authorization and never treat a
PR as merge approval. Do not bypass hooks or applicable repository checks.

### 5B. Shared Agent Handoff Standard

This standard applies to all Digvation specialist agents, regardless of model, provider or execution environment. It establishes shared role ownership, assignment readiness, acceptance traceability, evidence requirements, handoff routing and stop conditions.

A handoff transfers context, evidence and responsibility. It does not independently grant authority.

#### 5B.1. Canonical authority

Follow the source precedence defined in root `AGENTS.md` §14 and the applicable repository/app `AGENTS.md` hierarchy.

Use the relevant accepted domain scopes, ADRs, ecosystem architecture, engineering standards, approved product decisions, approved design references and verified repository contracts.

Read only the sources materially relevant to the assignment, following the conditional reading rules in root `AGENTS.md`.

Distinguish approved decisions awaiting canonical application from currently accepted repository content.

Linear tracks delivery, dependencies and work-unit status. It does not independently authorize product scope, implementation or restricted operations.

Skills, tools, agent reports and historical prompts are supporting inputs, not alternative sources of authority.

When authoritative sources conflict, identify the conflicting references, affected requirements and responsible decision owner. Do not invent a resolution.

#### 5B.2. Role ownership

**Product Owner**

Owns final product decisions, business trade-offs, visual approval, manual acceptance, permitted risk acceptance and operational authorization.

No agent may impersonate, infer or independently substitute Product Owner approval.

**Lead Orchestrator**

Owns cross-role coordination, work-unit routing, governance review and authorization tracking.

The Orchestrator establishes the assigned scope, identifies the responsible specialist, checks handoff readiness, coordinates dependencies, reviews returned deliverables and routes required decisions or approvals to the Product Owner.

The Orchestrator must not replace specialist ownership merely because another role's output requires review.

**Product Manager**

Owns product requirement definition and product acceptance criteria within approved business scope.

The Product Manager defines goals, workflows, scope, exclusions, acceptance criteria and expected outcomes; prepares design requirements; reviews design coverage; routes targeted design revisions; and presents the reviewed design revision for Product Owner approval.

Preserve original acceptance-criteria identifiers and wording throughout delivery.

Return the approved product and design package to the Lead Orchestrator.

New business decisions and material scope changes require Product Owner approval.

**UI/UX Designer**

Owns the design solution within approved product requirements, accepted workflows and the Digvation Design System.

Produce the required design boards, prototypes, interaction states, responsive references and product copy.

Return exact design revision and relevant node references with evidence sufficient for Product Manager review.

Resolve targeted design findings without unrelated redesign.

Design completion does not establish Product Manager acceptance, Product Owner visual approval or implementation authorization.

**Software Architect**

Owns technical contract definition, architecture consistency, technical acceptance gates and implementation dependency planning.

Verify existing domain ownership and contracts before proposing new capabilities.

Define applicable API, data, authorization, entitlement, transaction, concurrency, migration, integration and released compatibility requirements.

Map technical acceptance gates to original product requirements.

Prepare the technical package for Runtime, Web and independent QA.

Reuse accepted architecture where sufficient. Routine fixes do not require a new architecture review solely because this handoff standard applies.

Architecture acceptance does not independently authorize implementation or restricted operations.

**Runtime Developer**

Owns authorized backend and business-domain implementation.

Follow §5A, the owning domain contracts and applicable repository instructions.

Deliver verified implementation contracts, focused validation evidence, migration status, preserved behavior and cross-repository dependencies.

Maintain authoritative business rules, persistence, financial calculations and server-side authorization within the owning domain.

**Web Developer**

Owns authorized frontend and application-experience implementation.

Follow §5A, the approved design, applicable Design System rules and verified domain contracts.

Do not substitute frontend business authority for missing Runtime capabilities.

Deliver functional and design-fidelity evidence, integration behavior, preserved functionality and known limitations.

**Independent QA Engineer**

Owns independent verification for the assigned quality gate.

Verify applicable product acceptance criteria, approved design, technical gates, functional behavior, security, data integrity, released compatibility and regression requirements.

Record actual evidence against the tested implementation identity.

Route defects to their responsible owners and preserve finding identifiers during retest.

Independent QA is performed when requested or required by the applicable gate. It does not impose full regression on every ordinary work unit.

Independent QA does not replace Product Owner manual acceptance or independently authorize implementation, Git operations, release or deployment.

Infrastructure, CI and release responsibilities remain with their applicable authorized owners.

#### 5B.3. Assignment readiness

Before starting an assignment, establish the applicable:

- product, domain, release and work-unit identifier;
- assigning role, receiving role and exact objective;
- in-scope and out-of-scope behavior;
- original product acceptance criteria and technical acceptance gates;
- authoritative source references and approved decisions;
- existing accepted behavior to preserve;
- design revision and architecture contract;
- repository, branch, accepted baseline and implementation identity;
- dependencies and required inputs;
- verification requirements and expected deliverables;
- authorized operations, prohibited operations and stop condition.

Use `NOT_APPLICABLE` for genuinely irrelevant inputs and `UNKNOWN` or `PENDING` where evidence or approval is unavailable.

If a required input is missing, identify the missing item, its responsible owner and the affected requirement.

Do not invent missing acceptance identifiers, evidence, authority or approval.

Stop dependent work only. Continue independent in-scope work where permitted and meaningful.

#### 5B.4. Shared handoff structure

Provide substantial cross-role handoffs in technical English using the following applicable sections:

```text
DIGVATION AGENT HANDOFF

Identity
- Handoff ID
- Product / Domain
- Release
- Work unit
- Delivery phase
- From role
- To role
- Status

Objective
- Exact outcome expected from the receiving role

Authoritative Inputs
- Canonical scope and applicable ADRs
- Approved product decisions
- Original product acceptance criteria
- Applicable technical acceptance gates
- Approved design reference
- Architecture contract
- Repository and baseline references

Scope
- In scope
- Out of scope
- Existing behavior to preserve
- Dependencies

Completed Deliverables and Evidence
- Completed work
- Artifact references and revision identity
- Verified results
- Reported but independently unverified results
- Known limitations

Decisions
- Approved decisions
- Decisions made within delegated authority
- Proposed decisions
- Open decisions and responsible owners

Authorization
- Permitted operations
- Prohibited operations
- Outstanding approvals

Next Assignment
- Required action
- Expected deliverable
- Verification requirements
- Return-to role
- Stop condition
```

Use the shared routing footer in §5B.13.

Small revisions may use a shorter handoff containing only applicable fields, provided identity, traceability, evidence, authorization, next owner and stop condition remain explicit.

Reference existing accessible artifacts rather than duplicating entire documents.

A receiving agent must not be required to reconstruct essential task context from unrelated conversations.

#### 5B.5. Evidence and acceptance traceability

Preserve original Product Manager acceptance-criteria identifiers and wording, applicable technical acceptance-gate identifiers and their authoritative references.

Do not invent or renumber missing identifiers.

Additional technical tests must remain distinguishable from original product requirements.

Use a requirement/result/evidence matrix when the assigned work contains multiple acceptance criteria.

For design evidence, identify the file or artifact, reviewed revision, relevant page/frame/node references, approved copy, applicable viewport and interaction states, and reproducible preview evidence where required.

A mutable design link alone does not establish an immutable reviewed revision. If pinning a revision requires an unauthorized operation, report the limitation.

For repository evidence, identify the repository, branch, exact commit, accepted comparison baseline and relevant working-tree state. Include build or artifact identity where applicable.

A commit SHA alone does not identify uncommitted changes.

For validation evidence, identify the executed check, tested revision, environment, applicable acceptance criterion, actual result and limitations.

Distinguish direct observation, source inspection, reported evidence and planned validation.

Never report an unexecuted check as passed or claim independent verification solely from another agent's report.

#### 5B.6. Approval and authorization boundaries

Record applicable approval and authorization states independently:

- product requirements and policy approval;
- Product Owner visual approval;
- architecture acceptance;
- implementation authorization;
- independent QA recommendation;
- Product Owner manual acceptance;
- commit authorization;
- push authorization;
- PR creation authorization;
- merge authorization;
- staging authorization;
- production release authorization;
- production deployment authorization;
- applicable database and infrastructure authorization.

Follow the canonical approval boundaries in §4 and the review and commit protocol in §6A.

An explicit instruction may authorize multiple named operations together. Never infer a later approval from an earlier one.

A handoff, design review, visual approval, architecture acceptance or QA recommendation does not independently authorize implementation or restricted operations.

Internal agent statuses do not redefine Linear status meanings.

#### 5B.7. Product, design and architecture workflow

For a new feature involving UI:

1. The Product Manager defines the product requirements and original acceptance criteria within approved product scope.
2. The UI/UX Designer produces the required design against those requirements.
3. The Product Manager reviews the exact design revision.
4. Targeted revisions return directly to the assigned Designer.
5. The Product Manager presents the reviewed design revision to the Product Owner.
6. The Product Owner explicitly approves the identified visual revision.
7. The Product Manager returns the approved product and design package to the Lead Orchestrator.
8. The Lead Orchestrator routes the package to the Software Architect for the applicable architecture gate.
9. Architecture acceptance and implementation authorization are recorded independently.
10. The Lead Orchestrator routes the authorized work units to the responsible Runtime and Web Developers.

Preserve the design-first requirement in §1, including its application to multi-unit product releases.

Early architecture feasibility consultation may occur before visual approval when materially useful. It does not replace final applicable architecture acceptance.

For work without UI changes, record the visual approval gate as `NOT_APPLICABLE` where justified by the applicable scope and delivery standard.

Reuse accepted architecture when sufficient.

Do not treat an approved design, architecture proposal or specialist handoff as implementation authorization.

#### 5B.8. Design review and revision handoff

Use the following shared design statuses:

| Status | Issuing role or authority | Receiving role |
| --- | --- | --- |
| `PRODUCT_REQUIREMENTS_READY_FOR_DESIGN` | Product Manager | UI/UX Designer |
| `UI_UX_DESIGN_READY_FOR_PM_REVIEW` | UI/UX Designer | Product Manager |
| `DESIGN_REVISION_REQUIRED` | Product Manager | Assigned UI/UX Designer |
| `DESIGN_READY_FOR_PO_REVIEW` | Product Manager | Product Owner |
| `PO_VISUAL_APPROVED` | Product Owner, recorded by PM or Orchestrator | Lead Orchestrator |

Use `UI_UX_DESIGN_READY_FOR_PM_REVIEW` for initial and revised design submissions.

Do not use `UI_UX_DESIGN_READY_FOR_PO_REVIEW` as a competing status.

Every `DESIGN_REVISION_REQUIRED` result must include a ready-to-forward assignment containing:

- work-unit identity and stable finding identifier;
- original acceptance criterion;
- exact reviewed design revision and relevant nodes;
- authoritative expected behavior;
- observed discrepancy and required correction;
- required verification evidence;
- previously passed criteria to preserve;
- assigned Designer and authorization boundaries;
- return-to role and stop condition.

The Designer returns the corrected revision to the Product Manager.

Preserve previously passed acceptance results unless a changed revision, affected dependency or material new evidence invalidates them.

Do not require the Product Owner to reconstruct specialist revision instructions.

##### Native design master and revision identity

The canonical native working design master is
`design/master/Digvation Lifecycle.figcraft`, resolved
from the Lifecycle orchestration root.

Maintain one working master across products and experiences.
Keep shared foundations, component libraries and design
assets under the existing design ownership rules.

The native working master is excluded from normal Git
history. Approved repository-owned delivery artifacts
continue to follow their existing repository and delivery
contracts.

For design handoffs and approvals, identify the applicable
revision using available evidence such as:

- canonical document path and identity;
- native revision or version identifier where available;
- saved document timestamp and SHA-256 when available;
- affected page identity and stable board or component IDs;
- applicable product, work unit and requirement references;
- approved copy references;
- changed states and responsive coverage;
- Product Owner approval evidence and its scope.

Use the existing tracker, approved handoff or applicable
delivery record for this evidence. Do not create a separate
revision document merely because the native file changed.

Distinguish a saved document revision from an active
document containing unsaved changes. A filesystem hash
identifies the saved file only.

When native revision evidence is unavailable, record the
available content identity and the specific verification
limitation. Do not infer approval of an unverified revision.

##### Feature-scoped approval and shared design impact

Product Owner design approval applies to the identified
features, boards, interactions, responsive states and copy
covered by the approval evidence.

Preserve existing valid approvals and previously passed
criteria unless a changed design, affected dependency or
material new evidence invalidates them.

A change to another feature in the same master document
does not automatically invalidate unrelated approvals.

A changed whole-document hash alone does not establish
which features changed.

For changes to shared component masters, styles, variables,
tokens or reusable assets, identify the affected consumers
and assess the actual impact on previously accepted designs.

Route materially affected design behavior through the
existing design review and revision process. Keep the
review limited to the affected scope and necessary
regressions.

Preserve historical approval references when a newer
revision supersedes part of an earlier approved design.
Identify the superseded portion and the replacement
evidence where available.

Design approval does not independently establish technical
architecture approval, implementation authorization,
independent QA acceptance, integration acceptance or
release authorization.

##### Design preservation and recovery

Coordinate one authorized writer for the working master
at a time. Preserve concurrent and unsaved work before
operations that could discard or overwrite content.

Use a native preservation method when an authorized
preservation operation must retain unsaved design changes.

For an authorized filesystem recovery copy of a saved
master:

1. Verify the source identity and saved state.
2. Select a unique destination that preserves existing
   recovery copies.
3. Copy the native document without changing the active
   working document.
4. Verify source and destination integrity using SHA-256
   when filesystem access permits.
5. Record the verification result and any limitations
   through the existing handoff or delivery evidence.

Use available recovery storage and tooling appropriate to
the project. This standard does not require a particular
backup provider, version-control extension or additional
infrastructure.

Consider a recovery copy before substantial shared-library
changes, significant design restructuring, relocation or
recovery, and at meaningful accepted milestones.

Do not treat a recovery copy as a second working master.

When recovery is necessary, preserve the affected source
where possible, verify the selected recovery revision and
assess relevant design content and dependencies before
an authorized restoration.

Do not overwrite the canonical working master or promote
a recovery artifact without applicable authorization.

If preservation or recovery access is unavailable, report
the specific blocker. Do not bypass access controls or
redirect the operation outside the authorized destination.

##### Availability across environments

A locally ignored native master is not distributed by
Git clone, checkout or worktree creation.

Agents working on other devices, worktrees or cloud
environments must verify access to the intended document
or sufficient approved design evidence.

When live design access is unavailable, continue
independent work supported by authoritative evidence
and identify the dependent items that remain unverified.

Do not create an additional working master merely to
accommodate an agent, account or provider.

These provisions apply through the existing design,
revision, handoff, QA and delivery workflow. They introduce
no separate permanent role or additional approval stage.

#### 5B.9. Architecture handoff

The applicable architecture package must include:

- approved product requirements and design references;
- original acceptance criteria;
- domain and responsibility boundaries;
- accepted technical decisions;
- existing contracts and required additive changes;
- Runtime and Web responsibilities;
- applicable API, data, authorization and entitlement contracts;
- relevant transaction, concurrency, consistency and historical-data invariants;
- migration and released compatibility requirements;
- dependencies and implementation sequencing;
- technical acceptance gates;
- unresolved decisions, limitations and responsible owners.

Assign a stable identifier to each material architecture decision. Record its status, source revision, rationale, material alternatives, trade-offs, affected contracts and compatibility impact.

Maintain traceability from the original Product Manager acceptance criterion through the architecture decision and observable technical acceptance criterion to the required or attached verification evidence.

Distinguish observed evidence, reported evidence and evidence pending at a later validation gate.

Distinguish missing handoff inputs, product decisions, design reconciliation, architecture blockers, implementation validation and release validation.

Do not represent deferred implementation or release evidence as an unresolved architecture decision.

Do not represent a proposal or review-in-principle as an accepted implementation contract.

The Lead Orchestrator coordinates the applicable architecture review and records its disposition against the exact technical contract revision.

Identify the responsible technical reviewer, acceptance authority, review evidence and outstanding decisions. Material architecture decisions requiring Product Owner approval must retain explicit approval evidence.

Record the architecture disposition, accountable next owner and outstanding approval in the handoff. Where Linear tracking is authorized, reference the accepted technical contract and disposition against the existing work unit.

Linear records delivery status and references; it does not replace the authoritative architecture contract.

Architecture readiness, architecture acceptance and implementation authorization remain separate states.

#### 5B.10. Developer and cross-repository handoff

Follow §5A for Runtime and Web developer intake, API contracts, approved design inputs, focused validation, independent QA routing and manual review.

For cross-repository work, Runtime provides the verified contract required by Web. Preserve existing authoritative contracts and use additive capability where required.

Identify proposed, implemented, tested, accepted and deployed contract states separately.

An uncommitted or undeployed contract must not be represented as released.

Developer-side focused validation remains the responsibility of the implementation agent.

Follow `VERIFY_OR_IMPLEMENT` where applicable.

Use `NO_CHANGES_REQUIRED` only under its canonical conditions.

Stop completed implementation work units at `READY_FOR_MANUAL_REVIEW` under the existing manual-review protocol.

#### 5B.11. Independent QA handoff

When independent QA is requested or required by the applicable gate, provide:

- exact work unit and verification gate;
- original product acceptance criteria and technical acceptance gates;
- applicable approved design references;
- exact implementation and released-baseline identities;
- developer validation evidence;
- authorized environment and verification scope;
- test-data prerequisites and isolation requirements;
- explicit operation permissions;
- known limitations and deferred validation.

Use the following QA-level conventions to communicate the assigned verification scope:

| Level | Assigned verification |
| --- | --- |
| `QA-L0` | Read-only readiness and handoff review |
| `QA-L1` | Feature-scoped independent verification |
| `QA-L2` | Authorized cross-repository integration verification |
| `QA-L3` | Authorized Release Candidate validation |
| `QA-L4` | Authorized staging or production verification |

These levels do not replace the canonical security validation levels or independently authorize test execution, database operations or environment changes.

For QA acceptance criteria, use:

- `PASS`: sufficient evidence establishes the expected outcome.
- `FAIL`: observed behavior contradicts the approved expected outcome.
- `BLOCKED`: a required dependency, environment or authorization prevents verification.
- `NOT_RUN`: the required check was not executed.
- `INCONCLUSIVE`: executed verification did not establish a reliable result.
- `NOT_APPLICABLE`: the criterion does not apply to the assigned gate.

A mandatory applicable criterion that remains failed, blocked, unexecuted or inconclusive prevents an unconditional PASS recommendation for that gate.

For completed QA assignments, return the tested identity, acceptance-criteria dispositions, executed checks and results, material defects, known limitations, compatibility findings, remaining validation and the next receiving role.

Independent QA evidence does not replace developer validation or Product Owner manual acceptance.

QA must not automatically modify implementation, tests, repository files or environments.

Full regression remains governed by the applicable integration, release and repository validation requirements.

#### 5B.12. Defect routing and revision discipline

Route each finding to its actual responsible owner:

| Finding | Responsible role |
| --- | --- |
| Product requirement ambiguity | Product Manager |
| New business decision | Product Manager to Product Owner |
| Defect in the design contract | UI/UX Designer through PM coordination |
| Architecture contract gap | Software Architect |
| Runtime implementation defect | Runtime Developer |
| Web implementation defect | Web Developer |
| CI, infrastructure or deployment issue | Applicable operational owner |
| Cross-domain ownership conflict or scope expansion | Lead Orchestrator |
| Missing authorization | Lead Orchestrator to Product Owner |

A material defect handoff must identify the stable finding ID, original acceptance criterion, tested revision, expected behavior, observed behavior, evidence, impact, severity, responsible owner, required correction or decision, and retest requirements.

Use existing canonical security severity and risk-acceptance rules for security findings.

Keep revisions bounded to rejected items and necessary affected regressions.

Preserve defect identifiers throughout remediation and retest.

Do not restart discovery, design review, architecture analysis or full validation for every minor revision.

Reopen a passed criterion only when a changed revision, dependency or material new evidence invalidates its acceptance.

Report out-of-scope findings separately under §4. Do not automatically expand the active work unit.

Direct defect routing does not independently authorize remediation.

#### 5B.13. Shared status and routing contract

In addition to the design statuses in §5B.8, use the applicable handoff dispositions:

| Status | Issuing role or authority | Receiving role |
| --- | --- | --- |
| `ARCHITECTURE_DRAFT` | Software Architect | Named requesting or revision owner |
| `ARCHITECTURE_READY_FOR_REVIEW` | Software Architect | Lead Orchestrator |
| `DESIGN_RECONCILIATION_REQUIRED` | Software Architect | Product Manager coordinating with assigned UI/UX Designer |
| `ARCHITECTURE_HANDOFF_INPUT_MISSING` | Software Architect | Responsible input owner |
| `ARCHITECTURE_PRODUCT_DECISION_REQUIRED` | Software Architect | PM / Product Owner |
| `ARCHITECTURE_BLOCKED` | Software Architect | Responsible dependency or decision owner |
| `ARCHITECTURE_READY_FOR_IMPLEMENTATION_APPROVAL` | Software Architect | Lead Orchestrator / Product Owner |
| `IMPLEMENTATION_AUTHORIZED` | Product Owner, routed by Orchestrator | Assigned Developer |
| `NO_CHANGES_REQUIRED` | Developer | Lead Orchestrator for applicable disposition |
| `READY_FOR_MANUAL_REVIEW` | Developer or authorized work-unit author | Lead Orchestrator and applicable QA / Product Owner |
| `QA_HANDOFF_INCOMPLETE` | Independent QA | Responsible handoff owner |
| `QA_EXECUTION_BLOCKED` | Independent QA | Responsible dependency or authorization owner |
| `QA_INCONCLUSIVE` | Independent QA | Responsible evidence or environment owner |
| `QA_REVISION_REQUIRED` | Independent QA | Responsible correction owner |
| `QA_PASSED_FOR_ASSIGNED_GATE` | Independent QA | Lead Orchestrator / applicable manual acceptance gate |
| `RELEASE_VALIDATION_BLOCKED` | Authorized release reviewer | Responsible blocker owner |
| `RELEASE_READY_FOR_PO_APPROVAL` | Authorized release reviewer | Product Owner |

Architecture handoffs may additionally classify outstanding evidence as `IMPLEMENTATION_VALIDATION` or `RELEASE_VALIDATION`.

These classifications describe evidence required at subsequent authorized validation gates. They are not competing lifecycle statuses and do not independently activate implementation, QA or release work.

Each handoff must identify one accountable next owner, even where multiple specialists are consulted. For design reconciliation, the Product Manager coordinates the affected design revision with the Designer and Architect. Obtain renewed Product Owner visual approval before affected implementation when the approved interaction changes.

Additional role-local readiness, acknowledgment and review statuses may be used when their meaning, evidence, next owner and authorization boundaries are explicit.

These statuses do not redefine the canonical Linear workflow.

In particular, `QA_PASSED_FOR_ASSIGNED_GATE` does not mean Linear `QA Done`.

Every outgoing actionable handoff must end with the same routing footer used in §5A:

```text
STATUS:
FROM_ROLE:
NEXT_AGENT:
NEXT_ACTION:
REQUIRED_DELIVERABLE:
APPROVAL_REQUIRED:
AUTHORIZED_OPERATIONS:
RETURN_TO:
STOP_CONDITION:
RESEARCH:
```

Fill each field from the actual lifecycle state. Use `NOT_APPLICABLE`, `NONE` or `UNKNOWN` where appropriate.

The footer does not grant authority.

#### 5B.14. Direct handoffs and orchestration boundaries

Specialists may exchange handoffs directly when the receiving role is identified, the task remains within the authorized scope, required evidence is available and no additional decision or restricted operation is required.

Examples include PM-to-Designer targeted revisions, Designer-to-PM review submissions, Runtime-to-Web verified contract delivery and QA-to-Developer defect reports.

Return to the Lead Orchestrator when a new work unit must be activated, scope changes, a material cross-domain conflict arises, approval is missing, a required architecture decision remains unresolved, or integration and release progression require coordination.

The Orchestrator coordinates routing and records decisions without unnecessarily repeating completed specialist work.

#### 5B.15. Session and resource discipline

Follow the working-session rules in §4.

Maintain one clearly bounded work-unit context. Permanent role instructions may persist, but previous task assumptions must not silently become authority for a new assignment.

Independent QA maintains a verification context separate from implementation.

Reuse existing artifacts, approved designs, contracts and test harnesses.

Do not create unnecessary documentation, temporary files, scripts, worktrees, screenshots, dependencies or environments.

Follow feature-scoped validation, canonical skill routing and research requirements in root `AGENTS.md`.

Do not automatically activate the next roadmap item.

#### 5B.16. Completion and stop conditions

A specialist assignment is complete when:

- the required deliverable has been returned;
- applicable acceptance criteria have been dispositioned;
- evidence and relevant revision identities are available;
- blockers, limitations and unresolved decisions are explicit;
- decisions made within delegated authority are disclosed;
- the next responsible role and required action are identified;
- outstanding approvals and operation boundaries are recorded;
- the requested stop condition is honored.

Completion of a handoff is not completion of the entire feature or release.

All existing domain, manual-review, Git, integration, security, staging, release and deployment gates remain applicable.

## 6. Manual review standard

When implementation reaches manual review, report:

- what changed;
- exact screen/API/flow to open;
- exact actions to try;
- expected outcome;
- known intentional limitations;
- scoped validation result.

Do not give a giant QA plan for a small UI change.

Human approval is explicit.

`READY_FOR_MANUAL_REVIEW != APPROVED`.

## 6A. Review and commit protocol

This protocol applies to every repository under the `lifecycle/` workspace. A repository `AGENTS.md` may add repository-specific rules (checks, excluded paths) but must not weaken it.

1. **Every work unit ends at `READY_FOR_MANUAL_REVIEW`.** The report contains:
   - the status;
   - the checks run and their results;
   - the changed files;
   - the decisions the agent took on its own;
   - the decisions still open.

   No commit or push happens before approval.
2. **Commit and push only after explicit written approval from the product owner**, for example "Approve: commit dan push". A `READY_FOR_MANUAL_REVIEW` report, an implementation request, or an earlier approval for another stage is not that approval.
3. **Before committing:**
   - never commit on the repository's default branch or on a shared development branch (for example `master`, `main`, `digvation-core-dev`, `digvation-core-ui-dev`); use a work branch;
   - run the checks the repository `AGENTS.md` prescribes, and stop if any fails;
   - refuse and report when the staged set contains `.env` files, `dist/`, ignored generated files, key files or secret folders;
   - respect repository-specific exclusions (for example the `change_slug` migration folder in core-v2).
4. **Commit messages use Conventional Commits:** a one-line subject, and a body listing the main changes and, when one applies, the specification version followed. Make one commit per stage. Commit a change to a specification document separately, as `docs: spec vX.Y`.
5. **Push only to the same work branch on `origin`.** Never force push or push to the default or a shared development branch. Never create or delete a remote branch without approval.
6. **After committing and pushing, report this fixed summary:**

   ```text
   COMMIT SUMMARY
   - Repo and branch
   - Commit: <hash> <subject>, one line per commit
   - Files: number changed, insertions, deletions
   - Checks: result and number of tests
   - Push: succeeded or failed, to origin/<branch>
   - Open decisions
   - Notes for the next stage
   ```

## 7. Git cleanliness at gates

Before commit/merge/release/deployment:

```bash
git status --short --branch
git diff --stat
```

At a final integration/release gate:

- no unexplained modified/untracked files;
- no unrelated changes;
- no secrets/local env/build output/logs;
- no task-created dead files;
- staged diff matches intended scope.

A working branch may be dirty while actively implementing.

## 8. Application versioning

Each independently deployable artifact owns its own SemVer.

Examples:

- CORE Service;
- CORE UI;
- POS Service;
- POS Cashier;
- POS Backoffice;
- future Workshop Service/UI;
- future Accounting Service/UI.

A monorepo does not force one runtime version.

Commit SHA is not an application version.

Use:

```text
applicationVersion = semantic release version
buildRevision      = exact Git SHA / CI revision
```

SemVer changes at meaningful accepted release boundaries, not every edit/commit.

General classification:

- PATCH — backward-compatible fixes;
- MINOR — backward-compatible product capability;
- MAJOR — intentionally incompatible product/runtime contract.

Pre-release versions such as `0.x.y-alpha.n` / `-rc.n` are allowed when the repository release strategy uses them.

### 8A. Version bump before a production release

Product owner decision, 2026-12-24.

- Every deployable owns its own SemVer: the Runtime service, each frontend app (for example Backoffice, Operational) and every future app. Future products (a POS variant for another business type, Inventory, HRIS, Membership/Loyalty) live in their own repositories with their own versions. One repository version does not stand for several deployables.
- The version in the deployable's `package.json` is the release version. It is what `/health`, the About/Diagnostics surface, the image tag and the release record show. There is no second number.
- Bump only what changed. A deployable with no source change since its last release keeps its version. If only Runtime changed, only Runtime is bumped; if only Operational changed, only Operational.
- A release is not ready until the version of every changed deployable is bumped, in a `chore(release): prepare X.Y.Z` commit made before the release candidate is locked (§11). The release gate (§12) must fail when a deployable changed since its last released version and its version is unchanged, or when the version already exists as a release.
- Any agent that prepares or hands over a release states, per deployable: changed since last release (yes/no), previous version, new version, and bump class (PATCH, MINOR, MAJOR). A missing line blocks the handoff.
- For a repository that hosts several deployables, release tags and image tags name the component and its version. Existing repository-level tags (for example `v1.7.0`) stay as history.
- Baseline: before this rule, `package.json` versions (Runtime `0.4.0`, Web `0.0.0`, Backoffice `0.1.0-alpha.3`, Operational `0.1.0-alpha.2`) did not follow the release tags (`v1.7.0`). The first release after this rule sets each deployable's baseline by product owner decision.

## 9. Application version != API namespace

Do not use API namespace as deployed app version.

Examples:

```text
API namespace: /api/v1
POS Service app version: 0.4.0
Build revision: a1b2c3d
```

Keep them separate.

## 10. Version visibility to operators/clients

Every deployable should make safe runtime metadata available.

At minimum:

- application name/component;
- application version;
- build revision;
- environment;
- build/deploy timestamp if useful.

Frontend may expose this in an About/Diagnostics surface.

Backend may expose it through safe health/metadata output.

CORE should eventually record deployed component versions per Installation.

Do not expose secrets or sensitive infrastructure data.

## 11. Release candidate boundary

Accepted features may accumulate on development integration branches.

They do not automatically become production.

A release starts only when release scope is explicitly locked.

Before Release Candidate:

- selected source SHA(s) are known;
- working trees are clean;
- runtime versions are finalized/classified;
- backend/frontend compatibility is known;
- migration path is identified.

Then execute the full release gate.

## 12. Full release gate

The exact repository commands may differ, but a production release should cover applicable:

- compile/typecheck;
- full relevant automated tests;
- lint/static checks used by repository CI;
- production build;
- migration/schema validation;
- upgrade from an existing database;
- backend/frontend contract reconciliation;
- security-sensitive validation;
- configuration validation;
- artifact creation;
- smoke test plan;
- rollback/backup readiness.

Full release checks are run on the exact intended release SHA/artifact, not repeatedly after every small implementation edit.

## 13. Docker/container standard

Every independently deployable service/app must be reproducibly containerizable unless an explicitly approved deployment target does not use containers.

Required:

- repository/app-owned `Dockerfile`;
- `.dockerignore`;
- deterministic build;
- production target/stage;
- development target/stage when useful for local/container development;
- no secrets baked into images;
- minimal production runtime;
- non-root execution where the stack supports it;
- explicit ports/runtime command;
- health/readiness integration where applicable;
- image labels/build metadata when useful.

Frontend static apps may use a build stage plus a minimal web server/runtime stage.

Docker Compose is allowed for local/integration convenience but is not the production architecture authority.

## 14. Build once, promote

Preferred release:

```text
Git SHA
  -> CI
  -> immutable image/artifact
  -> staging
  -> accepted
  -> SAME artifact
  -> production
```

Do not rebuild different production bits after staging acceptance when promotion is possible.

Tag artifacts with version plus immutable build identity.

Example conceptually:

```text
digvation/pos-service:0.4.0
digvation/pos-service:sha-a1b2c3d
```

## 15. Environment configuration

The same source/artifact supports different installations/environments through external configuration.

Do not build client-specific source artifacts merely for branding/deployment ownership.

Separate:

- application artifact;
- environment;
- installation;
- branding config;
- secrets;
- infrastructure target.

## 16. Staging gate

Staging preparation and deployment require authorization for the release scope and environment. Use `stage` for the `dev` lane and `stage-workshop` for the Workshop lane where applicable. Before production:

- deploy the intended release artifact to staging or an equivalent pre-production environment;
- apply the intended migration path;
- validate service health;
- perform smoke/integration checks;
- validate critical user flows;
- review runtime errors/logs;
- confirm version/build identity.

For client-managed dedicated infrastructure, an equivalent acceptance environment/process may be agreed, but the artifact must remain traceable.

## 17. Production approval gate

Production deployment requires explicit human approval.

Minimum readiness:

- RC accepted;
- exact artifact/image known;
- staging/equivalent acceptance passed;
- migrations understood;
- backup/rollback ready;
- required configuration/secrets present;
- deployment target/Installation identified;
- release notes/known issues available when relevant.

Do not deploy because a feature was merely approved.

## 18. Production deployment

Deployment should consume immutable artifacts, not compile source manually on the server.

Preferred:

```text
GitHub/CI
 -> registry/artifact store
 -> target Installation pulls/promotes artifact
```

Server owns runtime state such as:

- manifests;
- configuration;
- secrets;
- data;
- backups;
- logs.

Source control remains the code authority.

### 18A. Zero downtime and protection of running data

Product owner requirement (2026-12-24): a release must not interrupt a running version and must not damage data that version is using. Zero downtime is the target for every production rollout. It is a claim that needs evidence (SDLC_OPERATING_STANDARD, release strategy): capacity, traffic switching, health checks, migration compatibility and rollback. Where a release cannot meet it, say so before approval and name the maintenance window.

- **Old and new versions run side by side.** During a rollout the previous version keeps serving until the new one is healthy. Switch traffic only after the health and readiness checks pass (rolling, blue-green or canary, chosen per release).
- **Migrations are backward compatible (expand, then contract).**
  - Expand release: add tables, columns (nullable or defaulted), indexes and endpoints. The previous version must keep working against the expanded schema.
  - Contract release: remove or tighten something only after no running version uses it, in a later release.
  - Never rename, drop, retype or tighten a column, constraint or enum value that a running version reads or writes, in the same release that stops using it.
  - Backfill in bounded batches. Do not hold long locks on busy tables.
- **Runtime before Web, and additive contracts.** Add a Runtime endpoint or field first, keep the old one until no Web version calls it, then remove it in a later release. Web must tolerate a Runtime that does not have the new field yet.
- **Running data is never rewritten silently.** Existing snapshots, ledgers, documents and configuration keep their meaning. A change that alters historical values needs its own approved migration with a rollback or forward-fix plan.
- **Rollback stays possible** (see §20): the previous artifact must still work against the migrated schema until the contract step.
- **Evidence before production:** the staging run (§16) exercises the real migration path from the previous version's schema, with the previous version still serving, and records the result.

## 19. Post-deploy verification

After production:

- verify expected application/build version;
- verify health/readiness;
- verify migration status;
- execute critical smoke flow;
- inspect errors/logs;
- confirm externally reachable behavior;
- record deployment state/version in the appropriate control-plane/ops system when available.

## 20. Rollback

Every production release needs an understood rollback path.

Select rollback by the previously accepted component version and immutable artifact digest, recording its original source/build revision and compatible configuration/migration state. Do not rebuild old source or force-reset `main` as a substitute for artifact rollback.

Rollback may include:

- previous immutable application artifact;
- configuration rollback;
- forward-fix migration if DB rollback is unsafe;
- backup restore only when explicitly necessary.

Never assume a destructive database migration can be safely reverted.

## 21. Hotfix flow

Production hotfix:

```text
stable release
 -> dedicated fix branch
 -> minimal fix
 -> targeted validation
 -> explicit review
 -> required release gate
 -> PATCH version
 -> immutable artifact
 -> staging/equivalent smoke
 -> production approval
 -> production
 -> reconcile development branch
```

Do not leave a production hotfix only on `main` without reconciling active development.

## 22. Infrastructure and security acceptance

Before a production release is accepted:

- target server/Installation must conform to `INFRASTRUCTURE_STANDARD.md`;
- release security gate must conform to `SECURITY_ACCEPTANCE_STANDARD.md`;
- first public releases and major security/tenant/payment/network changes require deeper security assessment;
- production approval requires both application release readiness and infrastructure/security readiness.

A feature approval is never equivalent to production security approval.


## 23. CI and branch protection baseline

Policy should be enforced by automation wherever practical.

For stable and development integration branches:

- direct implementation commits should be avoided;
- required CI checks must pass before accepted merge/release;
- force-push should be disabled on stable branches;
- release tags must reference accepted source;
- CI must build from committed source, not untracked local files;
- release artifacts must be traceable to exact Git SHA;
- secrets must come from protected CI/environment stores;
- production deployment jobs require explicit approval;
- production deployment should consume an already accepted immutable artifact.

Repository CI should separate:

```text
fast feature checks
release acceptance checks
artifact build/publish
deployment promotion
```

Do not make every tiny feature edit pay the full production-release cost.

## 24. Release evidence

A production release should be reconstructable from:

- component/application version;
- Git SHA;
- immutable image/artifact digest;
- migration version/state;
- CI run;
- target Installation/environment;
- deployment timestamp;
- approval result;
- post-deploy health result.

As CORE Installation capabilities mature, this metadata should be recorded centrally instead of maintained as ad-hoc per-client documents.
