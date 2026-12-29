# Application Code Instructions

## Scope
Applies to application code under `app/`. Read the repository root `AGENTS.md` first and any more specific nested guide.

## Architecture
- The Laravel application namespace is `App\\`; local packages under `app/Services` use their own namespaces and package boundaries.
- Keep HTTP concerns in controllers/middleware/Form Requests, persistence mapping in Eloquent models, application orchestration in existing services, and admin interaction in Filament.
- Follow actual nearby conventions. Do not relocate classes or introduce a new architecture as part of an unrelated task.
- Inspect service-provider registration in `bootstrap/providers.php` and package auto-discovery before assuming a provider is active.

## Implementation
- Prefer dependency injection and explicit contracts over hidden global state when consistent with the codebase.
- Avoid fat controllers and duplicated business rules. Before adding a service, search for an existing service, facade, repository, trait, or package that already owns the behavior.
- Validate input at trust boundaries. Enforce authorization and resource ownership in backend code.
- Keep Eloquent relationships, casts, fillable/guarded fields, scopes, and serialization behavior consistent with the domain.
- Do not add a generic repository layer around straightforward Eloquent operations without a concrete reason.

## Safety
- Never weaken authentication/authorization, CSRF, validation, or tenant isolation to make a flow work.
- Do not expose model internals or sensitive attributes through API/resource serialization.
- Schema changes require a separate impact review and tests.
