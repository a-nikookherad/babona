# Domain Boundaries and Data Ownership

This is a working map based on the models, migrations, and package code inspected. It is deliberately conservative; it does not define business policies that are not encoded in the repository.

## Catalog
Observed entities include `Product`, `ProductDetail`, `Merchant`, and category-related Production package models/repositories.
- `products` stores catalog-level attributes such as slug, names, status, description, tax, and category reference.
- `product_details` stores merchant-linked product variants/details, including size, color, price, discount, discount expiry, and the user who added the record.
- `ProductDetail.merchant_id` is a key ownership boundary. Verify merchant scoping in every read and write path.
- Product status values include waiting, archive, published, and upcoming in the inspected migration/enum usage.
- Soft deletes are present on products and product details.

## Identity and merchant membership
- The `User` model contains profile/contact, role, locale, merchant reference, and blocked-state attributes.
- `User` and `Merchant` expose a many-to-many relationship through `user_merchant` with a pivot `role`.
- Do not assume the scalar `users.merchant_id` and pivot membership are interchangeable. Inspect the migration and business usage before choosing the source of truth.
- Do not assume a panel's authentication middleware alone enforces merchant-level data isolation.

## Basket and order/payment
- The `Basket` model belongs to the application layer and has a many-to-many relation to `ProductDetail` through `basket_product_details`.
- The Cashier package contains order/invoice/payment-related code.
- The inspected `CashierService::createInvoice()` leaves important payment and total-validation work as TODOs. End-to-end checkout, payment verification, order finalization, and refund behavior require separate verification.

## Shipping
- An application `Shipment` model exists, and a Shipping package exists.
- The package's concrete service is currently empty. The repository alone does not establish carrier integrations, shipping fee rules, delivery state transitions, or merchant responsibility.

## Finance and loyalty
- Finance contains wallet/account/transaction/balance service traits and models.
- Loyalty contains campaign/tier entities and observer/provider code, but its service class is empty.
- Verify the ledger effects, eligibility rules, and reversal behavior before describing points, discounts, or wallet credits as complete.

## Attachments
- Attachment package contains a polymorphic File model and service/provider wiring.
- Confirm visibility, storage disk, authorization, cleanup, and URL behavior before exposing attachments publicly.

## Owner decisions that must not be invented
Before implementing or documenting customer-facing commerce/compliance behavior, obtain authoritative product-owner answers for:
- Whether Babona sells as principal, operates a multi-vendor marketplace, or combines both models.
- Contractual seller identity and responsibility for invoices, pricing, product claims, stock, dispatch, delivery, returns, refunds, and customer complaints.
- Payment recipient, settlement/commission rules, refund authority, and payment-provider arrangements.
- Supported delivery regions, shipping methods, delivery estimates, and return logistics.
- Actual legal identity, contact channels, addresses, licenses/registrations, and privacy/data-retention policy.

When these are unknown, record them as open owner inputs; never fabricate them.
