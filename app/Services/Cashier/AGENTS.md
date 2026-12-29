# Cashier Package Instructions

- Read repository, `app/`, and `app/Services/` guides first.
- Namespace: `Cashier\\`; package root: `app/Services/Cashier`; source: `src/`.
- Root Composer includes this directory as a local path repository; package provider discovery is declared in its `composer.json`.
- The package currently contains invoice/order orchestration, payment/order/campaign traits, models, DTOs, and an invoice responsibility pipeline. Inspect the concrete implementation and callers before extending it.
- `CashierService::createInvoice()` currently has TODO steps around total-price validation, wallet credit sufficiency, external payment handoff, and per-merchant totals. Do not treat these as implemented merely because the method exists.
- For checkout/payment changes, trace basket ownership and state, invoice/order creation, idempotency, transaction boundaries, amount/currency units, payment initiation, callback signature/verification, finalization, duplicate callbacks, refunds, and failure recovery.
- Never mark an order paid based only on a client redirect or unverified callback. Do not log card/payment secrets.
- Add tests for duplicate requests/callbacks, invalid transitions, amount mismatches, and rollback behavior where relevant.
