# Application Service Providers

- Read root and `app/AGENTS.md` first.
- Provider registration is defined in `bootstrap/providers.php`; verify this list before assuming a provider runs.
- Keep `register()` focused on container bindings and `boot()` focused on framework bootstrapping, observers, gates, and event hooks.
- Avoid expensive database/network work during provider boot.
- Review duplicate bindings, package auto-discovery, event registration, observers, and gate definitions before changing provider behavior.
- Changes to providers can affect every request and every Artisan command; test bootstrapping and relevant flows.
