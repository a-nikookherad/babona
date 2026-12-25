# Verified Technical Observations and Open Verification

This list records observations from a read-only inspection of the repository's `master` branch. Re-check each item against the target branch before acting.

## High-priority observations
1. **Route registration:** `bootstrap/app.php` currently comments out `routes/auth.php`, `routes/web.php`, and `routes/production.php` in the `withRouting(web: ...)` array. The route files exist, but are not registered through those entries.
2. **Test coverage configuration:** `phpunit.xml` comments out conventional Unit and Feature suites and enables a `production` suite located at `app/Services/Production`.
3. **Test database safety:** `phpunit.xml` sets `DB_DATABASE=babona`. Do not run migrations, refreshes, or destructive test commands until the effective environment/database target is confirmed to be isolated.
4. **Shipping implementation:** `ShippingService` is empty despite an interface with methods for order setup, cost calculation, carrier assignment, state, and stage.
5. **Loyalty implementation:** `LoyaltyService` is empty despite the presence of campaign/tier entities and related provider/observer code.
6. **Checkout/payment completeness:** `CashierService::createInvoice()` contains TODO comments for total-price validation, wallet-credit sufficiency, payment handoff, and merchant totals.

## Additional areas requiring verification
- Confirm all panel resources/actions enforce authorization and merchant-level data scoping on the server.
- Confirm product publication status, availability/stock, pricing, tax, discount expiry, and merchant ownership are enforced consistently in storefront, basket, and checkout paths.
- Confirm payment callbacks are authenticated, amount-checked, idempotent, and safe against replay.
- Confirm order cancellation, partial/full refunds, returns, and finance ledger reversals are implemented and tested.
- Confirm attachment access controls, storage visibility, and deletion cleanup.
- Confirm actual route/view linkage and public page content before launch.
- Confirm test suites cover the main storefront, merchant panel, customer panel, admin panel, order/payment, shipping, finance, and loyalty flows.

## Handling
- Do not silently fix these findings during unrelated tasks.
- For each finding, verify current state, describe business/security impact, propose a minimal fix, and obtain approval where behavior or product policy changes.
- Update this document when a finding is fixed or disproven, including the relevant commit or test evidence.
