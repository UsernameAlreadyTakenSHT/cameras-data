<img src="branding/logo.svg" width="96" align="right" alt="">

# Caméras

**English** · [Français](README.fr.md)

> [!WARNING]
> For transparency: this project is developed with the help of AI (Claude Code). Review the code accordingly before relying on it.

> [!NOTE]
> Personal project: releases are published on GitHub only. The app covers France only. See [CHANGELOG.md](CHANGELOG.md) for what changed in each version.

Android map of surveillance cameras in France: IGN base maps, cameras mapped by OpenStreetMap,
fixed speed cameras, address search, optional street-level photos. It also works offline.

<a href="https://github.com/UsernameAlreadyTakenSHT/cameras-data/releases/latest"><img src="branding/get-it-on-github.png" alt="Get it on GitHub" height="55"></a>
<a href="https://apps.obtainium.imranr.dev/redirect.html?r=obtainium%3A%2F%2Fadd%2Fhttps%3A%2F%2Fgithub.com%2FUsernameAlreadyTakenSHT%2Fcameras-data"><img src="branding/get-it-on-obtainium.png" alt="Get it on Obtainium" height="55"></a>

## Features

- **Base maps**: IGN map or aerial photographs, downloadable for all of France or by region for
  offline use.
- **Surveillance cameras**: one colour per type (fixed, pan-tilt, dome, guard, licence-plate
  reader), grouped into clusters at low zoom; tapping a point shows its details.
- **Fixed speed cameras**: type, speed limit, date of commissioning. No alerts while driving.
- **Search**: address or place, coordinates (`48.8566, 2.3522`, `48°51'24"N 2°21'08"E`…) or
  geohash (`u09tunqu`).
- **Long press on the map**: "View in" links to Mapillary, Google Street View, Google Maps and
  Apple Maps, which open outside the app.
- **Panoramax street photos**, off by default: no request is made until the box is ticked. Then
  a long press also shows the nearest photo.

## Online and offline

What works without a connection ships with the app; with a network, the app prefers the online
data, which is more recent.

| Data | Offline | Online |
|---|---|---|
| Base maps | downloaded areas and areas already browsed | IGN tiles |
| Addresses | built-in national database (26 million addresses) | IGN geocoding |
| Cameras | built-in file | the area on screen is re-read from OpenStreetMap |
| Speed cameras | built-in list | — |
| Street photos | those already seen (cache) | Panoramax |

**Monthly update.** On the 1st of each month, a GitHub Actions job
(`.github/workflows/data.yml`) rebuilds the addresses, cameras and speed cameras and publishes
them in the `data` release. At launch, at most once a month, the app downloads only what has
changed; the address database (about 190 MB) and the re-check of downloaded maps wait for Wi-Fi.
Phones therefore never query the source servers for whole datasets.

**Cache.** Photos and online searches are kept on the phone (300 MB at most) and shown again
without a request; "Clear cache" is in the layers menu.

## Privacy

Caméras collects nothing: no analytics, no ads, no trackers. Location, when granted, only shows
your position on the map. Network requests go to the data sources below (IGN, OpenStreetMap,
Panoramax once enabled) and to this repository's `data` release for the monthly update.

## Build

```
python tools/build_data.py addresses CACHE_FOLDER
gradlew.bat :app:assembleDebug
```

The first command builds the address database (358 MB, too heavy for the repository) into
`app/src/main/assets/`; `radars` and `cameras` rebuild the other two files the same way.
The APK is written to `app/build/outputs/apk/debug/` (about 290 MB). Tests:
`gradlew.bat :app:testDebugUnitTest`.

## Credits & Licensing

- **Logo icon**: dome camera from [Tabler Icons](https://github.com/tabler/tabler-icons) (`device-cctv-filled`), MIT License.

### Data sources

| Data | Source | License |
|---|---|---|
| Base maps | [Géoplateforme IGN](https://cartes.gouv.fr/) | Licence Ouverte 2.0 |
| Addresses | [Base Adresse Nationale](https://adresse.data.gouv.fr/) | Licence Ouverte 2.0 |
| Cameras | © [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors | ODbL |
| Speed cameras | [Ministère de l'Intérieur](https://www.data.gouv.fr/datasets/liste-des-radars-fixes-en-france) | Licence Ouverte 2.0 |
| Street photos | [Panoramax](https://panoramax.fr/) | open licenses |

The map is drawn by [MapLibre Native](https://maplibre.org/), with no API key.

Project licensed under the [MIT License](LICENSE). The license covers the code only: the data keep the licenses listed above.
