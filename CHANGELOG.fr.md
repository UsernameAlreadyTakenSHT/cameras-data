# Journal des modifications

[English](CHANGELOG.md) · **Français**

## Non publié

### Modifié
- Dépendances mises à jour : plugin Android Gradle 9.5.3, Kotlin 2.5.0, Compose BOM 2026.11.01, MapLibre 13.8.0, Gradle 9.9.3. OkHttp reste en 4.12.0, la version avec laquelle MapLibre est lui-même construit.
- README en anglais et en français, et ce journal dans les deux langues.
- Le projet est désormais sous licence MIT (les données gardent leurs propres licences).

## v0.2.4 — 2026-11-23

### Corrigé
- Les cartes téléchargées s'affichent sans connexion, y compris quand l'appli est ouverte hors ligne.
- Les fichiers régionaux s'afficheront seuls à toutes les échelles à partir de la prochaine reconstruction des cartes.
- L'écran Hors-ligne liste les cartes téléchargées même sans réseau.
- Corrections de fiabilité : base d'adresses, reprise des téléchargements, mises à jour mensuelles, fiches des caméras, recherche, coordonnées.

## v0.2.3 — 2026-11-23

### Ajouté
- Confirmation avant de supprimer une carte téléchargée dans Hors-ligne, avec la place qu'elle occupe.

Se met à jour par-dessus la 0.2.x, sans désinstaller.

## v0.2.2 — 2026-11-23

### Ajouté
- « Vider le cache » (menu des calques) efface tout ce qui est gardé automatiquement : cartes parcourues, photos de rue et recherches en ligne. Il demande confirmation en indiquant la place occupée, puis affiche la place libérée. Les cartes téléchargées dans Hors-ligne sont conservées.
- Rotation de la carte à deux doigts. Dès que la carte est tournée, un bouton boussole apparaît au-dessus de « Ma position » : un appui remet le nord en haut.

Se met à jour par-dessus la 0.2.x, sans désinstaller.

## v0.2.1 — 2026-11-23

### Ajouté
- Réglage de la taille du cache des cartes parcourues (50 Mo à 2 Go, 500 Mo par défaut) dans l'écran Hors-ligne, avec un bouton pour le vider.

### Corrigé
- Le bandeau « La carte ne se charge pas » n'apparaît plus en zoomant ou en déplaçant la carte : il attend des échecs qui durent au moins 4 secondes.

Se met à jour par-dessus la 0.2.0, sans désinstaller.

## v0.2.0 — 2026-11-22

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

## v0.1.1 — 2026-11-22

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

## v0.1.0-test2 — 2026-11-22 (version de test)

### Ajouté
- Un appui long sur la carte ouvre un panneau avec les coordonnées du point et des liens « Voir dans » Mapillary, Google Street View, Google Maps et Apple Plans (ils s'ouvrent hors de l'appli).
- Caméras intégrées : le Grand Est s'ajoute à l'Île-de-France, au Centre-Val de Loire et à la Bourgogne-Franche-Comté (30 947 caméras). Ailleurs, elles s'affichent en ligne en zoomant au niveau du quartier.

### Modifié
- Mapillary n'est plus interrogé par l'appli : plus de jeton à saisir.
- Les photos Panoramax restent en option, désactivées par défaut ; une fois activées, la photo la plus proche s'affiche dans le même panneau.

Cette version n'a pas été essayée sur un écran : elle compile et ses tests passent, mais le nouveau panneau n'a pas été vérifié sur émulateur. APK de débogage, non optimisé : 286 Mo, plus environ 360 Mo sur le téléphone après le premier lancement.

## v0.1.0-test1 — 2026-11-22 (version de test)

Première version de test.

- Fonds Plan IGN et photographies aériennes, téléchargeables par région pour le hors-ligne.
- Adresses de toute la France intégrées (recherche sans connexion), coordonnées et geohash reconnus.
- Caméras de surveillance OpenStreetMap et radars fixes.
- Photos de rue Panoramax et Mapillary en option (désactivées par défaut).

Limites de cette version : les caméras intégrées ne couvrent que l'Île-de-France, le Centre-Val de Loire et la Bourgogne-Franche-Comté (ailleurs, elles s'affichent en ligne en zoomant au niveau du quartier). APK de débogage, non optimisé : 286 Mo, plus environ 360 Mo sur le téléphone après le premier lancement.
