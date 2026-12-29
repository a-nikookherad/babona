# Loyalty Package Instructions

- Read repository, `app/`, and `app/Services/` guides first.
- Namespace: `Loyalty\\`; package root: `app/Services/Loyalty`; source: `src/`.
- The package contains campaign/tier models and provider/event wiring, but the current `LoyaltyService` class is empty. Do not infer a complete loyalty workflow from the presence of entities, observers, or migrations.
- Trace campaign eligibility, pricing/discount effects, wallet/finance interactions, expiry, usage limits, and order lifecycle before changing behavior.
- Avoid granting points, discounts, or wallet credit from untrusted client input. Make award/reversal operations atomic and idempotent.
- Preserve explicit relationships and event semantics. Add tests for eligibility boundaries, duplicate awards, expiry, reversals, and concurrent use where applicable.
