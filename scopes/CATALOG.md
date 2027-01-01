# Catalog Scope Contract

Kind: `SHARED_BUSINESS_FOUNDATION`
Status: `ACTIVE`
Entitlement Class: `PLATFORM_FOUNDATION` + `CAPABILITY` for optional Service composition
Commercial Packaging: base catalog foundation + explicitly entitled Service composition

## Purpose

Provide one reusable business catalog identity/classification foundation that can be referenced by POS, Promotion/Commercial Rules, Tax/Fiscal, future Inventory, Workshop, and other Digvation domains without making stock, selling, service execution, or tax rules the same domain.

Catalog describes **what a business offers or references**. It does not automatically own inventory quantity, a sale, a work order, or fiscal calculation. Catalog presence also does not grant optional consumers such as Inventory, Promotions, Loyalty Points, or Workshop; those require their own effective entitlements when applicable.

## Owns / Authority

Subject to current repository reality, Catalog may own reusable concepts such as:

- catalog entry identity;
- name/code/SKU/barcode-style business identifiers where the canonical owner is Catalog;
- category/classification hierarchy;
- active/inactive/availability-for-use status that is catalog-level rather than stock-level;
- reusable product/service/part classification metadata;
- domain capability tags/classifications that are genuinely reusable;
- tax/fiscal classification reference required by Tax/Fiscal evaluation;
- presentation metadata that belongs to the catalog entry rather than a transaction.

Do not force every future business offering into one giant global enum. Use extensible classification and domain-specific extensions where appropriate.

## Consumes / Depends On

- tenant/client context;
- Organization/Location only for catalog availability/configuration when explicitly required;
- Tax/Fiscal category/reference contract for classification mapping;
- authorization context.

## Does Not Own

- Inventory stock quantity, reservation, movement, warehouse, or costing;
- POS sale/transaction/cart/checkout;
- POS transaction price snapshot or discount result;
- Workshop work order/job/labor execution;
- Tax/Fiscal rules/rates/calculation;
- Membership benefits/points;
- promotion/campaign rules, eligibility, benefits, or lifecycle;
- procurement/purchasing lifecycle unless explicitly defined elsewhere.

Examples of domain relationships:

```text
Catalog Item / Service
  -> POS selling reference
  -> Inventory stock reference (when Inventory is active)
  -> Workshop part/service reference (when Workshop is active)
  -> Promotion targeting reference
  -> Tax/Fiscal classification reference
```

## Pricing Boundary

### Location pricing policy (PO decision, 2026-12-11)

A tenant with one active business location uses general Catalog base prices. Location-specific price configuration is available only when `MULTI_BRANCH` is granted and the tenant has more than one active business location, determined from authoritative tenant configuration rather than the locations visible to an individual user. Products, Services, Variants and Service composition component pricing follow the same policy. Locations inherit general prices unless an explicit location price applies; existing multi-location precedence remains in effect. Inventory and application placement do not govern Catalog pricing, and historical transaction snapshots remain unchanged.

Existing single-location overrides require an explicit reconciliation policy and approval before persisted data or customer selling prices are changed. This decision does not itself authorize a migration or silent removal of overrides.

The PO-approved reconciliation policy inventories overrides by item, variant, currency and effective period; preserves the current effective selling price and historical snapshots; and presents each conflict for approval before audited changes align the general price and retire the override. Approval of this policy does not authorize execution against a maintained database.

Catalog may hold reusable/base/list-price configuration only if current accepted architecture assigns that responsibility here.

The final transaction price, discounts, promotions, tax outcome, and monetary snapshots remain backend-authoritative in the owning transactional capability.

Do not silently make Catalog a universal pricing/discount engine.

## Service Composition / BOM Availability

Catalog owns the accepted reusable Service composition configuration: Service defaults, Service-Variant overrides, component quantities, and included/follow-current/fixed component pricing. POS owns the captured Sale component/price facts and execution outcome; Inventory stock remains a separate authority.

**BOM line unit (approved 2026-12-09):** a composition line may name the unit of its quantity: any packaging unit of the component item's chain or a standard unit of its measure type, as defined by Inventory ([scopes/INVENTORY.md](INVENTORY.md#bom-line-units)). The unit is optional; an empty unit means the component's base unit, so existing compositions stay valid. Catalog stores the unit with the line; units, conversions, and consumption remain Inventory authority. Composition import is delivered alongside the Inventory spreadsheet import.

The optional capability is `CATALOG_SERVICE_COMPOSITION`. Current Dedicated-first modern manifests declare `capabilities.CATALOG.SERVICE_COMPOSITION` explicitly true/false; explicit flat capabilities must include the key to grant it. The supported configuration modes and legacy defaults are owned by [ECOSYSTEM_ARCHITECTURE.md](../standards/ECOSYSTEM_ARCHITECTURE.md).

In the accepted `dev` baseline, OFF rejects new/replacement BOM configuration while existing compositions remain readable/executable under normal Service/POS permissions and selling capability checks. Services without BOM remain saleable. Do not treat OFF as permission to erase historical components or as disabling all Service sales. Component references do not grant Product selling or Inventory capability.

Evidence: Runtime [composition contract](https://github.com/dxweb98-sys/digvation-business-runtime/blob/1190ec6d9b21628a23af78e299beb576c1f75c27/src/modules/catalog/service-composition.ts), [write gate](https://github.com/dxweb98-sys/digvation-business-runtime/blob/1190ec6d9b21628a23af78e299beb576c1f75c27/src/modules/catalog/catalog.service.ts), and accepted Runtime [PR #113](https://github.com/dxweb98-sys/digvation-business-runtime/pull/113) / Web [PR #148](https://github.com/dxweb98-sys/digvation-business-web/pull/148). This does not establish production rollout or a client's enabled state.

## Promotion Relationship

Catalog exposes stable entries/categories/classifications that Promotion may target; Promotion owns campaign validity, eligibility, benefit, priority/stacking, and location scope.

Do not store a durable promotion engine directly inside Catalog.

Conceptually:

```text
Catalog entry/category/classification
        -> Promotion applicability
```

## Tax/Fiscal Relationship

Catalog exposes stable tax-relevant classifications; Tax/Fiscal owns rules and evaluation.

Conceptually:

```text
Catalog classification
        -> Tax/Fiscal rule evaluation
```

A future classification-based Tax configuration screen may show only classifications relevant to entitled/enabled domains. The current Business tax configuration does not assign tax per Catalog item; see [TAX_FISCAL.md](TAX_FISCAL.md).

Tax/Fiscal must not become the owner of Catalog merely because it configures tax mapping against catalog classifications.

## Backoffice Contribution

Catalog may contribute shared catalog-management surfaces, with domain-aware fields/sections composed from enabled capabilities.

Examples may include:

- Products/Items;
- Services;
- Categories/Classifications;
- tax classification mapping/reference;
- domain-specific extension sections when the owning domain contributes them.

The exact information hierarchy should remain readable and capability-aware, not one giant form containing every future domain field.

Any Catalog UI work must apply both `frontend-design` and `ui-ux-pro-max` when available under root `AGENTS.md`, alongside the existing Digvation Design System.

## Operational Contribution

Operational domains consume catalog lookup/search/selection as needed.

Examples:

- POS searches/selects sellable catalog entries;
- Workshop selects services/parts within its verified Work Order slice;
- Inventory later references catalog items for stock operations.

Catalog does not require a standalone Operational application.

## Dashboard Projection

Catalog normally contributes supporting counts/classifications rather than primary business-performance KPIs.

Examples, only when useful:

- active catalog entries;
- category coverage;
- configuration completeness.

Sales/service/stock performance stays with POS/Workshop/Inventory.

## Report Projection

May register catalog master-data reports such as catalog list/status/category mappings.

It must not duplicate transaction or inventory reports.

## Current Scope

Catalog is now a Digvation shared foundation and the durable owner of reusable catalog identity/classification semantics, subject to verification of existing accepted repository behavior before changes.

Existing POS catalog/product code is migration/reuse source and must not be rewritten merely because the durable ownership is now broader than historical POS naming.

Near-term Customer/Membership or Tax work may consume Catalog only where materially required by the requested feature.

## Deferred / Future

- advanced product variants/options;
- complex pricing engine;
- advanced promotion-specific catalog targeting helpers beyond the accepted Promotion contract;
- advanced recipes/production composition beyond the accepted Service BOM contract;
- vendor/procurement catalog;
- arbitrary domain schemas;
- any capability not explicitly activated.

## Integration Rules

- **[AI Smart Import](INTELLIGENCE.md#ai-smart-import) (PLANNED).** Catalog validates and saves user-confirmed product identities, variants, categories and general selling prices under existing create, edit and pricing rules. Recheck duplicates and changed values before saving. The draft cannot overwrite an item or set a location override automatically. Catalog import works without Inventory. Stock units and packaging conversions belong to Inventory.
- one reusable catalog identity/classification authority where concepts are truly shared;
- domain extensions stay with the owning domain;
- Inventory owns stock, not Catalog;
- Tax/Fiscal owns tax rules, not Catalog;
- Promotion owns promotion/campaign rules, not Catalog;
- POS/Workshop own their transaction/workflow semantics;
- avoid client-name/business-type hard-coded catalog structures;
- preserve accepted existing catalog behavior when re-homing ownership.
