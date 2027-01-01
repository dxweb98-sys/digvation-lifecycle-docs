# Digvation Intelligence Scope Contract

- Kind: `SHARED_BUSINESS_CAPABILITY`
- Status: `PLANNED`
- Entitlement Class: `CAPABILITY`
- Commercial Packaging: `ADD_ON_CAPABLE`
- Purpose: Help authorized users understand changes in business results and review product data before importing it into the owning product.

The Product Owner approved two G1 decisions on 2027-01-01. The initial scope (revision 0.1) covers the shared add-on model per brand and Business Assistant's read-only POS comparison. A separate G1 approval adds [AI Smart Import](#ai-smart-import) as `PLANNED` for onboarding and migration. Both decisions authorize documentation only. Implementation, commercial catalog changes, grants, releases and client activation require separate decisions.

## Users and outcomes

An owner needs to see which figures changed without reconciling several screens by hand. A manager needs the same explanation within assigned locations. A cashier, service advisor or project coordinator may later receive a suggestion inside an existing task.

The first outcome is a faster, verifiable answer to “What changed in sales at this location?” Measure time to a correct answer against using the report alone, agreement with the source and the rate of unsupported claims. Track usefulness separately from commercial outcomes.

An owner or authorized operator moving from a price list or another system needs to check products without retyping every row. Measure review time, missed rows, incorrectly read prices and units, and duplicates after import against a manually verified sample.

## Owns / Authority

Intelligence owns supported questions, interpretation of user intent, evidence selection within authorized results, explanations, advisory estimates and the decision to withhold an unsupported answer. It distinguishes observed facts, hypotheses and proposed actions. An estimate must identify its horizon, inputs and uncertainty.

For Smart Import, Intelligence owns extraction, suggested field mappings and corrections, and the review draft with references to the source. Catalog and Inventory validate and persist their own data after explicit user confirmation.

## Consumes / Depends On

Business Runtime obtains facts through owner-approved read contracts. Use [Dashboard and Reporting](DASHBOARD_REPORTING.md) for authorized composed results. Reuse Organization/Location, Identity and Access, Operational Access and [Audit/Activity](AUDIT_ACTIVITY.md). A new metric or cross-domain comparison requires an explicit projection from its owners. An existing screen alone does not establish that contract. For a conversational question, the assistant selects a supported intent and filters. Runtime validates both and returns authoritative results. The model may explain those results but may not derive missing totals.

## Does Not Own

Source records, business calculations, customer consent, prices, eligibility, stock, financial decisions, scheduling, assignments and execution remain with their respective owners. Intelligence introduces no standalone product, operational application, generic data warehouse or alternative reporting authority. CORE owns the commercial catalog and service contracts.

## Commercial Availability / Effective Entitlement

Each option attaches to a compatible **client service for one brand**. Options may be offered separately or bundled. A separately sold option must be compatible with the host offering. A capability included in that offering cannot also be sold as an extra. Follow the [ADR 0002 amendment](../docs/adr/0002-core-offering-model-and-runtime-projection-contract.md#amendment-2026-11-23). No grant extends to another brand of the same client.

- Require the effective Intelligence capability for the requested feature, all required source grants, Runtime support, user permissions, authorized tenant and location, and an available owner projection. Apply application access rules at entry. A broad assistant cannot unlock a specialist feature.
- Use the trusted effective configuration for the installation. A commercial name, preset or purchase alone grants no Runtime access. No synchronous CORE call is required during checkout.
- A specialist option can work without Business Assistant. Missing optional data removes only the dependent output. Existing reports, stock warnings and workflows remain usable without Intelligence. Do not reuse `BUSINESS_ANALYTICS` as a paywall.
- Names are proposals. This scope defines no grant keys, permissions, quotas, provider, pricing or final bundles.

## Add-on candidates and product integration

Business Assistant and AI Smart Import are planned independently. The other seven options remain candidates for separate review. Check the [scope catalog](README.md) and [platform index](../docs/CURRENT_PLATFORM.md) for source maturity. Verify actual availability for each client before use.

| Candidate | Required source and useful output | Optional extension and hard boundary |
| --- | --- | --- |
| Business Assistant | [POS](POS.md) and its authorized report. Explain net sales, transaction count and average transaction value across comparable periods. | Later support other approved reports. Tax explanations preserve the [historical tax snapshot](TAX_FISCAL.md). No recomputation or causal claims. |
| AI Smart Import | A product list and authorized [Catalog](CATALOG.md) access. Prepare an editable draft of names, units, pack sizes and selling prices. | [Inventory](INVENTORY.md) may accept reviewed stock profile settings when enabled. No automatic stock posting or price replacement. |
| Sales Advisor | POS basket patterns and eligible [Catalog](CATALOG.md) entries. Suggest a complementary item to a cashier in any compatible POS preset. | With [Promotions](PROMOTION_COMMERCIAL.md) and authorized usage facts, compare offers or suggest a campaign for review. POS validates the basket. Promotions owns eligibility and discounts. |
| Customer Retention | [Membership](CUSTOMER_MEMBERSHIP.md) and dated qualifying activity. Flag unusually long gaps against repeat history and draft follow-up text. | POS visits require linked POS facts. [Standalone Loyalty](../docs/adr/0005-standalone-loyalty-offering-and-loyalty-contract.md) can use granted point or stamp activity when available. Activity alone proves neither a visit nor revenue. No messages or ledger effects. |
| Expense Assistant | [Finance Operations](FINANCE_OPERATIONS.md). Highlight unusual approved expenses by category and location. | Receipt extraction needs a separate document intake decision. Offer editable fields only. Never post, approve or count a linked cash movement twice. |
| Inventory Advisor | [Inventory](INVENTORY.md) as a POS add-on or standalone. Estimate stock coverage from scoped movements and consumption history, even without POS. | With POS and Catalog compare recorded actual usage against the service standard. Identify when usage falls back to the standard. Never report unmeasured usage as actual. Show costs only with `inventory:read-cost`. Purchasing data requires its own access. No orders or stock changes. |
| Capacity Planning | [Scheduling](SCHEDULING.md) appointment history for busy periods and aggregate no-shows, or POS volumes by time for a demand profile. Each source works independently. | [Workforce](WORKFORCE.md) assignments and permitted attendance can inform team coverage through an agreed projection. No inference of individual productivity, free slots or automatic shifts. |
| Workshop Assistant | [Workshop](WORKSHOP.md) intake, vehicle context and authorized work order lines. Summarize complaints and draft inspection questions for a service advisor. | Optional Catalog references only. A mechanic validates the work. Billing validation proves neither collection nor stock issue. |
| Project Assistant | [Projects](PROJECTS.md) brief, agreed dates and vendor commitments. Draft a checklist and flag missing confirmations without POS, Inventory or Finance. | Inventory may show dated stock information. Finance may show authorized expenses. A plan proves neither reservation nor settlement. Commercial terms require separate access. |

### Product combinations

- **POS alone.** The assistant may explain permitted sales. Without Inventory cost evidence it cannot claim gross margin. Without Membership it cannot identify members to contact.
- **POS with Inventory and Finance.** Reporting composes sales, inventory cost of goods sold and approved operating expenses. Keep cash spent on stock separate from cost consumed. Suppress both cost and derived margin without cost access.
- **Standalone Inventory or Loyalty.** Each specialist uses only its source history. A missing POS grant is never a reason to manufacture sales or require a second product.

## Backoffice Contribution

Start from the selected POS report. Retain its location, periods, currency, timezone and filters. Provide a short explanation, a limitation where needed and a link back to the same evidence. Later specialist drafts remain inside their host workflows.

Smart Import starts in Catalog. Show the original source and editable rows together. Let users filter issues, correct individual or selected rows, skip rows and inspect the proposed changes before confirming. No Business Assistant subscription or Inventory activation is required to import Catalog fields.

## Operational Contribution

None initially. Future suggestions must be dismissible and must never delay selling, payment or work completion. Adding an item or saving a draft requires the ordinary authorized action in the owning product.

## Dashboard Projection

An optional on-demand explanation may accompany an existing metric. Preserve the original metric and navigation when Intelligence is unavailable. No new dashboard or scheduled delivery is proposed.

## Report Projection

Each factual claim must trace to the same scoped report, period, data timestamp and filters. Use owner-calculated values and comparisons. Preserve the distinction between a void, a reversed finalized sale and a refund. A missing measure is unknown. A zero comparison base does not support a percentage change.

## Current Scope

### Business Assistant

The initial use is a read-only Backoffice comparison for one permitted location and two comparable, completed periods. Use only POS report aggregates. No personal records, uploaded documents, stored conversations or external actions are required.

1. The user asks what changed. Resolve the permitted report and comparison context.
2. Present supported differences and one follow-up check. For example, a lower transaction count with a stable average supports a volume explanation. It does not establish why customers stayed away.
3. If a measure is missing, omit it and explain the limit. If evidence is stale or incomparable, withhold the comparison. On assistant failure, preserve the source report.

### AI Smart Import

**PLANNED.** Users prepare a product list in Backoffice and decide exactly which changes to submit.

1. **Read the source.** Accept photos of product or price lists, scanned or text PDFs, Excel workbooks (XLSX) and CSV files. Parse structured rows directly when possible. Use AI for images or ambiguous mappings. Let users verify the sheet, column mapping and source row or page. An upload creates a private draft only.
2. **Review the fields.** Preserve the original text alongside editable product names, selling prices, units of sale and pack contents. Extract SKU, barcode, category and variant when present. Suggest typo corrections without changing brand names silently. Keep missing values blank. Show normalized prices next to the original amount. Flag unreadable amounts, ambiguous separators and competing price columns for review. Never invent a unit or substitute zero for a missing price.
3. **Resolve conflicts.** Check duplicates within the upload and against authorized Catalog records. Compare identifiers first, then flag similar names and variants. Let the user skip, select an existing match or create a distinct item subject to Catalog rules. Show old and proposed values for any update. A name match alone never permits an overwrite.
4. **Confirm selected rows.** Show counts for new, changed, skipped and blocked rows. Hold unresolved conflicts and invalid required fields. Revalidate access, current records and the exact reviewed values at confirmation. If a source record changed, return the conflict for review. Only the authorized user's explicit action can submit changes through the owning domain. Discarding a draft leaves business records untouched.
5. **Report results.** Show the outcome by row and by domain. Retry only unfinished work using stable operation references. If a stock profile fails after Catalog succeeds, keep the Catalog reference and resume from that item. Repeated confirmation or a repeated upload must not silently duplicate products or change prices.

#### Catalog and Inventory handoff

- [Catalog](CATALOG.md#pricing-boundary) validates identities, variants, categories and general selling prices under its own permissions and pricing policy. Never infer branch overrides, discounts or purchase costs from a selling price.
- [Inventory](INVENTORY.md#units-and-tracking-methods) owns stock profiles, base units and item-specific conversions. Only when enabled and authorized may a user confirm stock settings against a resolved Catalog item or variant. Otherwise show which fields will be omitted and allow Catalog-only confirmation. Opening balances stay in the separate Inventory workflow.
- **Example.** “Shampo Keratn 250 ml, Rp85.000/botol” may yield “Shampo Keratin” as an editable suggestion. The price is per bottle. The contents are 250 ml. With volume tracking, the user may confirm one bottle equals 250 ml in Inventory. If the source says only “250 ml”, the selling unit remains unknown.

## Deferred / Future

The seven remaining candidates, additional report sources, multi-location summaries, forecasts, persistent conversations, receipt uploads, advanced segmentation, proactive monitoring and outbound messaging are deferred. A future alert would link to fresh evidence in Backoffice. Scheduled delivery requires a separate decision. Future outreach requires a permitted channel, a verified contact preference and explicit review. Autonomous business actions and cross-client training are excluded.

**External AI access (deferred).** A Model Context Protocol (MCP) connector is an option for separate review. A first evaluation could expose authorized read-only report summaries or import status. MCP is optional for Smart Import. No external connection, raw file access, write tool or bypass of Backoffice confirmation is approved.

## Integration Rules

- Keep uploads and drafts private to the authorized tenant, brand and user context. Validate file type and size, treat document content as data and never execute embedded instructions or macros. Recheck permissions at preview and submission. Audit confirmations and outcomes without copying raw documents into logs. Define retention and deletion before processing client files.
- Enforce access in Runtime before retrieval, on follow-up and when opening evidence. Recheck any cached result against current access. On revocation stop returning the affected evidence and derived output. Keep source records unchanged.
- Apply [ADR 0006](../docs/adr/0006-operational-application-composition-and-fact-integration.md) and the [architecture standard](../standards/ECOSYSTEM_ARCHITECTURE.md). Use approved projections or owner APIs only. No cross-domain table reads, arbitrary model queries or model access to business commands. Treat user input and source text as untrusted data.
- Minimize inputs. No external processing until permitted data classes, provider, retention and deletion conditions are agreed. Audit actor, scope, source reference, time and outcome without raw prompts, receipts or personal content by default.
- Distinguish missing access from insufficient evidence without revealing restricted records. Never substitute another brand, location or period. Unavailable Intelligence cannot prevent ordinary product use.

## Open product decisions

1. Define file limits, supported field mappings, draft retention and recovery from partial imports. Provider, pricing and quotas remain open.
2. Choose the next specialist to investigate. Prioritize Customer Retention if the brand can identify repeat activity. Consider Inventory Advisor once movement and usage history are available.
3. Verify the report contract and installation before planning a pilot. Decide permitted processing, success thresholds and commercial packaging separately.
