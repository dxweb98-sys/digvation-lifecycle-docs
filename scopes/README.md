# Digvation Scope Contracts

This folder is the readable, extensible catalog of durable Digvation business scope.

It exists to answer two different questions without mixing them:

1. **Domain envelope** — what a domain/foundation/capability conceptually owns and may support.
2. **Current delivery scope** — what is actually approved to exist or be implemented now.

A scope contract is NOT a roadmap authorization. Agents must never implement `Deferred`, `Planned`, or merely conceptual items unless the current user task explicitly activates them.

## Scope kinds

Use one of these labels in `Kind`:

- `BUSINESS_DOMAIN` — authoritative operational domain such as POS, Inventory, Workshop.
- `SHARED_BUSINESS_FOUNDATION` — reusable business identity/foundation such as Workforce or Customer.
- `SHARED_BUSINESS_CAPABILITY` — reusable rules/behavior consumed by multiple domains, such as Tax/Fiscal or Operational Access.
- `EXPERIENCE_PROJECTION` — shared Backoffice/Operational composition such as Dashboard/Reporting. It does not become source-of-truth for contributing domains.

## Status vocabulary

- `ACTIVE` — scope exists and is currently part of the Digvation platform; this is not a certification of every conceptual feature.
- `PARTIAL` — an accepted implementation subset exists, while the wider contract still contains undelivered/deferred capabilities. Use the scope's verified delivery section to identify the supported subset.
- `NEXT` — next intended scope, but implementation still requires an explicit task.
- `PLANNED` — boundary is reserved/understood, but detailed feature scope is not yet locked.
- `DRAFT` — still being discussed; do not use as implementation authority.

### Delivery and availability evidence

Keep these facts separate:

| Fact | Evidence / meaning |
| --- | --- |
| Durable scope status | Domain/foundation/capability maturity and ownership; never roadmap authorization. |
| Implemented capability | Named behavior verified in source at an exact repository/branch/SHA. |
| Accepted integration | Accepted/merged source in `dev` or `dev-workshop`; this alone does not prove a release. |
| Release / deployment | Accepted version/artifact plus release/Installation evidence. If unavailable, record `NOT_VERIFIED`, rather than guessing deployed or unreleased. |
| Client enabled/disabled state | The Installation's effective entitlements and current runtime/session projection, independent from scope status. |
| Future / deferred | Domain envelope only; requires a separately authorized work unit. |

The verified delivery sections below were reconciled on 2026-10-16 (Asia/Jakarta). They distinguish accepted source from release/deployment and do not certify live client configuration. `PARTIAL` does not mean the listed implemented capabilities are unusable; it prevents claiming the whole wider envelope is complete.

## Entitlement and commercial availability

Every durable scope must declare how availability is controlled. Do not infer availability from source-code presence, business type, deployment mode, or branding.

Entitlement classes describe Runtime domain and capability grants. Commercial offerings (for example POS Salon) and operational application grants are separate layers defined in [ADR 0001](../docs/adr/0001-commercial-offerings-and-operational-applications.md); an offering is never a scope or a Runtime product key.

Use these `Entitlement Class` values:

- `PLATFORM_FOUNDATION` — required/shared platform foundation. It is not automatically a separately sold product, although visibility and actions still require context/permission.
- `PRODUCT` — separately entitled business domain/product such as POS, Inventory, or Workshop.
- `CAPABILITY` — optional reusable capability enabled only when the client's effective entitlement set grants it.
- `EXPERIENCE` — Backoffice/Operational projection/composition; availability comes from the entitled capabilities it composes rather than a separate business-data authority.

Use `Commercial Packaging` only as a packaging hint, not authorization:

- `BASE` — platform/base capability;
- `PRODUCT` — top-level product/domain offering;
- `ADD_ON_CAPABLE` — may be sold separately or bundled by a SaaS plan/contract;
- `BUNDLED_OR_OPTIONAL` — may be bundled by a product/plan or enabled explicitly;
- `N/A` — not a standalone commercial item.

The runtime/frontend must consume the **effective entitlement set** from the supported trusted source. CORE remains the central control-plane authority; current Dedicated-first Installations may use explicit deployment manifests or flat local configuration without synchronous CORE dependency. [ECOSYSTEM_ARCHITECTURE.md](../standards/ECOSYSTEM_ARCHITECTURE.md) owns those modes and compatibility rules. A SaaS package may bundle products/capabilities, but business runtimes must not infer package contents from a plan name.

Example:

```text
SaaS Plan: Retail Pro
  -> Product: POS
  -> Product: Inventory
  -> Capability: Promotions
  -> Capability: Loyalty Points

Effective Entitlement Set
  POS = enabled
  INVENTORY = enabled
  PROMOTIONS = enabled
  LOYALTY_POINTS = enabled
```

A different client may have POS without Inventory, Promotions, or Loyalty Points. Dedicated/white-label deployment follows the same entitlement rules.

## Required structure

Each scope file should stay short and use this structure where applicable:

```text
# <Scope Name>

Kind:
Status:
Entitlement Class:
Commercial Packaging:
Purpose:

Owns / Authority
Consumes / Depends On
Does Not Own

Backoffice Contribution
Operational Contribution
Dashboard Projection
Report Projection

Current Scope
Deferred / Future
Integration Rules
```

Sections that genuinely do not apply may say `None` rather than inventing behavior.

## Adding a new Digvation domain or major module

When the user defines a new durable domain/module such as Workshop:

1. update or create exactly one scope contract;
2. define authority and non-authority first;
3. define shared dependencies instead of duplicating them;
4. state what it contributes to Backoffice and/or Operational;
5. state dashboard/report projections if relevant;
6. separate `Current Scope` from `Deferred / Future`;
7. update `ECOSYSTEM_ARCHITECTURE.md` only when the ecosystem-level boundary itself changes.

Do not duplicate the same durable rule into multiple scope files.

## Agent reading rule

For ordinary implementation, read only:

- the applicable `AGENTS.md` hierarchy;
- this README when scope classification is unclear;
- the one or two scope contracts materially involved in the task;
- additional lifecycle standards only when their conditional trigger applies.

Then use Codebase Memory MCP to map the scope contract to current repository reality and verify important findings against source.

For frontend/UI work, discover, read, and apply both `frontend-design` and `ui-ux-pro-max` when available, as required by root `AGENTS.md`, and preserve the existing Digvation Design System as the implementation authority.

## Current scope catalog

| Scope contract | Status | Current boundary |
| --- | --- | --- |
| [POS.md](POS.md) | `ACTIVE` | Business domain. |
| [ORGANIZATION_LOCATION.md](ORGANIZATION_LOCATION.md) | `ACTIVE` | Shared organization/location foundation. |
| [CATALOG.md](CATALOG.md) | `ACTIVE` | Shared catalog foundation, including the verified Service composition subset. |
| [WORKFORCE.md](WORKFORCE.md) | `ACTIVE` | Shared workforce foundation. |
| [IDENTITY_ACCESS.md](IDENTITY_ACCESS.md) | `ACTIVE` | Shared account/identity/RBAC foundation. |
| [OPERATIONAL_ACCESS.md](OPERATIONAL_ACCESS.md) | `ACTIVE` | Shared location-access authority. |
| [AUDIT_ACTIVITY.md](AUDIT_ACTIVITY.md) | `ACTIVE` | Shared audit/activity foundation. |
| [DASHBOARD_REPORTING.md](DASHBOARD_REPORTING.md) | `ACTIVE` | Shared projection/composition contract. |
| [FINANCE_OPERATIONS.md](FINANCE_OPERATIONS.md) | `ACTIVE` | Shared financial-operations capability. |
| [CUSTOMER_MEMBERSHIP.md](CUSTOMER_MEMBERSHIP.md) | `PARTIAL` | Customer directory, Membership and Loyalty subset accepted in `dev`; wider suite remains bounded. |
| [PROMOTION_COMMERCIAL.md](PROMOTION_COMMERCIAL.md) | `PARTIAL` | Monetary discounts and member eligibility accepted in `dev`; campaign points modifiers remain deferred. |
| [TAX_FISCAL.md](TAX_FISCAL.md) | `PARTIAL` | Business-level tax configuration and transaction/report facts accepted in `dev`; wider fiscal engine remains future. |
| [INVENTORY.md](INVENTORY.md) | `NEXT` | Business domain; sold as a basic add-on to POS offerings or as a standalone product. Scope approved 2026-12-03. No Runtime implementation yet. |
| [WORKSHOP.md](WORKSHOP.md) | `PARTIAL` | Work Order execution/billing-validation subset accepted in `dev-workshop`; wider integrations remain future. |
| [SCHEDULING.md](SCHEDULING.md) | `NEXT` | Business domain; Service Appointment scope defined. No Runtime implementation verified on `main`, `dev`, or `dev-workshop` (2026-10-27). |
| [PROJECTS.md](PROJECTS.md) | `PLANNED` | Customer projects from brief to handover, including tasks, vendor commitments and material and payment plans. Standalone product proposed for Backoffice. |
| [INTELLIGENCE.md](INTELLIGENCE.md) | `PLANNED` | Digvation Intelligence has two planned add-ons per brand. Business Assistant compares POS reports. [AI Smart Import](INTELLIGENCE.md#ai-smart-import) prepares product lists for Catalog review with optional Inventory settings. |

This table is descriptive. Actual repository/source reality must still be verified before implementation. Since the 2026-10-16 reconciliation, Runtime/Web `dev` content was released as `v1.6.1` on `main` (2026-10-23); release and deployment evidence is tracked in [docs/CURRENT_PLATFORM.md](../docs/CURRENT_PLATFORM.md), not in this catalog.

## Current entitlement/packaging examples

```text
POS                    PRODUCT              PRODUCT
INVENTORY              PRODUCT              PRODUCT
WORKSHOP               PRODUCT              PRODUCT
SCHEDULING             PRODUCT              PRODUCT
PROMOTIONS             CAPABILITY           ADD_ON_CAPABLE
LOYALTY_POINTS          CAPABILITY           ADD_ON_CAPABLE
TAX_FISCAL              CAPABILITY           BUNDLED_OR_OPTIONAL
MEMBERSHIP              CAPABILITY           BUNDLED_OR_OPTIONAL
FINANCE_OPERATIONS      CAPABILITY           ADD_ON_CAPABLE

Organization/Location  PLATFORM_FOUNDATION  BASE
Identity/RBAC           PLATFORM_FOUNDATION  BASE
Operational Access      PLATFORM_FOUNDATION  BASE
Audit/Activity          PLATFORM_FOUNDATION  BASE
Catalog foundation      PLATFORM_FOUNDATION  BASE
Workforce foundation    PLATFORM_FOUNDATION  BASE
Customer foundation     PLATFORM_FOUNDATION  BASE
Dashboard/Reporting     EXPERIENCE           N/A
```

There is no separate customer-management capability ([ADR 0001](../docs/adr/0001-commercial-offerings-and-operational-applications.md) G7): standard customers come with the offering through the Customer foundation, and member/loyalty customer management comes with `MEMBERSHIP` / `LOYALTY_POINTS`. CORE's `CUSTOMER_MANAGEMENT` code grants nothing on its own.

This matrix describes entitlement shape, not final pricing. `ADD_ON_CAPABLE` means the capability can be sold separately or bundled. A future commercial decision may change packaging without changing domain ownership.
