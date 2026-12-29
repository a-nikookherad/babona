# Repository Agent Instructions

## Project facts
- This is a Laravel 12 application. The root Composer manifest currently requires PHP `^8.2`, Laravel `^12.0`, and Filament `^3.3`. Do not silently raise the minimum PHP version or assume a newer framework API.
- The repository contains a Laravel application plus local Composer packages under `app/Services/*`. These packages are part of the application architecture and have their own PSR-4 namespaces and service providers.
- The frontend uses Vite, Tailwind CSS 3, and JavaScript modules. Filament is used for separate Admin, Customer, and Merchant panels (provider registrations are in `bootstrap/providers.php`).
- Domain behavior is distributed across Eloquent models, HTTP controllers, Filament panels, local packages, and repository/facade classes. Trace the existing flow before changing it.

## Mandatory workflow
1. Read this file and every applicable nested `AGENTS.md` before editing.
2. Inspect the current branch, working tree, relevant code, tests, migrations, and callers. Do not infer behavior from class or directory names alone.
3. State the smallest viable implementation plan for non-trivial work. Identify affected domains, data contracts, compatibility risks, and tests.
4. Preserve established behavior unless the task explicitly asks to change it. Avoid unrelated refactors, broad formatting, dependency upgrades, and speculative abstractions.
5. Prefer the simplest design that fits the existing code. Apply SOLID, separation of concerns, and clear domain boundaries pragmatically; do not introduce layers merely to satisfy a pattern.
6. Use Form Requests for substantial HTTP validation when consistent with nearby code; keep controllers focused on HTTP orchestration. Reuse existing services/repositories/DTOs where they are genuinely established.
7. Follow the local package's namespace, Composer autoloading, service-provider, migration, and testing conventions when working under `app/Services/*`.
8. Never assume a feature is complete because its model, interface, route, or Filament resource exists. Trace the complete runtime path and label findings as implemented, partial, stubbed, or unverified.
9. Add or update tests for behavior changes. Do not weaken, delete, or disable tests to make a change pass.
10. Run focused tests and relevant static/format checks when the environment permits. Report commands not run and why.

## Data and database safety
- Treat migrations and persisted data as compatibility contracts. Do not rewrite deployed migrations, drop/rename columns, truncate tables, or run destructive database commands unless explicitly authorized.
- Before schema changes, inspect all reads/writes, relationships, factories, seeders, casts, indexes, constraints, and package migrations.
- Do not use production data for tests. Never assume the configured test database is isolated: inspect `phpunit.xml` and environment configuration first.
- Do not put secrets or real personal/customer data in source code, fixtures, logs, or documentation.

## Configuration and security
- Do not hardcode environment-specific URLs, credentials, API keys, payment secrets, or business/legal claims. Read configuration through Laravel config; `env()` belongs in config files.
- Preserve authentication, authorization, CSRF, validation, ownership checks, and tenant boundaries. Do not bypass middleware or policies for convenience.
- Treat payment, wallet, order, inventory, merchant, and customer data as security-sensitive. Verify authorization on the server, not only in UI visibility.
- Do not expose debug output, stack traces, secrets, or internal identifiers in public responses.

## Project-specific cautions verified in the repository
- `bootstrap/app.php` currently passes an array to `withRouting(web: ...)` whose `web.php`, `auth.php`, and `production.php` entries are commented out. Do not assume those route files are active. Route activation is a separate, potentially high-impact runtime change and must be explicitly requested.
- `phpunit.xml` currently enables a `production` suite under `app/Services/Production`; the conventional `tests/Unit` and `tests/Feature` suites are commented out. Inspect the actual test setup before claiming broad test coverage.
- The embedded `ShippingService` class is currently empty while its interface declares operations. `LoyaltyService` is also currently empty. Treat these as incomplete scaffolding, not functioning business capabilities.
- `CashierService::createInvoice()` contains TODO/incomplete payment and total-validation steps. Do not claim checkout/payment completion without tracing the entire flow.
- User-facing legal, merchant, payment, refund, shipping, and privacy behavior must reflect verified product decisions and applicable law. Never invent business facts, policies, addresses, licenses, or compliance status.

## Definition of done
- Relevant nested instructions were followed.
- The change is limited to the requested scope and preserves unrelated behavior.
- Tests/checks and any limitations are reported accurately.
- Documentation distinguishes verified facts from assumptions and open owner decisions.
- Final summary lists changed files, behavior, tests, risks, and follow-up work.
