# Eloquent Model Instructions

- Read the root and `app/AGENTS.md` guides first.
- Models represent persisted state and relationships; do not turn them into controllers or broad workflow coordinators.
- Before changing a model, inspect its migrations, factories, seeders, casts, observers, policies, scopes, relationship callers, and serialization usage.
- Preserve explicit relationship foreign keys and pivot semantics; this codebase has custom relationship definitions in several places.
- Treat fillable/guarded, hidden attributes, casts, soft deletes, and event hooks as security and data-integrity contracts.
- Do not assume that a model property or relationship is populated in every query; inspect eager-loading and query paths.
- Add/update model and feature tests for changes to persistence behavior. Do not rewrite existing migrations unless explicitly authorized.
