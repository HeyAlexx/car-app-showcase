# Car App

**Android tablet dashboard prototype featuring maps, local audio and simulated trips.**

[Español](README.md) · [Download demo APK](https://github.com/HeyAlexx/car-app-showcase/releases/tag/v0.3-demo) · [Technical overview](TECHNICAL_OVERVIEW.md) · [Validation](VALIDATION.md)

![Vehicle and audio on the left, interactive map on the right](assets/home.png)

Car App explores a readable tablet interface that brings together maps, media and vehicle information. Version 0.3 is an evaluation prototype: maps and local audio work, while vehicle instruments and trip statistics remain simulated.

This is a **portfolio showcase**, containing documentation and screenshots. A demo APK is available through Releases. **Application source code is not published.** Car App is a working name.

## Implemented

- Interactive OpenStreetMap maps on Home, Trip and Range screens, with zoom, destination search and a vehicle marker.
- A split home screen: vehicle/media on the left and the map on the right, using approximately 55% of the main area.
- Permission-based foreground location, local audio playback, file selection and an included test melody.
- Separate speedometer/RPM instruments, persisted simulated trips and a sample range calculator.
- Icon navigation, device clock, connectivity indicator, night theme and quick actions.

Place-name search depends on the Android geocoder; coordinate search is also supported. Route directions are delegated to an external application.

## Current limitations

No OBD connection, real fuel/range measurements, radio integration, Spotify control, Android Auto, weather service, offline maps or built-in turn-by-turn navigation. No physical tablet or vehicle validation has been completed. The initial San José map is a labeled demonstration, not the user's current position.

![Simulated speed and RPM instruments](assets/dashboard.png)

## Try the demo

Download **CarApp-0.3-demo.apk** from the [latest release](https://github.com/HeyAlexx/car-app-showcase/releases/tag/v0.3-demo). Declared minimum Android version: 8.0 / API 26; documented emulator testing used Android 15. Drag the APK onto an Android emulator or install the file on an Android device. Open Car App · Demo and start the simulator or play the included audio.

The APK uses a debug signature and is intended for prototype evaluation. GitHub's automatically generated source archives contain this showcase documentation, not the Android application source.

## Engineering and validation

Kotlin, Jetpack Compose, Android location/geocoding APIs, MediaPlayer, WebView/Leaflet, JUnit and Android Lint. Eight unit tests passed, with functional checks for maps, coordinate search, dual instruments, audio and night mode. GPS reception was checked using synthetic coordinates on a GPS-enabled emulator. See [validation evidence and remaining gaps](VALIDATION.md).

Personal project by [Alexander / HeyAlexx](https://github.com/HeyAlexx): requirements definition, interface iteration, integration and validation using **AI-assisted development with Codex**. This is not represented as exclusively hand-written code or a production-ready product.

[Technical overview](TECHNICAL_OVERVIEW.md) · [Privacy](PRIVACY.md) · [Third-party notices](THIRD_PARTY_NOTICES.md)

