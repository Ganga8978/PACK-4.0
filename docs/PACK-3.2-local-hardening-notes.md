# PACK 3.2 local source hardening — implementation notes

Date: 2026-12-01

The following changes have been made to the working sanitized source tree at `/mnt/data/pack_audit/sanitized`. They are packaged in the companion source ZIP, but are **not yet imported into this GitHub repository** because the connected GitHub integration does not support binary archive upload.

## Changes made

1. Exclude the entire `gemini` SharedPreferences namespace from backup export. This prevents the Gemini API key from entering backup JSON.
2. Ignore legacy `gemini` preferences during restore so old backups cannot restore an API key.
3. Change preference restore from clear-and-replace to merge semantics, preserving preferences that are absent from older or partial backups.
4. Validate backup version and preference structure before applying the database restore.
5. Apply preferences only after the SQLite transaction completes successfully.
6. Disable automatic weekly export to shared Downloads. The explicit backup action in Settings remains available.

## Validation status

- Source-level review: completed for the modified methods.
- Static packaging check: confirmed the sanitized archive excludes `key.jks` and `signing.properties`.
- Android compile: **not run successfully**; Android SDK 35 / Build Tools 35.0.0 are unavailable in the local execution environment.
- Existing Java logic tests: **blocked before test compilation** by the same missing `aapt2` executable.
- Runtime restore tests: pending.
- CI APK: pending source import and successful GitHub Actions run.

## Important caveat

The current repository contains the CI workflow and audit documentation, not the full Android source tree yet. The source ZIP is a local working artifact. Do not treat the local code changes as merged or released until the source tree is imported and CI passes.
