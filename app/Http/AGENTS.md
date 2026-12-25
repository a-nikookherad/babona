# HTTP Layer Instructions

- Read root and `app/AGENTS.md` instructions first.
- Trace route registration from `bootstrap/app.php` before debugging a controller. A route file existing on disk does not mean Laravel loads it.
- Keep controllers focused on request/response orchestration. Reuse domain/application services for business workflows.
- Validate request data at the boundary and authorize every sensitive operation server-side.
- Preserve middleware order, session/auth guard behavior, CSRF protection, locale handling, and route names used by views or redirects.
- Do not change public URLs or route names casually; search callers and tests first.
- Avoid debug statements (`dd`, `dump`, `var_dump`) and never return internal exception details to public users.
- For public pages, verify view paths, asset references, localization, and empty/error states.
