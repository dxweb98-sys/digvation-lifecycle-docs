# ADR 0007 — Shared Business Runtime Document Generation and Private Artifact Storage

**Accepted at G5 on 2026-12-30** by the Lead Orchestrator for [DIG-324](https://linear.app/digvation/issue/DIG-324). The Product Owner confirmed the product requirements and performance targets. The TD-06 condition is closed.

## Governing decision

Apply the following in descending order of authority.

1. The binding performance correction and delivery boundaries below.
2. [TD-06 amendment](#dig-324--targeted-adr-amendment-td-06) for cross-process notification freshness and AC-66 through AC-80.
3. [Consolidated ADR Revision 1.0](#adr--shared-business-runtime-document-generation-and-private-artifact-storage) for the shared architecture, PR-01 through PR-27, TD-01 through TD-18 and AC-01 through AC-65.

Both source texts follow in full. Their draft, conditional and pending status labels describe the review history. The final G5 disposition above governs. See [Inventory export and print](../../scopes/INVENTORY.md#inventory-export-and-print) for the product scope.

## Binding performance correction

These Product Owner targets supersede conflicting values and claims of approval in Revision 1.0 §§21–23 and TD-06 §12, including examples and derived acceptance checks. Independent QA must demonstrate them on Stock Overview before adoption expands.

Compare equivalent 30-minute checkout runs on the same infrastructure, first without exports and then with 20 simultaneous large export requests. Use 10 tenants, 100 active cashiers in total and 100,000 catalog items per tenant.

| Measurement | Required result |
|---|---|
| Checkout p95 degradation from baseline | ≤10% |
| Checkout p99 degradation from baseline | ≤15% |
| Loaded technical error rate, measured as an absolute rate | <0.1% |
| Queue submission p95 | ≤2 seconds |
| Eligible direct exports up to 500 rows, p95 | ≤5 seconds |
| Committed READY to visible ready notification in the active connected requester's browser, p95 | ≤10 seconds |

Route heavy or uncertain workloads to the queue even below 500 rows. Preserve zero tolerance for lost or duplicate checkout transactions, unauthorized disclosure, silent truncation, partial results published as successful, duplicate artifact publication, export-induced database pool exhaustion and Runtime API crashes. Additional technical targets and capacity assumptions require evidence. No benchmark result is implied.

## Delivery and evidence

One Senior Software Engineer works sequentially in the primary repositories with no new worktrees. The planning range including TD-06 once is 73–116 person-days or 19–29 calendar weeks at 80% effective capacity. This supersedes the parallel staffing estimate in §31. Implementation, branch creation and other restricted operations require their own authorizations.

Stock Overview must prove PDF and XLSX through both direct and queued execution before other resources proceed. The PO-approved Page 02 export design package has SHA-256 `C199E5CE0C5E05F13E7F621089511A220D7A99FF98E12C44692FBB0B811B8013`. Retain supplementary evidence for restricted document history, count and purchase order workbooks and nonfinancial movement PDF and XLSX parity.

## Preserved source revisions

Original SHA-256 values identify the source files before Markdown line-ending normalization.

* Consolidated ADR Revision 1.0 — `072662289561D7485A3BD43846A49E59EACB683691EA0782E05ECFCA38A60C00`
* TD-06 amendment — `E12588DF0B844C0CB933BCEBBDBFD36C58DD2BA56337B50DE47CA90049BA701C`

---

# ADR — Shared Business Runtime Document Generation and Private Artifact Storage

| Attribute | Value |
|---|---|
| Work unit | DIG-324 |
| Revision | **1.0 — Consolidated G5 Review Draft** |
| Date | 2026-12-30 |
| Author | Senior Software Architect |
| Requesting role | Senior Product Manager |
| Decision authority | Product Owner / Lead Orchestrator |
| Product | Shared Business Platform |
| Experience | Shared Backoffice |
| First adoption | Inventory Release 1 |
| Architecture status | Proposed for G5 approval |
| Product requirements | Confirmed |
| Performance acceptance targets | PO-approved |
| Implementation authorization | Pending |
| Research classification | `SKIP_RESEARCH` |

---

## 1. Document control

This is the first complete consolidated ADR for the requested architecture.

The earlier responses contained separate architecture assessments, technical acceptance packages, revisions and storage recommendations. They did not constitute a single complete, revision-controlled ADR.

**Revision 1.0 consolidates and supersedes those separate technical proposals for G5 review.**

### 1.1 Incorporated decisions

- Centralized server-side document generation.
- Domain-owned authorized data providers.
- Synchronous and asynchronous generation.
- Durable background execution.
- Execution-start data snapshots.
- Historical document consistency.
- Cloudflare R2 private artifact storage.
- Stable tenant storage identity.
- Artifact expiration and personal history.
- Requester-specific notification delivery.
- Tenant fairness and checkout protection.
- PO-approved measurable performance targets.
- Reporting PR #166 compatibility.
- All eleven Inventory resources.

### 1.2 Decision status

| Classification | Meaning |
|---|---|
| `CONFIRMED` | Product Owner decision incorporated into this ADR |
| `RECOMMENDED` | Technical decision submitted for G5 approval |
| `PRESERVE` | Existing accepted behavior that must remain compatible |
| `VALIDATION_REQUIRED` | Proposed technical choice requiring implementation evidence |
| `DEFERRED` | Outside the authorized first-adoption scope |

Approval of this ADR and authorization to implement it remain separate decisions under the Digvation G5 technical gate.

---

# 2. Context and problem statement

Digvation Business Runtime currently supports several document-related responsibilities through separate implementations.

Reporting provides server-generated Excel and CSV exports. Inventory Backoffice provides browser-generated list and operational document printing. Sales provides a dedicated server-generated POS receipt renderer.

These implementations address different business requirements, but they do not yet establish a shared document-generation lifecycle capable of supporting all approved requirements.

The current architecture presents the following limitations:

1. Some Inventory print actions operate on data currently loaded by Web.
2. Filtering behavior is partly implemented in Web.
3. Large output generation may consume substantial application memory.
4. Reporting has an existing 10,000-row export limit.
5. Existing POS receipts use a specialized receipt layout.
6. Existing object storage has capacity policies designed around smaller objects.
7. General-purpose durable document jobs are unavailable.
8. Background execution requires explicit user and tenant authorization reconstruction.
9. Existing live notification delivery uses an in-process event bus.
10. Existing application storage policies do not provide a document-specific lifecycle.

The platform requires a reusable architecture that addresses these limitations while preserving accepted functionality.

---

# 3. Authoritative references and verified baseline

## 3.1 Governance and domain references

This decision follows:

- `AGENTS.md`
- `standards/ECOSYSTEM_ARCHITECTURE.md`
- `standards/ENGINEERING_STANDARD.md`
- `standards/SDLC_OPERATING_STANDARD.md`
- `standards/DELIVERY_RELEASE_STANDARD.md` §5A, §5B.9 and §5B.13
- `standards/SECURITY_ACCEPTANCE_STANDARD.md`
- `standards/INFRASTRUCTURE_STANDARD.md`
- `scopes/INVENTORY.md`
- `scopes/DASHBOARD_REPORTING.md`
- ADR 0001 — Commercial offerings and operational applications
- ADR 0002 — CORE offering model and Runtime projection
- ADR 0006 — Operational application composition and fact integration

## 3.2 Product references

| Reference | Responsibility |
|---|---|
| [DIG-324](https://linear.app/digvation/issue/DIG-324) | Global export and print requirements |
| [DIG-268](https://linear.app/digvation/issue/DIG-268) | Inventory Reporting |
| [DIG-269](https://linear.app/digvation/issue/DIG-269) | Backoffice Inventory |
| [DIG-282](https://linear.app/digvation/issue/DIG-282) | Stock page design |
| [DIG-286](https://linear.app/digvation/issue/DIG-286) | Movement, document and count designs |
| [DIG-287](https://linear.app/digvation/issue/DIG-287) | Supplier, purchasing and reporting designs |

The latest explicit Product Owner decisions supplied during reconciliation supersede earlier conflicting descriptions.

## 3.3 Accepted integration baseline

Remote integration branches were reverified during this revision.

| Repository | Branch | Verified revision |
|---|---|---|
| Business Runtime | `feat/inventory` | `45d40a8a05b7f31f8d09d8bbe5810fe4f5e500cc` |
| Business Web | `feat/inventory` | `41d0e983148838321bc96495a68980882c3c75c2` |

Accepted integration references:

- [Runtime PR #166 — Inventory Reporting integration](https://github.com/dxweb98-sys/digvation-business-runtime/pull/166)
- [Web PR #221 — Stock and purchasing summary cards](https://github.com/dxweb98-sys/digvation-business-web/pull/221)

The Web integration baseline has advanced from the earlier `c3f380cf` reference.

The current local Runtime reporting commit has an identical source tree to the accepted Runtime baseline. Local changes and untracked files remain untouched.

The current Web working branch contains unrelated active Inventory item-creation work. Its ownership must be preserved during future implementation assignments.

## 3.4 Design evidence

Canonical design master:

```text
design/master/Digvation Lifecycle.figcraft
```

Previously verified active design references:

| Page / node | Identity |
|---|---|
| Page `8564` | Backoffice baseline |
| `661664` | Ekspor · Tombol di tabel |
| `662158` | Ekspor · Pilih format |
| `662652` | Ekspor · Menyiapkan PDF |
| `663146` | Ekspor · Alternatif ringkas |

The document identity and these sections were verified during earlier reconciliation. At that inspection, the native document contained unsaved changes.

The saved revision, final asynchronous states and final PDF/XLSX template approval must be reconciled with the applicable design handoff before dependent implementation.

This ADR does not independently grant visual approval.

---

# 4. Confirmed product requirements

The following requirements are binding inputs.

| ID | Requirement |
|---|---|
| PR-01 | Centralized Business Runtime document generation |
| PR-02 | Shared Backoffice export interaction |
| PR-03 | Unified PDF and XLSX export for supported lists |
| PR-04 | Dedicated PDF printing for supported operational documents |
| PR-05 | Preserve existing domain read permissions |
| PR-06 | Exclude restricted financial fields |
| PR-07 | Permit purchase order printing without cost access |
| PR-08 | Preserve blind stock counting |
| PR-09 | Capture one consistent dataset snapshot at execution start |
| PR-10 | Preserve original filters and location context |
| PR-11 | Include all authorized matching rows exactly once |
| PR-12 | Mandatory asynchronous generation for large or uncertain workloads |
| PR-13 | Explicitly reject workloads above absolute supported limits |
| PR-14 | Empty datasets produce no artifact |
| PR-15 | Preserve historical document facts |
| PR-16 | Identify current business identity when historical identity is unavailable |
| PR-17 | Reject stale operational document versions |
| PR-18 | Use shared business branding and domain-owned statuses |
| PR-19 | Store completed generated artifacts in Cloudflare R2 |
| PR-20 | Keep artifacts available for 24 hours from readiness |
| PR-21 | Maintain personal export history for 30 days |
| PR-22 | Notify the requesting user when a result is ready |
| PR-23 | Preserve Catalog object-storage behavior and limits |
| PR-24 | Preserve Reporting CSV and XLSX compatibility |
| PR-25 | Preserve POS receipt implementation |
| PR-26 | Protect interactive checkout performance |
| PR-27 | Support shared SaaS and Dedicated installations |

No additional product decisions are requested by this ADR.

---

# 5. Scope and exclusions

## 5.1 First adoption

| Resource | PDF | XLSX | Interaction |
|---|:---:|:---:|---|
| Stock overview | ✓ | ✓ | Ekspor |
| Item movement history | ✓ | ✓ | Ekspor |
| Document history | ✓ | ✓ | Ekspor |
| Stock count list | ✓ | ✓ | Ekspor |
| Suppliers | ✓ | ✓ | Ekspor |
| Purchase order list | ✓ | ✓ | Ekspor |
| Physical stock count sheet | ✓ | — | Cetak |
| Purchase order | ✓ | — | Cetak |
| Goods receipt | ✓ | — | Cetak |
| Opening balance | ✓ | — | Cetak |
| Stock adjustment | ✓ | — | Cetak |

**Total: 11 resources and 17 resource-format combinations.**

## 5.2 First vertical slice

Stock Overview PDF and XLSX must demonstrate the complete architecture, including:

- Synchronous execution.
- Asynchronous execution.
- Domain-owned filtering.
- Consistent data capture.
- Financial redaction.
- Private R2 storage.
- Personal history.
- Requester notification.
- Cancellation and recovery.
- Artifact expiration.
- Tenant fairness.
- Checkout performance protection.

## 5.3 Exclusions

- Permanent business document archive.
- General-purpose document management system.
- Arbitrary user-defined templates.
- Scheduled recurring exports.
- Email and WhatsApp export distribution.
- Public document links.
- New bulk-export permissions.
- New commercial entitlement products.
- Migration of POS receipt generation.
- Automatic migration of all Reporting exports.
- Reporting Package B functionality.
- Historical data reconstruction from incomplete records.
- New independent UI shell.
- New dedicated document microservice.

---

# 6. Architecture decision

## 6.1 Selected architecture

Adopt shared document generation within Business Runtime, using:

1. Explicit document registration.
2. Domain-owned authorized data providers.
3. Execution-start snapshots.
4. Bounded synchronous execution.
5. Durable asynchronous execution.
6. Independently scalable document workers.
7. Private Cloudflare R2 artifact storage.
8. Runtime-authorized artifact retrieval.
9. Persistent requester-specific notifications.
10. Shared Backoffice presentation components.

```mermaid
flowchart TB
    WEB[Shared Backoffice]
    WEB --> API

    subgraph Runtime["Business Runtime API"]
        API[Document API]
        AUTH[Authorization and Entitlements]
        REG[Document Registry]
        CLASS[Workload Classifier]
        HISTORY[Personal History]
        RETRIEVE[Authorized Retrieval]

        API --> AUTH
        AUTH --> REG
        REG --> CLASS
        API --> HISTORY
        API --> RETRIEVE
    end

    CLASS --> JOB[(Durable Job Store)]

    subgraph Worker["Document Execution"]
        SCHED[Fair Scheduler]
        CLAIM[Job Claim and Lease]
        REAUTH[Reauthorization]
        PROVIDER[Domain Provider]
        SNAP[Consistent Snapshot]
        RENDER[PDF and XLSX Renderers]
        PUB[Artifact Publication]

        SCHED --> CLAIM
        CLAIM --> REAUTH
        REAUTH --> PROVIDER
        PROVIDER --> SNAP
        SNAP --> RENDER
        RENDER --> PUB
    end

    JOB --> SCHED
    PROVIDER --> DATA[(Business Domain Data)]
    PUB --> R2[(Private Cloudflare R2)]
    PUB --> JOB

    JOB --> OUTBOX[Notification Delivery Intent]
    OUTBOX --> NOTIFY[Notification Dispatcher]
    NOTIFY --> INBOX[(Business Notification Inbox)]
    INBOX --> WEB

    RETRIEVE --> R2
    HISTORY --> JOB
    CLEAN[Cleanup and Recovery] --> JOB
    CLEAN --> R2
```

The diagram represents responsibilities and data flow. A small request may wait for bounded execution and receive its completed file immediately. Large requests return a durable job reference.

Both paths use the same authorization, snapshot, renderer and artifact contracts.

## 6.2 Architecture rationale

This approach preserves:

- Existing business-domain authority.
- Shared platform ownership.
- Independent worker scaling.
- Consistent security decisions.
- Shared presentation.
- Existing Runtime deployment compatibility.
- Incremental adoption across domains.
- Controlled storage and processing costs.

---

# 7. Alternatives considered

| Alternative | Advantages | Limitations | Decision |
|---|---|---|---|
| Browser-generated documents | Low initial server complexity | Incomplete datasets and duplicated presentation logic | REJECT |
| Independent engines per domain | Local autonomy | Inconsistent security, formatting and lifecycle | REJECT |
| Synchronous generation only | Simpler execution | Cannot satisfy mandatory large exports | REJECT |
| In-memory background queue | Low setup cost | Lost work during restart and inconsistent replica coordination | REJECT |
| PostgreSQL durable jobs | Reuses existing persistence and deployment capabilities | Requires careful contention and lease management | RECOMMEND |
| Redis-backed job queue | Mature scheduling capabilities | Additional operational dependency | ALTERNATIVE |
| Managed message broker | Independent transport scalability | Additional infrastructure and provider dependency | DEFER |
| Dedicated generation microservice | Strong process isolation | Larger integration and deployment surface | DEFER |
| Shared Runtime with separate workers | Shared contracts and independent processing capacity | Requires explicit worker composition | ADOPT |

The recommended initial transport is PostgreSQL-backed job persistence. A queue abstraction permits replacement if measured capacity requires another transport.

---

# 8. Ownership and dependency boundaries

## 8.1 Responsibility matrix

| Responsibility | Accountable owner |
|---|---|
| Product and capability entitlement | CORE through accepted Runtime projection |
| Tenant and actor verification | Business Runtime security |
| Document registry | Shared Business Runtime |
| Generation orchestration | Shared Business Runtime |
| Job lifecycle | Shared Business Runtime |
| Inventory filters and business rules | Inventory |
| Purchase order facts | Inventory Purchasing |
| Reporting projections | Reporting and contributing domains |
| Financial redaction | Owning domain |
| Historical document facts | Owning domain |
| Document layout primitives | Shared Runtime presentation |
| PDF and XLSX implementation | Runtime rendering infrastructure |
| Object storage adapter | Runtime infrastructure |
| R2 provisioning and policy | Infrastructure |
| Worker deployment and sizing | Infrastructure |
| Notification persistence | Existing notification module |
| Notification interaction | Shared Backoffice |
| Shared export controls | Shared Backoffice |
| Independent acceptance | Independent QA |
| Product acceptance | Product Owner |

## 8.2 Required module boundaries

Proposed Runtime ownership:

```text
src/
├── modules/
│   ├── document-exports/
│   │   ├── document-export.controller
│   │   ├── document-export.service
│   │   ├── document-registry
│   │   ├── document-workload-classifier
│   │   ├── document-job.service
│   │   ├── document-access.service
│   │   ├── document-artifact.service
│   │   └── document-history.service
│   │
│   ├── inventory/
│   │   └── Domain-owned export providers
│   │
│   ├── reports/
│   ├── notifications/
│   └── sales/
│
├── infrastructure/
│   ├── database/
│   │   └── Document persistence adapters
│   ├── document-rendering/
│   └── object-storage/
│
└── Worker application composition
```

The structure defines ownership. Final file boundaries follow repository conventions and the reuse-first rule.

### Dependency restrictions

- Renderers cannot access Prisma directly.
- Shared export orchestration cannot calculate inventory costs.
- Web cannot provide authoritative row data.
- Document providers cannot bypass owning domain authorization.
- Worker code cannot manufacture trusted identity from client payloads.
- Document generation cannot access another domain’s database tables through an unauthorized shortcut.
- The export module cannot become an alternative reporting authority.

---

# 9. Document registration contract

## 9.1 Core definitions

```typescript
type DocumentFormat = 'pdf' | 'xlsx' | 'csv';

type DocumentKind =
  | 'list'
  | 'document'
  | 'report';

interface DocumentDefinition {
  readonly key: string;
  readonly domain: string;
  readonly kind: DocumentKind;

  readonly formats: readonly DocumentFormat[];

  readonly schemaVersion: number;
  readonly templateVersion: string;

  readonly consistency:
    | 'execution-snapshot'
    | 'versioned-document';
}
```

## 9.2 Initial resource registry

| Resource key | Kind | Supported formats |
|---|---|---|
| `inventory.stock` | list | pdf, xlsx |
| `inventory.item-movements` | list | pdf, xlsx |
| `inventory.stock-documents` | list | pdf, xlsx |
| `inventory.stock-counts` | list | pdf, xlsx |
| `inventory.suppliers` | list | pdf, xlsx |
| `inventory.purchase-orders` | list | pdf, xlsx |
| `inventory.stock-count-sheet` | document | pdf |
| `inventory.purchase-order` | document | pdf |
| `inventory.goods-receipt` | document | pdf |
| `inventory.opening-balance` | document | pdf |
| `inventory.stock-adjustment` | document | pdf |

## 9.3 Registration invariants

- Registration occurs through explicit Runtime dependency injection.
- Resource keys must be unique.
- Supported formats must be allowlisted.
- Every provider must declare an authorization policy.
- Every provider must expose a validated request contract.
- Templates must be compatible with registered schema versions.
- Arbitrary template paths cannot be supplied by clients.
- Duplicate or incomplete definitions fail startup validation.
- Adding a new domain provider must not require changes in unrelated domain providers.

## 9.4 Provider contract

```typescript
interface DocumentProvider<TRequest, TModel> {
  readonly definition: DocumentDefinition;

  normalize(input: unknown): TRequest;

  authorize(
    context: DocumentActorContext,
    request: TRequest,
  ): Promise<DocumentAccess>;

  estimate(
    context: DocumentActorContext,
    request: TRequest,
    access: DocumentAccess,
  ): Promise<DocumentWorkloadEstimate>;

  capture(
    context: DocumentExecutionContext,
    request: TRequest,
    access: DocumentAccess,
  ): Promise<DocumentSnapshot<TModel>>;
}
```

The provider owns normalization and interpretation of domain filters.

A shared schema may describe column presentation, but it cannot override domain authorization or business semantics.

---

# 10. API contract

## 10.1 Submission

```http
POST /api/v1/document-exports/inventory/stock
Idempotency-Key: <client-request-id>
Content-Type: application/json
```

```json
{
  "format": "xlsx",
  "locale": "id",
  "filters": {
    "sellingLocationId": "location-id",
    "status": "NEGATIVE",
    "trackingMethod": "PER_TRANSACTION",
    "search": "Shampoo"
  }
}
```

The server resolves:

- Tenant identity.
- Requester identity.
- Effective permissions.
- Product entitlement.
- Capability entitlement.
- Permitted locations.
- Financial visibility.
- Business preferences.
- Branding.
- Template revision.

Client requests must not contain authoritative tenant identifiers, financial-visibility flags, rendered HTML or complete datasets.

## 10.2 Responses

| Response | Meaning |
|---|---|
| `200 OK` binary | Complete synchronous result |
| `200 OK` JSON with `EMPTY` | Valid request without matching rows |
| `202 Accepted` | Durable asynchronous job |
| `400 Bad Request` | Invalid request |
| `401 Unauthorized` | Authentication required |
| `403 Forbidden` | Insufficient access |
| `404 Not Found` | Resource unavailable or outside authorized identity |
| `409 Conflict` | Stale version or idempotency conflict |
| `410 Gone` | Expired artifact |
| `422 Unprocessable Entity` | Unsupported workload or format constraints |
| `429 Too Many Requests` | Admission or quota limit |
| `503 Service Unavailable` | Temporary generation dependency unavailable |

Proposed async response:

```json
{
  "id": "export-job-id",
  "state": "QUEUED",
  "resource": "inventory.stock",
  "format": "xlsx",
  "submittedAt": "2026-12-30T03:00:00Z",
  "statusUrl": "/api/v1/document-exports/jobs/export-job-id"
}
```

## 10.3 Job management

| Method | Endpoint |
|---|---|
| GET | `/api/v1/document-exports/jobs` |
| GET | `/api/v1/document-exports/jobs/:id` |
| GET | `/api/v1/document-exports/jobs/:id/file` |
| POST | `/api/v1/document-exports/jobs/:id/cancel` |
| POST | `/api/v1/document-exports/jobs/:id/retry` |

The API shape is proposed for additive implementation. Existing Reporting and Sales endpoints remain unchanged.

---

# 11. Generation lifecycle

## 11.1 Unified execution

Every accepted generation request receives a durable execution identity.

The workload classifier selects whether the HTTP request may wait for completion.

- Small and predictable requests may complete synchronously.
- Large, uncertain or capacity-constrained requests return `202`.
- Requests above absolute supported limits are rejected explicitly.

A synchronous timeout must retain the same job identity and snapshot. The client receives an asynchronous reference when generation can continue safely.

This prevents duplicate processing when an operation crosses the synchronous waiting budget.

## 11.2 Permitted transitions

```mermaid
stateDiagram-v2
    [*] --> QUEUED

    QUEUED --> RUNNING
    QUEUED --> CANCELLED
    QUEUED --> REJECTED
    QUEUED --> REVOKED

    RUNNING --> EMPTY
    RUNNING --> READY
    RUNNING --> FAILED
    RUNNING --> RETRY_WAIT
    RUNNING --> CANCEL_REQUESTED
    RUNNING --> REVOKED
    RUNNING --> STALE
    RUNNING --> REJECTED

    RETRY_WAIT --> QUEUED
    RETRY_WAIT --> CANCELLED
    RETRY_WAIT --> FAILED
    RETRY_WAIT --> REVOKED

    CANCEL_REQUESTED --> CANCELLED

    READY --> EXPIRED
    READY --> INVALIDATED
    READY --> REVOKED
```

| State | Meaning |
|---|---|
| `QUEUED` | Durable request awaiting capacity |
| `RUNNING` | Active worker owns execution lease |
| `RETRY_WAIT` | Recoverable failure awaiting retry |
| `CANCEL_REQUESTED` | Cooperative cancellation in progress |
| `CANCELLED` | Execution terminated |
| `EMPTY` | No authorized matching records |
| `READY` | Complete private artifact published |
| `FAILED` | Terminal technical failure |
| `REJECTED` | Unsupported or excessive workload |
| `STALE` | Requested document revision no longer matches |
| `REVOKED` | Authorization no longer satisfies required scope |
| `EXPIRED` | Artifact availability period ended |
| `INVALIDATED` | Previously published artifact is no longer valid |

Terminal jobs cannot return to `RUNNING`. Explicit user retry creates a new job linked to the previous request.

## 11.3 Progress stages

```text
WAITING_FOR_CAPACITY
AUTHORIZING
CAPTURING_SNAPSHOT
RENDERING
UPLOADING
VALIDATING
FINALIZING
```

Expose processed rows and total rows only when measurable. Do not fabricate progress percentages.

---

# 12. Idempotency, worker lease and cancellation

## 12.1 Submission idempotency

The unique submission identity combines:

```text
tenantId
requestedByActorKind
requestedByActorId
idempotencyKey
```

Rules:

1. Same key and same canonical request returns the existing job.
2. Same key with a different request returns a conflict.
3. Repeated submission does not execute duplicate work.
4. Different users cannot share execution results.
5. Different tenants cannot share execution results.
6. An explicit retry uses a new submission identity.
7. Reuse never bypasses current authorization.

## 12.2 Worker claim

The recommended job transport uses PostgreSQL-backed durable records.

Workers claim eligible work using short transactions and concurrent-safe row selection.

Each successful claim obtains:

- Worker identity.
- Lease expiration.
- Incremented execution version.
- Current attempt number.

The worker releases the claim transaction before rendering or uploading.

The existing transaction-scoped `TenantJobLock` should not hold a database connection throughout document generation.

## 12.3 Execution fencing

Every publication must verify:

- Matching job ID.
- Matching tenant.
- Matching execution version.
- Valid worker lease.
- Valid snapshot.
- Compatible authorization.
- No winning cancellation transition.

A stale worker cannot publish over the result of a newer execution.

## 12.4 Retry and recovery parameters

| Parameter | Approved target |
|---|---:|
| Maximum automatic attempts | 3 |
| Lease duration | 90 seconds |
| Heartbeat interval | 20 seconds |
| Recovery scan interval | 30 seconds |
| First retry delay | 15 seconds plus jitter |
| Second retry delay | 60 seconds plus jitter |
| Maximum attempt duration | 15 minutes |
| Crash detection and reclaim | ≤120 seconds |

Retries must preserve the established snapshot when one exists.

## 12.5 Cancellation

Queued work may be cancelled immediately.

Running work enters `CANCEL_REQUESTED`. Workers check cancellation during extraction, batch boundaries, rendering, upload and finalization.

Cancellation and publication use mutually exclusive conditional transitions.

Cancellation removes temporary data and unpublished artifacts. Closing the browser does not automatically cancel an asynchronous request.

---

# 13. Dataset and snapshot consistency

## 13.1 Authoritative lifecycle

```text
submittedAt
    ↓
Preserve original request and location
    ↓
Worker execution begins
    ↓
Reauthorize requester
    ↓
snapshotAt
    ↓
Capture consistent authorized projection
    ↓
Render from snapshot
    ↓
Publish artifact
    ↓
readyAt
```

## 13.2 Consistency model

The document represents the business dataset at execution start.

The following invariants apply:

- Original filters are preserved.
- Original location scope is preserved.
- Every matching authorized record appears exactly once.
- Ordering is deterministic.
- Summary and detail represent the same snapshot.
- Transactions committed after snapshot acquisition do not partially appear in the result.
- Rendering never reads a newer business dataset midway through the document.

## 13.3 Recommended capture strategy

Use a bounded consistent database read to capture the authorized projection.

For small workloads, the projection may remain in bounded memory.

For larger workloads, use protected staged data that permits rendering and retry from the same completed snapshot.

Database transaction lifetime covers the consistent extraction only. It must end before document rendering and artifact upload.

| Strategy | Decision |
|---|---|
| Independent page reads without consistent snapshot | REJECT |
| Database transaction throughout rendering | REJECT |
| Bounded consistent extraction | ADOPT |
| Protected staged projection | ADOPT where required |
| Immutable source watermark | Conditional on proven domain semantics |

A timestamp predicate alone cannot reconstruct a historical mutable stock balance.

## 13.4 Snapshot persistence and recovery

A recoverable snapshot requires:

- Snapshot identity.
- Capture timestamp.
- Schema revision.
- Authorization scope.
- Source revision where applicable.
- Expected row count.
- Completion and integrity evidence.
- Protected storage reference where applicable.

Incomplete snapshot data cannot be reused as a completed snapshot.

If a completed snapshot becomes unavailable and cannot be reconstructed exactly, the job terminates with an explicit snapshot failure.

The same job must not silently obtain a different snapshot.

## 13.5 First-slice Stock Overview parity

Previously verified source:

- `stock-ledger.service.ts`
- `stock-ledger.dto.ts`
- `prisma-stock-ledger.repository.ts`
- `stock-page.tsx`

Existing Runtime resolves location, tracking method, stock state and financial visibility.

Web additionally distinguishes negative balances and applies local search.

The shared provider must preserve the following behavior.

| Filter | Required semantics |
|---|---|
| `LOW` | Existing LOW calculation |
| `OUT` | Existing OUT state excluding negative balances |
| `NEGATIVE` | Negative quantity |
| Tracking | `PER_TRANSACTION` or `PERIODIC` |
| Search | Item name, item code and variant name |
| Location | Original authorized selling location |
| Ordering | Item name, variant name and stable tie-breaker |
| Pagination | Excluded from dataset restriction |

The current repository loads matching stock profiles through `findMany()` and sorts the resulting collection in memory.

Large export processing therefore requires an additive, bounded query path or equivalent domain-owned capture mechanism.

Ordering equivalence must be verified against existing `localeCompare` behavior, including duplicate names, variant names, case and non-ASCII characters.

---

# 14. Historical documents and version invalidation

Operational document requests include an expected version.

```json
{
  "documentId": "document-id",
  "expectedVersion": 7,
  "format": "pdf",
  "locale": "id"
}
```

Existing Prisma models for StockDocument, PurchaseOrder and StockCount contain version information.

Implementation must verify that changes affecting printable facts update the corresponding document version.

### Required version checks

| Stage | Behavior |
|---|---|
| Submission | Validate expected version |
| Snapshot capture | Read header and lines consistently |
| Publication | Reject materially changed document |
| Retrieval | Invalidate artifact when applicable document version has become stale |

Return an explicit `DOCUMENT_VERSION_STALE` result where appropriate.

List exports remain historical representations of their execution snapshot and do not become stale merely because subsequent business transactions occur.

### Historical fact precedence

1. Stored document facts.
2. Stored historical line values.
3. Historical business identity when available.
4. Clearly identified current business identity when historical identity is unavailable.

Current catalog prices, packaging factors and business calculations cannot replace historical document facts.

Supplier and item labels without historical snapshots must not be represented as verified historical values.

---

# 15. Authorization and financial protection

## 15.1 Authorization checkpoints

| Stage | Required checks |
|---|---|
| Submission | Current user, tenant, product, capability, permission and location |
| Execution | Resolve effective authorization again |
| Capture | Apply authorized data projection |
| Publication | Verify access has not materially decreased |
| Status and history | Verify requester ownership and tenant |
| Retrieval | Reauthorize the complete artifact scope |

The worker reconstructs verified actor context using trusted server-side identity sources.

It must not retain bearer tokens or treat stored permission claims as current authority.

## 15.2 Permission matrix

All Inventory resources require the applicable authenticated Backoffice access and `INVENTORY` product entitlement.

| Resource | Existing authorization | Additional capability |
|---|---|---|
| Stock overview | `inventory:read` | — |
| Item movements | `inventory:read` | — |
| Document history | `inventory:read` | — |
| Stock count list | `inventory:count` or `inventory:count-post` | — |
| Suppliers | `inventory:receive` or `inventory:configure` | — |
| Purchase order list | `inventory:purchase` or `inventory:receive` | `INVENTORY_PURCHASING` |
| Physical count sheet | Existing stock count detail access | — |
| Purchase order PDF | Existing purchase order detail access | `INVENTORY_PURCHASING` |
| Goods receipt PDF | Existing stock document read access | — |
| Opening balance PDF | Existing stock document read access | — |
| Adjustment PDF | Existing stock document read access | — |

No additional bulk-export permission is introduced.

## 15.3 Financial visibility

Without `inventory:read-cost`, the authorized projection excludes restricted financial information.

This includes applicable:

- Unit prices.
- Unit costs.
- Average costs.
- Stock valuations.
- Financial subtotals.
- Taxes.
- Financial discounts.
- Totals.
- Monetary variances.
- Amounts written in words.
- Financial metadata and derived values.

Omission applies to headers, summary sections, hidden cells, formulas, metadata and downloadable content.

The renderer receives a model with restricted data already removed.

## 15.4 Blind counting

Physical stock count sheets contain authorized item identifiers, units and empty count fields.

They must exclude:

- System quantity.
- Previous counted quantity.
- Count variance.
- Cost.
- Stock valuation.

Financial permission does not override blind-counting restrictions.

## 15.5 Access changes

| Change | Required outcome |
|---|---|
| User disabled | Deny |
| Tenant disabled | Deny |
| Product revoked | Deny affected artifact |
| Capability revoked | Deny affected artifact |
| Location access reduced | Deny artifact containing unavailable locations |
| Cost access revoked | Deny financial artifact |
| Access increased | Preserve original projection |
| Authorization unavailable | Fail closed |

An unauthorized artifact cannot be converted into a safe replacement by editing the published binary in place. A new authorized generation request is required.

---

# 16. Global Document Storage Contract

## 16.1 Provider decision

Cloudflare R2 is the required final storage provider for generated document artifacts.

Reuse the existing Runtime foundation:

- `ObjectStoragePort`
- `createObjectStorage()`
- `S3CompatibleObjectStorage`
- Verified `TenantContext`
- Existing tenant object-key infrastructure
- Authorized `openObject()` streaming

Generated export results must not be retained permanently on Runtime application disks.

## 16.2 Dedicated document storage binding

Proposed binding:

```typescript
DOCUMENT_ARTIFACT_STORAGE
```

Existing binding:

```typescript
OBJECT_STORAGE
```

The bindings use independently configured storage instances.

```mermaid
flowchart TB
    APP[Business Runtime]

    APP --> C[Existing Object Storage Binding]
    APP --> D[Document Artifact Storage Binding]

    C --> ASSET[(Existing Asset Storage)]
    D --> EXPORT[(Private R2 Export Bucket)]

    ASSET --> CAT[Catalog Images]
    ASSET --> RECEIPT[Existing Receipt Objects]

    EXPORT --> INV[Inventory]
    EXPORT --> FUTURE[Future Registered Consumers]
```

Document capacity policy must not modify Catalog image storage configuration.

## 16.3 Canonical object key

```text
client/{deploymentProfile}/{workspace}/document/{module}/{documentType}/{documentType}_{yyyyMMdd}_{HHmmss}_{UUID}.{extension}
```

Example:

```text
client/shared/550e8400-e29b-41d4-a716-446655440000/document/inventory/stock/stock_20261230_031500_829b851c-77f2-41c8-ad42-086cbed67217.pdf
```

| Segment | Source |
|---|---|
| `client` | Existing fixed namespace |
| `deploymentProfile` | Normalized verified Runtime profile |
| `workspace` | Stable verified tenant storage identity |
| `document` | Fixed generated-document namespace |
| `module` | Registered business domain |
| `documentType` | Registered document resource |
| Date and time | UTC |
| UUID | Server-generated artifact identity |
| Extension | Registered format |

## 16.4 Stable tenant identity

Existing `tenantObjectKey()` prefers a login namespace and falls back to the verified tenant UUID.

Previous source reconciliation identified that the inspected `TenantContext` constructor does not currently assign `loginNamespace` to the instance.

The new document contract must explicitly preserve stable tenant UUID semantics.

Implementation must:

- Preserve existing helper defaults for Catalog and receipt consumers.
- Resolve document workspace identity from the verified tenant binding.
- Avoid mutable business names and login aliases.
- Persist the exact generated object key.
- Persist the applicable storage binding identity.
- Avoid reconstructing historical retrieval keys from mutable session labels.

Any broader correction of existing identity-binding behavior remains a separately scoped operation.

## 16.5 Private bucket boundary

Use a private export bucket separated from Catalog assets.

Requirements:

- Public development access disabled.
- Public custom domain access disabled.
- No anonymous downloads.
- No browser credentials.
- No public CDN caching.
- Environment separation.
- Server-side credential management.
- Bucket-scoped permissions where supported.
- Encryption and transport controls consistent with Infrastructure standards.

A dedicated bucket also permits export-specific lifecycle rules without matching Catalog objects under multiple tenant prefixes.

## 16.6 Immutable object publication

Each artifact has an immutable server-generated UUID.

Retries of the same upload retain its reserved key. A new execution attempt after lease loss receives a new artifact identity.

Extend the R2 adapter with an opt-in conditional create-only operation using:

```http
If-None-Match: *
```

Cloudflare documents atomic conditional creation for `PutObject` and conditional completion for multipart uploads. See [Cloudflare R2 S3 API compatibility](https://developers.cloudflare.com/r2/api/s3/api/).

An existing object must be reconciled against the reserved identity and suitable integrity evidence before the upload is treated as successful.

Content length and ETag alone must not be assumed to establish universal binary equivalence.

## 16.7 Temporary workspace

The existing `putObject()` contract requires `contentLength`.

Permitted implementation strategies:

- Bounded memory for small files.
- Protected ephemeral worker spool for larger files.
- Approved multipart streaming implementation where required.

Temporary files require quota enforcement, restricted access, cleanup after completion and recovery after interruption.

Temporary workspace is excluded from permanent application storage and backups.

## 16.8 Retrieval

```http
GET /api/v1/document-exports/jobs/:jobId/file
```

Retrieval sequence:

1. Authenticate current requester.
2. Resolve tenant and job ownership.
3. Check artifact state.
4. Check expiration.
5. Reauthorize current effective access.
6. Verify applicable source version.
7. Resolve the persisted object key.
8. Open the private object through Runtime.
9. Stream the authorized response.

Response headers include:

```http
Cache-Control: private, no-store
X-Content-Type-Options: nosniff
```

The browser must never receive raw object storage credentials or a reusable direct artifact URL.

---

# 17. Artifact retention and storage recovery

## 17.1 Retention contract

```text
artifactExpiresAt = readyAt + 24 hours

historyExpiresAt = submittedAt + 30 days
```

| Data | Retention |
|---|---|
| Completed artifact | 24 hours after readiness |
| Personal history | 30 days |
| Temporary render file | Remove immediately after processing |
| Protected snapshot | Remove after publication or terminal failure |
| Retry snapshot | Retain only while required for permitted recovery |
| Audit events | Existing audit policy |

At `now >= artifactExpiresAt`, Runtime immediately blocks retrieval.

Physical existence in R2 cannot extend authorized availability.

## 17.2 Cleanup mechanisms

| Mechanism | Responsibility |
|---|---|
| Runtime access checks | Immediate expiry enforcement |
| Scheduled cleanup | Delete expired artifacts |
| Database reconciliation | Recover incomplete publication and orphan reservations |
| Storage reconciliation | Detect unmanaged orphan objects within the export boundary |
| R2 lifecycle | Secondary physical deletion safeguard |

Recommended cleanup interval is 15 minutes.

Healthy physical cleanup must complete within 60 minutes after expiration.

A secondary R2 lifecycle rule for objects older than three days is recommended, subject to Infrastructure review. Its safety margin must account for upload-to-readiness time.

R2 lifecycle operates independently of the application’s readiness timestamp. Runtime remains responsible for precise access expiration. See [Cloudflare R2 Object Lifecycles](https://developers.cloudflare.com/r2/buckets/object-lifecycles/).

## 17.3 Durable archive separation

Temporary exports and future permanent business archives have different lifecycle requirements.

| Attribute | Temporary export | Future durable archive |
|---|---|---|
| Purpose | Download and printing | Official long-term record |
| Retention | 24 hours | Separate domain policy |
| Storage | Private export bucket | Separate archive boundary |
| Expiration | Automatic | Governed |
| Regeneration | Authorized new request | Historical evidence policy |

Deletion of generated artifacts must never delete Inventory transactions or authoritative business facts.

---

# 18. Worker notification delivery

## 18.1 Existing foundation

Current Runtime source provides:

- `NotificationService.notifyUser()`
- `NotificationRecipientResolver`
- `PrismaNotificationRepository`
- `LiveUpdatePublisher`
- `InProcessLiveEventBus`

The database notification repository deduplicates insertions using tenant, recipient and deduplication key.

The current live event bus is process-local.

Consequently, a worker running in a separate process cannot rely on publishing an in-process event to update browser connections held by another Runtime process.

This is a material integration requirement for launch.

## 18.2 Selected delivery architecture

Use durable notification delivery intent and the existing persistent Business Notification inbox.

```mermaid
sequenceDiagram
    participant W as Document Worker
    participant J as Job Database
    participant D as Notification Dispatcher
    participant N as Notification Service
    participant I as Persistent Inbox
    participant A as Runtime API
    participant B as Backoffice

    W->>J: Verify publication conditions
    W->>J: Commit READY and delivery intent
    D->>J: Claim notification intent
    D->>N: Notify original requester
    N->>I: Insert with deduplication key
    I-->>N: Durable result
    N-->>D: Delivery outcome
    D->>J: Mark intent delivered

    B->>A: Refresh notifications or history
    A->>I: Read authorized inbox
    I-->>B: Export ready notification
```

## 18.3 Atomic publication

The following changes belong to one database transaction:

- Transition job to `READY`.
- Record winning artifact reference.
- Record `readyAt`.
- Record `artifactExpiresAt`.
- Persist durable notification delivery intent.

The transaction does not include an open R2 upload or browser delivery.

The dispatcher operates after commit.

## 18.4 Delivery contract

```json
{
  "type": "DOCUMENT_EXPORT_READY",
  "resourceType": "DOCUMENT_EXPORT",
  "resourceId": "export-job-id",
  "dedupeKey": "document-export-ready:export-job-id"
}
```

Requirements:

- Recipient is the original requesting user.
- Recipient is resolved within verified tenant context.
- Delivery checks that the user remains eligible.
- No financial values appear in notification content.
- No R2 object key or storage URL appears.
- An expired or revoked artifact cannot generate a newly actionable download notification.
- The notification opens authorized export detail or history.
- A notification does not itself provide download authority.

## 18.5 Worker context reconstruction

The existing notification recipient resolver delegates user lookup through an authentication service.

The worker must provide a verified background execution context compatible with the existing authentication and notification ownership contracts.

Required additive work:

1. Resolve tenant and actor through trusted infrastructure.
2. Bind execution context explicitly for the duration of the operation.
3. Verify user membership and active status.
4. Resolve effective authorization.
5. Invoke notification delivery with the verified context.
6. Release context after execution.

Background work must not assume an HTTP request context exists.

## 18.6 Notification recovery

| Condition | Required behavior |
|---|---|
| Worker crashes after `READY` commit | Dispatcher discovers pending intent |
| Dispatcher crashes after inbox insert | Retry reconciles deduplicated notification |
| Recipient disabled | Suppress delivery and record outcome |
| Notification service unavailable | Retry independently |
| Live event unavailable | Persistent inbox remains available |
| Browser disconnected | Notification appears on reconnect or refresh |
| Notification permanently fails | Keep artifact accessible through authorized history |

A zero-row notification insertion must be distinguished from a previously delivered duplicate or an unavailable recipient before marking delivery complete.

## 18.7 Cross-process delivery

First release recommendation:

- Persistent inbox as authoritative notification state.
- Existing notification polling fallback.
- Immediate refresh when the application reconnects or regains focus.
- Existing live updates when publication occurs in the same API process.
- Personal export history as the recovery path.

A distributed live event transport may be introduced separately if measured notification latency requires it.

A new Redis or broker dependency is not required solely to provide reliable notification persistence.

---

# 19. Presentation and template contracts

## 19.1 PDF

Shared PDF presentation provides:

- Approved business identity.
- Logo where available and authorized.
- Document title.
- Applicable location and period.
- Active filters.
- Snapshot timestamp.
- Generation timestamp.
- Business timezone.
- Repeated table headers.
- Page numbering.
- Controlled page breaks.
- A4 portrait or landscape layout.
- Domain-specific summary and status sections.

Long names, localized numbers, negative quantities, packaging and signed values require explicit layout tests.

## 19.2 Excel

Reuse ExcelJS and accepted formatting behavior where compatible.

| Value | Required representation |
|---|---|
| SKU and barcode | Text |
| Document number | Text |
| Quantity | Numeric with domain precision |
| Money | Authorized numeric cell |
| Percentage | Numeric percentage |
| Calendar date | Correct business-date semantics |
| Timestamp | Business timezone representation |
| User-provided text | Literal text |
| Status | Localized domain label |

Requirements:

- Frozen headers.
- Meaningful worksheet names.
- Filter metadata.
- Consistent column sizing.
- Accurate numeric precision.
- Preserved leading zeros.
- No executable formulas derived from user-provided content.
- No restricted columns or hidden restricted values.
- Explicit handling of values exceeding safe spreadsheet precision.

## 19.3 Localized filenames

Internal object names remain stable technical identifiers.

User-facing download filenames follow locale and business timezone.

Examples:

```text
Daftar Stok - 30 Desember 2026.xlsx
Riwayat Barang - 30 Desember 2026.pdf
Pesanan Pembelian - PO-000123.pdf
```

Filename normalization must remove invalid path characters and control characters and provide compatible download encoding.

## 19.4 Versioning

Each result records:

- Domain resource identity.
- Data schema version.
- Presentation template version.
- Renderer implementation revision.
- Source document version where applicable.

Template revisions do not automatically change the API namespace.

Workers must either support the registered revision pinned to an existing job or terminate it with an explicit compatibility error. Silent template substitution is prohibited.

---

# 20. PDF renderer decision

## 20.1 Alternatives

| Approach | Evaluation | Decision |
|---|---|---|
| Extend existing POS receipt renderer | Specialized single-receipt design with substantial general-layout work | REJECT |
| Programmatic PDF library | Suitable candidate for bounded server-controlled layouts | PREFERRED |
| Headless browser rendering | Flexible HTML/CSS layouts with additional runtime overhead | ALTERNATIVE |
| External rendering service | Additional data transfer and dependency boundaries | DEFER |
| Custom PDF implementation | High long-term maintenance burden | REJECT |

## 20.2 Recommended candidate

Evaluate PDFKit first behind a renderer abstraction.

The candidate has not been installed or validated against current Digvation templates.

Dependency approval requires evidence covering:

- License compatibility.
- Font embedding requirements.
- Existing Node runtime compatibility.
- Dependency footprint.
- Pagination correctness.
- International characters.
- Long table rows.
- Repeated headers.
- Memory consumption.
- Worker cancellation.
- Generation latency.
- Restricted asset loading.
- Compatibility with the approved template designs.

If the preferred candidate fails, compare alternatives using the same evidence requirements.

No PDF dependency is authorized by this ADR draft.

---

# 21. Resource budgets and workload classification

## 21.1 Approved synchronous targets

The Product Owner confirmed the numerical targets from the preceding technical package.

| Parameter | Target |
|---|---:|
| PDF rows | ≤200 |
| PDF estimated pages | ≤10 |
| XLSX rows | ≤2,000 |
| XLSX cells | ≤40,000 |
| Estimated artifact size | ≤2 MiB |
| Synchronous generation P95 | ≤2 seconds |
| Maximum synchronous wait | 5 seconds |

All applicable conditions must be satisfied for synchronous eligibility.

Unknown workload estimates automatically select asynchronous execution.

## 21.2 Approved background resource budgets

| Parameter | Target |
|---|---:|
| Active jobs per user | 1 |
| Pending jobs per user | 3 |
| Active jobs per tenant | 2 |
| Pending jobs per tenant | 20 |
| Render concurrency per worker | 1 |
| Database fetch batch | 500–2,000 rows |
| Worker database connections | Maximum 2 per replica |
| Combined document worker DB allocation | Maximum 10% of allocated database connection capacity |
| Worker memory limit | 1 GiB |
| Worker CPU baseline | 1 vCPU |
| Temporary worker workspace | 2 GiB |
| Maximum attempt duration | 15 minutes |
| Progress persistence | Every 2–5 seconds or stage transition |

These targets are acceptance inputs. Their feasibility must be demonstrated on the intended deployment topology.

## 21.3 Supported workload ceilings

| Resource | Ceiling |
|---|---:|
| PDF rows | 25,000 |
| PDF pages | 1,000 |
| XLSX rows | 250,000 |
| XLSX cells | 5,000,000 |
| Completed artifact | 100 MiB |
| Protected snapshot per job | 512 MiB |
| Scratch usage per execution | 1 GiB |

The first applicable ceiling controls admission.

A document exceeding any supported ceiling must fail explicitly without publishing a partial result.

These limits belong to the new document generation capability. They do not replace the legacy Reporting API limit.

---

# 22. Tenant fairness and checkout protection

## 22.1 Scheduling policy

Use a tenant-aware fair scheduler.

```mermaid
flowchart LR
    T1[Tenant A] --> Q1[Eligible Jobs]
    T2[Tenant B] --> Q2[Eligible Jobs]
    T3[Tenant C] --> Q3[Eligible Jobs]

    Q1 --> FAIR[Fair Scheduler]
    Q2 --> FAIR
    Q3 --> FAIR

    FAIR --> LIMIT[Global Capacity Admission]
    LIMIT --> W1[Worker 1]
    LIMIT --> W2[Worker 2]
```

Mandatory scheduler properties:

- Global enforcement across replicas.
- Per-user admission limits.
- Per-tenant active and pending limits.
- Fair rotation among eligible tenants.
- Aging for long-waiting workloads.
- Protection against one tenant monopolizing all queued execution.
- Backpressure under database or storage pressure.

A newly eligible tenant must receive a scheduling opportunity in the next applicable fair rotation when capacity becomes available.

## 22.2 Isolation requirements

- Document workers run independently from interactive API processes.
- Worker CPU and memory have explicit limits.
- Workers have a bounded database connection allocation.
- Rendering does not hold business database transactions.
- Slow uploads do not retain database connections.
- Scale-out cannot exceed the aggregate database budget.
- Storage failure cannot disable unrelated checkout operations.
- Heavy exports do not execute unbounded CPU work on the checkout request event loop.

---

# 23. PO-approved measurable performance acceptance

## 23.1 Checkout gates

These are binding acceptance targets confirmed for this revision.

| Metric | Acceptance threshold |
|---|---:|
| Checkout P95 latency degradation | **≤5%** |
| Checkout P99 latency degradation | **≤10%** |
| Checkout error-rate increase | **≤0.1 percentage point** |
| Lost checkout transactions | **0** |
| Duplicate checkout transactions | **0** |
| Export-induced DB pool exhaustion | **0** |
| Export-induced Runtime API crashes | **0** |
| Unauthorized artifact disclosure | **0** |
| Silent truncation | **0** |
| Duplicate accepted artifact publication | **0** |

Latency calculation:

```text
degradationPercent =
  ((loadedLatency - baselineLatency) / baselineLatency) × 100
```

Error-rate calculation:

```text
errorRateIncrease =
  loadedErrorPercentage - baselineErrorPercentage
```

Example:

| Metric | Baseline | Maximum accepted loaded result |
|---|---:|---:|
| Checkout P95 | 200 ms | 210 ms |
| Checkout P99 | 400 ms | 440 ms |
| Checkout error rate | 0.20% | 0.30% |

The example illustrates threshold calculation. It is not an observed benchmark.

## 23.2 Export gates

| Metric | Acceptance threshold |
|---|---:|
| Async submission P95 | ≤500 ms |
| Job status P95 | ≤300 ms |
| Personal history P95 | ≤500 ms |
| Small synchronous export P95 | ≤2 seconds |
| First visible execution progress | ≤5 seconds after execution starts |
| XLSX 10,000 rows | ≤30 seconds |
| XLSX 100,000 rows | ≤180 seconds |
| PDF 1,000 rows | ≤30 seconds |
| PDF 10,000 rows | ≤180 seconds |
| Worker interruption detection and reclaim | ≤120 seconds |
| Cancellation acknowledgement | ≤5 seconds |
| Expired artifact retrieval | 100% denied |
| Healthy physical artifact cleanup | ≤60 minutes after expiration |

Generation time is measured from execution start until `READY`, including capture, rendering, upload and finalization.

Queue waiting time is measured independently.

## 23.3 Benchmark procedure

Independent QA must record:

- Application revisions.
- Worker image revision.
- Hardware and deployment profile.
- CPU and memory allocations.
- Database pool configuration.
- R2 configuration scope.
- Dataset size and column count.
- Template versions.
- Checkout request mix.
- Combined concurrent users.
- Warm-up period.
- Measurement window.
- Failed and cancelled jobs.
- API and worker resource utilization.

Baseline and loaded tests use equivalent checkout traffic and the same infrastructure capacity.

Latency measurements must include failed and timed-out attempts in the supporting error analysis.

## 23.4 Required load scenarios

| Scenario | Acceptance objective |
|---|---|
| Checkout baseline | Establish reference performance |
| Small synchronous exports | Verify bounded execution |
| Ten concurrent large exports | Verify admission and isolation |
| Ten active tenants | Verify scheduling fairness |
| One noisy tenant | Verify other tenants retain service |
| 9,999 / 10,000 / 10,001 rows | Verify legacy and new boundaries |
| 50,000 / 100,000 XLSX rows | Verify large generation targets |
| 1,000 / 5,000 / 10,000 PDF rows | Verify multipage processing |
| Supported ceiling and ceiling + 1 | Verify hard-limit enforcement |
| Concurrent sales and adjustments | Verify snapshot consistency |
| Worker interruption | Verify lease recovery |
| R2 interruption | Verify backpressure and cleanup |
| Permission revocation | Verify current authorization |
| Mixed workload soak | Minimum two hours |

Failure of a mandatory checkout or data-security target blocks acceptance of the affected release candidate.

---

# 24. Database and migration contract

## 24.1 Logical persistence model

```mermaid
erDiagram
    DOCUMENT_EXPORT_JOB ||--o{ DOCUMENT_EXPORT_ATTEMPT : executes
    DOCUMENT_EXPORT_JOB ||--o| DOCUMENT_EXPORT_SNAPSHOT : captures
    DOCUMENT_EXPORT_JOB ||--o{ DOCUMENT_EXPORT_ARTIFACT : produces
    DOCUMENT_EXPORT_JOB ||--o{ DOCUMENT_EXPORT_DELIVERY : schedules
    DOCUMENT_EXPORT_JOB ||--o{ DOCUMENT_EXPORT_EVENT : records
```

These are logical responsibilities. The physical schema may consolidate them when invariants remain enforceable.

## 24.2 Required persisted information

| Group | Required information |
|---|---|
| Job | ID, tenant, requester identity, resource, format |
| Request | Canonical filters, locale, original location scope |
| Access | Authorized projection scope and financial visibility |
| Version | Schema, template, expected document revision |
| Idempotency | Key and canonical request identity |
| Lifecycle | State, progress, attempts and cancellation |
| Execution | Worker, lease expiry and execution version |
| Snapshot | Identity, timestamp, scope and protected reference |
| Artifact | UUID, exact object key, binding, size and media type |
| Publication | Winning execution, readiness timestamp |
| Retention | Artifact expiry, history expiry, cleanup timestamps |
| Delivery | Notification intent, deduplication and recovery |
| Failure | Safe error code and retry eligibility |

## 24.3 Required constraints

- Unique requester-scoped submission identity.
- Unique artifact identity.
- Single accepted result per job.
- Tenant-scoped job lookup.
- Conditional execution ownership.
- Conditional lifecycle transitions.
- Durable notification deduplication.
- Protection against multiple authorized publications.

## 24.4 Required query support

Indexes or equivalent access paths must support:

- Eligible job claiming.
- Tenant scheduling.
- Requester history pagination.
- Expired lease recovery.
- Pending notification dispatch.
- Artifact expiration.
- Cleanup retries.
- Orphan reconciliation.

## 24.5 Migration boundaries

- Additive migration only.
- Preserve existing Inventory transaction facts.
- Preserve Reporting PR #166.
- Preserve Catalog object-storage keys and configuration.
- Avoid storing generated PDF or XLSX binaries in business transaction tables.
- Audit model changes only when existing capabilities cannot satisfy the approved contract.
- Separate historical data-model expansion from document generation when additional domain facts are required.

Migration design, generation and execution remain subject to the applicable database gates.

---

# 25. Infrastructure ownership and deployment contract

## 25.1 Required production topology

```text
Business Runtime API
│
├── Existing business database
│   ├── Domain data
│   ├── Durable document jobs
│   └── Notification delivery state
│
├── Independently managed document workers
│   ├── Bounded processing capacity
│   ├── Protected temporary workspace
│   └── Restricted database pool
│
├── Private Cloudflare R2 export bucket
│
├── Notification dispatcher
│
└── Cleanup and recovery scheduler
```

The worker may use the same immutable application image as Runtime with a dedicated entrypoint.

It must not inadvertently launch every unrelated Runtime scheduler.

## 25.2 Infrastructure responsibility matrix

| Component | Definition owner | Operational owner |
|---|---|---|
| Application generation contract | Runtime | Runtime |
| Job database schema | Runtime database owner | Database/Infrastructure |
| Worker entrypoint | Runtime | Infrastructure |
| Worker resources | Architect and Runtime | Infrastructure |
| R2 bucket | Architect storage contract | Infrastructure |
| Credentials | Infrastructure security | Infrastructure |
| R2 lifecycle rules | Architect retention contract | Infrastructure |
| Temporary workspace | Runtime requirements | Infrastructure |
| Fair scheduling | Runtime | Runtime |
| Aggregate connection sizing | Runtime and Architect | Infrastructure |
| Notification dispatcher | Runtime | Infrastructure |
| Metrics and alerting | Runtime instrumentation | Infrastructure |
| Load acceptance | Architect and QA | Independent QA |

## 25.3 Configuration boundaries

Proposed configuration responsibilities:

```text
DOCUMENT_ARTIFACT_STORAGE_PROVIDER
DOCUMENT_ARTIFACT_R2_ACCOUNT_ID
DOCUMENT_ARTIFACT_R2_BUCKET
DOCUMENT_ARTIFACT_R2_ACCESS_KEY_ID
DOCUMENT_ARTIFACT_R2_SECRET_ACCESS_KEY
DOCUMENT_ARTIFACT_MAX_BYTES
DOCUMENT_ARTIFACT_TEMP_MAX_BYTES
DOCUMENT_ARTIFACT_CLEANUP_INTERVAL
DOCUMENT_WORKER_CONCURRENCY
DOCUMENT_WORKER_DATABASE_BUDGET
```

These names are proposed technical identifiers.

Existing `OBJECT_STORAGE_*` and Catalog capacity configuration remain unchanged.

Retention requirements cannot be extended through arbitrary deployment overrides.

## 25.4 Deployment compatibility

| Deployment | Required support |
|---|---|
| Shared SaaS | Shared private R2 boundary with tenant-scoped artifacts |
| Dedicated Digvation | Dedicated installation configuration and bounded worker |
| Dedicated client infrastructure | Authorized R2 configuration under client infrastructure governance |
| Staging | Isolated non-production R2 storage |
| Local development | Explicit non-production configuration or permitted test doubles |

No deployment profile may silently fall back to permanent application-disk storage.

## 25.5 Operational observability

Required metrics include:

- Queue depth and age.
- Job completion duration.
- Failure and retry counts.
- Worker CPU and memory.
- Database connection utilization.
- Temporary disk utilization.
- R2 upload and retrieval failures.
- Artifact bytes.
- Tenant-attributed storage usage.
- Expired artifacts awaiting deletion.
- Orphan count.
- Notification delivery backlog.
- Checkout latency and error rate.

Tenant-specific accounting must remain available through authorized operational reporting without exposing sensitive values in metric labels.

---

# 26. Failure and recovery matrix

| Failure | Required handling |
|---|---|
| Duplicate submission | Resolve existing job |
| HTTP timeout after acceptance | Recover existing identity |
| Worker crash before snapshot | Reclaim eligible work |
| Worker crash during committed snapshot capture | Preserve exact snapshot or fail explicitly |
| Worker crash after snapshot | Resume from valid saved snapshot |
| Renderer failure | Retry only when classified transient |
| Database contention | Backpressure and bounded retry |
| Memory limit reached | Terminate safely without partial publication |
| Temporary workspace full | Release resources and surface infrastructure failure |
| Upload timeout | Reconcile reserved object before retry |
| Duplicate conditional upload | Verify existing artifact identity |
| Upload succeeds, publication fails | Recover or delete orphan |
| Worker loses lease | Reject stale publication |
| Cancellation during rendering | Stop and clean temporary data |
| Cancellation during publication | Conditional transition selects one winner |
| Permission revoked | Deny and revoke |
| Document revision changes | Reject stale output |
| Artifact missing | Invalidate and offer new generation |
| Expired artifact remains in R2 | Deny retrieval immediately |
| Cleanup fails | Retry deletion independently |
| Notification fails | Preserve artifact and retry delivery |
| Browser closes | Continue authorized asynchronous work |
| R2 unavailable | Fail export operations safely, preserve unrelated business activity |

No partial output is treated as a successful document.

---

# 27. Reporting, Catalog and POS compatibility

## 27.1 Reporting PR #166

Preserve existing:

```http
GET /api/v1/reports/:type/export.xlsx
GET /api/v1/reports/:type/export.csv
```

Preserve:

```typescript
export const EXPORT_ROW_LIMIT = 10_000;
```

This limit continues to apply to existing Reporting export paths.

The new Inventory document platform has independent supported limits.

`ReportExportService`, report schemas and value formatting are reusable foundations. Existing report authorization, expense handling, stock card, purchasing and count variance calculations remain owned by their accepted providers.

Large Inventory exports must not call an internally truncated Reporting query and present the result as complete.

## 27.2 Catalog

Preserve existing:

- Object key generation.
- Catalog image paths.
- Public or authorized asset behavior according to its existing contract.
- Default object limit of 1 MiB.
- Maximum configurable object limit of 5 MiB.

Document-specific capacity uses separate configuration.

## 27.3 POS

Preserve:

- `renderPosReceiptPdf()`.
- Receipt delivery.
- Receipt retrieval.
- Existing receipt object-key paths.
- Existing checkout semantics.

POS receipt generation remains outside the shared export worker migration.

---

# 28. Audit and privacy

Required audit events include:

```text
DOCUMENT_EXPORT_REQUESTED
DOCUMENT_EXPORT_STARTED
DOCUMENT_EXPORT_COMPLETED
DOCUMENT_EXPORT_DOWNLOADED
DOCUMENT_EXPORT_CANCELLED
DOCUMENT_EXPORT_FAILED
DOCUMENT_EXPORT_REVOKED
DOCUMENT_EXPORT_EXPIRED
DOCUMENT_EXPORT_INVALIDATED
```

Audit information includes authorized operational metadata:

- Tenant.
- Requester.
- Resource.
- Format.
- Execution revision.
- Template revision.
- Outcome.
- Row count where appropriate.
- Artifact size.
- Correlation identity.
- Relevant timestamps.

Audit records must exclude:

- Complete document contents.
- Raw sensitive search text.
- Restricted financial content.
- Credentials.
- Authorization tokens.
- Signed storage URLs.
- Unnecessary personal information.

Audit retention remains governed by the authoritative audit policy.

---

# 29. Acceptance traceability

The following matrix consolidates the technical acceptance criteria from the preceding package and storage revision.

## 29.1 Functional and dataset acceptance

| AC | Requirement | ADR section | Required evidence |
|---|---|---|---|
| AC-01 | Stock PDF and XLSX | §5, §19 | Approved document samples |
| AC-02 | Small synchronous execution | §11, §21 | API integration |
| AC-03 | Large async execution | §11, §21 | Worker integration |
| AC-04 | Unknown workload routes async | §21 | Classifier tests |
| AC-05 | Filter parity | §13 | Domain and Web fixtures |
| AC-06 | OUT and NEGATIVE distinction | §13 | Stock calculation tests |
| AC-07 | Stable ordering | §13 | Sorting fixtures |
| AC-08 | Complete pagination-independent results | §13 | Multi-page comparison |
| AC-09 | Consistent snapshot | §13 | Concurrent business mutations |
| AC-10 | Quantity and packaging accuracy | §13 | Domain comparison |
| AC-11 | Financial redaction | §15 | PDF and XLSX inspection |
| AC-12 | Tenant isolation | §15 | Cross-tenant authorization tests |
| AC-13 | Location restrictions | §15 | Location access tests |
| AC-14 | Revocation before download | §15 | Reauthorization tests |
| AC-15 | Empty result without artifact | §10 | Storage and API assertions |

## 29.2 Job lifecycle and compatibility acceptance

| AC | Requirement | ADR section | Required evidence |
|---|---|---|---|
| AC-16 | Duplicate request prevention | §12 | Idempotency tests |
| AC-17 | Worker recovery | §12, §26 | Interruption tests |
| AC-18 | Cancellation race safety | §12 | Concurrent transition tests |
| AC-19 | Artifact expiry at 24 hours | §17 | Controlled-clock tests |
| AC-20 | Personal history for 30 days | §17 | Retention tests |
| AC-21 | Requester-only notification | §18 | Dispatcher and inbox tests |
| AC-22 | Explicit workload rejection | §21 | Boundary tests |
| AC-23 | Catalog storage limits preserved | §27 | Configuration regression |
| AC-24 | Reporting PR #166 preserved | §27 | Focused parity tests |
| AC-25 | POS receipts preserved | §27 | Applicable compatibility evidence |
| AC-26 | Checkout performance budgets | §23 | Controlled load results |
| AC-27 | Orphan and temporary cleanup | §17, §26 | Lifecycle recovery tests |
| AC-28 | Tenant fairness | §22 | Multi-tenant workload tests |

## 29.3 Storage acceptance

| AC | Requirement | ADR section | Required evidence |
|---|---|---|---|
| AC-29 | Completed artifacts use R2 | §16 | Authorized storage integration |
| AC-30 | No permanent application-disk artifact | §16 | Worker filesystem inspection |
| AC-31 | Private document bucket | §16 | Infrastructure evidence |
| AC-32 | Verified tenant-derived key | §16 | Identity tests |
| AC-33 | Stable identity after display-name changes | §16 | Rename regression |
| AC-34 | Existing Catalog namespace preserved | §27 | Key compatibility tests |
| AC-35 | Independent document capacity | §16 | Separate binding tests |
| AC-36 | Existing 1 MiB / 5 MiB limits preserved | §27 | Configuration tests |
| AC-37 | Immutable concurrent upload | §16 | Conditional-write tests |
| AC-38 | Idempotent upload recovery | §16 | Interrupted upload tests |
| AC-39 | Runtime-authorized retrieval | §16 | API/storage integration |
| AC-40 | No browser storage credentials or raw keys | §16 | Response inspection |
| AC-41 | Localized download filenames | §19 | Locale fixtures |
| AC-42 | Expired access blocked independently of R2 deletion | §17 | Expiry boundary tests |
| AC-43 | Personal history survives artifact expiry | §17 | History lifecycle tests |
| AC-44 | Crash after upload reconciled | §26 | Orphan recovery tests |
| AC-45 | Failed cleanup cannot restore access | §17 | Failure-path tests |
| AC-46 | Lifecycle excludes unrelated assets | §16, §17 | Bucket-policy review |
| AC-47 | Tenant storage attribution | §25 | Accounting reconciliation |
| AC-48 | Storage outage preserves checkout | §22, §23 | Combined failure/load tests |
| AC-49 | Permission and location reauthorization | §15 | Authorization change tests |
| AC-50 | Temporary export separate from archive | §17 | Architecture and deployment evidence |

## 29.4 Additional consolidated acceptance criteria

| AC | Requirement | Required evidence |
|---|---|---|
| AC-51 | Eleven registered resources and seventeen supported format combinations | Registry contract tests |
| AC-52 | Existing read permissions reused without new bulk permissions | Permission matrix |
| AC-53 | Blind count sheets never reveal system quantities | PDF content inspection |
| AC-54 | Purchase order without cost access excludes financial fields | Authorized output comparison |
| AC-55 | Historical facts preserved | Historical document fixtures |
| AC-56 | Current business identity identified where historical identity is unavailable | Template fixtures |
| AC-57 | Stale operational versions rejected | Concurrent version tests |
| AC-58 | Worker notification persists across process boundaries | Separate-process integration |
| AC-59 | Notification recovery after publication crash | Dispatcher restart tests |
| AC-60 | Exactly one recipient notification after retry | Dedupe tests |
| AC-61 | Stable snapshot across retries | Snapshot recovery tests |
| AC-62 | PDF multipage correctness | Approved visual samples |
| AC-63 | Spreadsheet data types, identifiers and formula safety | Workbook inspection |
| AC-64 | Shared and Dedicated installation support | Deployment topology evidence |
| AC-65 | Resource and load targets meet approved thresholds | Independent benchmark report |

Passing compilation alone does not satisfy these criteria.

---

# 30. Implementation sequence

## 30.1 Delivery dependency graph

```mermaid
flowchart TD
    G5[G5 Architecture Acceptance]
    AUTH[Explicit Implementation Authorization]

    G5 --> AUTH
    AUTH --> F[Contract Freeze]

    F --> J[Job Persistence and Worker]
    F --> I[Inventory Snapshot Provider]
    F --> R[Rendering Foundation]
    F --> S[R2 Artifact Storage]
    F --> W[Web Interaction]
    F --> N[Notification Delivery]
    F --> Q[QA Fixtures]
    F --> INF[Infrastructure Preparation]

    J --> V[Stock Overview Vertical Slice]
    I --> V
    R --> V
    S --> V
    W --> V
    N --> V
    INF --> V

    V --> A[Integrated Acceptance]
    Q --> A

    A --> PERF[Performance and Recovery Gate]
    PERF --> REVIEW[First Slice Review]
    REVIEW --> REM[Remaining Inventory Adoption]
```

## 30.2 Parallel work packages

| Package | Owner | Deliverable |
|---|---|---|
| Contract foundation | Runtime integration owner | Registry, DTOs, states and API contract |
| Durable processing | Runtime background engineer | Job claim, fencing, retry and recovery |
| Inventory data | Inventory Runtime engineer | Authorized stock snapshot provider |
| Document presentation | Runtime rendering engineer | PDF and XLSX implementation |
| Artifact infrastructure | Runtime storage owner | R2 binding, immutable publication and cleanup |
| Notification delivery | Runtime notification owner | Durable intent and requester inbox |
| Shared Web interaction | Web engineer | Export controls, progress and preview |
| History and recovery | Web engineer | Personal history and notification navigation |
| Deployment composition | Infrastructure engineer | Worker, storage and resource readiness |
| Independent acceptance | Independent QA | Functional, security, load and recovery evidence |

## 30.3 Single-writer boundaries

| Shared area | Assigned edit owner |
|---|---|
| Runtime dependency manifest | Runtime integration owner |
| Prisma schema and migrations | Database owner |
| Document registry composition | Runtime foundation owner |
| Inventory stock query contract | Inventory owner |
| Object storage factory and signing | Storage owner |
| Notification registry | Notification owner |
| Backoffice router | Web integration owner |
| Existing Inventory screens | Assigned Inventory Web owner |
| Infrastructure configuration | Infrastructure owner |

Active unrelated work must be preserved.

The latest accepted integration revisions must be reverified immediately before developer assignment.

## 30.4 First-slice exit criteria

Before expanding adoption, Stock Overview must demonstrate:

- Complete authorized dataset.
- Correct filters and ordering.
- Financial redaction.
- Both execution modes.
- Consistent snapshot.
- Durable background recovery.
- Private R2 publication.
- Requester notification.
- Personal history.
- Artifact expiration.
- Tenant fairness.
- Checkout protection.
- Existing compatibility.

Further resource adoption requires the applicable delivery authorization.

---

# 31. Estimated delivery effort

The preceding consolidated estimates and incremental storage allowance remain the planning basis.

| Workstream | Estimated effort |
|---|---:|
| Runtime foundation and workers | 16–24 person-days |
| Inventory providers and snapshot consistency | 11–17 person-days |
| PDF/XLSX rendering | 10–16 person-days |
| Web integration | 13–20 person-days |
| Infrastructure | 6–10 person-days |
| Independent QA | 10–15 person-days |
| Additional storage reconciliation allowance | 3–7 person-days |
| **Total** | **69–109 person-days** |

This estimate assumes notification delivery and recovery can extend the existing notification foundation.

It excludes:

- New commercial infrastructure procurement.
- Major historical data-model reconstruction.
- A new message broker.
- A dedicated generation microservice.
- Permanent business document archival.
- Waiting time for approval and installation access.

With two Runtime engineers, one Web engineer, infrastructure support and independent QA, the indicative planning range remains approximately **6–10 calendar weeks**, depending on capacity and approval timing.

The estimate is a planning input, not a delivery commitment.

---

# 32. Outstanding technical decision register

All product decisions have been reconciled. The following technical selections require the applicable G5 or subsequent operational approvals.

| ID | Decision | Recommended resolution | Approval owner |
|---|---|---|---|
| TD-01 | Durable job technology | PostgreSQL-backed persistence | Lead / Architecture |
| TD-02 | Worker topology | Separate execution process using shared application artifact | Lead / Infrastructure |
| TD-03 | Snapshot implementation | Bounded consistent extraction and protected staging | Architecture / Database |
| TD-04 | Worker identity reconstruction | Trusted verified background context | Runtime security owner |
| TD-05 | Notification delivery | Durable intent with existing persistent inbox | Runtime integration owner |
| TD-06 | Cross-process notification freshness | Existing polling fallback with persistent inbox | Web / Runtime |
| TD-07 | PDF renderer | Evaluate PDFKit first | Dependency approval authority |
| TD-08 | XLSX renderer | Existing ExcelJS with bounded output path | Runtime |
| TD-09 | R2 topology | Separate private export bucket | Infrastructure |
| TD-10 | Storage binding | Independent document capacity policy | Runtime / Infrastructure |
| TD-11 | Immutable uploads | Conditional-create support | Storage owner |
| TD-12 | Temporary staging | Protected bounded workspace | Infrastructure / Security |
| TD-13 | Database schema | Additive durable job and artifact metadata | Database owner |
| TD-14 | Storage lifecycle | Runtime expiry and cleanup with R2 safety net | Infrastructure |
| TD-15 | Resource sizing | Approved targets, validated against actual topology | Infrastructure / QA |
| TD-16 | Template compatibility | Version-pinned shared templates | Designer / Runtime |
| TD-17 | Operational monitoring | Metrics, alerts and capacity evidence | Infrastructure |
| TD-18 | Deployment readiness | Worker, database and R2 readiness before feature activation | Lead / Infrastructure |

These decisions have recommended resolutions. G5 review may accept the recommendations, request a targeted revision, or reserve technology-specific approval until supporting evidence is available.

---

# 33. Risks and mitigations

| Risk | Severity | Mitigation |
|---|---|---|
| Checkout degradation | Critical | Independent workers, bounded DB pool and load gates |
| Cross-tenant artifact exposure | Critical | Trusted namespace and retrieval reauthorization |
| Financial disclosure | Critical | Domain-owned authorized projection |
| Inconsistent inventory snapshot | High | Execution-start consistent extraction |
| Worker crash losing work | High | Durable jobs, lease recovery and snapshot identity |
| Duplicate publication | High | Execution fencing and conditional uploads |
| In-process notification isolation | High | Persistent delivery intent and inbox polling |
| Storage capacity conflict with Catalog | High | Independent binding and limits |
| Artifact accessible after expiry | High | Runtime-enforced expiration |
| R2 outage | High | Isolated failure handling and retry |
| Missing historical labels | Medium | Preserve stored facts and identify current identity |
| Excessive temporary storage | Medium | Quotas and reconciliation |
| PDF layout incompatibility | Medium | Dependency evaluation and approved template fixtures |
| Shared module regression | Medium | Existing contract parity tests |
| Unbounded notification retries | Medium | Bounded delivery retry and observable terminal outcome |

---

# 34. Consequences

## 34.1 Positive consequences

- A reusable document-generation architecture across business domains.
- A consistent Backoffice export experience.
- Controlled large-dataset processing.
- Reduced duplication of rendering and storage responsibilities.
- Explicit protection of historical facts.
- Stronger authorization throughout artifact lifecycle.
- Clear cost attribution.
- Independent background workload scalability.
- Compatibility with existing Reporting, Catalog and POS behavior.

## 34.2 Operational costs

- Additional durable persistence.
- Worker deployment and supervision.
- Private R2 storage management.
- Snapshot staging.
- Notification delivery reconciliation.
- Monitoring and cleanup.
- Additional performance and failure-recovery acceptance requirements.

## 34.3 Future extensibility

The architecture permits future authorized adoption by:

- Reporting.
- Finance operations.
- Sales document exports.
- Workshop.
- Employee and commission reporting.
- Additional business domains.

Future adoption requires each domain to register an authorized data provider, compatible template and supported resource policy.

This ADR does not activate those future work units.

---

# 35. G5 acceptance and authorization boundary

## 35.1 Architecture review readiness

| Gate | Status |
|---|---|
| Product requirements | CONFIRMED |
| Measurable performance targets | PO-APPROVED |
| Accepted Runtime baseline | VERIFIED |
| Accepted Web baseline | VERIFIED |
| Reporting PR #166 compatibility | RECONCILED |
| Web PR #221 baseline | RECONCILED |
| Shared architecture | DEFINED |
| Domain ownership | DEFINED |
| API and registration contract | PROPOSED |
| Durable job lifecycle | DEFINED |
| Worker notification delivery | RECONCILED |
| Snapshot consistency | DEFINED |
| Recovery and cancellation | DEFINED |
| R2 storage contract | INCORPORATED |
| Catalog preservation | REQUIRED |
| Infrastructure ownership | DEFINED |
| Acceptance traceability | COMPLETE FOR REVIEW |
| Remaining technology selections | DOCUMENTED |
| Independent benchmark results | NOT EXECUTED |
| G5 architecture approval | PENDING |
| Implementation authorization | PENDING |

## 35.2 Approval requested

The Product Owner and Lead Orchestrator are requested to review:

1. The consolidated architecture.
2. The recommended technical decisions.
3. The implementation boundaries.
4. The required migration and infrastructure dependencies.
5. The first vertical slice and its acceptance gates.
6. The evidence required before broader Inventory adoption.

Architecture approval does not automatically authorize:

- Dependency installation.
- Repository implementation.
- Database migration generation or execution.
- Cloudflare R2 provisioning.
- Infrastructure modification.
- Git writes.
- Deployment.

Those operations require their respective explicit authorization.

---

# 36. Verification record

| Operation | Actual outcome |
|---|---|
| Linear DIG-324 inspection | Completed |
| Runtime remote integration revision | Verified |
| Web remote integration revision | Verified |
| Runtime source reconciliation | Completed |
| Web integration delta inspection | Completed |
| Notification recipient resolution | Inspected |
| Notification database deduplication | Inspected |
| In-process live event boundary | Verified |
| Web notification polling fallback | Verified |
| Existing storage implementation | Reconciled from prior targeted inspection |
| Official R2 capabilities | Reconciled from prior documentation verification |
| PO performance target confirmation | Received directly |
| Saved final design revision | Not reverified |
| Dependency installation | None |
| Code implementation | None |
| Database operations | None |
| Infrastructure changes | None |
| Functional testing | Not executed |
| Benchmarking | Not executed |
| Full regression | Not executed |
| Git writes | None |
| Linear mutations | None |
| Deployment | None |

The performance values in this ADR are approved acceptance thresholds. They are not claims that the current Runtime already achieves those results.

The ADR is returned in full through this response. No repository document has been created or modified.

---

# 37. Final architecture disposition

**Revision 1.0 — Consolidated G5 Review Draft** is ready for formal review.

The recommended architecture retains shared Runtime ownership, establishes mandatory durable background processing, incorporates the complete Global Document Storage Contract, resolves cross-process notification delivery through persistent reconciliation, and defines measurable acceptance criteria for the first vertical slice.

The initial Stock Overview implementation must demonstrate the complete architecture before broader adoption proceeds.

```text
STATUS: CONSOLIDATED_ADR_READY_FOR_G5_REVIEW

FROM_ROLE: Senior Software Architect

NEXT_AGENT:
Senior Product Manager / Lead Orchestrator

NEXT_ACTION:
Review the complete consolidated ADR Revision 1.0
and route the documented technical decisions
through the applicable G5 acceptance process.

REQUIRED_DELIVERABLE:
Accepted technical architecture, decision
dispositions, approved implementation boundaries
and separately authorized developer assignments.

APPROVAL_REQUIRED:
G5 architecture acceptance.
Technology-specific approvals where applicable.
Explicit implementation authorization.
Separate database and infrastructure approvals.

AUTHORIZED_OPERATIONS:
Read-only architecture reconciliation and planning.

RETURN_TO:
Senior Product Manager / Lead Orchestrator

STOP_CONDITION:
CONSOLIDATED_ADR_READY_FOR_G5_REVIEW

RESEARCH:
SKIP_RESEARCH
```

**`CONSOLIDATED_ADR_READY_FOR_G5_REVIEW`**

---

# DIG-324 — Targeted ADR Amendment TD-06

| Attribute | Value |
|---|---|
| Parent document | Consolidated ADR Revision 1.0 |
| Amendment | TD-06 — Cross-process notification freshness |
| Date | 2026-12-30 |
| Parent status | G5 conditionally accepted |
| Scope | TD-06 only |
| Product acceptance target | Ready notification visible at P95 ≤10 seconds from `READY` |
| Delivery model | Sequential single-SWE |
| Research | `SKIP_RESEARCH` |
| Implementation authorization | None |

This amendment preserves the existing ADR, its approved product requirements, storage architecture, worker isolation and performance thresholds.

---

## 1. Verified current behavior

The following behavior has been reconfirmed against repository source.

| Component | Verified behavior |
|---|---|
| `notification-bell.tsx` | Normal polling interval of 60 seconds |
| `live-updates-context.tsx` | Healthy live connection fallback polling interval of 300 seconds |
| `live-events.module.ts` | Uses `InProcessLiveEventBus` |
| `NotificationService.notifyUser()` | Supports individual recipient notification |
| `PrismaNotificationRepository` | Persistent notification deduplication by tenant, recipient and deduplication key |

An independent document worker cannot reliably notify browser connections attached to another Runtime API process through the current process-local event bus.

Normal notification polling can also delay visibility for up to the applicable polling interval.

**The existing notification delivery design cannot independently guarantee the approved P95 ≤10-second target.**

---

## 2. Exact amended TD-06 decision

Replace the existing TD-06 decision in ADR Revision 1.0 §32 with the following decision.

| ID | Decision | Recommended resolution | Approval owner |
|---|---|---|---|
| TD-06 | Cross-process export notification freshness | Scope bounded active-export reconciliation to the original requesting user. Poll one consolidated export activity endpoint every three seconds while eligible exports or pending ready notifications exist. Preserve durable notification intent, the existing persistent inbox and existing live updates. Reconcile immediately on reconnect, focus and applicable live events. Require visible ready notification at P95 ≤10 seconds from `READY` under the approved connected-client workload. | Lead / Runtime / Web |

### Normative decision text

> Business Runtime and Shared Backoffice shall provide bounded, requester-scoped export notification reconciliation independently of process-local live event delivery.
>
> A connected requesting client shall temporarily reconcile active export jobs and their durable notification delivery state at a three-second interval. Reconciliation shall continue through the transition to `READY` until the corresponding persistent notification becomes visible or the result reaches an applicable terminal or inaccessible state.
>
> Existing notification polling intervals shall remain unchanged for users without active export reconciliation requirements.
>
> The persistent Business Notification inbox remains the authoritative notification record. Live events may accelerate visibility. Polling and reconciliation shall provide the cross-process delivery guarantee without requiring a new distributed event broker for the initial release.
>
> The P95 elapsed time between committed `READY` state and a visibly rendered ready notification shall not exceed ten seconds under the approved connected-client workload.

---

## 3. Alternatives evaluated

| Alternative | Freshness | Infrastructure impact | Decision |
|---|---|---|---|
| Existing 60/300-second polling | Insufficient | None | REJECT |
| Permanently poll all notifications every three seconds | Potentially sufficient | Excessive recurring API traffic | REJECT |
| Poll every individual export job | Potentially sufficient | Request volume increases with job count | REJECT |
| Requester-scoped active-export reconciliation | Bounded and measurable | Limited additive API and Web work | **ADOPT** |
| PostgreSQL LISTEN/NOTIFY | Potentially immediate | Additional connection lifecycle and recovery complexity | DEFER |
| Redis Pub/Sub | Potentially immediate | Additional infrastructure | DEFER |
| Dedicated distributed event broker | Scalable real-time delivery | Significant operational expansion | DEFER |

### Rationale

Active-export reconciliation satisfies the required delivery boundary while preserving:

- Independent workers.
- Existing persistent notification storage.
- Existing Runtime deployment architecture.
- Shared SaaS and Dedicated compatibility.
- Bounded implementation scope.
- Sequential single-SWE delivery.

A distributed transport remains an optional future optimization if measured results demonstrate that polling cannot meet the approved target.

---

## 4. Amendment to ADR §18 — Worker notification delivery

### 4.1 Replace §18.7 with the following

### 18.7 Cross-process notification freshness

The system shall use a hybrid delivery mechanism consisting of:

1. Durable notification delivery intent.
2. Existing persistent Business Notification inbox.
3. Existing process-local live updates where available.
4. Temporary requester-scoped active-export reconciliation.
5. Immediate reconciliation on reconnect and browser focus.

```mermaid
sequenceDiagram
    participant W as Document Worker
    participant DB as Runtime Database
    participant D as Notification Dispatcher
    participant API as Runtime API
    participant B as Backoffice

    W->>DB: Commit READY and notification intent
    D->>DB: Claim outstanding intent
    D->>DB: Persist requester notification

    loop Every 3 seconds while eligible
        B->>API: Reconcile export activity
        API->>DB: Read authorized jobs and notifications
        DB-->>API: Job and inbox delivery state
        API-->>B: Consolidated activity response
    end

    B->>B: Render ready notification
    B->>B: Update notification cache
    B->>B: Stop polling when no eligible work remains
```

The delivery path shall remain functional when the document worker, notification dispatcher and Runtime API run in separate processes.

A process-local event shall never be the sole mechanism responsible for meeting the export notification freshness target.

### 4.2 Add §18.8 — Active export reconciliation contract

Proposed additive endpoint:

```http
GET /api/v1/document-exports/activity
```

Example response:

```json
{
  "activities": [
    {
      "jobId": "export-job-id",
      "resource": "inventory.stock",
      "format": "xlsx",
      "state": "READY",
      "readyAt": "2026-12-30T03:00:00Z",
      "notification": {
        "state": "DELIVERED",
        "id": "notification-id",
        "type": "DOCUMENT_EXPORT_READY",
        "readAt": null
      }
    }
  ],
  "hasPendingActivity": false,
  "nextCursor": "opaque-cursor"
}
```

The endpoint shall:

- Resolve the original requesting user through verified authentication.
- Scope results to the current tenant and authorized actor.
- Consolidate all eligible export activity into one bounded request.
- Include newly delivered ready notifications since the previous reconciliation cursor.
- Provide sufficient authorized notification data for direct presentation.
- Include pending delivery state when publication has completed but notification insertion remains outstanding.
- Preserve the existing notification inbox as the authority for notification identity and read state.
- Avoid returning raw object keys, R2 credentials or storage URLs.

The cursor must support deterministic incremental reconciliation without skipping notifications committed between requests.

A client that submits an export must establish its reconciliation scope before a fast completion can be missed. The initial reconciliation must include the newly accepted job or its associated notification even if it has already reached `READY`.

### 4.3 Add §18.9 — Notification visibility contract

A notification counts as visible when the requesting user's active Backoffice client renders an identifiable export-ready notification through an approved visible notification surface.

Eligible examples:

- A visible export-ready toast.
- A visible notification item in an open notification panel.
- A visible persistent export-ready notification banner.

The following evidence is insufficient on its own:

- Worker transition to `READY`.
- Notification database insertion.
- Successful HTTP response.
- Live event receipt.
- An updated unread counter without identifiable ready notification content.
- A history item that requires the user to navigate manually.

The notification must identify the relevant export and provide an authorized route to preview or download.

Web shall not mark a notification as read merely because it has been rendered.

---

## 5. Polling lifecycle

### 5.1 Activation

Activate temporary polling when:

- The requester receives an asynchronous export acceptance.
- A synchronous request transitions into asynchronous processing.
- A pending job is discovered during session restoration.
- An applicable job or notification live event arrives.
- The active user reconnects with outstanding export activity.
- The application regains focus with unresolved jobs.

### 5.2 Polling states

| Job or delivery state | Polling behavior |
|---|---|
| `QUEUED` | Active |
| `RUNNING` | Active |
| `RETRY_WAIT` | Active |
| `CANCEL_REQUESTED` | Active until resolved |
| `READY` with notification pending | Active |
| `READY` with delivered notification not yet reconciled | Active |
| `READY` with notification reconciled | Stop for this job |
| `EMPTY` | Final reconciliation, then stop |
| `FAILED` | Final reconciliation, then stop |
| `CANCELLED` | Stop |
| `REJECTED` | Stop |
| `STALE` | Stop |
| `EXPIRED` | Stop and remove applicable actions |
| `REVOKED` | Stop and invalidate inaccessible data |
| `INVALIDATED` | Stop and invalidate inaccessible data |

**A transition to `READY` alone must not terminate polling.**

This prevents the race where the worker commits the artifact before the notification dispatcher commits the inbox entry.

### 5.3 Normal termination

Stop the accelerated polling loop when:

- All tracked jobs have resolved.
- All applicable ready notifications have been reconciled.
- No pending delivery or undisplayed export response remains.
- The user signs out.
- The workspace or authenticated actor changes.

Normal notification behavior then continues using the existing 60-second or 300-second polling interval.

### 5.4 Backoff and failure recovery

| Condition | Behavior |
|---|---|
| Healthy response | Poll every 3 seconds |
| First transient failure | Retry after 3 seconds |
| Second consecutive failure | Retry after 6 seconds |
| Third consecutive failure | Retry after 12 seconds |
| Continued failures | Maximum 30-second interval |
| HTTP 429 | Honor server retry guidance |
| HTTP 401 | Stop pending authentication recovery |
| HTTP 403 | Remove inaccessible activity |
| Browser offline | Suspend network requests |
| Connectivity restored | Reconcile immediately |
| Successful recovery | Restore normal active interval |

Use bounded jitter to avoid synchronized requests. Under normal connected conditions, the scheduled request gap must not exceed the allocated healthy polling budget.

Extended backoff is a degraded recovery mechanism. It does not waive the approved connected-client performance requirement.

A pending notification delivery must have a bounded operational timeout, explicit recovery state and dispatcher alerting. It cannot cause indefinite accelerated polling.

---

## 6. Multiple tabs, reconnect and duplicate prevention

### 6.1 Multiple tabs

For the same browser, tenant and authenticated actor:

- Coordinate one active polling owner where supported.
- Use browser-native coordination capabilities such as Web Locks and BroadcastChannel where compatible.
- Distribute reconciliation results to eligible tabs.
- Transfer polling ownership when the active owner closes or becomes unavailable.
- Avoid broadcasting credentials, object storage references or unrestricted business data.

If browser coordination is unavailable, use a bounded fallback with the same server-enforced requester budget.

The server shall enforce request limits independently of browser cooperation.

### 6.2 Reconnect and focus

Reconcile immediately when:

- Browser connectivity returns.
- An authenticated session is restored.
- A relevant tab becomes visible.
- The application regains focus.
- An existing live connection receives a resync event.

Coalesce overlapping triggers into one request.

The connected-client P95 measurement applies while an authenticated client remains online, visible, able to execute JavaScript, and connected to the supported service.

Background-suspended browsers and disconnected clients require separate recovery evidence measured from restoration.

### 6.3 Duplicate prevention

Use the persistent notification ID as the client reconciliation identity.

Retain the existing backend deduplication constraint:

```text
tenantId
+ recipientUserId
+ dedupeKey
```

Proposed deduplication key:

```text
document-export-ready:{jobId}
```

Requirements:

- Repeated dispatcher attempts produce one durable ready notification.
- Polling and live events reconcile to the same inbox entry.
- Repeated responses do not create repeated ready toasts.
- Multiple tabs coordinate transient notification presentation.
- A previously read notification remains read.
- Reconnection does not recreate a dismissed notification.
- Notification delivery never changes artifact authorization.

---

## 7. Worker restart and authorization changes

| Scenario | Required behavior |
|---|---|
| Worker crashes after committing `READY` | Durable intent remains discoverable |
| Dispatcher crashes before inbox insertion | Retry outstanding intent |
| Dispatcher crashes after inbox insertion | Resolve existing deduplicated inbox entry |
| API restarts independently | Persistent state remains recoverable |
| Browser restarts | Reconcile authorized pending activity |
| Artifact expires before notification delivery | Suppress actionable ready notification |
| User loses permission | Suppress inaccessible output and invalidate cached actions |
| User changes tenant | Stop old reconciliation and clear scoped state |
| Notification becomes stale | Remove download action and route to current status |
| Live event is lost | Active reconciliation provides recovery |

Notification delivery intent must remain transactionally associated with `READY`.

The worker and dispatcher must retain the verified background identity requirements established by ADR §18.5.

The document worker's existing 120-second execution lease recovery target does not satisfy the ten-second notification requirement by itself.

The notification dispatcher therefore requires an independently bounded claim and dispatch cycle for healthy operation, without waiting for document worker lease expiration.

---

## 8. Measurable freshness budget

### 8.1 Mandatory PO acceptance target

| Metric | Target |
|---|---:|
| Ready-to-visible notification P95 | **≤10 seconds** |

Measurement:

```text
notificationVisibilityLatency =
    visibleNotificationAt - readyCommittedAt
```

`readyCommittedAt` is the authoritative committed database readiness timestamp.

`visibleNotificationAt` is the browser-observed rendering milestone for the identifiable ready notification.

### 8.2 Proposed internal engineering allocation

| Stage | Budget |
|---|---:|
| Dispatcher claim and inbox persistence | ≤2 seconds |
| Active reconciliation scheduling | ≤3 seconds |
| Activity endpoint response | ≤500 ms |
| Browser cache reconciliation and rendering | ≤1 second |
| Scheduling, network and processing allowance | 3.5 seconds |
| **Total end-to-end target** | **10 seconds** |

These are internal engineering allocations supporting the approved end-to-end threshold.

Individual percentile measurements must not be summed and presented as proof of the end-to-end percentile. The complete latency distribution must be measured directly.

---

## 9. Request budgets and tenant fairness

### 9.1 Proposed reconciliation budget

| Parameter | Budget |
|---|---:|
| Healthy active polling interval | 3 seconds |
| Steady-state requests per active requester | 20/minute |
| Concurrent reconciliation requests per requester | 1 |
| Requests per individual job | 0 additional |
| Accelerated requests for unrelated users | 0 |
| Accelerated requests after termination | 0 |
| Activity endpoint P95 | ≤500 ms |
| Maximum transient backoff | 30 seconds |

Immediate reconnect, submission and focus triggers must be coalesced and controlled by the same requester-level admission policy, with a small bounded burst allowance.

The activity endpoint must aggregate outstanding jobs and delivery states. It must not run one history query, unread-count query and notification-list query for every individual export.

### 9.2 Illustrative capacity calculation

| Active requesters | Steady-state aggregate reconciliation load |
|---:|---:|
| 1 | 0.33 requests/sec |
| 10 | 3.33 requests/sec |
| 50 | 16.67 requests/sec |
| 100 | 33.33 requests/sec |
| 500 | 166.67 requests/sec |

These are mathematical planning estimates before retries, browser coordination and burst allowances.

### 9.3 Tenant fairness requirements

- Enforce requester-scoped throttling.
- Enforce a separately bounded tenant reconciliation budget.
- Use tenant- and requester-scoped indexed queries.
- Avoid unbounded history scans.
- Coalesce duplicate activity requests where applicable.
- Prevent one tenant from consuming all available reconciliation capacity.
- Respect server backpressure.
- Preserve checkout connection and CPU capacity.

Infrastructure and Runtime must validate the aggregate request budget against the approved connected-client workload.

The final tenant-level rate must accommodate legitimate active requesters while preserving the existing fairness and checkout requirements.

---

## 10. Acceptance traceability amendment

Extend the existing acceptance matrix without renumbering AC-01 through AC-65.

| ID | Acceptance criterion | Evidence |
|---|---|---|
| AC-66 | Ready notification visible at P95 ≤10 seconds from committed `READY` | End-to-end latency distribution |
| AC-67 | Delivery works across independent API and worker processes | Separate-process integration |
| AC-68 | Existing 60/300-second global notification intervals remain unchanged | Configuration and network evidence |
| AC-69 | Accelerated polling applies only to eligible requesters | Network inspection |
| AC-70 | Multiple jobs share one reconciliation loop | Request-count assertions |
| AC-71 | Multiple tabs coordinate polling and prevent duplicate transient notifications | Multi-tab integration |
| AC-72 | Reconnect and focus trigger immediate authorized reconciliation | Browser lifecycle tests |
| AC-73 | Polling continues through `READY` until inbox delivery is reconciled | Publication race test |
| AC-74 | Worker or dispatcher restart preserves notification delivery | Interruption and recovery tests |
| AC-75 | Polling and live events cannot produce duplicate notifications | Deduplication tests |
| AC-76 | Expired and revoked artifacts cannot produce actionable unauthorized notifications | Authorization and expiry tests |
| AC-77 | Polling terminates after applicable activity resolves | Controlled timer tests |
| AC-78 | Retry and backoff remain bounded | Failure injection |
| AC-79 | Request budgets and tenant fairness are maintained | Multi-tenant load evidence |
| AC-80 | Existing checkout and export performance thresholds remain satisfied | Combined load report |

Existing AC-21, AC-58, AC-59, AC-60 and AC-65 remain applicable and must be evaluated together with these additions.

---

## 11. Required independent acceptance evidence

### 11.1 Test topology

```text
Backoffice Browser
        │
        ▼
Runtime API Process A
        │
        ├── Shared Business Database
        │
        ├── Document Worker Process B
        │
        └── Notification Dispatcher Process C
```

The acceptance environment must demonstrate actual process separation.

A test using a shared in-memory bus across simulated components does not establish cross-process delivery.

### 11.2 Required scenarios

| Scenario | Expected evidence |
|---|---|
| Healthy SSE connection with 300-second fallback | Ready notification satisfies ≤10-second P95 |
| Normal 60-second notification polling | Ready notification satisfies ≤10-second P95 |
| No cross-process live event | Active reconciliation delivers |
| One requester with several jobs | Consolidated bounded polling |
| Multiple browser tabs | Coordinated polling and deduplication |
| Notification delayed after `READY` | Polling continues until inbox reconciliation |
| Worker restart after readiness | Intent survives |
| Dispatcher restart after inbox persistence | No duplicate notification |
| Focus restoration | Immediate reconciliation |
| Reconnect | Outstanding notification recovered |
| Expired artifact | No actionable download |
| Revoked permission | No unauthorized access |
| Unrelated user without exports | No accelerated polling |
| Multiple tenants with checkout traffic | Original checkout performance targets preserved |

### 11.3 Measurement requirements

Record:

```text
jobId
notificationId
readyCommittedAt
notificationPersistedAt
reconciliationRequestedAt
reconciliationResponseAt
visibleNotificationAt
```

Use controlled test instrumentation, clock synchronization and correlation IDs without recording document contents or sensitive filters.

Acceptance reporting must include:

- Sample count.
- P50, P95 and P99 notification latency.
- Maximum observed latency.
- Missing notifications.
- Duplicate notifications.
- Reconciliation requests per requester.
- Aggregate request rate.
- Tenant distribution.
- Dispatcher recovery outcomes.
- Checkout latency and error-rate results.

A missing notification must be reported as a delivery failure. It cannot be excluded silently from the latency dataset.

Fault-recovery scenarios must be reported separately from the healthy connected-client distribution.

---

## 12. Preserved original performance requirements

No previously approved threshold is relaxed.

| Metric | Preserved requirement |
|---|---:|
| Checkout P95 degradation | ≤5% |
| Checkout P99 degradation | ≤10% |
| Checkout error-rate increase | ≤0.1 percentage point |
| Async submission P95 | ≤500 ms |
| Job status P95 | ≤300 ms |
| Personal history P95 | ≤500 ms |
| Synchronous export P95 | ≤2 seconds |
| Maximum synchronous wait | 5 seconds |
| First visible execution progress | ≤5 seconds |
| XLSX 10,000 rows | ≤30 seconds |
| XLSX 100,000 rows | ≤180 seconds |
| PDF 1,000 rows | ≤30 seconds |
| PDF 10,000 rows | ≤180 seconds |
| Worker interruption detection and reclaim | ≤120 seconds |
| Cancellation acknowledgement | ≤5 seconds |
| Physical cleanup under healthy conditions | ≤60 minutes |
| Ready notification visibility P95 | **≤10 seconds** |

All existing zero-tolerance requirements concerning unauthorized disclosure, silent truncation, duplicate publication, lost checkout transactions, database pool exhaustion and Runtime crashes remain binding.

All original resource ceilings and worker isolation requirements remain unchanged.

---

## 13. Affected ADR sections

| ADR section | Amendment |
|---|---|
| §10.3 Job management | Add consolidated activity reconciliation endpoint |
| §18.7 Cross-process delivery | Replace with bounded freshness decision |
| §18.8–18.9 | Add reconciliation contract and visibility semantics |
| §21 Resource budgets | Add temporary reconciliation request budget |
| §22 Tenant fairness | Apply fairness to reconciliation traffic |
| §23 Performance acceptance | Add committed-READY-to-visible P95 ≤10 seconds |
| §25 Infrastructure ownership | Include dispatcher health and reconciliation observability |
| §26 Recovery | Cover delayed inbox publication and polling recovery |
| §29 Acceptance traceability | Append AC-66 through AC-80 |
| §30 Implementation sequence | Apply sequential single-SWE delivery |
| §31 Estimates | Apply incremental effort only |
| §32 TD-06 | Replace existing decision |
| §33 Risks | Add polling amplification and missed-delivery risks |

All other ADR sections remain unchanged.

---

## 14. Implementation impact

### Runtime

Additive responsibilities:

- Requester-scoped activity reconciliation endpoint.
- Authorized consolidated job and delivery-state query.
- Cursor-based reconciliation.
- Bounded delivery dispatch scheduling.
- Existing inbox deduplication verification.
- Delivery latency instrumentation.

Reuse existing durable notification intent, notification repository and recipient authorization.

### Web

Additive responsibilities:

- Temporary active-export reconciliation.
- Shared activity state independent of individual pages.
- Focus and reconnect reconciliation.
- Multi-tab coordination.
- Notification cache integration.
- Duplicate presentation prevention.
- Polling termination and bounded backoff.

Preserve existing global notification intervals.

### Infrastructure

- No new message broker required.
- No Redis requirement introduced.
- Monitor dispatcher delay and reconciliation API latency.
- Include reconciliation traffic in existing capacity acceptance.
- Preserve independent API and worker deployment.

No additional database schema is mandated solely by TD-06. Existing proposed delivery-state persistence and indexes must be reviewed for query suitability.

---

## 15. Sequential single-SWE delivery and estimate delta

Preserve the established sequential single-SWE delivery model.

| Sequence | Work | Incremental effort |
|---|---|---:|
| 1 | Runtime reconciliation contract and bounded query | 0.75–1 day |
| 2 | Dispatcher delivery deadline and recovery integration | 0.5–1 day |
| 3 | Web polling, lifecycle and multi-tab coordination | 1–1.5 days |
| 4 | Focused integration tests and instrumentation | 0.75–1.5 days |
| | **Single-SWE incremental effort** | **3–5 person-days** |
| 5 | Independent QA freshness and combined-load acceptance | 1–2 person-days |
| | **Total incremental effort** | **4–7 person-days** |

The estimate includes incremental work beyond the existing ADR notification responsibilities.

No parallel engineering capacity is assumed.

Independent QA remains separately owned. Existing delivery estimates should receive this delta once, avoiding duplicate allocation for previously included notification work.

---

## 16. Final amendment disposition

| Decision | Outcome |
|---|---|
| TD-06 technical resolution | Bounded active-export reconciliation |
| Healthy polling interval | 3 seconds |
| Original ready notification target | P95 ≤10 seconds |
| Durable notification intent | Preserved |
| Existing persistent inbox | Preserved |
| Independent worker deployment | Preserved |
| Global notification polling | Unchanged |
| New distributed broker | Not required for initial adoption |
| Original performance thresholds | Preserved |
| Delivery model | Sequential single-SWE |
| Estimate delta | 4–7 person-days including QA |
| Implementation | Not authorized |

### Verification status

Repository source verification was performed read-only. No performance benchmark, browser test, implementation, dependency installation, database operation, infrastructure change, Git write or tracker mutation was performed.

The proposed timing allocation is an engineering acceptance contract. Actual P95 compliance remains subject to independent measurement.
