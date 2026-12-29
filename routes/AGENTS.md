# Route Definition Instructions

- Read repository root and applicable application guides first.
- Route files are only active when registered by `bootstrap/app.php` or another explicit route provider. Verify registration before assuming a route is reachable.
- At the time this guide was written, `bootstrap/app.php` had the `web.php`, `auth.php`, and `production.php` entries commented out. This is a verified configuration observation, not permission to uncomment them.
- Before adding or changing routes, inspect route names, prefixes, middleware, guards, bindings, controller methods, view references, and callers.
- Keep public, authenticated, admin, customer, and merchant routes separated according to established boundaries.
- Never remove authentication, authorization, CSRF, throttling, or ownership middleware to make a route work.
- Preserve named-route compatibility and test both successful and denied access.
