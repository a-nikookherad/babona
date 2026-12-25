# Database, Migrations, Factories, and Seeders

- Read repository and application instructions first.
- Treat migrations as long-lived deployment history. Do not edit an already-applied migration to change schema; create a new forward migration unless explicitly directed otherwise for a disposable pre-release database.
- Inspect related models, package migrations, foreign keys, indexes, factories, seeders, observers, and query patterns before changing schema.
- The application loads migrations from some local packages through their service providers. Check package-specific migration loading to avoid duplicate or missing schema.
- Preserve referential integrity and transaction boundaries. Avoid destructive rollback assumptions and unbounded data migrations.
- Do not use production credentials or data in tests. Verify `phpunit.xml` database configuration before running tests; it currently names the database `babona`, so do not assume test isolation.
- Seeders must be deterministic and safe to rerun where practical. Never seed real customer details, credentials, or invented legal/company information.
