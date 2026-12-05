# Validation / Validación

Application version: **0.3-demo**. Recorded validation: **2 December 2026**. Showcase prepared: **4 December 2026**.

## Recorded results

- `testDebugUnitTest`, `lintDebug` and `assembleDebug` completed successfully.
- **8 unit tests passed:** distance conversion/input validation, example range calculation, decimal parsing, demo marker interpolation and coordinate validation.
- **No blocking Android Lint errors** in the validated build. Version/style/backup recommendations remain.
- APK debug signature verified using Android apksigner.
- Functional checks passed on an Android 15 Pixel Tablet emulator: split home screen, map on Home/Trip/Range, separate speed/RPM instruments, coordinate search and destination selection, actual playback/pause of the included audio, and night theme.
- Device-location permission denial and approval were exercised. The Pixel Tablet AVD profile has GPS disabled, so it was not used to claim GPS reception.
- A separate GPS-enabled AVD delivered synthetic coordinates to the application and updated the marker. This is a software integration check, not a measurement of physical GPS accuracy.

## What has not been established

Physical tablet/vehicle behavior, OBD compatibility, radio/audio hardware integration, thermal stability, visibility in direct sunlight, long-duration operation, every supported Android version, every audio format/document provider, all geocoding providers, TalkBack or enlarged-font accessibility.

Instrument values and saved trip statistics are still a simulation. The map's initial route is a demonstration, not a navigation route calculated for driving.

## Build identity

Package: `com.carapp.dashboard` · version code: `3` · min SDK: `26` · target SDK: `35`.

SHA-256 for `CarApp-0.3-demo.apk`:

```text
5094BD562F1A49973E208F04E5FE90CF39CBE47D47D76C49B1B4580C6B25C59F
```

This page summarizes existing validation records. It does not claim a new hardware test or a fresh test run on the showcase publication date.
