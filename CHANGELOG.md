# Changelog

Each version in English, with the French text folded below it.

## v0.2.5 — 2026-12-02

### Changed
- New app icon: a dome surveillance camera on sky blue, in the style of the author's other apps; it also follows the themed icons of Android 13+.
- Dependencies updated: Android Gradle plugin 9.5.3, Kotlin 2.5.0, Compose BOM 2026.11.01, MapLibre 13.8.0, Gradle 9.9.3. OkHttp stays on 4.12.0, the version MapLibre itself is built against.
- README in English and French, and this changelog in both languages.
- The project is now under the MIT License (the data keep their own licenses).

<details><summary>Français</summary>

### Modifié
- Nouvelle icône : une caméra de surveillance dôme sur bleu ciel, dans le style des autres applis de l'auteur ; elle suit aussi les icônes à thème d'Android 13+.
- Dépendances mises à jour : plugin Android Gradle 9.5.3, Kotlin 2.5.0, Compose BOM 2026.11.01, MapLibre 13.8.0, Gradle 9.9.3. OkHttp reste en 4.12.0, la version avec laquelle MapLibre est lui-même construit.
- README en anglais et en français, et ce journal dans les deux langues.
- Le projet est désormais sous licence MIT (les données gardent leurs propres licences).

</details>

## v0.2.4 — 2026-11-23

### Fixed
- Downloaded maps show without a connection, including when the app is opened offline.
- Regional map files will show on their own at every zoom level from the next map rebuild.
- The Offline screen lists the downloaded maps even without a network.
- Reliability fixes: address database, resumed downloads, monthly updates, camera details, search, coordinates.

<details><summary>Français</summary>

### Corrigé
- Les cartes téléchargées s'affichent sans connexion, y compris quand l'appli est ouverte hors ligne.
- Les fichiers régionaux s'afficheront seuls à toutes les échelles à partir de la prochaine reconstruction des cartes.
- L'écran Hors-ligne liste les cartes téléchargées même sans réseau.
- Corrections de fiabilité : base d'adresses, reprise des téléchargements, mises à jour mensuelles, fiches des caméras, recherche, coordonnées.

</details>

## v0.2.3 — 2026-11-23

### Added
- Confirmation before deleting a downloaded map in Offline, with the space it takes.

Installs over 0.2.x without uninstalling.

<details><summary>Français</summary>

### Ajouté
- Confirmation avant de supprimer une carte téléchargée dans Hors-ligne, avec la place qu'elle occupe.

Se met à jour par-dessus la 0.2.x, sans désinstaller.

</details>

## v0.2.2 — 2026-11-23

### Added
- "Clear cache" (layers menu) erases everything kept automatically: browsed maps, street photos and online searches. It asks for confirmation with the space used, then shows the space freed. Maps downloaded in Offline are kept.
- Two-finger map rotation. As soon as the map is rotated, a compass button appears above "My location": a tap puts north back up.

Installs over 0.2.x without uninstalling.

<details><summary>Français</summary>

### Ajouté
- « Vider le cache » (menu des calques) efface tout ce qui est gardé automatiquement : cartes parcourues, photos de rue et recherches en ligne. Il demande confirmation en indiquant la place occupée, puis affiche la place libérée. Les cartes téléchargées dans Hors-ligne sont conservées.
- Rotation de la carte à deux doigts. Dès que la carte est tournée, un bouton boussole apparaît au-dessus de « Ma position » : un appui remet le nord en haut.

Se met à jour par-dessus la 0.2.x, sans désinstaller.

</details>

## v0.2.1 — 2026-11-23

### Added
- Size setting for the browsed-maps cache (50 MB to 2 GB, 500 MB by default) in the Offline screen, with a button to clear it.

### Fixed
- The "The map does not load" banner no longer appears while zooming or moving the map: it waits for failures lasting at least 4 seconds.

Installs over 0.2.0 without uninstalling.

<details><summary>Français</summary>

### Ajouté
- Réglage de la taille du cache des cartes parcourues (50 Mo à 2 Go, 500 Mo par défaut) dans l'écran Hors-ligne, avec un bouton pour le vider.

### Corrigé
- Le bandeau « La carte ne se charge pas » n'apparaît plus en zoomant ou en déplaçant la carte : il attend des échecs qui durent au moins 4 secondes.

Se met à jour par-dessus la 0.2.0, sans désinstaller.

</details>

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

<details><summary>Français</summary>

Carte des caméras de surveillance en France, utilisable sans connexion.

**Important : désinstallez d'abord l'ancienne version.** Cette version est signée avec la clé définitive de l'appli : Android refuse de l'installer par-dessus les versions de test 0.1.x. Les cartes téléchargées avec l'ancienne version seront à télécharger de nouveau.

### Ajouté
- Caméras de surveillance de toute la France intégrées (78 415, OpenStreetMap), avec le nombre de caméras sur chaque grappe et la légende des couleurs dans le menu des calques.
- Bouton « Ma position », avec un message clair si la localisation est coupée ou refusée.
- Cartes hors-ligne téléchargées depuis GitHub : la France entière jusqu'aux quartiers (zoom 13), puis chaque région jusqu'aux rues (zoom 14), pour le Plan IGN et les photos aériennes. Elles se mettent à jour chaque mois en Wi-Fi.
- Message explicatif quand la carte ne se charge pas (serveur bloqué par un filtre DNS ou un VPN, ou injoignable).

### Modifié
- Version optimisée : 210 Mo au lieu de 286.

Les cartes hors-ligne sont devenues disponibles quelques heures après cette version, le temps de leur fabrication : d'ici là, l'écran Hors-ligne les indiquait « Pas encore publiées ».

</details>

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

<details><summary>Français</summary>

Carte des caméras de surveillance en France, utilisable sans connexion.

- Fonds de carte de l'IGN (Plan IGN, photographies aériennes), téléchargeables par France entière ou par région.
- Caméras de surveillance recensées par OpenStreetMap, avec une couleur par type, et radars fixes.
- Recherche d'adresse dans toute la France, même hors connexion ; coordonnées et geohash reconnus.
- Appui long sur la carte : liens « Voir dans » Mapillary, Google Street View, Google Maps et Apple Plans.
- Photos de rue Panoramax en option, désactivées par défaut.
- Mise à jour mensuelle automatique des adresses, des caméras et des radars.

Limites de cette version :
- Les caméras intégrées couvrent l'Île-de-France, le Centre-Val de Loire, la Bourgogne-Franche-Comté et le Grand Est (30 947 caméras). Ailleurs, elles s'affichent en ligne en zoomant au niveau du quartier.
- APK de débogage, non optimisé : 286 Mo, plus environ 360 Mo sur le téléphone après le premier lancement.

</details>

## v0.1.0-test2 — 2026-11-22 (test version)

### Added
- A long press on the map opens a panel with the point's coordinates and "View in" links to Mapillary, Google Street View, Google Maps and Apple Maps (they open outside the app).
- Built-in cameras: Grand Est joins Île-de-France, Centre-Val de Loire and Bourgogne-Franche-Comté (30,947 cameras). Elsewhere, they show online when zoomed to neighbourhood level.

### Changed
- Mapillary is no longer queried by the app: no more token to enter.
- Panoramax photos stay optional, off by default; once enabled, the nearest photo shows in the same panel.

This version was not tried on a screen: it builds and its tests pass, but the new panel was not checked on an emulator. Debug APK, not optimised: 286 MB, plus about 360 MB on the phone after the first launch.

<details><summary>Français</summary>

### Ajouté
- Un appui long sur la carte ouvre un panneau avec les coordonnées du point et des liens « Voir dans » Mapillary, Google Street View, Google Maps et Apple Plans (ils s'ouvrent hors de l'appli).
- Caméras intégrées : le Grand Est s'ajoute à l'Île-de-France, au Centre-Val de Loire et à la Bourgogne-Franche-Comté (30 947 caméras). Ailleurs, elles s'affichent en ligne en zoomant au niveau du quartier.

### Modifié
- Mapillary n'est plus interrogé par l'appli : plus de jeton à saisir.
- Les photos Panoramax restent en option, désactivées par défaut ; une fois activées, la photo la plus proche s'affiche dans le même panneau.

Cette version n'a pas été essayée sur un écran : elle compile et ses tests passent, mais le nouveau panneau n'a pas été vérifié sur émulateur. APK de débogage, non optimisé : 286 Mo, plus environ 360 Mo sur le téléphone après le premier lancement.

</details>

## v0.1.0-test1 — 2026-11-22 (test version)

First test version.

- IGN map and aerial photographs, downloadable by region for offline use.
- Addresses of all of France built in (offline search), coordinates and geohash recognised.
- OpenStreetMap surveillance cameras and fixed speed cameras.
- Optional Panoramax and Mapillary street photos (off by default).

Limits of this version: the built-in cameras only cover Île-de-France, Centre-Val de Loire and Bourgogne-Franche-Comté (elsewhere, they show online when zoomed to neighbourhood level). Debug APK, not optimised: 286 MB, plus about 360 MB on the phone after the first launch.

<details><summary>Français</summary>

Première version de test.

- Fonds Plan IGN et photographies aériennes, téléchargeables par région pour le hors-ligne.
- Adresses de toute la France intégrées (recherche sans connexion), coordonnées et geohash reconnus.
- Caméras de surveillance OpenStreetMap et radars fixes.
- Photos de rue Panoramax et Mapillary en option (désactivées par défaut).

Limites de cette version : les caméras intégrées ne couvrent que l'Île-de-France, le Centre-Val de Loire et la Bourgogne-Franche-Comté (ailleurs, elles s'affichent en ligne en zoomant au niveau du quartier). APK de débogage, non optimisé : 286 Mo, plus environ 360 Mo sur le téléphone après le premier lancement.

</details>
