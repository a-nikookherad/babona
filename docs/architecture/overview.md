# Babona — Architecture Overview

## Status and scope
This document describes repository structure observed on the `master` branch during the documentation pass. It is not a claim that every described component is operational or production-ready. Confirm current code before relying on it.

## Technology baseline
- PHP requirement in root `composer.json`: `^8.2`.
- Laravel framework: `^12.0`.
- Filament: `^3.3`.
- Frontend build: Vite, Tailwind CSS 3, and JavaScript modules.
- Jalali date support is included through `morilog/jalali` and `mokhosh/filament-jalali`.
- Several application capabilities are packaged as local Composer packages under `app/Services`.

## Runtime composition
- Laravel bootstrap: `bootstrap/app.php`.
- Provider registration: `bootstrap/providers.php`.
- Route definitions are stored in `routes/`.
- HTTP controllers and middleware are under `app/Http`.
- Eloquent models are under `app/Models`.
- Filament panel providers are under `app/Providers/Filament`.
- Repository/infrastructure code exists under `app/Infrastructure`.
- Local packages are under `app/Services`; each package has its own Composer manifest, namespace, and provider declarations.

## Filament panels
The provider registry includes:
- Admin panel — ID `admin`, path `admin`.
- Customer panel — ID `customer`, path `customer`.
- Merchant panel — ID `merchant`, path `merchant`.

Each panel discovers resources/pages/widgets from its corresponding `app/Filament/{Panel}` directories. Panel registration and authentication middleware are not, by themselves, proof that every resource has correct authorization or merchant scoping. Verify policies, resource queries, actions, and model access checks for each change.

## Important routing observation
At the inspected revision, `bootstrap/app.php` passes an array to `withRouting(web: ...)` with the registrations for `routes/auth.php`, `routes/web.php`, and `routes/production.php` commented out. Therefore, the presence of these files does not establish that their routes are currently active. This is recorded as a high-priority runtime observation, not changed by this documentation work.

## Architecture style
The repository is a Laravel application with embedded local Composer packages and a set of repository/facade abstractions. It should not be described as a fully isolated modular monolith without further dependency and runtime analysis. Use existing package boundaries where they are real, and avoid adding new layers without a concrete reason.

## Change strategy
1. Trace the end-to-end flow (route/panel → controller/page/action → service/repository → model/database → external integration).
2. Identify which package/domain owns the rule.
3. Preserve public contracts and persisted data semantics.
4. Implement the smallest cohesive change.
5. Test success, validation, authorization, failure, and retry paths relevant to the change.
6. Update this documentation only when verified architecture changes.
