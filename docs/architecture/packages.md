# Local Package Map

The root Composer manifest declares local path repositories under `app/Services`. The package manifests use PSR-4 namespaces and Laravel provider auto-discovery metadata. Read each package's `AGENTS.md` before editing it.

| Package | Namespace | Observed responsibility / contents | Current caution |
|---|---|---|---|
| Cashier | `Cashier\\` | Basket-to-order/invoice orchestration, payment/order/campaign traits, invoice responsibilities and DTOs | `CashierService::createInvoice()` contains TODO steps for totals, wallet credit, payment handoff, and merchant totals. Do not claim checkout/payment is complete. |
| Finance | `Finance\\` | Wallet, account, transaction, balance behavior composed through traits | Financial state must remain atomic and auditable; inspect sign/unit/precision conventions before changes. |
| Shipping | `Shipping\\` | Shipping model, service contract, provider and migrations | Concrete `ShippingService` is empty while its interface declares operations. Treat as incomplete. |
| Loyalty | `Loyalty\\` | Campaign/tier models, provider and observer/event wiring | `LoyaltyService` is empty. Do not infer a complete rewards workflow. |
| Production | `Production\\` | Catalog/product/category and related repository/model behavior | Verify product publication, merchant ownership, inventory, and purchase eligibility at each caller. |
| Attachment | `Attachment\\` | File model, observer, storage/attachment service and contract | Verify authorization, storage disk, private/public access, and cleanup behavior. |
| Response | `Response\\` | Shared response package | Inspect actual contracts and consumers before changing response shapes. |
| Taggable | `Imanghafoori\\Tags\\` | Temporary Eloquent tagging helpers/traits | Temporary tags are not automatically equivalent to permanent catalog taxonomy. |

## Dependency and integration rules
- Check both root and package `composer.json` before changing package dependencies or namespaces.
- Check Laravel provider auto-discovery and `bootstrap/providers.php`; do not assume every package provider is active.
- Avoid circular package dependencies.
- Keep cross-package integration explicit and testable.
- Package presence, migrations, interfaces, and model classes are not evidence that the full business capability works.
