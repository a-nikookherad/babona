# Finance Package Instructions

- Read repository, `app/`, and `app/Services/` guides first.
- Namespace: `Finance\\`; package root: `app/Services/Finance`; source: `src/`.
- The package exposes a `FinanceService` composed from wallet, account, transaction, and balance traits, with its own provider and migrations.
- Inspect models, repositories, exceptions, traits, observers, migrations, and all callers before changing financial behavior.
- Treat balances and transactions as ledger-like data: preserve atomicity, exact decimal/integer money representation, explicit units, and auditable state transitions.
- Never use floating-point arithmetic for monetary amounts unless an existing, verified domain contract explicitly requires it; prefer the established database precision and money conventions.
- Do not silently change wallet semantics, account types, transaction signs, balance recalculation, or date/calendar handling.
- Add tests for insufficient credit, concurrent/duplicate operations, balance consistency, and transaction rollback as appropriate.
