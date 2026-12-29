# Configuration Instructions

- Read repository and application instructions first.
- Keep environment-specific values in environment variables and expose them through Laravel config files. Do not call `env()` directly from application code.
- Never commit secrets, private keys, payment credentials, or production endpoints.
- When adding configuration, provide safe defaults where appropriate and document required environment variables without publishing their values.
- Check config caching behavior and all consumers before renaming configuration keys.
- Do not use configuration changes to silently disable security controls, middleware, logging protections, or payment verification.
