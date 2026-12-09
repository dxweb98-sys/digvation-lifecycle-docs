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

### Feature integration branch for a multi-unit product version

When one product version is delivered as several approved work units that must reach `dev` together (first case: Inventory first version, product owner 2026-12-09):

- design first: before any work unit with UI starts, the screens of the version are designed and approved by the product owner (boards plus a copy table that is the authority for every text); the approved design is committed to the Web repository under `docs/design/<product>/` through its own work-unit branch, and UI units implement against it. Backend units follow the scope contract and start after the design is approved, so the product owner can test against a known picture;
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
  - the **discussion chat** decides architecture, scope changes, and findings, and writes approved decisions to this repository;
  - the **orchestration chat** of a release issues each implementation prompt (`CLAUDE.md` §9), reviews the agent report against the issue, scope, and design, keeps the issue status current, and sends anything outside the active unit back to the discussion chat;
  - **one fresh Claude Code session per work unit**, design units included, started from the lifecycle root.
- **Findings:** a finding outside the active unit becomes a Backlog issue in the project without a milestone, with a comment naming where it was found. It joins a release only after the discussion chat approves it and the scope contract is updated.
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
