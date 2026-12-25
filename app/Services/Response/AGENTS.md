# Response Package Instructions

- Read repository, `app/`, and `app/Services/` guides first.
- Namespace: `Response\\`; package root: `app/Services/Response`; source: `src/`.
- This is a local Composer package with a service provider. Inspect its actual response contracts/helpers and callers before changing it.
- Keep response formats consistent with existing API/client contracts. Do not leak exception messages, stack traces, SQL, secrets, or internal model attributes.
- Avoid broad response-shape changes; search frontend and API consumers and add contract tests when changing serialized output.
