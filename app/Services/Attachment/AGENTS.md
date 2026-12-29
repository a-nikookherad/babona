# Attachment Package Instructions

- Read repository, `app/`, and `app/Services/` guides first.
- Namespace: `Attachment\\`; package root: `app/Services/Attachment`; source: `src/`.
- The package exposes an attachment service contract, storage-related traits, a File model/observer, and a provider that loads package migrations and binds the service.
- Trace storage disks, file metadata, polymorphic ownership, cleanup behavior, and all consumers before changing upload/delete logic.
- Validate file size, MIME/content, extension, ownership, and authorization on the server. Never trust a client-provided path or disk name.
- Do not expose private storage URLs or allow arbitrary path traversal. Preserve cleanup consistency when a parent entity is deleted.
- Test invalid uploads, ownership violations, missing files, storage failures, and deletion behavior.
