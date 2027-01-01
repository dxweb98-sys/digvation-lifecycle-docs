# Inventory Scope Contract

Kind: `BUSINESS_DOMAIN`
Status: `NEXT` (scope approved by the product owner on 2026-12-03; first-version decisions approved on 2026-12-09)
Entitlement Class: `PRODUCT`
Commercial Packaging: `PRODUCT` and `ADD_ON_CAPABLE` (a basic subset can be sold as an add-on to POS offerings)

> This contract locks scope only; each implementation work unit still needs its own explicit task. Application composition, module placement, and the fact-integration mechanism follow [ADR 0006](../docs/adr/0006-operational-application-composition-and-fact-integration.md).

## Purpose

Inventory is the canonical stock authority of a business: what is held, where, at what cost, and how it moved. It is one business domain, sold in two ways:

- as a **basic add-on** to a POS offering (first client: Nova Beauty Salon, POS Salon), and
- as a **standalone Inventory product**, with or without POS.

Both use the same domain, the same data, and the same code. The add-on is a subset of the product's capabilities, never a separate implementation and never client-specific. Upgrading from the add-on to the product changes entitlements only; no data migration.

## Commercial Availability / Effective Entitlement

Inventory is available only when the effective entitlement set grants the `INVENTORY` domain. Owning POS, Workshop, or another product never grants it implicitly.

| Grant | Code | Kind | Basic add-on | Inventory product |
| --- | --- | --- | --- | --- |
| Stock core (this whole contract except the rows below), including every unit type and tracking method | `INVENTORY` | Domain | Yes | Yes |
| Purchase orders (the supplier list itself is part of stock core) | `INVENTORY_PURCHASING` | Capability | Optional, granted separately | Yes |
| Transfers between locations | `INVENTORY_TRANSFER` | Capability | No | Yes |
| Inventory operational application | `INVENTORY_APP` | Application | Yes | Yes |

Rules:

- **POS integration has no separate grant.** It is active whenever both `POS` and `INVENTORY` are enabled for the tenant.
- **The Inventory application follows any `INVENTORY` grant.** The add-on and the product differ by capabilities, not by application access.
- **Multiple locations** follow the existing foundation rule: more than one active location requires `MULTI_BRANCH`. Stock is always recorded per location, so a single-location tenant becomes multi-location without data change.
- The basic add-on and the Inventory product are **mutually exclusive** for one tenant. Granting the product supersedes the add-on; data is untouched.
- **Losing the grant never deletes data.** Stock history stays readable in reports; Inventory actions become unavailable.
- **Manifest (Dedicated mode):** new keys are optional and default to off, so every existing manifest stays valid and grants nothing new (the pattern of ADR 0005, G1 rule 1). Keys: `INVENTORY.enabled`, `capabilities.INVENTORY.PURCHASING`, `capabilities.INVENTORY.TRANSFER`. The application key follows ADR 0001 step 6. A Dedicated tenant does not wait for the CORE catalog.
- First client: Nova's manifest grants `INVENTORY` and `INVENTORY_PURCHASING`. Whether this is sold as the add-on plus purchasing or as the Inventory product is a commercial decision and changes no code.

## Verified Starting Point

Verified in Business Runtime `dev` `87af4a3` (2026-12-03) and re-verified at `9dab0f6` (2026-12-04). No stock, unit-of-measure, or cost model exists. Integration points:

- `ServiceComponent`: Catalog-owned composition (BOM) of a Service or variant, requiring Product components with a composition quantity and no unit. Its schema comment states that stock, UOM, and consumption belong to Inventory.
- `SaleLineComponent`: immutable Sale-time evidence of each resolved component, with `quantity`, item and variant snapshots, and source (`FIXED_BOM` or `SALE_SELECTED`). `FIXED_BOM` quantities cannot be changed per Sale. `SALE_SELECTED` Products (`additionalComponents`) carry pricing.
- `ProductUsage`: `STANDALONE_AND_COMPONENT` (sellable) or `COMPONENT_ONLY` (consumable, for example treatment materials).
- `Sale`: `status` `FINALIZED` with `finalizedAt` and `sellingLocationId`. Finalize requires every `TRACKED` line to be `COMPLETED` (`SALE_FULFILLMENT_INCOMPLETE`); completed work is not correctable.
- `SaleReversal`: append-only, one per Sale, with a free-text `reason` and `reversedAt` (indexed per tenant).
- Void of an `IN_PROGRESS` Sale is allowed with `sales:adjust-progressed`.
- No domain event or outbox mechanism for Sales. Background job patterns exist (`unfinished-sale-auto-void.job.ts` with `TenantJobLock`; `OutboundDelivery` processor with `FOR UPDATE SKIP LOCKED`).
- Permissions use `domain:action` keys with Indonesian and English labels in `src/common/security/permission-registry.ts`.

## Owns / Authority

- **Stock profile** per Catalog item or variant: measure type, units, tracking method, minimum stock per location.
- **Stock ledger:** immutable movements with type, quantity in the base unit, unit and conversion factor used, location, unit cost, source reference, actor, reason, and time. Corrections are compensating movements, never edits.
- **Stock balance** per item or variant per location, derived from the ledger.
- **Valuation:** see [Costing](#costing). Every issue movement snapshots the cost used.
- **Stock receipt** (manual): items received into a location, with quantity, unit (any unit of the item, chosen per line and stored on the document), unit cost, and an optional supplier picked from the supplier list (a supplier is registered with full details: name, address, phone and other contact data). With one location the receipt form shows the location as read-only text; it becomes a selector when more than one location exists (2026-12-20). A user without `inventory:read-cost` saves a manual receipt as **waiting for price** (Indonesian "Menunggu harga"): a draft that does not change stock. A user with cost access completes the prices and posts it; stock increases then. A receipt against a purchase order takes its prices from the order and is never held (product owner decision 2026-12-09).
- **Stock count** (opname): count document per location with lifecycle `DRAFT → COUNTING → POSTED` or `CANCELLED`; posting records variances as movements (see [Stock count control](#stock-count-control)).
- **Stock adjustment** with a direction (add or reduce) and a required reason (reduce: damaged, lost, internal use, correction; add: found again, return, correction; plus material usage correction of a finalized Sale). An adjustment takes no price (product owner decision 2026-12-20). Quantity added is valued at the item's current moving-average cost, so the average does not change; reduced quantity keeps the cost used at that moment. An item with no average cost (zero or negative balance and no earlier cost) cannot take an added adjustment until a price exists: it is saved as **waiting for price** like a receipt. Changing the cost without changing quantity is not in the first version. Purchases are recorded through a receipt, which carries the price; the opening balance keeps its own entry. Reasons are picked from an autocomplete: fixed system reasons (reduce: damaged, lost, internal use, correction; add: found again, return, correction) that reports and rules rely on, plus tenant reasons typed in the field and saved for reuse (decided 2026-12-20). Tenant reasons are renamed or deactivated in Inventory settings; there is no separate reason master page. A tenant reason cannot be deleted once used.
- **Opening balance** for tenants starting Inventory, including existing POS tenants. One opening balance per item (or variant) and location; an opening balance waiting for price counts as the existing one. A wrong opening balance is corrected with an adjustment or a count (product owner decision 2026-12-09).
- **Choosing an item in Inventory forms** (receipt, opening balance, purchase order, count) is an autocomplete: the user types, picks a registered item from matches that show name, SKU and current stock, and only then the row fills (units, price). If nothing matches, the user can create the item from the same form; it is created in Catalog (Catalog stays the owner and the user needs the Catalog item-create permission) and selected on the row. Inventory has no item list of its own (product owner decision 2026-12-20).
- **Low-stock state** per item and location against minimum stock.
- **Inventory settings:** costing method, module placement (first version has one value; a choice appears with the Inventory application), notification preferences within the platform notification rules.
- **Suppliers** (name, address, phone and other contact data) belong to stock core so a manual receipt can reference one, without purchasing (product owner decision 2026-12-20). With `INVENTORY_PURCHASING`: **purchase orders** (`DRAFT → ORDERED → PARTIALLY_RECEIVED → RECEIVED`, or `CANCELLED`), and receipts against a purchase order.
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
  - ordering and receiving may use different units of the same item; both convert to the base unit;
  - purchase cost is converted to cost per base unit, which is the cost used for valuation.

Worked examples (product owner, 2026-12-09):

- 1 karton = 12 pack, 1 pack = 20 pcs, so 1 karton = 240 pcs. Buying 2 karton at Rp1,200,000 each adds 480 pcs at Rp5,000 per pcs. A BOM line of 1 pcs costs Rp5,000.
- 1 box = 10 tube, 1 tube = 60 g, so 1 box = 600 g. Buying 1 box at Rp900,000 gives Rp1,500 per g. A BOM line of 30 g costs Rp45,000.

### BOM line units

- A BOM line (`ServiceComponent`) may use **any unit of its component item**: a packaging unit of the item's chain or a standard unit of its measure type. Catalog stores the unit with the line; Inventory converts to the base unit at consumption.
- The unit is optional: an empty unit means the item's base unit, so existing compositions (including Nova's) stay valid. During Inventory setup, creating a stock profile shows the compositions that use the item so their quantities can be confirmed in the right unit.
- `SaleLineComponent` snapshots the unit and conversion factor at Sale time, so a later change to the composition or to a packaging unit never rewrites history.
- An approximate unit may be used in a BOM; it converts with its estimate and differences appear at the next count.

### Tracking methods

| Method | Behaviour | Typical use |
| --- | --- | --- |
| `PER_TRANSACTION` (default) | Every sale and every recipe use creates a movement at once | Retail products, hair colour, keratin |
| `PERIODIC` | No movement per sale or use. Consumption is derived when a count is posted: opening + received − counted, recorded as `PERIODIC_CONSUMPTION` and valued at average cost | Shampoo, cotton, materials hard to measure per use |
| `NOT_TRACKED` | No stock. A receipt records the purchase cost only | Cheap disposables (tissue, plastic) |

- A recipe component whose item is `PERIODIC` or `NOT_TRACKED` creates no movement when the Service is sold.
- An item can move from `NOT_TRACKED` to another method with an opening balance; changing between `PER_TRANSACTION` and `PERIODIC` takes effect at a posted count.
- There is no separate "integrated" switch. Integration is controlled by the `INVENTORY` grant (tenant), the posted opening balance (location), and the tracking method (item). Items without a stock profile never create movements.

## Costing

- **First version: perpetual moving average per item or variant per location.** New average = (balance quantity × average + received quantity × unit cost) ÷ (balance quantity + received quantity). When the balance is zero or negative before a receipt, the new average is the receipt's unit cost; issues already posted keep their cost snapshot.
- **Precision:** quantities in the base unit with four decimals; unit cost per base unit with at least six decimals; HPP is rounded to the currency unit only for presentation.
- **Allowed methods:** moving average (first version) and FIFO (later capability). Both are permitted by Indonesian income tax law (UU PPh Art. 10(6)) and PSAK 202. **LIFO is not built.** Specific identification is considered only together with serial numbers.
- **One method per tenant**, chosen at Inventory setup. A change is owner-only, needs explicit confirmation, takes effect at the next posted stock count (the first FIFO layer opens at the current average cost), is audited, and shows a notice that a tax method change needs approval of the Directorate General of Taxes. Digvation informs; it does not give tax advice.
- FIFO is a cost-flow rule only. Physical picking order (for example first-expiry-first-out) belongs to batch and expiry, a separate later capability.

## Consumes / Depends On

Required (platform foundations only, so Inventory runs without POS):

- Catalog: item and variant identity, Product or Service classification, `ProductUsage`, and the composition (BOM) definition including BOM line units.
- Organization / Location and Operational Access.
- Identity / RBAC.
- Audit / Activity.
- Notifications foundation.

Optional, only when the other domain is enabled:

- POS: finalized Sale facts, reversals with their outcome, and actual material usage, through the [POS integration contract](#pos-integration-contract).
- Finance / Financial Operations: the stock purchase expense category (see [Stock purchases and expenses](#stock-purchases-and-expenses)).
- Later: Finance for supplier payables, Tax / Fiscal for purchase tax, Workshop for parts consumption (all deferred).

## Does Not Own

- item or service identity, prices, and the composition (BOM) definition (Catalog);
- Sale, payment, checkout, receipt, refund, void, reversal and its outcome (POS);
- the actual material usage recorded on a Sale before finalize (POS);
- supplier payments, payables, expenses, and general ledger (Finance);
- tax rules (Tax / Fiscal);
- employee identity (Workforce);
- product entitlement (CORE);
- business-to-business selling (sales order, delivery order, invoice, receivables), which belongs to a selling domain.

## Backoffice Contribution

Menu **Persediaan**:

- stock overview per location with low-stock, out-of-stock and negative-balance filters, quantities and authorized values;
- list exports and operational document printing as defined below;
- stock settings on the Catalog item (tracking method, units and conversions, minimum stock), contributed by Inventory to the Catalog item page;
- stock receipts, stock counts, adjustments, stock card (movement history);
- opening balance entry and import;
- with `INVENTORY_PURCHASING`: purchase orders (suppliers are stock core);
- with `INVENTORY_TRANSFER`: transfers;
- Inventory settings: costing method, module placement.

### Inventory export and print

Shared Backoffice offers **Ekspor** on Stock Overview, item movement history, document history, stock counts, suppliers and purchase order lists. PDF opens a preview with download and print actions. Excel downloads a formatted XLSX workbook. **Cetak** opens a server-generated PDF for a physical count sheet, purchase order, goods receipt, opening balance or stock adjustment.

Business Runtime generates the files. Inventory owns the authorized data, calculations, filters and document facts. Capture one consistent snapshot at execution start, keeping the original search, filters, location scope and ordering. Include all matching authorized records exactly once across pages. Preserve stored historical facts, identify current business identity when historical identity is unavailable and reject stale operational document versions.

Apply existing domain read permissions, tenant, entitlement and location rules without an additional bulk-export permission. Recheck access at submission, execution, publication and retrieval. Without `inventory:read-cost`, omit all restricted financial fields and derived values, including hidden cells and formulas. Authorized purchase order readers can still print without prices, subtotals or totals. Physical count sheets always use blank count fields and omit system quantities, previous counts, variances and financial values.

Small predictable requests may complete directly. Queue large or uncertain requests durably. Empty results produce no file. Reject requests above supported limits with guidance to narrow filters. Never truncate silently.

Store completed files privately in Cloudflare R2 and serve them through authenticated Runtime access for 24 hours from readiness. Notify only the requester. Keep personal history under **Profil → Ekspor saya** for 30 days from submission. Temporary exports do not create a permanent archive. Existing Reporting exports and POS receipt behavior remain unchanged.

## Operational Contribution

All operational Inventory screens live in one `inventory-ops` module package (ADR 0006 D3), host-agnostic, under the `/inventory/...` route namespace. Where they appear follows the tenant's **module placement** setting (ADR 0006 D4):

| Placement | POS application | Inventory application |
| --- | --- | --- |
| **None in POS** (first version, decided 2026-12-20) | No Inventory menu. Stock lookup, receiving, counting, and purchase orders are managed only in Backoffice Persediaan | Not needed |
| **Separate** (after the first version) | The four POS integrations below | All Inventory modules |

Always in POS when Inventory is active (see [POS integration contract](#pos-integration-contract)):

1. **Stock label** on a Product card: the quantity with its base unit (for example "3 pcs", "-2 pcs", or "Habis"), without a "Stock" or "Left" prefix.
2. **Out-of-stock warning** when a Product recorded as out of stock is added to a sale (see [Stock warning and negative stock](#stock-warning-and-negative-stock)).
3. **Optional actual material usage** on a Service line (see [Actual material usage per Sale](#actual-material-usage-per-sale)).
4. **Reversal question** "was the service performed?" when cancelling a finalized Sale.

The Inventory application (`INVENTORY_APP`) is built after the first version, from the same package, once the behavior-neutral `app-frame` extraction exists (ADR 0006 D3). A barcode-first or offline warehouse build remains deferred.

## Permissions

| Permission | Meaning | Default roles |
| --- | --- | --- |
| `inventory:read` | Stock lookup, quantities only | Cashier, staff, manager, owner |
| `inventory:read-cost` | Unit costs, stock value, HPP | Manager, owner |
| `inventory:receive` | Receive stock (manual or against a purchase order); pick a supplier on a receipt | Staff, manager, owner |
| `inventory:count` | Enter count quantities | Staff, manager, owner |
| `inventory:count-post` | Post a count | Manager, owner |
| `inventory:adjust` | Adjustments, including material usage correction after finalize | Manager, owner |
| `inventory:purchase` | Purchase orders and receipts against an order (suppliers are stock core); creating or editing an order also requires `inventory:read-cost` because an order carries prices | Manager, owner |
| `inventory:configure` | Stock profiles, units, tracking method, placement; create, edit and deactivate suppliers; costing method change is owner-only | Manager, owner |

POS adds `sales:record-material-usage` (see [Actual material usage](#actual-material-usage-per-sale)). Default role assignments are defaults only; tenants change them through the existing role management. Any response or screen without `inventory:read-cost` hides costs and values.

## POS integration contract

### Mechanism

Inventory projects movements from POS facts through a **POS read contract with a cursor** (ADR 0006 D7). The POS write path is not changed for this purpose.

- POS exposes, per tenant, finalized Sale facts, reversals with their outcome, and actual material usage, ordered by a stable position (time and id). An additive index on `sales (tenantId, finalizedAt)` supports it; reversals already have `(tenantId, reversedAt)`.
- Inventory keeps a fast cursor per tenant and location, reads with a safety lag and a small overlap, and applies each fact idempotently by a source reference unique per movement type and tenant. To recover commits that become visible beyond the overlap, Inventory also runs bounded recurring reconciliation over historical ranges since location activation, persisting its reconciliation progress and repeating completed cycles. Reconciliation preserves Sale-before-reversal ordering and the accepted count reconciliation and costing rules. No job execution requires a full historical scan.
- A job runs every few seconds per tenant under a tenant lock, following the existing job pattern. Stock therefore updates seconds after a Sale, never blocking it.
- Activation: the cursor of a location starts at its posted opening balance. **Sales finalized before activation are never projected** (product owner, 2026-12-09); activation is deployed outside business hours and announced to users.
- The same fact contract can later be published through an outbox when other consumers (for example HRIS payroll or Finance) need push delivery.

### Deduction moment

Movements are created on `FINALIZED` only:

- `SALE_ISSUE` for `PER_TRANSACTION` Products sold;
- `SERVICE_CONSUMPTION` for `PER_TRANSACTION` Service materials, at the actual quantity when an actual material usage was recorded, otherwise at the `SaleLineComponent` quantity, converted with its unit snapshot.

A void of an unfinished Sale has no stock effect. A void after work started records no movement; the "voided after work started" report lists such Sales so count variances can be traced. Recording consumption on such voids is a later option.

### Reversal of a finalized Sale

When Inventory is active and the Sale has Service materials, the POS reversal flow records a structured answer: **was the service actually performed?** (stored as a structured reversal outcome, additive to the free-text reason; shown only for Inventory-active tenants on Sales with materials).

| Outcome | Example | Sold Products | Service materials |
| --- | --- | --- | --- |
| Not performed | Wrong entry, duplicate | Return (`SALE_REVERSAL_RETURN`) | Return (`SALE_REVERSAL_RETURN`) |
| Performed | Complaint, refund after service | Return (`SALE_REVERSAL_RETURN`) | Stay consumed (consumption without revenue) |

- A return is posted only where an issue or consumption movement exists for that source. A Sale finalized before activation changes no stock when reversed.
- A sold Product returned damaged is handled by an adjustment.
- A returned movement uses the cost snapshot of the original issue.

### Actual material usage per Sale

- **Before finalize**, in POS on the Service line: recording is **optional**. The standard (BOM) materials are consumed automatically when the Service completes. A permitted user may change the **actual quantity** of a BOM material, with a reason when it differs (example: BOM 30 g colour, actual 45 g, "thick hair"). A material not in the BOM cannot be added in POS; the BOM is changed in Backoffice Catalog. The card appears only when the Service has BOM materials (product owner decision 2026-12-20). Permission `sales:record-material-usage` is available through existing tenant role management. Owner retains access through the existing OWNER authority. Tenants explicitly configure this permission for other roles; existing customized roles are not modified automatically.
- **After finalize:** an Inventory adjustment that references the Sale and its Service line, so it stays linked to the service and performer in reports. Permission `inventory:adjust`. The finalized Sale is never changed.
- Affects stock and HPP only; never the customer price or commission. Materials charged separately keep using the existing line replacement and additional Products.
- Standard (BOM) and actual quantities are stored side by side, in a new POS-owned usage record; `SaleLineComponent` is not changed and no component source is added.
- Shown only when Inventory is active.

### Stock warning and negative stock

- A **POS fact is never refused by Inventory.** Sales and services are never blocked for stock. Issue and consumption are always recorded, even below zero.
- POS shows the stock label on Product cards and a warning toast when a Product recorded as out of stock is added (presentation from the Inventory projection); the cashier can continue and the sale is never blocked (product owner decision 2026-12-20).
- When a balance becomes negative, owner and manager receive a notification. The next count corrects the balance.
- **Movements started inside Inventory** (adjustment out, transfer dispatch) are refused when they would take the balance below zero.
- Blocking the sale of directly sold retail Products when out of stock remains deferred (tenant setting).

## Stock count control

- The person who enters counts and the person who posts can differ (`inventory:count`, `inventory:count-post`).
- Before posting, the variance per item is shown in quantity and value; posting needs confirmation.
- A posted count is immutable. Corrections are a new adjustment or a new count.
- Counting while the business is open: each item's count records the time it was counted. Movements after that time are not part of that item's variance, so the business does not need to close for a count.

## Stock purchases and expenses

A stock purchase paid through a Finance Expense must not be counted twice (as an expense and again as HPP when consumed):

- Finance provides a reserved expense category **Pembelian persediaan** (stock purchase). An Expense may reference a purchase order or receipt (optional).
- When Inventory is active, Reporting excludes that category from operating expenses and shows it separately as cash spent on stock; HPP comes from Inventory movements ([scopes/FINANCE_OPERATIONS.md](FINANCE_OPERATIONS.md), [scopes/DASHBOARD_REPORTING.md](DASHBOARD_REPORTING.md)).
- Expenses recorded before activation are left as they are.
- Supplier payables in Finance remain deferred.

## Dashboard Projection

- low-stock and out-of-stock counts;
- stock value per location (with `inventory:read-cost`). Summary cards write the amount in words from 1 million up (`Rp 3,22 juta`, `Rp 1,28 miliar`, `Rp 2,5 triliun`) with the exact amount on a second line (`Tepatnya Rp 3.215.750`); below 1 million the full amount is shown. Tables always show the full amount;
- top consumed or sold items.

## Report Projection

- stock balance and valuation per location;
- stock card (movement history with source Sale, service, performer, cashier, location, time, and when a balance became negative);
- consumption: standard (BOM) against actual (recorded material usage and count variances) per item, per service, and per performer; periodic consumption per count period;
- voided after work started;
- count variance report;
- cost of goods sold and gross margin per Product and Service, composed by Dashboard/Reporting from POS sales and the cost snapshots of `SALE_ISSUE` and `SERVICE_CONSUMPTION` movements;
- with `INVENTORY_PURCHASING`: purchase and receiving reports.

## Current Scope

### First version (approved 2026-12-09)

Managed in Backoffice **Persediaan**; POS Salon (Nova) carries only the four POS integrations in [Operational Contribution](#operational-contribution) and has no Inventory menu (decided 2026-12-20). Everything is built host-agnostic so it moves to the Inventory application without rework. Work order:

0. **Design:** every first-version screen (Backoffice, POS, reports) with its copy table, approved by the product owner before items 1 to 7 start, and committed to Business Web `docs/design/inventory/` ([DELIVERY_RELEASE_STANDARD.md](../standards/DELIVERY_RELEASE_STANDARD.md) §1).
1. **Stock core:** grant codes and manifest keys, permissions, stock profile, units (including BOM line units), tracking methods, minimum stock, costing method setting, stock ledger, balance per location, moving-average valuation, opening balance, manual receipt, adjustment with reason, stock count with control, periodic-consumption posting. Spreadsheet import of stock profiles with units and of opening balances; composition import is a Catalog addition delivered alongside it.
2. **POS integration:** POS read contract and index, cursor projection, reversal outcome, actual material usage record, negative-balance and low-stock notifications.
3. **Purchasing** (`INVENTORY_PURCHASING`): purchase orders in any unit of the item, receipts against an order (partial, and in a unit other than the order's). Manual receipt never requires a purchase order.
4. **Finance:** the reserved stock purchase expense category and optional reference to a purchase order or receipt.
5. **Backoffice Persediaan** and Inventory settings, including Catalog item stock settings and BOM line units.
6. **POS (Web):** stock label on Product cards, out-of-stock warning, optional actual material usage on Service lines, and the reversal question. No Inventory menu in POS; the `inventory-ops` module package and its mount point wait for the Inventory application.
7. **Reports:** stock card, standard against actual (per service and performer), voided after work started, count variance, HPP and gross margin, purchasing reports, and the business performance split of stock purchases.

Location-ready data with single-location presentation; multiple locations under `MULTI_BRANCH`.

### After the first version

- `app-frame` extraction (behavior-neutral) and the Inventory application (`INVENTORY_APP`) with placement **separate**.
- Transfers (`INVENTORY_TRANSFER`).

## Deferred / Future

Later capabilities belong to the Inventory domain (new codes when scoped), not to the Inventory application; their screens follow the placement setting. First-version constraints that keep them additive: an immutable ledger with per-movement quantity, unit, unit cost, and source; lot as a later optional dimension on movements and balances.

- FIFO costing (see [Costing](#costing));
- batch or lot and expiry, with first-expiry-first-out picking (first candidate: salon colour and chemicals); serial numbers;
- stock reservations;
- blocking the sale of directly sold retail Products when out of stock;
- consumption recorded on a void after work started;
- returns to supplier;
- landed cost;
- automatic reorder suggestions;
- supplier payables and Finance integration; purchase tax;
- goods-issue document (internal use, samples, issue to a project or department);
- barcode-first or offline warehouse application build;
- public API for external POS systems;
- Workshop parts consumption;
- general ledger postings.

## Integration Rules

- **[AI Smart Import](INTELLIGENCE.md#ai-smart-import) (PLANNED).** With `INVENTORY` and `inventory:configure`, a user may confirm reviewed stock profile settings for a resolved Catalog item or variant. Inventory validates units and item-specific packaging conversions. The measure type and base unit remain locked after the first movement. Pack contents never establish stock on hand. A selling price never establishes unit cost. Opening balances require the separate Inventory workflow. The planned spreadsheet imports for stock profiles and opening balances remain independent of Intelligence.
- POS and other domains reach Inventory only through explicit contracts; no cross-domain repository or table access.
- Inventory reacts to POS facts, never the reverse: POS does not wait on Inventory to finalize a Sale.
- Every movement created from another domain carries a source reference that is unique per movement type and tenant; a retry or replay returns the first outcome.
- Runtime Inventory APIs authorize on the `INVENTORY` grant, Inventory capabilities, `inventory:*` permissions, tenant, and location; never on the application that sent the request (ADR 0006 D5).
- Catalog stays the item and composition authority; Inventory stores only stock-specific settings that reference Catalog items and variants.
- Entitlement, not business type, branding, or placement, decides availability.
- Existing accepted POS, Catalog, and composition behavior is preserved; Inventory adds to it. The additive POS and Catalog changes are limited to: the reversal outcome, the actual material usage record, BOM line units, the `SaleLineComponent` unit snapshot, the read contract and its index, and the module-mount point.
- **Selling in another unit is POS base behavior** (product owner, 2026-12-03). Selling per gram from stock held per kg, or per `pcs` of an item measured by weight, needs Sale lines with a unit and decimal quantities. This belongs to the POS standard offering, so every POS variant has it; it is specified in the POS scope and delivered as its own POS/Catalog work unit. Inventory only converts the unit and quantity that POS records. Evidence (Runtime `dev` `87af4a3`): `SaleLine.quantity` is already `Decimal(19, 4)`; Sale lines and Catalog items carry no unit; decimal support in the API and UI is not verified.
- Business-to-business selling, when scoped, is owned by a selling domain and feeds Inventory through facts, like POS.

## Resolved decisions (2026-12-09)

| Former open decision | Resolution |
| --- | --- |
| Codes and manifest keys | `INVENTORY`, `INVENTORY_PURCHASING`, `INVENTORY_TRANSFER`, `INVENTORY_APP`; manifest keys optional and default off |
| BOM unit | Any unit of the component item, stored with the line; empty means base unit ([BOM line units](#bom-line-units)) |
| Reversal | Structured outcome; components return only when the service was not performed ([Reversal](#reversal-of-a-finalized-sale)) |
| Per-Sale component correction | First version: actual material usage before finalize, linked adjustment after finalize ([Actual material usage](#actual-material-usage-per-sale)) |
| Cost granularity | Moving average per location |
| Deduction moment | `FINALIZED` |
| Application identity | The Inventory application follows the branding rule of the POS application in the same Installation, labelled "Persediaan" |

## Open decisions

1. **CORE catalog:** the CORE spec lets an add-on grant features and capabilities but not a base domain. The basic add-on must enable the `INVENTORY` domain (catalog-depth slice). Not needed for Dedicated tenants such as Nova.
2. **Commercial packaging for Nova:** add-on plus purchasing, or the Inventory product.
