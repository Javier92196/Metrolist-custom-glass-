# Metrolist 14.2.0 — Glass Welcome customization

This is a community-style source customization based on the uploaded Metrolist 14.2.0 source archive. It is not an official Metrolist release.

## Included in this first implementation

- Reworked the first-run welcome feature area in `EditorialOnboarding.kt`.
- Added a lightweight Liquid Glass-inspired hero panel using the active Material 3 color scheme, translucent surfaces, a subtle gradient, rounded geometry, and a thin highlight border.
- Added a short entrance fade/scale using the app's existing Material motion scheme.
- Kept the existing onboarding state machine and all original setup actions intact: migration, crash-report choice, notification permission, language/lyrics settings, playback preferences, login, and backup restore.
- Avoided runtime blur and continuous infinite animations in this welcome panel to keep the effect inexpensive on lower-end phones.

## Build verification

A compile was attempted with:

```bash
bash gradlew :androidApp:compileDebugKotlin --offline --no-daemon
```

The build could not start because the Gradle wrapper distribution (`gradle-9.9.3-bin.zip`) was not cached and this environment could not resolve `services.gradle.org`. Therefore this archive is **source-modified but not build-verified**. Please compile it in an environment with Gradle distribution access before installing it.

## Source of truth

The Android project was modified from `Metrolist-14.2.0.zip`. The supplied `.tar.gz` is an alternate source archive, and `metrolist-altstore.json` describes an iOS AltStore IPA release; it is not the Android build configuration.
