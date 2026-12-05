# Prototype privacy and permissions

- Internet is used for visible OpenStreetMap tiles and optional Android place-name geocoding. Tile requests reveal the viewed area and IP address to the provider.
- Location permission is requested when the user activates device location. Location subscriptions run only while the app is visible. This version does not persist a GPS trace.
- Audio uses Android's document picker for selected files; it does not request unrestricted storage access. A cloud document provider may download a file selected through that provider.
- Demo trip/settings data are stored locally. No Car App account, custom backend or advertising SDK has been added.
- The Calls shortcut opens a dialer; it does not place a call or request call permission.
- External directions and gas-station searches are handled by another app/browser selected on the device, with that service's own behavior and policies.

The public screenshots show demo/synthetic data. This repository does not include local debug logs, real travel traces, credentials, signing keys or application source code.

The APK itself is a public Android binary and can be analyzed like other APKs. Keeping source code out of this repository is not a guarantee against reverse engineering.
