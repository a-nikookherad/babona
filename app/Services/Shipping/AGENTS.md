# Shipping Package Instructions

- Read repository, `app/`, and `app/Services/` guides first.
- Namespace: `Shipping\\`; package root: `app/Services/Shipping`; source: `src/`.
- The package has a shipping model, service contract, provider, and migration loading. The current concrete `ShippingService` is empty while its interface declares order setup, cost calculation, carrier assignment, state, and stage operations.
- Treat shipping as incomplete scaffolding until each operation is implemented and connected to order/merchant workflows.
- Before implementing, establish the business rules and ownership model: who ships, who pays, how carrier selection works, what states/transitions are valid, how fees are calculated, and how multi-merchant orders are split. Do not invent these decisions.
- Keep carrier integrations behind explicit contracts and configuration. Protect credentials and validate webhook authenticity.
- Test state transitions, fee calculations, invalid transitions, merchant isolation, carrier failures, and retry/idempotency behavior.
