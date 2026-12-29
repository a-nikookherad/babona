# Taggable Package Instructions

- Read repository, `app/`, and `app/Services/` guides first.
- This local package uses the `Imanghafoori\\Tags\\` namespace and provides temporary-tagging behavior plus helper functions.
- Inspect the package implementation and the root dependency/autoload configuration before changing tag semantics.
- Do not confuse temporary tags with permanent product taxonomy or categories. Preserve existing pivot/table and query behavior.
- Check every model using the package trait and add tests for attach/detach/query behavior before modifying internals.
