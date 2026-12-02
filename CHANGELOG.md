# Changelog

**English** · [Français](CHANGELOG.fr.md)

## Unreleased

### Changed
- Dependencies updated: Android Gradle plugin 9.5.3, Kotlin 2.5.0, Compose BOM 2026.11.01, MapLibre 13.8.0, Gradle 9.9.3. OkHttp stays on 4.12.0, the version MapLibre itself is built against.
- README in English and French, and this changelog in both languages.
- The project is now under the MIT License (the data keep their own licenses).

## v0.2.4 — 2026-11-23

### Fixed
- Downloaded maps show without a connection, including when the app is opened offline.
- Regional map files will show on their own at every zoom level from the next map rebuild.
- The Offline screen lists the downloaded maps even without a network.
- Reliability fixes: address database, resumed downloads, monthly updates, camera details, search, coordinates.

## v0.2.3 — 2026-11-23

### Added
- Confirmation before deleting a downloaded map in Offline, with the space it takes.

Installs over 0.2.x without uninstalling.

## v0.2.2 — 2026-11-23

### Added
- "Clear cache" (layers menu) erases everything kept automatically: browsed maps, street photos and online searches. It asks for confirmation with the space used, then shows the space freed. Maps downloaded in Offline are kept.
- Two-finger map rotation. As soon as the map is rotated, a compass button appears above "My location": a tap puts north back up.

Installs over 0.2.x without uninstalling.

## v0.2.1 — 2026-11-23

### Added
- Size setting for the browsed-maps cache (50 MB to 2 GB, 500 MB by default) in the Offline screen, with a button to clear it.

### Fixed
- The "The map does not load" banner no longer appears while zooming or moving the map: it waits for failures lasting at least 4 seconds.

Installs over 0.2.0 without uninstalling.

## v0.2.0 — 2026-11-22

Map of surveillance cameras in France, usable offline.

**Important: uninstall the previous version first.** This version is signed with the app's final key: Android refuses to install it over the 0.1.x test versions. Maps downloaded with the old version have to be downloaded again.

### Added
- Surveillance cameras of all of France built in (78,415, OpenStreetMap), with the number of cameras on each cluster and the colour legend in the layers menu.
- "My location" button, with a clear message when location is off or refused.
- Offline maps downloaded from GitHub: all of France down to neighbourhoods (zoom 13), then each region down to streets (zoom 14), for the IGN map and aerial photos. They update every month on Wi-Fi.
- An explanation when the map does not load (server blocked by a DNS filter or a VPN, or unreachable).

### Changed
- Optimised build: 210 MB instead of 286.

The offline maps became available a few hours after this version, once built: until then, the Offline screen showed them as "Not published yet".

## v0.1.1 — 2026-11-22

Map of surveillance cameras in France, usable offline.

- IGN base maps (IGN map, aerial photographs), downloadable for all of France or by region.
- Surveillance cameras mapped by OpenStreetMap, one colour per type, and fixed speed cameras.
- Address search across France, even offline; coordinates and geohash recognised.
- Long press on the map: "View in" links to Mapillary, Google Street View, Google Maps and Apple Maps.
- Optional Panoramax street photos, off by default.
- Automatic monthly update of addresses, cameras and speed cameras.

Limits of this version:
- The built-in cameras cover Île-de-France, Centre-Val de Loire, Bourgogne-Franche-Comté and Grand Est (30,947 cameras). Elsewhere, they show online when zoomed to neighbourhood level.
- Debug APK, not optimised: 286 MB, plus about 360 MB on the phone after the first launch.

## v0.1.0-test2 — 2026-11-22 (test version)

### Added
- A long press on the map opens a panel with the point's coordinates and "View in" links to Mapillary, Google Street View, Google Maps and Apple Maps (they open outside the app).
- Built-in cameras: Grand Est joins Île-de-France, Centre-Val de Loire and Bourgogne-Franche-Comté (30,947 cameras). Elsewhere, they show online when zoomed to neighbourhood level.

### Changed
- Mapillary is no longer queried by the app: no more token to enter.
- Panoramax photos stay optional, off by default; once enabled, the nearest photo shows in the same panel.

This version was not tried on a screen: it builds and its tests pass, but the new panel was not checked on an emulator. Debug APK, not optimised: 286 MB, plus about 360 MB on the phone after the first launch.

## v0.1.0-test1 — 2026-11-22 (test version)

First test version.

- IGN map and aerial photographs, downloadable by region for offline use.
- Addresses of all of France built in (offline search), coordinates and geohash recognised.
- OpenStreetMap surveillance cameras and fixed speed cameras.
- Optional Panoramax and Mapillary street photos (off by default).

Limits of this version: the built-in cameras only cover Île-de-France, Centre-Val de Loire and Bourgogne-Franche-Comté (elsewhere, they show online when zoomed to neighbourhood level). Debug APK, not optimised: 286 MB, plus about 360 MB on the phone after the first launch.
