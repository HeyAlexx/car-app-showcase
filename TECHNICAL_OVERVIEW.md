# Technical overview / Resumen técnico

## Goal

Prototype an Android tablet interface for maps, media and vehicle information without binding its core behavior to one vehicle model. The first reference vehicle is a Hyundai Tucson 2011; the hardware connection is a later integration stage.

## Implemented decisions

| Area | Current implementation | Practical boundary |
|---|---|---|
| Interface | Kotlin and Jetpack Compose; wide split layout and stacked compact layout | Primary visual validation used tablet emulators |
| Maps | Bundled Leaflet 1.9.4 inside a WebView; HTTPS OpenStreetMap tiles | Online service, not offline navigation |
| WebView | Bundled page/scripts, HTTPS local origin, local file access disabled, no native JavaScript bridge | Place labels are inserted as text; visible map attribution retained |
| Location | Foreground LocationManager subscriptions and contextual permissions | GPS-enabled hardware/provider required; Android geocoder availability varies |
| Audio | MediaPlayer, asynchronous preparation and Android audio focus | Local playback pauses when the app leaves the foreground |
| Trip state | Simulated samples and private SharedPreferences persistence | GPS position does not convert simulated trip metrics into real telemetry |
| Vehicle profile | Initial vehicle metadata separated from map/audio/trip calculations | No OBD transport or vehicle capability discovery implemented yet |
| Verification | JUnit calculations/coordinate validation, Android Lint and emulator interaction checks | Not a complete accessibility, security or hardware qualification |

The project currently does not require a custom backend or a Car App account. External map tiles, optional geocoding and delegated route applications still use network services.

## Representative problems addressed

- Correcting a zero-height map container inside the Android WebView before accepting visual delivery.
- Separating simulated measurements from unavailable vehicle readings and real device location.
- Pausing simulated trip sampling and location subscriptions when the activity is not visible.
- Handling coordinate validation, permission denial and audio focus rather than assuming successful integration.
- Keeping device integration separate from a specific vehicle profile, so hardware validation can proceed incrementally.

## Development process

Requirements and visual references were iterated into an installable prototype with AI-assisted development using Codex. The public material documents behavior and decisions; it does not provide access to the implementation repository or application sources.
