# ADR 0002: CORE Offering Model and Runtime Projection Contract

- **Status:** **Amended (2026-11-23)** — partly superseded by CORE functional specification v1.24, partly descoped pending re-approval. See [Amendment](#amendment-2026-11-23); the tables below keep their meaning only where that section says so. Originally Accepted (2026-11-01).
- **Refines:** [ADR 0001](0001-commercial-offerings-and-operational-applications.md) implementation step 4; resolves its gates G1 and G2.
- **Scope:** Ecosystem architecture and the CORE → Runtime integration contract. Not implementation authority: each [work unit](#implementation-work-units) needs its own approval.
- **Evidence:** CORE `digvation-core-dev` `49c591e5` and Runtime `dev` `25f49078`, verified 2026-11-10 era state on 2026-11-01, and re-read against CORE `refactor/core-clean` `a1d13f0` on 2026-11-23.

## Amendment (2026-11-23)

The product owner decided the CORE domain model and the CORE scope on 2026-11-23 (specification v1.24, decisions D11 to D19 and section 8). Three things follow for this ADR. Nothing here rewrites the vocabulary layers of ADR 0001; those still hold.

### Superseded — replaced by a newer decision

| This ADR | Was | Now | Authority |
| --- | --- | --- | --- |
| G1, D3, and the "Client-scoped shared add-ons" section | Add-ons shared per client, billed once per client, held as `ClientAddOn(clientId, addOnOfferingId)`, with four shared packages | **An add-on is held per brand, through that brand's service.** Brand A may hold one that brand B does not, also inside one client and one group; there is no client-wide add-on and no cross-brand holding. The four package groupings are catalog content, not a model rule, and are not adopted as client-scoped | spec D13, §8 of `CORE_DOMAIN_MODEL.md` (DM-5/DM-10) |
| The `Subscription`/`ClientProduct` naming throughout | Contract and holding names of the old branch | **`Contract`, `contract term`, `contract add-on` and `client service`** are the CORE names; a contract belongs to one client service, and a contract add-on is priced per held add-on | spec 3.4, 3.5 |
| D5 ("an offering keeps following the operator-set `ClientProduct` status") | Status set by an operator on the holding | **The service status follows its contract** (PENDING/TRIAL/ACTIVE/SUSPENDED/EXPIRED/CANCELLED drive it), with manual transitions needing a reason | spec 3.5 rules |
| "A client may serve a domain from at most one Installation per environment" | Domain-level single-installation rule | The current rule is narrower and stated per service: **a service is hosted by at most one non-decommissioned installation per environment.** The domain-level form returns only with the projection work below | spec 3.7 |

### Descoped — not rejected, but not authority until re-approved

The Runtime half of this ADR is the projection and delivery machinery that CORE no longer holds as a contract (spec v1.24 section 8.1 and 8.2). It stays recorded here as the direction, and **none of it may be implemented before that work is re-approved**:

- the offering model tables `ProductDomainGrant` and `ProductApplicationGrant`, the code vocabularies mirrored with Runtime, and the mapping-change guard (work unit 1);
- the Resolution formula and everything about effective-set computation;
- the installation-centered `RuntimeBinding`/`InstallationProductBinding`/`InstallationGrandfatheredGrant` model and its expand/contract migration (work units 4, 6, 7);
- the Projection contract v1/v2 table, the sequence with Runtime, and work unit 5.

Two consequences worth naming. First, under the 2026-11-23 direction an **imported manifest is the authority** for what runs and a CORE-built one is only a comparison, so this ADR's assumption that CORE computes and emits the effective set to Runtime is no longer the planned shape (spec D18). Second, `Application` is not a CORE catalog entity in v1.24 (3.2 descopes it with the mapping); the application *layer* of ADR 0001 remains real ecosystem vocabulary, it simply has no CORE table yet.

### Still valid

- **ADR 0001's four layers** — commercial offering, domain grant, application grant, capability — and the rule that an offering code is never used as a Runtime product code. CORE still resolves entitlement from products, selected features and held add-ons of services (spec 3.2, 3.4).
- **D2**: catalog statuses move through the catalog lifecycle, never by seed.
- **D4**: `BUSINESS_ANALYTICS` is not included in POS Salon; that is catalog content and stands.
- The **capability-inclusion distinction** (`INCLUDED` always on and not sellable, `COMPATIBLE` may be granted) — kept in spec 3.2, and it is what makes "self vs add-on" a per-product catalog decision (D13).
- **Quantity limits stay reserved.** v1.24 does not model outlets, users or storage limits; the placeholder in "Quantity limits (reserved)" remains the right place for that decision.
- The **compatibility guard idea** in general: a grant only means something against a product that supports it. Where it was enforced through the projection, enforcement now waits for that work.

### Work-unit status after this amendment

Units 1, 2, 3, 4, 5, 6 and 7 are all **not approved** as written: unit 3 is superseded, units 1, 2, 4, 5, 6, 7 are descoped. CORE's approved build order is specification v1.24 section 5. If the projection work returns, it returns as its own ADR revision against the direction above, not as these units resumed unchanged.

## Context

Today CORE emits `Product.code` directly as the Runtime product code. `ProductCapability` expresses compatibility only, with no inclusion. Add-ons belong to one Product, and `RuntimeBinding` references one `ClientProduct`. The projection resolves client-wide and does not consider which offerings the bound runtime serves. Runtime rejects unknown codes, requires `coreClientProductId`, and ignores extra payload fields.

## Decisions (product owner, 2026-11-01)

| ID | Decision |
| --- | --- |
| G1 | **A.** Client-scoped shared add-on subscriptions, billed once per client. A synthetic platform product (B) is rejected. |
| G2 | **Approved.** The Runtime binding moves from `ClientProduct` to the Installation through an expand/contract migration. |
| D1 | Application codes: legacy Operational = `OPERATIONAL_APP`; POS Salon = `POS_SALON_APP`. `BACKOFFICE` is emitted in the application set whenever any offering is active. |
| D2 | The nine `DRAFT` capabilities used by the live installation are activated through the catalog lifecycle when CORE is prepared for release, never by seed. |
| D3 | Shared add-ons are four packages: Customer Engagement (`MEMBERSHIP`, `LOYALTY_POINTS`, `PROMOTIONS`), Attendance (`WORKFORCE_ATTENDANCE`), Multi-Location (`MULTI_BRANCH`), Finance Operations (`FINANCE_OPERATIONS`). |
| D4 | `BUSINESS_ANALYTICS` is not included in POS Salon; basic reporting does not require it. |
| D5 | An offering keeps following the operator-set `ClientProduct` status. Subscription-driven deactivation is later work. |

### POS Salon packaging

| Offering | Domain | Application | Included capabilities | Compatible shared add-ons |
| --- | --- | --- | --- | --- |
| `POS_SALON` | `POS` | `POS_SALON_APP` | `POS_PRODUCT_SALES`, `POS_SERVICE_SALES`, `POS_PRODUCT_COMMISSION`, `CATALOG_SERVICE_COMPOSITION`, `EMPLOYEE_WORKFORCE`, `TAX_FISCAL` | Customer Engagement, Attendance, Multi-Location, Finance Operations |

Dedicated white-label offerings may include `MULTI_BRANCH` with a branch limit. Quantity limits are a later, separate decision (see [Quantity limits](#quantity-limits-reserved)).

## Offering model

An offering is a CORE `Product` (priced, held through `ClientProduct`, subscribed through `Subscription`). Its Runtime meaning comes only from explicit mappings, never from `Product.code`.

| Concept | Model | Rule |
| --- | --- | --- |
| Domain grant | `ProductDomainGrant` (new) | Codes from the Runtime domain vocabulary (`POS`, `INVENTORY`, `WORKSHOP`) |
| Application grant | `ProductApplicationGrant` (new) | Codes from the application vocabulary (`OPERATIONAL_APP`, `POS_SALON_APP`, …) |
| Included capability | `ProductCapability.inclusion = INCLUDED` (extension) | An included capability is compatible by construction |
| Compatible capability | `ProductCapability.inclusion = COMPATIBLE` (current meaning) | Allows a grant; grants nothing by itself |

- Domain and application vocabularies are owned in code and mirrored with Runtime, like the capability vocabulary. Writes reject unknown codes, and a contract test proves that CORE output is a subset of the Runtime vocabulary.
- Existing products are backfilled as follows. `POS` → domain `POS`, application `OPERATIONAL_APP`, nothing included, so current projections are unchanged. `WORKSHOP` → `WORKSHOP` and `INVENTORY` → `INVENTORY`.
- Changing an inclusion or mapping on an `ACTIVE` product that effective clients hold changes their effective set. Like the existing compatibility guard, such a change is rejected (409) unless an explicit operator decision allows it. Seed creates missing rows only and never changes an existing status, inclusion, or mapping.
- `POS_SALON` is seeded as `DRAFT`.

```prisma
enum CapabilityInclusion { COMPATIBLE INCLUDED }
model ProductCapability { /* existing */ inclusion CapabilityInclusion @default(COMPATIBLE) }

model ProductDomainGrant {
  productId  String @db.Uuid
  domainCode String @db.Citext
  @@id([productId, domainCode]) @@map("product_domain_grants")
}
model ProductApplicationGrant {
  productId       String @db.Uuid
  applicationCode String @db.Citext
  @@id([productId, applicationCode]) @@map("product_application_grants")
}
```

## Client-scoped shared add-ons

| Concept | Model | Rule |
| --- | --- | --- |
| Catalog | `AddOnOffering.scope` = `PRODUCT` \| `CLIENT` | `productId` is required for `PRODUCT` and absent for `CLIENT`. Codes are unique per product (`PRODUCT`) or globally (`CLIENT`). Feature grants are allowed for `PRODUCT` only. |
| Holding | `ClientAddOn` (new) | One per client and add-on, with a lifecycle that mirrors `ClientProduct` |
| Commercial term | `Subscription` | Owned by exactly one of `ClientProduct` or `ClientAddOn`, and reuses `SubscriptionTerm`, renewal, lifecycle, and audit |
| Compatibility | `ProductCapability` (reused) | No separate add-on compatibility table |

- **Lifetime rule:** a shared add-on capability is effective only while the holding is effective, its subscription is effective, a term covers now, the capability is `ACTIVE`, and at least one effective offering in the same projection scope is compatible with it.
- Activation is rejected (409) unless every capability of the add-on is compatible with at least one effective offering of the client.
- A shared add-on has its own term starting at purchase, so it needs no co-term proration. `CO_TERM_PRORATED` remains for `PRODUCT` add-ons.
- Existing `PRODUCT` add-ons stay valid. New `PRODUCT`-scope grants of a capability sold as a shared add-on are rejected, to prevent double billing.
- The compatibility guard also counts effective `ClientAddOn` dependents.

```prisma
enum AddOnScope { PRODUCT CLIENT }
model AddOnOffering { productId String? @db.Uuid  scope AddOnScope @default(PRODUCT) }   // CHECK + partial uniques in SQL
model ClientAddOn {
  id              String @id @db.Uuid
  clientId        String @db.Uuid
  addOnOfferingId String @db.Uuid
  status          ClientAddOnStatus @default(PROVISIONING)
  @@unique([clientId, addOnOfferingId]) @@map("client_add_ons")
}
model Subscription { clientProductId String? @unique  clientAddOnId String? @unique }   // CHECK num_nonnulls(...) = 1
```

## Installation-centered binding

- `RuntimeBinding.installationId` replaces `clientProductId`. There is at most one `ACTIVE` binding per Installation.
- `InstallationProductBinding` carries `clientId`, with composite foreign keys to the Installation and the `ClientProduct`. The database therefore rejects binding another client's offering.
- A client may serve a domain from at most one Installation per environment, which keeps a single POS ledger. Service validation enforces this.
- Decommissioning an Installation revokes its bindings in the same transaction.
- Projection scope = the client's effective set limited to offerings bound to that Installation, plus that Installation's grandfathered grants.

**Migration (expand/contract):**

1. **Expand:** add nullable `installation_id`. Backfill a row only when exactly one Installation binds its `client_product_id`. If any row has zero or several candidates, the migration fails and lists those rows; it never guesses.
2. **Contract**, after the Runtime consumer is released: make `installation_id` `NOT NULL` and drop `client_product_id`.

```prisma
model RuntimeBinding { clientProductId String? @db.Uuid  installationId String? @db.Uuid }   // UQ(installation_id) WHERE status = 'ACTIVE'
model InstallationProductBinding { clientId String @db.Uuid }                               // composite FKs (…, client_id)
model InstallationGrandfatheredGrant {
  installationId String @db.Uuid
  kind           GrandfatheredGrantKind   // DOMAIN | APPLICATION | CAPABILITY
  code           String @db.Citext
  status         RuntimeBindingStatus     // ACTIVE | REVOKED
  sourceEvidence String                   // e.g. manifest sha256
  @@unique([installationId, kind, code])
}
```

## Resolution

```text
O = offerings of the client with ClientProduct TRIAL/ACTIVE and Product ACTIVE, bound to the Installation   (D5)
G = ACTIVE grandfathered grants of the Installation
live(c)       = Capability c is ACTIVE
compatible(c) = ∃ o ∈ O : ProductCapability(o, c)

domains      = ∪ ProductDomainGrant(O)      ∪ G.DOMAIN
applications = ∪ ProductApplicationGrant(O) ∪ G.APPLICATION ∪ { BACKOFFICE if O ≠ ∅ }   (D1)
capabilities = { c INCLUDED by o ∈ O              | live(c) }
             ∪ { c of effective ClientCapability   | live(c) ∧ compatible(c) }
             ∪ { c of live PRODUCT add-on on o ∈ O | live(c) ∧ ProductCapability(o, c) }
             ∪ { c of effective CLIENT add-on      | live(c) ∧ compatible(c) ∧ term covers now }
             ∪ { c ∈ G.CAPABILITY                  | live(c) }
```

- An inactive client resolves to the empty set.
- Grandfathered grants bypass compatibility but **still follow catalog status**, so a `DRAFT` capability never becomes effective. Grandfather snapshots record `BACKOFFICE` and `OPERATIONAL_APP` as application grants, so a technical migration never removes Backoffice.
- Every emitted code is validated against the Runtime vocabulary. A failure rejects the projection (an error response, logged); codes are never silently dropped.
- **Live baseline:** grandfathered `POS` plus the twelve live capabilities, or `POS_SALON` plus the four shared add-ons, each reproduce the live set as a superset once D2 has activated the nine `DRAFT` capabilities. Until then, no-loss verification blocks cutover.

## Projection contract

| Field | v1 (current) | v2 (expand) | After contract |
| --- | --- | --- | --- |
| `contractVersion` | absent | `2` | `2` |
| `runtimeBindingId`, `runtimeId`, `resolvedAt` | present | present | present |
| `coreClientProductId` | required | only while the binding still has one | removed |
| `coreInstallationId` | — | present | required |
| `effectiveEntitlements.products` | `Product.code` of effective ClientProducts | domain codes from `ProductDomainGrant` | same |
| `effectiveEntitlements.capabilities` | v1 resolution | [Resolution](#resolution) | same |
| `effectiveEntitlements.applications` | — | present; ignored by current Runtime | consumed after ADR 0001 step 6 |

- Offering codes never appear in `products`. Application codes never appear in `products` or `capabilities`, because Runtime would reject the whole projection.
- **Sequence:**
  1. CORE emits v2 alongside the v1 fields.
  2. Runtime accepts v2 and validates `coreInstallationId` against a new tenant anchor column (Runtime migration). It stores `applications` without enforcing them.
  3. CORE removes `coreClientProductId`.
- Once Runtime enforces applications, an unknown application code rejects the projection.

## Quantity limits (reserved)

This is not part of the contract yet. A later decision may attach limits to a grant source (included capability, client add-on, or client capability). For example, `EntitlementLimit(sourceKind, sourceId, capabilityId, limitKey, maxValue)` would surface as an optional `effectiveEntitlements.limits[]`. An absent limit means unlimited, which preserves today's on/off semantics. How limits combine is part of that decision.

## Implementation work units

Each unit is separately approved. Migrations run on a test database first, under their own approval.

1. **CORE offering mapping:** inclusion, domain and application grants, vocabulary validation, `POS_SALON` seeded `DRAFT`, backfill of existing products, mapping change guard.
2. **CORE resolution v2:** domains and included capabilities from the mapping. No behavior change for `POS`.
3. **CORE client-scoped shared add-ons:** scope, `ClientAddOn`, Subscription ownership, lifetime rule.
4. **CORE Installation binding and projection v2 (expand):** `installationId`, client-consistent bindings, one Installation per domain per client and environment.
5. **Runtime consumer:** v2 contract, installation identity, stored applications without enforcement.
6. **Grandfather snapshot tooling:** `InstallationGrandfatheredGrant`, snapshot import, no-loss verification per Installation.
7. **CORE contract phase:** drop `RuntimeBinding.clientProductId` and `coreClientProductId`.
