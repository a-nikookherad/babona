# Production / Catalog Package Instructions

- Read repository, `app/`, and `app/Services/` guides first.
- Namespace: `Production\\`; package root: `app/Services/Production`; source: `src/`.
- Root Composer declares this as a local package and its dependencies include Response, Attachment, and Taggable packages. Inspect its own Composer manifest, provider(s), models, repositories, migrations, observers, and tests before edits.
- Search for callers in the Laravel application and Filament panels; this package appears to own product/category/catalog persistence and related repository behavior.
- Keep catalog rules (product state, category relationships, merchant ownership, product details) consistent across storefront, basket, admin, and merchant workflows.
- Do not assume every product is public, purchasable, in stock, or owned by the current merchant. Verify status and authorization at each boundary.
- Avoid changing SKU/slug, soft-delete, tag, attachment, or category semantics without checking dependent code and data.
