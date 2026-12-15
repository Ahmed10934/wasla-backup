# Wasla source backups

No site deploys from this repository. The backups contain source and artwork, not database rows, Supabase secrets, OAuth settings, or uploaded media.

- `pre-retention-tested` preserves `912e596`, the last build checked before the retention changes. It is a tested web demo, not a pilot-ready release. It predates the new icon.
- `main` preserves the newer source and the new artwork, including the original image at `assets/icons/icon-source.jpg`. It is a recovery candidate, not an approved release. Automatic verification-file deletion had not been verified at snapshot time.

## When a snapshot is known good

Check the deployed build, not only the commit. Check Google sign-in, mobile rendering, moderator-only access and the feature that changed. For verification, use disposable media and confirm playback and removal before calling the feature ready. Tag the exact production commit after those checks pass and keep the previous tested tag.

## Restore safely

Restore only the files needed from the tested tag onto a new branch in the production repository. Compare the diff with the current release, verify it in a preview, then merge through a pull request. Do not force-push the backup over the live branch. A code restore does not roll back database changes; review schema and storage changes separately.
