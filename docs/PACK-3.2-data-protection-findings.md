# PACK 3.2 — Data Protection Findings

Review date: 2026-12-01  
Scope: source inspection of `Backup.java`, `Db.java`, `Gem.java`, and `AndroidManifest.xml`.

## Finding 1 — Gemini API key is included in general preference backups

**Evidence**

- `Gem.java` stores the user's Gemini API key in the `gemini` SharedPreferences file under the key `key`.
- `Backup.prefsOut()` enumerates every file under `shared_prefs` and serializes every preference except the two names in `SKIP` (`guides` and `WebViewChromiumPrefs`).
- `Db.export()` includes `Backup.prefsOut(app)` in the exported JSON.
- Therefore the Gemini API key is included in the exported backup JSON.

**Risk**

The API key can be exposed when the user exports or shares a backup. The app also keeps a private copy of the same backup JSON for sharing.

**Required remediation before PACK 4.0 release**

- Exclude the entire `gemini` preference namespace from backup export, or at minimum exclude the `key` entry.
- Ensure backup import ignores legacy API-key entries rather than restoring them.
- Add regression tests proving that API keys never appear in exported backup JSON and are not imported from older backups.
- Consider a separate secure credential re-entry flow after restore.

## Finding 2 — Automatic weekly backup writes sensitive data to shared Downloads

**Evidence**

- `TodayActivity` calls `Backup.autoWeekly()` when the app opens.
- `Backup.autoWeekly()` calls `Backup.write()` after seven days.
- `Backup.write()` writes the complete exported JSON into `Downloads/Pack/Pack-backup-latest.json` using the MediaStore Downloads collection.
- The same JSON is also copied into the app's private files for the share-to-Drive flow.

**Risk**

The backup contains health, food, financial, location/trip, and preference data. Writing it automatically to a user-visible shared Downloads location creates a larger exposure surface than app-private storage. The export is plain JSON, not encrypted.

**Required remediation before PACK 4.0 release**

- Do not silently place unencrypted full backups in shared Downloads.
- Keep scheduled backups app-private and protected by Android app sandboxing, or implement authenticated encryption with a user-controlled recovery secret.
- Make external export a deliberate user action with a clear explanation of what data is included.
- Add tests for backup scope, encryption/format, and restore behavior.

## Finding 3 — Backup import clears and replaces preference namespaces

**Evidence**

- `Backup.prefsIn()` obtains each namespace from the imported JSON and creates an editor with `.clear()` before restoring values.

**Risk**

Importing an old or partial backup can erase current values in any included preference namespace. A malformed or incomplete backup may therefore cause unexpected settings loss.

**Required remediation before PACK 4.0 release**

- Validate the entire backup schema and version before writing anything.
- Restore transactionally where possible; otherwise stage and validate all preference/table changes before applying.
- Use explicit merge/replace semantics and confirm destructive replacement with the user.
- Add interrupted-import and malformed-backup tests.

## Release gate

These are source-level findings, not claims of an exploit or confirmed data exfiltration. They should be fixed and regression-tested before PACK 4.0 is treated as a production release.
