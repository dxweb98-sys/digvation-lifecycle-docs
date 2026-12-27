# Projects Scope Contract

- Kind: `BUSINESS_DOMAIN`
- Status: `PLANNED`
- Entitlement Class: `PRODUCT`
- Commercial Packaging: `PRODUCT`
- Purpose: Coordinate a customer's agreed work from brief to handover, including commitments, deadlines, people, vendors and material needs.

## Users and fit

An owner reviews upcoming obligations and planned costs. A coordinator confirms what the customer requested, assigns work and records handover. An assignee sees authorized tasks and updates progress. The unit of work is one customer project with a defined outcome, which can span multiple dates and involve zero or more outside vendors.

| Example | What belongs in Projects | Boundary |
| --- | --- | --- |
| Wedding or event organizer | Event dates, venue, client brief, supplier confirmations, setup checklist | A confirmed booking gives no proof of payment. |
| Interior or installation team | Site requirements, materials list, milestones, subcontractors, handover | Inventory controls any physical stock. |
| Creative agency or production house | Brief, assignments, revisions and agreed deliverables | File storage and a client portal require separate decisions. |
| Custom print or fabrication shop | Specification, proof approval, quantity, delivery date | Machine planning and production control remain outside Projects. |

A counter sale belongs to POS. A service appointment belongs to [Scheduling](SCHEDULING.md). A vehicle repair order belongs to [Workshop](WORKSHOP.md). Use Projects when the business needs to coordinate a distinct customer deliverable across activities.

## Owns / Authority

- Project reference, primary customer link, responsible location, coordinator, delivery window, venue, requirements, changes and handover history. A venue never grants branch access.
- Milestones, assigned tasks, due dates, required checklist items, completion evidence and documented waivers.
- Project-specific vendor commitments, service description, contact snapshot, booking confirmation, agreed fee and planned due dates. Booking, fulfillment and payment have independent states.
- Planned materials, quantity, unit, need date and expected return date for reusable items. Allow free text when no Catalog item is linked.
- Agreed customer value, estimated direct costs and planned customer and vendor installments in one currency. A confirmed quote replaces the corresponding estimate once. Preserve the prior terms and reason for each change.

## Consumes / Depends On

Use shared Organization/Location, Identity/RBAC, Operational Access, Audit/Activity and [Customer identity](CUSTOMER_MEMBERSHIP.md). Standalone Projects needs customer identity without requiring POS or Membership. Use authorized accounts for assignments. Workforce and Catalog references are optional.

## Does Not Own

[Inventory](INVENTORY.md) owns suppliers for goods, purchase orders, receipts, units, stock, movements and valuation. [Finance Operations](FINANCE_OPERATIONS.md) owns financial accounts, expense decisions, cash movements and settlements. Sales, invoices, payments, refunds and revenue require the appropriate selling or payment owner. CORE handles Digvation's service contracts and entitlements. Project agreements with end customers stay separate.

## Commercial Availability / Effective Entitlement

Projects is proposed as a standalone product in the shared Backoffice. A customer with Inventory may add Projects as a second product for the same brand. An optional job reference on Inventory documents would be an Inventory feature only and would create no project. The [CORE catalog](../docs/adr/0002-core-offering-model-and-runtime-projection-contract.md#amendment-2026-11-23) distinguishes included and compatible capabilities.

Finance Operations may be bundled or optional where compatible. Vendor quote comparison and reusable templates are possible add-ons. No package, preset or installation implicitly grants access. This scope issues no domain key, application grant or capability code.

## Backoffice Contribution

A shared **Proyek** area would contain the register, brief, tasks, vendors, materials, payment plan and history. Separate access to commercial terms from access to assigned work.

## Operational Contribution

None initially. A field workflow would need a separate decision under [ADR 0006](../docs/adr/0006-operational-application-composition-and-fact-integration.md).

## Dashboard Projection

Upcoming handovers, overdue required tasks, unconfirmed vendor commitments and dated material needs.

## Report Projection

Project progress, vendor commitments and planned margin in currency, calculated as agreed value less estimated direct costs. [Reporting](DASHBOARD_REPORTING.md) composes authorized owner projections. Omit realized profit until revenue and costs have authoritative coverage.

## Current Scope

No delivery has been authorized. The following is a candidate first version for product review.

1. Create and confirm a customer project with a coordinator, authorized location, brief and delivery dates.
2. Track tasks, milestones, vendor bookings, material requirements, agreed amounts and planned payment dates without POS, Finance or Inventory.
3. Record handover after required work is completed or explicitly waived. Preserve cancellation reasons and flag outstanding vendor commitments for follow-up. Completion never marks payments settled or equipment returned.

A wedding with several vendors and an agency assignment with no vendor or stock should both work in this version. Without a verified payment source show the plan only. No manual action can mark an agreement paid.

## Deferred / Future

Stock reservations, project goods issues and returns, equipment custody, payment allocations, non-POS collections, receivables, payables, formal budgeting, financial reconciliation and realized profit require separate owner decisions. Also deferred are the optional add-ons, reminders, a client portal and a dedicated field experience. No delivery order or date is implied.

## Integration Rules

These proposals depend on explicit contracts with the owning domains.

- **Inventory.** Link a requirement to a Catalog item and an authorized location. Read the on-hand balance with its observation time. Only Inventory may confirm a dated reservation, issue or return. On reschedule keep the old hold visible until Inventory confirms replacement. On cancellation request release of unused holds and track issued items separately.
- **Finance.** Attribute an approved expense once, including when it has a linked cash movement. Exclude pending and rejected expenses. With Inventory enabled, separate cash spent buying stock from the cost of stock consumed. An approved expense alone cannot settle a vendor agreement.
- **Balances.** Require authorized receipts or disbursements allocated to the correct agreement, currency and counterparty. Apply reversals to their original allocations. Keep customer collections and vendor payments separate. Completion and cancellation never post money automatically.
- **Controls.** Each owner enforces tenant, location, effective grants, runtime support and permissions, including cost access in reports. Use stable operation references for retries and distinct references for new partial transactions. Never read another domain's tables. Mark stale or missing facts as unverified. Preserve source links on loss of access and reconcile on reactivation without replaying plans.
