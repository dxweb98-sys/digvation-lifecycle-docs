# Inventory Scope Contract

Kind: `BUSINESS_DOMAIN`
Status: `NEXT` (approved by the product owner on 2026-12-03)
Entitlement Class: `PRODUCT`
Commercial Packaging: `PRODUCT` and `ADD_ON_CAPABLE` (a basic subset can be sold as an add-on to POS offerings)

> Approved 2026-12-03. This contract locks scope only; each implementation work unit still needs its own explicit task. Items listed under [Open decisions](#open-decisions) are not decided.

## Purpose

Inventory is the canonical stock authority of a business: what is held, where, at what cost, and how it moved. It is one business domain, sold in two ways:

- as a **basic add-on** to a POS offering (first client: Nova Beauty Salon, POS Salon), and
- as a **standalone Inventory product**, with or without POS.

Both use the same domain, the same data, and the same code. The add-on is a subset of the product's capabilities, never a separate implementation and never client-specific. Upgrading from the add-on to the product changes entitlements only; no data migration.

## Commercial Availability / Effective Entitlement

Inventory is available only when the effective entitlement set grants the `INVENTORY` domain. Owning POS, Workshop, or another product never grants it implicitly.

| Grant | Proposed code | Kind | Basic add-on | Inventory product |
| --- | --- | --- | --- | --- |
| Stock core (this whole contract except the rows below), including every unit type and tracking method | `INVENTORY` | Domain | Yes | Yes |
| Suppliers and purchase orders | `INVENTORY_PURCHASING` | Capability | No | Yes |
| Transfers between locations | `INVENTORY_TRANSFER` | Capability | No | Yes |
| Dedicated Inventory operational application identity | `INVENTORY_APP` | Application | No | Yes |

Rules:

- **POS integration has no separate grant.** It is active whenever both `POS` and `INVENTORY` are enabled for the tenant.
- **Multiple locations** follow the existing foundation rule: more than one active location requires `MULTI_BRANCH`. Stock is always recorded per location, so a single-location tenant becomes multi-location without data change.
- The basic add-on and the Inventory product are **mutually exclusive** for one tenant. Granting the product supersedes the add-on; data is untouched.
- **Losing the grant never deletes data.** Stock history stays readable in reports; Inventory actions become unavailable.
- **Manifest (Dedicated mode):** new keys are optional and default to off, so every existing manifest stays valid and grants nothing new (the pattern of ADR 0005, G1 rule 1). Proposed keys: `INVENTORY.enabled`, `capabilities.INVENTORY.PURCHASING`, `capabilities.INVENTORY.TRANSFER`. The application key follows ADR 0001 step 6.

## Verified Starting Point

Verified in Business Runtime `dev` `87af4a3` (2026-12-03). No stock, unit-of-measure, or cost model exists. The following Catalog and POS structures already exist and are the integration points:

- `ServiceComponent`: Catalog-owned composition (BOM) of a Service or variant, requiring Product components with a composition quantity. Its schema comment states that stock, UOM, and consumption belong to Inventory.
- `SaleLineComponent`: immutable Sale-time evidence of each resolved component, with `quantity`, item and variant snapshots, and source (fixed BOM or sale-selected).
- `ProductUsage`: `STANDALONE_AND_COMPONENT` (sellable) or `COMPONENT_ONLY` (consumable, for example treatment materials).
- `SaleStatus` `FINALIZED` and the append-only `SaleReversal` record (POS scope).

## Owns / Authority

- **Stock profile** per Catalog item or variant: tracking method, units (see [Units and tracking methods](#units-and-tracking-methods)), minimum stock per location.
- **Stock ledger:** immutable movements with type, quantity in the base unit, location, unit cost, source reference, actor, reason, and time. Corrections are compensating movements, never edits.
- **Stock balance** per item or variant per location, derived from the ledger.
- **Valuation:** moving-average cost per item or variant per location; every issue movement snapshots the cost used.
- **Stock receipt** (manual): items received into a location, with quantity, unit, unit cost, and optional supplier reference.
- **Stock count** (opname): count document per location with lifecycle `DRAFT → COUNTING → POSTED` or `CANCELLED`; posting records variances as movements.
- **Stock adjustment** with a required reason (damage, loss, internal use, correction).
- **Opening balance** for tenants starting Inventory, including existing POS tenants.
- **Low-stock state** per item and location against minimum stock.
- With `INVENTORY_PURCHASING`: **suppliers**, **purchase orders** (`DRAFT → ORDERED → PARTIALLY_RECEIVED → RECEIVED`, or `CANCELLED`), and receipts against a purchase order.
- With `INVENTORY_TRANSFER`: **transfers** (`DRAFT → IN_TRANSIT → RECEIVED`, or `CANCELLED`); dispatch and receipt post their own movements.

Movement types: `OPENING_BALANCE`, `RECEIPT`, `PURCHASE_RECEIPT`, `SALE_ISSUE`, `SERVICE_CONSUMPTION`, `SALE_REVERSAL_RETURN`, `ADJUSTMENT`, `COUNT_VARIANCE`, `PERIODIC_CONSUMPTION`, `TRANSFER_OUT`, `TRANSFER_IN`.

## Units and tracking methods

Every option below is part of stock core, so it is available with the basic add-on and the Inventory product alike. Each item chooses its own settings; defaults are fixed units and per-transaction tracking.

### Units

- **Measure type and base unit.** An item measures by volume, weight, length, or count. The base unit is chosen automatically as the smallest standard unit of that measure type (`ml`, `g`, `cm` or `m`, `pcs`); the user never picks it. Quantities are stored in the base unit with four decimal places.
- **Standard conversions are global** (`l` = 1,000 `ml`, `kg` = 1,000 `g`, dozen = 12 `pcs`) and are never entered per item.
- **Packaging units are per item and chained.** Each packaging unit is defined against one other unit of the same item or one standard unit, for example `bal` = 10 `botol`, `botol` = 1 `l`. The user links the smallest packaging unit to a standard unit once; every other conversion is derived. The item page shows the resolved chain (1 bal = 10 botol = 10 l = 10,000 ml).
- **Unit types:**
  - **Fixed:** the content never varies (`dus` = 12 `botol`). Conversions are exact.
  - **Approximate:** the content varies or is an estimate (1 kg of nails ≈ 500 `pcs`, a sack of rice ≈ 25 kg). Stock is kept in the reliably measurable unit; the approximate unit converts with its estimate and is shown with "≈". A receipt may record the actually measured quantity in place of the estimate.
  - **Bulk (sold by measure):** the item is bought in large units and issued in any amount, with decimal quantities (nails per gram, cable or fabric per metre).
- **Rules:**
  - a chain may not loop and must end in a standard unit or `pcs`;
  - a conversion between measure types (for example a tube of 60 g for a volume-measured item) exists only as a packaging unit defined on that item, never as a global conversion;
  - every document line stores the unit used and its conversion factor at that time, so later changes to a packaging unit never rewrite history;
  - the measure type and base unit are locked after the item's first movement; packaging units can be added at any time;
  - purchase cost is converted to cost per base unit (a `dus` of Rp600,000 holding 12,000 `ml` costs Rp50 per `ml`), which is the cost used for valuation.

### Tracking methods

| Method | Behaviour | Typical use |
| --- | --- | --- |
| `PER_TRANSACTION` (default) | Every sale and every recipe use creates a movement at once | Retail products, hair colour, keratin |
| `PERIODIC` | No movement per sale or use. Consumption is derived when a count is posted: opening + received − counted, recorded as `PERIODIC_CONSUMPTION` and valued at moving-average cost | Shampoo, cotton, materials hard to measure per use |
| `NOT_TRACKED` | No stock. A receipt records the purchase cost only | Cheap disposables (tissue, plastic) |

- A recipe component whose item is `PERIODIC` or `NOT_TRACKED` creates no movement when the Service is sold.
- An item can move from `NOT_TRACKED` to another method with an opening balance; changing between `PER_TRANSACTION` and `PERIODIC` takes effect at a posted count.

## Consumes / Depends On

Required (platform foundations only, so Inventory runs without POS):

- Catalog: item and variant identity, Product or Service classification, `ProductUsage`, and the composition (BOM) definition.
- Organization / Location and Operational Access.
- Identity / RBAC.
- Audit / Activity.

Optional, only when the other domain is enabled:

- POS: finalized Sale outcomes and reversals, through an explicit port or event (see [Integration Rules](#integration-rules)).
- Later: Finance / Financial Operations for supplier payables, Tax / Fiscal for purchase tax, Workshop for parts consumption (all deferred).

## Does Not Own

- item or service identity, prices, and the composition (BOM) definition (Catalog);
- Sale, payment, checkout, receipt, refund, reversal (POS);
- the quantity recorded on a Sale component, including any per-Sale correction (POS);
- supplier payments, payables, and general ledger (Finance, future);
- tax rules (Tax / Fiscal);
- employee identity (Workforce);
- product entitlement (CORE).

## Backoffice Contribution

Menu **Persediaan**:

- stock overview per location with low-stock and out-of-stock filters, quantity, and value;
- stock settings on the Catalog item (tracking method, units and conversions, minimum stock), contributed by Inventory to the Catalog item page;
- stock receipts, stock counts, adjustments, movement history;
- opening balance entry and import;
- with `INVENTORY_PURCHASING`: suppliers and purchase orders;
- with `INVENTORY_TRANSFER`: transfers;
- Inventory settings.

## Operational Contribution

One shared Operational shell; modules follow entitlement and the user's role:

- **Basic add-on**, inside the POS application for permitted roles: receive stock, count stock, look up stock. While selling, POS may show the available quantity of a tracked Product by reading the Inventory projection (presentation only).
- **Inventory product**, under the `INVENTORY_APP` identity (shown as Digvation Inventory): receiving (manual and against a purchase order), counting, transfer dispatch and receipt, stock lookup.

A separately built warehouse application is justified only by a device or connectivity need (continuous barcode scanning, offline work); it would reuse the same Runtime contracts and shared UI packages.

## Dashboard Projection

- low-stock and out-of-stock counts;
- stock value per location;
- top consumed or sold items.

## Report Projection

- stock balance and valuation per location;
- movement history;
- consumption: theoretical (recorded `SERVICE_CONSUMPTION`) against actual (after count variances) per item, and periodic consumption per count period;
- count variance report;
- cost of goods sold and gross margin per Product, composed by Dashboard/Reporting from POS sales and the cost snapshots of `SALE_ISSUE` and `SERVICE_CONSUMPTION` movements;
- with `INVENTORY_PURCHASING`: purchase and receiving reports.

## Current Scope

Proposed for approval:

1. Stock profile, units (fixed, approximate, bulk; chained packaging units; global standard conversions), tracking methods (`PER_TRANSACTION`, `PERIODIC`, `NOT_TRACKED`), minimum stock. Items without a stock profile never create movements, so a tenant can start with a few items.
2. Stock ledger, balance per location, moving-average valuation.
3. Opening balance, manual receipt, adjustment with reason, stock count with variance and periodic-consumption posting.
4. POS integration: `SALE_ISSUE` for `PER_TRANSACTION` Products sold and `SERVICE_CONSUMPTION` for `PER_TRANSACTION` components recorded on `SaleLineComponent`, on `FINALIZED`.
5. Spreadsheet import of stock profiles with units, and of opening balances. Recipe (composition) import is a Catalog addition delivered alongside it, because Catalog owns the composition.
6. Negative stock policy (below).
7. Location-ready data with single-location presentation; multiple locations under `MULTI_BRANCH`.
8. Backoffice **Persediaan** and the basic Operational modules inside the POS application.
9. Purchasing (`INVENTORY_PURCHASING`): suppliers, purchase orders in any unit of the item, receipts against an order (partial, and in a unit other than the order's). Manual receipt never requires a purchase order.
10. Transfers (`INVENTORY_TRANSFER`) and the `INVENTORY_APP` identity, after items 1 to 9.

### Negative stock policy

- A **POS fact is never refused by Inventory.** A finalized Sale happened; its issue or consumption is always recorded, even when the balance goes below zero. The user sees a warning and the owner a notification; the next count corrects the balance.
- **Movements started inside Inventory** (adjustment out, transfer dispatch) are refused when they would take the balance below zero.
- Blocking a POS Sale for insufficient stock is deferred (tenant setting, for warehouse-style tenants).

### Material usage against the BOM

- By default, each finalized Service consumes its components at the quantities recorded on `SaleLineComponent`.
- Differences between that theoretical usage and real usage show up as count variances and in the consumption report. Weighing every use is out of scope.
- A per-Sale correction of a component quantity (for example two tubes of colour instead of one) is POS behavior on `SaleLineComponent`. Inventory consumes whatever quantity is recorded.

## Deferred / Future

- batch or lot and expiry; serial numbers;
- FIFO or other costing methods;
- stock reservations;
- blocking POS Sales for insufficient stock;
- returns to supplier;
- landed cost;
- automatic reorder suggestions;
- supplier payables and Finance integration; purchase tax;
- barcode-first or offline warehouse application build;
- public API for external POS systems;
- Workshop parts consumption;
- general ledger postings.

## Integration Rules

- POS and other domains reach Inventory only through explicit ports or events; no cross-domain repository or table access.
- Inventory reacts to POS facts, never the reverse: POS does not wait on Inventory to finalize a Sale.
- Every movement created from another domain carries a source reference (for example Sale line or Sale component id) that is unique per movement type and tenant; a retry returns the first outcome.
- Movements are created on `FINALIZED` only. A void of an unfinished Sale has no stock effect.
- Catalog stays the item and composition authority; Inventory stores only stock-specific settings that reference Catalog items and variants.
- Entitlement, not business type or branding, decides availability.
- Existing accepted POS, Catalog, and composition behavior is preserved; Inventory adds to it.
- **Selling in another unit is POS base behavior** (product owner, 2026-12-03). Selling per gram from stock held per kg, or per `pcs` of an item measured by weight, needs Sale lines with a unit and decimal quantities. This belongs to the POS standard offering, so every POS variant has it; it is specified in the POS scope and delivered as its own POS/Catalog work unit. Inventory only converts the unit and quantity that POS records. Evidence (Runtime `dev` `87af4a3`): `SaleLine.quantity` is already `Decimal(19, 4)`; Sale lines and Catalog items carry no unit; decimal support in the API and UI is not verified.

## Open decisions

1. **Codes and manifest keys:** confirm `INVENTORY`, `INVENTORY_PURCHASING`, `INVENTORY_TRANSFER`, `INVENTORY_APP` and the optional manifest keys.
2. **CORE catalog:** the CORE spec lets an add-on grant features and capabilities but not a base domain. The basic add-on must enable the `INVENTORY` domain (catalog-depth slice).
3. **BOM unit:** `ServiceComponent` quantity has no unit. Proposal: it is read in the component's base unit (`ml`, `g`, `pcs`), and the Catalog composition screen shows that unit. Existing Nova BOM data must be checked, and converted where needed, before activation.
4. **Reversal:** proposal: a reversed Sale returns sold Products to stock (`SALE_REVERSAL_RETURN`) and does not return consumed Service components; anything else is an adjustment. Confirm.
5. **Per-Sale component correction:** verify whether POS already allows editing a component quantity; if not, it is a separate POS work unit.
6. **Cost granularity:** moving average per location (proposed) or per tenant.
7. **Deduction moment:** `FINALIZED` (proposed) or when the Service starts (`IN_PROGRESS`).
8. **Application identity** when a tenant holds POS and the Inventory product: client brand name or a Digvation product name.
