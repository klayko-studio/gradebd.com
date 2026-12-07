# Directus content snapshot

Raw export of the live gradebd.com Directus content, taken 2026-12-05 through the
Directus items API (`GET /items/<collection>?limit=-1`), one file per collection.

- `_files-metadata.json`: file records only (name, title, alt text, size, focal point).
  The image binaries (about 240 MB) are not in git.
- Not included: `enquiries` (customer messages), users, tokens, folders, the schema.
  The schema is declared in `scripts/directus/model.mjs`.
- This differs from `src/content/*.json`, which is the original seed. Moderators have
  edited the live CMS since, so this snapshot is the current state.
- Rows reference images by Directus file id; look the id up in `_files-metadata.json`.
