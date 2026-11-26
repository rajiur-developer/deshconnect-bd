# AGENTS.md

## Project backend

DeshConnect uses **Supabase** for authentication, PostgreSQL data, and private/public Storage, with **Cloudflare R2** for public media when configured.

- Do not add InsForge SDK, auth, database, or storage dependencies.
- Preserve the existing Supabase project, database records, Auth users, RLS policies, and Storage buckets.
- Do not change authentication flows or database schemas unless the task explicitly requires it.
- Some service modules and compatibility adapters still have legacy `insforge` names, but their current database implementation calls Supabase. Do not delete or rename them without migrating every importer and verifying the build.
- `NEXT_PUBLIC_INSFORGE_URL` is retained only as an optional legacy image-host setting while old stored image URLs may exist. It is not used for authentication or database requests. Do not remove its image compatibility until legacy URLs have been migrated and checked.
- New public media should use the existing R2 upload flow when configured, otherwise Supabase Storage. Private attachments must remain in private Supabase Storage with the existing access controls.
- Keep the UI, routes, server actions, data contracts, and current design unchanged when doing backend cleanup.
- Never delete the legacy cloud project or its stored objects as part of a source-code cleanup. Verify backups and migrate any remaining assets first.

## Development checks

Run `npm run typecheck`, `npm test`, and `npm run build` after code changes when the environment permits.
