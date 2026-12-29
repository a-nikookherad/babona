# Infrastructure and Repository Instructions

- Read repository and application instructions first.
- This directory contains infrastructure/repository adapters and facade-backed services; inspect namespaces and service bindings before adding another abstraction.
- Search all callers and the underlying model/package before changing a repository method or return shape.
- Keep persistence details out of HTTP and Filament presentation code where an existing repository/service boundary is already established.
- Do not assume repositories enforce authorization or merchant scoping. Verify query constraints and enforce access rules at the appropriate application boundary.
- Avoid N+1 queries and accidental unbounded result sets; preserve pagination and ordering contracts.
- Add focused tests for query filters, ownership constraints, and returned data shape.
