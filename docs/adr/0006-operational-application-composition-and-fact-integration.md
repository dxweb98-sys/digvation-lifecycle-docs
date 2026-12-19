# ADR 0006: Operational Application Composition and Fact-Based Domain Integration

- **Status:** Accepted in principle by the product owner (2026-12-09). Not implementation authority: each step in [Implementation sequence](#implementation-sequence) needs its own approved work unit. Items under [Not decided](#not-decided) are open.
- **Refines:** [ADR 0001](0001-commercial-offerings-and-operational-applications.md) (operational applications, deployment target, transition) and [ECOSYSTEM_ARCHITECTURE.md](../../standards/ECOSYSTEM_ARCHITECTURE.md) §5, §6, §11.
- **Scope:** how operational applications are composed in Business Web, where domain modules appear, how domains exchange facts, and the first application of these rules to Inventory ([scopes/INVENTORY.md](../../scopes/INVENTORY.md)).
- **Evidence:** Business Web `main` (2026-12-08): shared packages `@digvation/business-api`, `-auth`, `-runtime`, `-money`, `-system-states`, `-payment-correction-ui` used by `apps/backoffice` and `apps/operational`; one Dockerfile target per application; `features/sell/pos-operational-navigation.ts` already contributes a navigation section to the Operational shell. Business Runtime `dev` `9dab0f6` (2026-12-04): no domain event or outbox mechanism for Sales; background patterns exist (`unfinished-sale-auto-void.job.ts` with `TenantJobLock`; `OutboundDelivery` processor with `FOR UPDATE SKIP LOCKED`).

## Context

The product owner wants each product family (POS, Inventory, later HRIS and others) to be usable on its own or together, fully integrated, without rebuilding shared parts and without migrations when a client adds a product. The current POS Salon shell is fixed inside `apps/operational`. Inventory is the next product: its first version runs inside POS Salon for Nova Beauty Salon and must later move to its own Inventory application without rework. Clients that hold several products may not want to switch between applications.

## Decision

### D1. What justifies an operational application

A new operational application is justified by a **different user, device, or way of working** (for example warehouse staff, employees on their own phones, a kitchen display), not by a new product name. A product offering may contribute Backoffice modules, its own application, modules inside other applications, or any combination. Features belong to a domain and its capabilities; an application is only where they are shown.

POS variants (standard, Salon, later F&B) are **presets of one POS application**: application identity, labels, defaults, menu order, and home page. Presets never grant features; entitlement does. A separate POS application is justified only by a genuinely different workflow (ADR 0001 rule).

### D2. Build-time composition, no runtime micro-frontends

Operational applications are separate apps in the Business Web monorepo, each with its own build and image (ADR 0001 deployment target). They share code through workspace packages compiled into each build. Runtime composition (Module Federation or similar) is not used: Digvation has one team, one Runtime contract, one session model, and one Design System, so runtime composition would add version skew and shared-dependency conflicts without a matching benefit. Revisit only if separate teams must release parts of one screen independently.

### D3. Domain module packages

- Each domain's operational UI lives in a domain-owned package (for example `inventory-ops`), split into a **headless core** (API client, state, client-side rules, validation) and a **web UI layer**, so a future native mobile application can reuse the core.
- A module contributes routes under its own namespace (for example `/inventory/...`), navigation entries, and its entitlement and permission requirements. Host applications register modules; they do not contain domain code.
- An `app-frame` package (shell, navigation, profile, location selection, module contract) is extracted from `apps/operational` as a **behavior-neutral** refactor when the second operational application is built. Until then, `apps/operational` receives a small additive module-mount point so external packages can contribute routes and navigation. Copying the shell into a new application is not allowed.

### D4. Module placement is a tenant setting

Where a domain's modules appear is a tenant setting, not code:

- **Compact:** all permitted modules of the domain appear inside an existing application (for Inventory: inside POS).
- **Separate:** the domain's own application shows the full modules; other applications keep only quick views (for Inventory: stock lookup and stock warning in POS).

Entitlement decides which modules exist, placement decides where they appear, and permissions decide who sees them. Placement never grants a feature. The client chooses at onboarding (default compact) and can switch later without migration.

**Amendment, 2026-12-20 (product owner):** for the first Inventory version, no operational Inventory menu appears in POS. Stock work is managed only in Backoffice Persediaan, and POS carries only the integrations in [scopes/INVENTORY.md](../../scopes/INVENTORY.md#operational-contribution): stock label, out-of-stock warning, optional actual material usage, and the reversal question. The compact option is therefore not offered until the Inventory application exists; this decision on placement does not change D3 or D5.

### D5. Domain APIs never authorize on the host application

Runtime domain APIs authorize on the domain grant, capability grants, permissions, tenant, and location. They do not depend on which application sent the request, so a module can move between host applications without backend changes. ADR 0001 application grants remain required for application access and for behavior that is genuinely exclusive to one application.

### D6. One fact, one owner; insights are composed

- Each domain records the facts it owns. Business insights such as cost of goods sold (HPP), gross margin, and employee performance are composed by Dashboard/Reporting from owner projections ([scopes/DASHBOARD_REPORTING.md](../../scopes/DASHBOARD_REPORTING.md)).
- Selling several domains together (for example POS with Inventory for a café) is **commercial bundling**, not merging code. Domains integrate only through explicit contracts (ECOSYSTEM §11).
- A producing domain records complete facts even before a consuming product exists, because facts cannot be recreated later while reports can.

### D7. Consumer projection over a read contract

When a new consuming domain must react to another domain's facts and the producer's write path must stay unchanged, the default mechanism is a **consumer projection over a producer read contract**:

- the producer exposes a read contract of its committed facts ordered by a stable position (for example finalization time and id);
- the consumer keeps a cursor per tenant, reads with a safety lag and a small overlap because concurrent commits can land out of order, and applies each fact idempotently by a source reference that is unique per fact type and tenant;
- the consumer never blocks or refuses the producer's operation and can replay from any earlier position;
- the producer may later publish the same fact contract through an outbox when several consumers need push delivery; consumers keep the same fact contract.

First instance: POS to Inventory ([scopes/INVENTORY.md](../../scopes/INVENTORY.md#pos-integration-contract)).

## Consequences

- Business Web gains domain module packages and, for Inventory, a module-mount point in `apps/operational`; the `app-frame` extraction follows with the Inventory application.
- Runtime domain APIs are written host-agnostic from the start.
- Each domain that offers operational modules defines its placement options; Inventory is the first.
- POS exposes a read contract of finalized Sale facts; Inventory projects from it. No change to the POS write path beyond decisions recorded in the Inventory scope.
- ADR 0001 transition remains: the grandfathered `apps/operational` build is the POS application; renaming it is a separate work unit with its own migration plan.

## Not decided

Recorded for later discussion; none is authorized by this ADR:

1. Sale contributor model: unify service performers and product salesperson into contributors with a POS-owned role (no global role list in Workforce).
2. Product recipes and modifiers (Catalog) for food and beverage.
3. Table service, open bill, and kitchen display.
4. Capability map per business type (salon, café or restaurant, retail, laundry, workshop, distributor) as the basis for offerings and presets.
5. Employee self-service application for HRIS (first mobile candidate).
6. Sign-in and switching across applications (shared session and application switcher, or per-application sign-in); related to ADR 0001 G4.
7. POS standard as its own offering.
8. Outbound stock flows without POS: an Inventory goods-issue document, and business-to-business selling (sales order, delivery order, invoice, receivables) owned by a selling domain that feeds Inventory through facts like POS.

## Implementation sequence

Each step is a separately approved work unit.

1. Inventory first version per [scopes/INVENTORY.md](../../scopes/INVENTORY.md#first-version-approved-2026-12-09), including the POS read contract and the `apps/operational` module-mount point.
2. `app-frame` extraction (behavior-neutral) and the Inventory application.
3. Other domains adopt the module and placement rules when they add operational modules.
