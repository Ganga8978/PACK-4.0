# PACK 3.2 → PACK 4.0: Initial Source Audit

Audit date: 2026-12-01  
Input: user-supplied `Pack-3.2-project.zip` and `Pack-3.2.apk`

## Verified project facts

- Android application ID: `com.pack.today`
- Manifest version: `3.2`, version code `27`
- Minimum SDK: 29; target SDK: 35
- Build system: custom shell script (`build.sh`), not Gradle
- Java source: 17,238 lines across the supplied source tree
- The archive contains Java source, Android resources, local food data, a Java test harness, WireGuard and ZXing dependencies, documentation, and build scripts.
- The manifest declares launcher entry points for Today, Calories, Money, Rides, Browser, and VPN. It also declares internal activities for Food, Insights, Money Insights, Fuel, Patterns, Gym, Setup, Coach, Sleep, Wallet, Import, Problems, and Settings; plus share handling, a ride location service, VPN service, reminders receiver, and Today widget.
- The README describes itself as Pack 1.0 despite the manifest identifying version 3.2. This documentation drift needs correction.
- The build script expects Android SDK 35 at `$HOME/sdk` by default, including Build Tools 35.0.0.

## Local verification result

Attempted the supplied test/build entry point:

```sh
bash tools/test.sh
```

Result: blocked before Java compilation because `/home/oai/sdk/build-tools/35.0.0/aapt2` is not installed in the current build environment. No test pass or APK build is claimed.

## Security and release blockers

- The source archive contains `key.jks` and `signing.properties`. They must never be committed to this public repository.
- The supplied signing material must be treated as exposed. Do not use it for a release build or publish its contents.
- A new signing identity will not normally update an already-installed PACK 3.2 app. Before issuing an upgrade APK, decide how existing app data and signing continuity will be handled. Do not advise users to uninstall the existing app as a casual workaround.
- The APK must be rebuilt and verified from the audited source before calling it a PACK 4.0 release.

## Initial module inventory

The manifest and source tree indicate these functional areas:

- Today dashboard and widget
- Calories, food logging, food search, food editing, scanning, nutrition data
- Coach, plans, training, gym, health/lab data, sleep, problems, insights, patterns
- Money, wallet, money insights, statement/import/share-in
- Rides, fuel, location service
- Browser and VPN
- Setup, settings, reminders, backup, shared UI/base components

This is an inventory, not a feature-completeness assessment. Each module still requires source-level review, runtime validation, and regression tests.

## Next engineering sequence

1. Securely stage the source tree in this repository, excluding signing files, generated build output, APKs, and secrets.
2. Reproduce the Android SDK 35 build in CI and run the existing Java test suite.
3. Audit database schema, migrations, backup/restore, permissions, background work, and failure handling.
4. Establish a PACK 4.0 baseline with versioning and release signing designed before feature work.
5. Upgrade modules in small reviewable increments, retaining existing behavior unless a change is explicitly approved.
6. Add cross-module intelligence only after data ownership and deterministic calculation boundaries are clear.
7. Run regression tests and produce a signed APK only with an approved, secure signing path.

## Current status

Repository scaffold exists. This audit is committed as a planning artifact. The PACK 3.2 source tree has not yet been imported into this repository, and no PACK 4.0 APK has been built.
