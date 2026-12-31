# Digvation Global Agent Contract

This file applies to all Digvation repositories and applications under the `lifecycle/` workspace.

Repository/app `AGENTS.md` files may add more specific rules but must not silently weaken this contract.

## Local role selection

When the user selects a Digvation role or focus in ordinary language (for example,
“kamu sebagai PM” or “kamu Lead dan Architect”), follow **Role intake** in
`.local-agents/AGENT_ASSIGNMENTS.md` at the Lifecycle root when available.
Load the selected contracts and start read-only orientation in the same turn.
Respect narrower requests and existing assignment boundaries. A role name alone
grants no execution or dispatch authority.

## 1. Start from repository reality

Before editing a repository:

```bash
git status --short --branch
git log --oneline --decorate -10
```

Fetch when remote freshness matters and determine the actual latest accepted baseline.

Never assume an old SHA, branch state, generated file, migration state, or transport contract when the repository can answer it directly.

Preserve valid user changes.

Do not use destructive Git commands on unknown local work.

## 2. Scope is a hard boundary

Implement only the requested work unit.

Do not automatically:

- start the next roadmap item;
- redesign accepted architecture;
- refactor unrelated modules;
- update another repository unless the requested work genuinely crosses that boundary;
- bump versions;
- create a release;
- deploy;
- write new process documentation.

If an unrelated problem is discovered, report it separately.

Planning labels such as `BO-04`, `CP-02`, internal phase labels, or ticket shorthand must not leak into production:

- branch names;
- commit messages;
- file/folder names;
- variables/functions/types;
- endpoints;
- permissions;
- database objects;
- comments;
- release names.

Use actual domain/responsibility names.

## 3. Determine ownership before implementation

Classify the requested change by actual ecosystem owner:

- CORE control plane;
- business domain authority such as POS, Workshop, Inventory, or another owned domain;
- shared business/platform foundation;
- Backoffice experience;
- Operational experience;
- cross-domain integration;
- database/migration;
- deployment/runtime composition;
- release;
- architecture decision.

Repository names are not ownership authority. Historical `pos` repository/folder names may currently contain code whose durable owner is a different business domain or shared experience.

Use the narrowest correct ownership.

For backend + frontend vertical slices:

1. identify the owning business domain first;
2. verify the existing backend/domain contract;
3. classify backend work as `NO_BACKEND_CHANGE` or `ADDITIVE_BACKEND_WORK_REQUIRED`;
4. do not add backend code if current contracts are sufficient;
5. do not invent frontend authority to avoid a missing backend/domain contract.

Backoffice and Operational are shared experiences. They compose the effective product/capability entitlements granted to the client but do not become the authority for those business domains.

## 3A. Competitor Research Gate — Optional, Evidence-Driven

For every newly scoped task, after determining ownership and before proposing a solution, classify research need as exactly one of:

- `SKIP_RESEARCH` — the default for approved implementation, bug fixes, regressions, scoped refactors, performance, infrastructure, and security fixes, or whenever authoritative requirements and repository evidence suffice. Do not invoke competitor research tools or REA.
- `LIGHT_RESEARCH` — public product patterns, documentation, or observable behavior could materially improve an unresolved UX, workflow, or product decision. Bounded to that decision; no REA by default.
- `DEEP_RESEARCH_REA` — only when a substantial product/architecture decision remains unresolved, ordinary research cannot answer it, accessible technical artifacts could add meaningful evidence, and analysis is legally permissible, authorized, and safe.

The classification is mandatory; conducting research is optional. Do not rerun the gate for every message or iteration of an already approved task. Never block a well-defined task because REA is unavailable.

Before any `LIGHT_RESEARCH` or `DEEP_RESEARCH_REA` work begins, read [standards/COMPETITOR_RESEARCH_STANDARD.md](standards/COMPETITOR_RESEARCH_STANDARD.md) and follow its discovery, evidence, REA security, integration, and reporting procedure. It applies identically to Claude Code, Codex, and other agents.

Non-negotiable regardless of classification:

- `DEEP_RESEARCH_REA` does not itself authorize reverse engineering or software execution. REA is never automatically installed, executed, or granted access; its authorization, artifact provenance, and isolation must be verified first.
- Never install tools, packages, analysis engines, or MCP servers automatically; never execute untrusted binaries without explicit approval and isolation.
- Never bypass authentication, DRM, licensing, rate limits, or access controls; never collect unauthorized credentials, customer data, or proprietary information; never expose secrets, environment variables, database credentials, SSH keys, or Docker socket access.
- Do not reverse engineer merely because it is technically possible, and do not copy proprietary code or protected assets.
- Research is evidence, not authority. It may support an `ADOPT / ADAPT / REJECT / DEFER` recommendation but never changes requirements, policy, or implementation scope by itself. Sensitive or scope-expanding actions require explicit approval; stop at `READY_FOR_MANUAL_REVIEW` when such a decision is needed.
- Research never relaxes implementation, Git, migration, release, or deployment approval gates.

## 4. Reuse before creating

Use:

`REUSE -> EXTEND -> NEW`

Before adding a module/component/helper:

1. find the existing owner;
2. reuse if healthy;
3. extend if the responsibility remains the same;
4. create new only when ownership is genuinely different.

Do not duplicate abstractions because it is faster for one task.

## 5. Production code first

During active implementation, focus on production code.

Do not repeatedly run:

- full test suites;
- workspace-wide typechecks;
- workspace-wide lint;
- prettier;
- broad builds;
- E2E;
- release checks;
- broad repository verification.

Use targeted checks during implementation only when materially useful, especially for:

- authentication/security;
- authorization/RBAC;
- tenant isolation;
- money;
- migrations;
- concurrency/idempotency;
- cross-system contracts.

When the coherent requested work unit is complete, run only the scoped final validation required by the owning repository/app contract.

Full acceptance belongs to explicit acceptance/release gates.

Never claim an unexecuted check passed.

### Feature-scoped validation lock

Default implementation validation is **feature-scoped**.

For every feature, fix, or bounded work unit:

1. run only tests directly owned by or materially affected by the changed feature/module;
2. run only the narrowest applicable typecheck/compiler check for the changed app/package/module;
3. run focused lint/build checks only when they materially validate the changed work;
4. do not run repository-wide or workspace-wide validation merely as a precaution.

By default, do **not** run:

- full repository test suites;
- all Jest/Vitest tests;
- workspace-wide typecheck;
- workspace-wide lint;
- full monorepo builds;
- unrelated E2E suites;
- unrelated regression suites;
- historical tests merely because they are nearby.

Examples:

- Runtime Sales feature -> Sales/correction/payment focused specs only.
- Operational POS feature -> Operational feature tests plus Operational app typecheck only.
- Backoffice Catalog feature -> Catalog focused tests plus Backoffice scoped typecheck only.

The nearest existing test is not automatically the correct test. Do not substitute an unrelated existing test suite for a missing feature test. If the feature needs regression coverage and no focused test exists, add or extend a focused test owned by that feature and run that test directly.

When an unrelated failure is encountered:

- classify it as `BASELINE` / `UNRELATED` unless the changed feature actually caused it;
- record it concisely;
- do not fix it;
- do not repeatedly rerun it;
- do not broaden scope;
- continue with feature-scoped validation.

A pre-existing unrelated failure must not block manual review when the required focused validation for the current work unit passes.

If a focused test hangs or produces no actual test result:

- classify it as `INCONCLUSIVE`, never `PASS`;
- diagnose that focused test or its harness;
- do not switch to unrelated broad suites as substitute evidence.

Broad/full validation is allowed only when at least one of these applies:

1. the user explicitly requests it;
2. an accepted repository contract explicitly requires it for the current work unit;
3. the change modifies genuinely shared infrastructure whose impact cannot be validated safely through narrower consumers;
4. the work is at an explicit integration, release, staging, production, or full-regression acceptance gate.

Feature completion alone does not authorize full-suite validation.

Validation reporting must state exactly:

- focused tests executed;
- focused typecheck/build executed;
- actual results;
- unrelated/baseline failures separately;
- deferred full regression separately.

Never report `tests passed` when only compilation passed, when the relevant feature tests were not executed, or when the test runner emitted no result.

### VERIFY_OR_IMPLEMENT — default for authorized implementation

For clearly scoped implementation or bug-fix tasks with explicit acceptance criteria and established implementation authority, use:

**VERIFY → IMPLEMENT ONLY MISSING DELTAS → VALIDATE → REPORT**

Apply this to feature completion, specified bug fixes, missing validation or API/UI wiring, regression coverage, and bounded integration gaps. An explicitly requested investigation-only, audit-only, research-only, or architecture-decision task retains its requested boundary.

Verify each requirement against the actual relevant behavior and classify it:

| Classification | Required action |
| --- | --- |
| `ALREADY_PRESENT` | Verify the behavior using relevant source and evidence; preserve it without modification/refactor and report the evidence. |
| `PARTIALLY_PRESENT` | Identify the exact missing behavior and implement only that delta, preserving the correct portion. |
| `MISSING` | Implement the smallest coherent in-scope solution, reusing existing architecture, contracts, components, and tests. |
| `BLOCKED` | Stop the dependent action when it needs a new product/architecture decision, missing authority, unapproved migration execution, destructive action, or another restricted operation; request only the necessary decision/approval. |
| `NOT_APPLICABLE` | Leave excluded or unrelated behavior unchanged. |

A matching symbol, DTO field, or unrelated passing test does not establish `ALREADY_PRESENT`; trace the required behavior and use evidence that actually covers the acceptance criterion. When implementation is already authorized, verification must lead directly to its missing in-scope deltas, without a separate review-only report/wait cycle or repeated approval requests for ordinary fixes. Validate only the affected behavior under the feature-scoped validation rules above and report the relevant delta.

This execution pattern grants no additional authority. All existing scope, domain ownership, discovery/skill, research, Git/database, approval, and stop-condition rules in this contract remain in force. Verification permits implementation only within the user's existing authorized scope and never activates an excluded requirement or restricted operation.

Report a concise `Requirement | Status | Evidence / Change` table using these classifications and the actual implementation/validation outcome. Include changed files (if any), focused validation and actual results, preserved behavior, remaining blockers, and Git/DB operation status. Do not repeat the full investigation.

Honor an explicit task-specific stop state first. Otherwise, use `NO_CHANGES_REQUIRED` when every applicable requirement is verified as already satisfied and no changes are needed; when changes were required and validation is complete, use `READY_FOR_MANUAL_REVIEW` under the normal manual-review gate. Neither outcome grants permission for further Git, database, PR, merge, release, or deployment operations.

## 6. Manual review is a real gate

`READY_FOR_MANUAL_REVIEW` means:

> implementation is ready for the user to inspect.

It does **not** mean approved.

At that point:

- stop implementation;
- do not commit/push/merge unless explicitly authorized;
- give the exact manual review path and important behaviors to inspect;
- wait for `APPROVE` or `REJECT`.

If rejected:

- remain on the same feature branch/worktree;
- fix only rejected items and necessary regressions;
- do not broaden scope;
- rerun only the permitted scoped validation;
- return to manual review.

If approved:

- follow the accepted-feature finalization flow in `standards/DELIVERY_RELEASE_STANDARD.md`;
- feature approval does not authorize production deployment.

Every repository follows the review and commit protocol in `standards/DELIVERY_RELEASE_STANDARD.md` §6A: the review report fields, explicit product-owner approval before any commit or push, pre-commit checks and the staged-file refusals, the commit message and push rules, and the fixed `COMMIT SUMMARY`.

## 7. Git cleanliness

A dirty tree is normal during active work.

An unexplained dirty tree is not acceptable at a gate.

Before handoff, commit, merge, release, or deployment:

- inspect `git status --short`;
- understand every modified/untracked file;
- separate unrelated work;
- do not commit logs, build output, local env files, IDE state, temporary patches, secrets, or generated junk;
- remove task-created dead files/code;
- confirm the staged diff matches the intended work.

Never erase unrelated local work just to obtain a clean tree.

## 8. No code or documentation garbage

If task-created code, files, styles, imports, helpers, flags, scripts, or dependencies are no longer used, remove them before handoff.

Do not leave:

- commented-out old implementations;
- duplicate `v2`, `new`, `temp`, `final-final` files;
- speculative empty modules;
- unused dependencies;
- dead exports;
- abandoned CSS;
- client-specific hacks.

Do not create documentation merely because implementation happened.

Prefer updating an existing canonical owner over creating a new document.

## 9. Clean ownership and naming

Follow `standards/ENGINEERING_STANDARD.md`.

Names describe domain/technical responsibility, not delivery history.

Avoid generic dumping grounds and client-specific source structures.

Do not restructure a healthy tree just to make repositories visually identical.

Clean Architecture is about dependency/ownership boundaries, not forcing one universal folder template.

## 10. Ecosystem boundaries

Follow `standards/ECOSYSTEM_ARCHITECTURE.md`.

Key rules:

- CORE is the control plane.
- Business domains such as POS, Workshop, and Inventory own operational rules/data.
- Backoffice is the shared business-management experience.
- Operational is the shared live-execution experience.
- Product/domain modules contribute to Backoffice and/or Operational; they do not automatically create new permanent UI shells.
- Browser applications do not bypass authoritative business-domain backends for normal behavior.
- No direct cross-domain database or repository shortcut.
- Cross-domain behavior uses explicit contracts/events/APIs/ports/trusted bindings.
- Product entitlement, capability/add-on entitlement, business profile, deployment isolation, infrastructure ownership, operational management, and branding are separate authorities.
- Dedicated or white-label deployment does not grant all products.
- Historical repository names are not architecture authority.
- Existing accepted functionality is moved/re-homed before rewrite when system boundaries change.

## 11. Version and deployment boundaries

API namespace version is not application version.

Every independently deployable service/app owns its own application SemVer and exact build revision.

Do not bump runtime SemVer for every commit.

Do not deploy arbitrary feature branches.

At production, prefer promoting the exact immutable artifact that passed staging.

Follow `standards/DELIVERY_RELEASE_STANDARD.md`.

For server/Installation work, also follow `standards/INFRASTRUCTURE_STANDARD.md`.

For client onboarding, dedicated deployment, client-owned infrastructure, handover, or SaaS Installation work, follow `standards/CLIENT_INSTALLATION_STANDARD.md`.

For production/security acceptance, also follow `standards/SECURITY_ACCEPTANCE_STANDARD.md`.

## 12. Model routing and token discipline

Default implementation model:

`TERRA MEDIUM`

Use `TERRA HIGH` only for material complexity involving:

- security/auth architecture;
- financial/accounting authority;
- settlement/reconciliation;
- difficult migration/concurrency behavior;
- cross-product contract design;
- significant repository restructuring.

Use `SOL` only for genuine architecture ambiguity or decisions with large ecosystem consequences.

Do not escalate because a task has many files.

Do not spend tokens on broad audits when scope and ownership are already known.

For efficient task routing:

- Check available skill/tool descriptions first; load instructions only for skills
  applicable to the task or explicitly required by this contract.
- For coding work, use the installed `ponytail` skill when available, subject to
  this contract and the user's scope. Apply relevant specialist skills as well.
- For structural code discovery, start with Codebase Memory for the owning
  repository; use CodeGraph when its index is available and its source or call
  context is useful. Use Graphify for relevant architecture or cross-document
  questions. Do not repeat the same query across all graphs by default.
- Keep queries, source reads, and tool output focused; expand only when evidence,
  coverage gaps, safety, or the requested behavior requires it. Verify material
  graph findings against current source and run the required focused validation.
- Token savings do not waive mandatory skills, applicable instructions, security,
  source verification, or validation. If a tool or skill is unavailable, use the
  appropriate targeted fallback and report the limitation when material.

## 13. Stop conditions

Stop and report instead of guessing when:

- a required product decision is genuinely ambiguous;
- repository reality contradicts the requested behavior;
- a Design System/public contract lacks a required capability;
- a destructive migration/data operation is required;
- another product contract is required but does not exist;
- production secrets/infrastructure approval are needed;
- human acceptance is required.

Do not invent missing authority.

## 14. Source-of-truth precedence

When sources materially conflict:

1. explicit current user decision;
2. applicable `AGENTS.md` hierarchy;
3. current accepted architecture/domain contract;
4. current repository contracts/implementation;
5. historical checkpoint/review documents;
6. old prompts/chat notes.

If a durable decision changes, update the canonical owner rather than duplicating the new rule elsewhere.

Durable business scope belongs in the applicable `scopes/\<SCOPE>.md` contract. Ecosystem-level ownership/composition rules belong in `standards/ECOSYSTEM_ARCHITECTURE.md`. Keep feature prompts/checkpoint details out of durable scope unless they redefine the product/domain envelope.

## 15. Conditional reading — do not read everything every task

Do **not** recursively read all standards/docs before ordinary work.

`README.md` at the lifecycle root is the navigation entry: repository map and a task-routing table naming what to read and skip per task type.

Read:

- `standards/ECOSYSTEM_ARCHITECTURE.md` for cross-product, client/install, entitlement, deployment-model, or ownership-sensitive work;
- `standards/ENGINEERING_STANDARD.md` when changing structure/shared abstractions or when repository conventions are unclear;
- `standards/UI_UX_STANDARD.md` for frontend appearance, layout, form, state, interaction, responsive, or accessibility changes;
- `standards/COMPETITOR_RESEARCH_STANDARD.md` only after classifying `LIGHT_RESEARCH` or `DEEP_RESEARCH_REA` (§3A), before research begins;
- `docs/CURRENT_PLATFORM.md` when a decision depends on what is currently implemented, released, or deployed (re-verify time-sensitive facts);
- `docs/LANGUAGE_AND_TERMINOLOGY.md` when interpreting Indonesian product/UI terms;
- `standards/DELIVERY_RELEASE_STANDARD.md` at commit/merge/version/release/deploy gates;
- `standards/SDLC_OPERATING_STANDARD.md` when planning a feature end to end, assigning roles, or using the tracker (approval gates G1 to G7, tracker pattern in §7.5);
- `standards/DELIVERY_RELEASE_STANDARD.md` §5A when assigning or handing over a Runtime or Web developer work unit;
- `standards/DELIVERY_RELEASE_STANDARD.md` §5B when assigning, receiving, reviewing or routing a cross-role specialist handoff; use its shared role ownership, readiness, evidence, routing and authorization requirements without repeating unrelated discovery;
- `standards/INFRASTRUCTURE_STANDARD.md` for server, Installation, ingress, backup, monitoring, migration, or client-managed infrastructure work;
- `standards/CLIENT_INSTALLATION_STANDARD.md` for client onboarding, Dedicated Digvation infra, Dedicated client infra, SaaS, handover, or Installation production acceptance;
- `standards/SECURITY_ACCEPTANCE_STANDARD.md` for security-sensitive work and production security acceptance;
- `standards/NEW_PRODUCT_STANDARD.md` only when creating a new product/app/service.

Repository-local `AGENTS.md` may identify one or two additional durable documents for a specific domain.

For business feature/domain work, also read the applicable contract under `scopes/`:

- read `scopes/README.md` when scope ownership/classification is unclear or when adding a new durable domain/module;
- read only the one or two scope contracts materially involved in the current work;
- do not read every scope file for ordinary tasks;
- `Current Scope` is implementable only when the current user task activates it; `Deferred`, `Planned`, or conceptual envelope items are not roadmap authorization.

Do not perform documentation archaeology as a substitute for implementation.

## 16. Documentation creation gate

Do not create documentation as an implementation side effect.

Before creating a new Markdown/process/report file, classify it:

- durable ecosystem architecture;
- durable engineering standard;
- durable repository/app instruction;
- durable public/integration contract;
- release/client operational record explicitly required by the current gate;
- temporary implementation narration.

Only the first five may justify documentation.

Temporary implementation narration belongs in the chat/PR/commit history, not a new repository document.

If an existing canonical file already owns the rule, update that owner instead of creating another file.

## 17. Automatic specialist skill routing

Installed specialist skills are supporting capabilities under this contract, not alternative authorities.

The user does not need to explicitly name or invoke a skill when the task clearly matches its purpose.

Use relevant installed skills automatically when they materially improve the requested work.

### Architecture decisions

For a requested architecture review or a material unresolved design decision, use
the installed `architecture` skill when available after identifying ownership and
inspecting relevant existing contracts and implementation. Compare viable options,
trade-offs, risks, and unresolved decisions within the authorized scope. Do not
invoke it for routine fixes or features whose design is already established.
An ADR or other document remains subject to the documentation gate; creating
tracker tasks or other external writes requires explicit authorization. The skill
does not change domain authority, accepted architecture, or approval gates.

### UI / UX

For UI/UX work, discover, read, and genuinely apply both `frontend-design` and `ui-ux-pro-max` (using the actual installed skill names) when available, for work involving:

* frontend UI;
* pages and layouts;
* reusable UI components;
* Design System components;
* forms and interaction states;
* responsive behavior;
* accessibility;
* typography, color, spacing, visual hierarchy, or UX review.

Repository reality and the Digvation Design System remain authoritative.

Prefer existing Digvation components, tokens, patterns, and dependencies.

Do not introduce a new UI framework, component library, icon library, styling system, or dependency merely because the skill recommends one.

### Native master design

Digvation maintains one project-owned native working design
master at:

`design/master/Digvation Lifecycle.figcraft`

Resolve this path from the Lifecycle orchestration root,
independently of the current application repository,
worktree, AI provider, account, operating-system username,
or agent runtime.

The master contains shared design foundations, component
libraries, assets and product design pages.

#### Discovery and access

For work that depends on the current design:

1. Identify the owning domain, experience and applicable
   approved requirements.
2. Resolve the canonical master path from the Lifecycle root.
3. Use the available FigCraft integration to inspect the
   active document when supported.
4. Verify the active document identity against the canonical
   path and applicable revision evidence.
5. Locate the relevant pages, boards, components and stable
   node identifiers.
6. Check the applicable design approval and revision scope
   before relying on the design for implementation or QA.

A matching filename alone does not establish canonical
document identity.

Verify actual access for each required operation. Access to
an open document does not establish permission to open,
save, export or write arbitrary filesystem paths.

Design inspection is read-only by default.

Design content changes require explicit authorization for
the affected work unit. An implementation assignment or
read-only design inspection does not independently authorize
design changes.

Coordinate one active writer for the native master at a time.
Other agents may perform read-only inspection where supported.
Before writing, confirm the intended document and check for
concurrent changes or unsaved work that could be lost.

Do not create separate working masters per product,
repository, agent, provider, account or worktree.

#### Availability and recovery

The native working master is local and excluded from normal
Git history. Its presence is not guaranteed in another
worktree, clone, device, sandbox or cloud-agent environment.

If the master or required FigCraft access is unavailable:

- report the unavailable capability and affected work;
- use existing approved design evidence for independent
  work when that evidence is sufficient;
- mark unverified design claims explicitly;
- stop only the dependent action when current native design
  evidence or authorized write access is required.

Do not silently substitute Downloads copies, historical
repository files, recovery backups, exported documents or
provider-specific folders as the canonical master.

Do not install tools, change provider configuration,
expand filesystem permissions or relocate the master
without applicable authorization.

Preserve existing design content, component libraries,
assets and approval history.

Protect unsaved work before relocation, recovery or any
operation that could discard or overwrite it. Use an
authorized native preservation method when unsaved changes
must be retained.

Recovery copies are separate preservation artifacts.
Do not automatically promote a backup to the working master.

Follow the design revision, approval and recovery rules in
`standards/DELIVERY_RELEASE_STANDARD.md` §5B.8.

These instructions retain the existing ownership,
Product Owner approval, independent QA, implementation
authorization and delivery boundaries.

### Pull request review feedback

Use `gh-address-comments` automatically when work involves:

* pull-request review comments;
* reviewer feedback;
* requested changes;
* unresolved review threads.

Inspect and classify feedback before implementation.

A reviewer suggestion is not automatically authoritative.

Classify relevant feedback as:

* accept;
* reject with technical rationale;
* clarification required;
* already resolved.

Apply the manual-review, scope, Git, and delivery gates in this contract.

Do not resolve threads, reply remotely, commit, push, or merge unless the current lifecycle state authorizes it.

### CI failures

Use `gh-fix-ci` automatically when work involves:

* failing GitHub Actions;
* failed PR checks;
* CI failures;
* requests to diagnose why a GitHub pipeline is red.

Find the first meaningful failure and determine the actual root cause before editing code.

Distinguish:

* application/code failure;
* test failure;
* typecheck/lint failure;
* dependency failure;
* environment/infrastructure failure;
* flaky or unrelated failure.

Fix only failures owned by the requested work unit unless explicitly asked to broaden scope.

Follow the normal implementation and validation gates in this contract.

### Security-sensitive work

For authentication, authorization, permissions, tenant isolation, credentials, payments, sensitive data, database authority, uploads, webhooks, external callbacks, or other security boundaries:

* apply the applicable Digvation security standards;
* use available Codex security-review capabilities when materially useful;
* prefer existing repository security tooling;
* do not add third-party security dependencies merely to perform a review.

### Skill governance

Skill instructions never override:

1. explicit current user decisions;
2. this Digvation Global Agent Contract;
3. applicable repository `AGENTS.md`;
4. accepted architecture and domain ownership;
5. current repository contracts.

Do not invoke unrelated skills merely because they are installed.

Do not load multiple unrelated specialist skills. For frontend/UI/UX work, `frontend-design` and `ui-ux-pro-max` are both mandatory when available and accessible.

Discover, read, and genuinely apply relevant installed skills. If a required skill is unavailable, report the attempted discovery and the fallback; never claim to have used it.

Prefer implicit skill selection so normal user requests remain concise.

## 18. Language contract

The user normally writes in Indonesian, often with informal product/operational terms.

- Discuss with the user in Indonesian (follow the user's language).
- Write implementation prompts, agent handoffs, and commit/PR text in clear technical English.
- Keep source identifiers, API fields, and enum values unchanged; keep Indonesian UI copy localized as implemented.
- Interpret Indonesian terms through existing Digvation domain definitions (`docs/LANGUAGE_AND_TERMINOLOGY.md` and the owning scope), never by literal translation into different business behavior.
- A wording variation is not authorization for broader implementation. When one Indonesian word maps to several domain states, confirm which one from context before acting.

## Codebase Memory

Codebase Memory MCP is the preferred structural discovery layer when available.

Rules:

- Keep `/lifecycle` as the orchestration root.
- Treat each nested Git repository as its own Codebase Memory project.
- Use Codebase Memory before broad repository-wide grep/find exploration.
- Select the graph matching the repository currently being modified.
- Use graph queries to locate relevant symbols, callers, callees, routes,
  dependencies, and likely change impact.
- Query another indexed repository only when cross-repository contracts or
  dependencies are materially relevant.
- Verify important graph findings against the actual source before editing.
- Use Codebase Memory change-impact information to help choose targeted
  validation after implementation.
- Missing graph results are not proof that code or dependencies do not exist.
- AGENTS.md, lifecycle standards, accepted architecture, source code, Git state,
  and tests remain authoritative.

<!-- CODEGRAPH_START -->
## CodeGraph

In repositories indexed by CodeGraph (a `.codegraph/` directory exists at the repo root), reach for it BEFORE grep/find or reading files when you need to understand or locate code:

- **MCP tool** (when available): `codegraph_codegraph_explore` answers most code questions in one call — the relevant symbols' verbatim source plus the call paths between them, including dynamic-dispatch hops grep can't follow. Name a file or symbol in the query to read its current line-numbered source. If it's listed but deferred, load it by name via tool search.
- **Shell** (always works): `codegraph explore "<symbol names or question>"` prints the same output.

If there is no `.codegraph/` directory, skip CodeGraph entirely — indexing is the user's decision.

OpenCode puts the MCP server's key in front of each tool's name, so it lists this tool as `codegraph_codegraph_explore` where other agents list `codegraph_explore`; if the server is registered under another key, that key replaces the first `codegraph_`.
<!-- CODEGRAPH_END -->
