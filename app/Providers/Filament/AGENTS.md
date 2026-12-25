# Filament Panel Providers

- Read root, `app/AGENTS.md`, and provider instructions first.
- This application registers Admin, Customer, and Merchant panel providers from `bootstrap/providers.php`. Preserve the distinction between panels.
- Inspect each panel's ID, path, authentication guard, middleware, login configuration, resources, pages, widgets, and access checks before modifying it.
- UI visibility is not authorization. Enforce permissions and tenant/merchant ownership in policies, queries, actions, and backend services as appropriate.
- For Merchant panel work, verify that records are scoped to the authenticated merchant/user relationship; do not rely only on a navigation filter.
- Avoid copying resources between panels without checking differences in permissions and data scope.
- Test panel access for allowed and denied roles, including cross-merchant access attempts where applicable.
