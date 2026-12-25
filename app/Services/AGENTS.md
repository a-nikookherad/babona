# Embedded Service Packages

- Read root and `app/AGENTS.md` first, then the package-specific guide for the package being changed.
- Each directory under this folder is a local Composer package. Inspect its `composer.json`, PSR-4 namespace, dependencies, service providers, contracts, migrations, and package tests before editing.
- Keep package-specific business rules inside the package that owns them. Cross-package calls should use existing contracts/facades/services where available; avoid circular dependencies.
- Do not assume Laravel auto-discovery is sufficient: confirm the package is listed as a root path repository, required by the root Composer manifest, and has the expected provider registration.
- Package migrations are loaded by providers in some packages; inspect provider boot methods before changing migration behavior.
- A contract/interface is not proof of implementation. Check concrete classes and integration paths.
- Keep package Composer constraints compatible with the root application's PHP/Laravel constraints. Dependency changes require explicit justification.
- Do not move package code into `app/` or merge packages without an explicit architectural task.
