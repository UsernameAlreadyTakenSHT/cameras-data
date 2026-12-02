<img src="branding/logo.svg" width="96" align="right" alt="">

# Caméras

[English](README.md) · **Français**

> [!WARNING]
> Par transparence : ce projet est développé avec l'aide d'une IA (Claude Code). Relisez le code en conséquence avant de vous y fier.

> [!NOTE]
> Projet personnel : les versions sont publiées sur GitHub uniquement. L'appli ne couvre que la France. Voir [CHANGELOG.md](CHANGELOG.md) pour les changements de chaque version (en anglais, avec le français sous chaque version).

Appli Android de cartographie des caméras de surveillance en France : fonds de carte de l'IGN,
caméras recensées par OpenStreetMap, radars fixes, recherche d'adresse, photos de rue en option.
Elle fonctionne aussi sans connexion.

<a href="https://github.com/UsernameAlreadyTakenSHT/cameras-data/releases/latest"><img src="branding/get-it-on-github.png" alt="Disponible sur GitHub" height="55"></a>
<a href="https://apps.obtainium.imranr.dev/redirect.html?r=obtainium%3A%2F%2Fadd%2Fhttps%3A%2F%2Fgithub.com%2FUsernameAlreadyTakenSHT%2Fcameras-data"><img src="branding/get-it-on-obtainium.png" alt="Disponible sur Obtainium" height="55"></a>

## Fonctions

- **Fonds de carte** : Plan IGN ou photographies aériennes, téléchargeables par France entière ou
  par région pour le hors-ligne.
- **Caméras de surveillance** : une couleur par type (fixe, orientable, dôme, gardien, lecture de
  plaques), regroupées en grappes aux petits zooms ; toucher un point affiche sa fiche.
- **Radars fixes** : type, vitesse limite, date de mise en service. Aucune alerte en conduite.
- **Recherche** : adresse ou lieu, coordonnées (`48.8566, 2.3522`, `48°51'24"N 2°21'08"E`…) ou
  geohash (`u09tunqu`).
- **Appui long sur la carte** : liens « Voir dans » Mapillary, Google Street View, Google Maps et
  Apple Plans, qui s'ouvrent hors de l'appli.
- **Photos de rue Panoramax**, désactivées par défaut : aucune requête tant que la case n'est pas
  cochée. Ensuite, l'appui long affiche aussi la photo la plus proche.

## En ligne et hors-ligne

Ce qui sert hors connexion est fourni avec l'appli ; avec du réseau, l'appli préfère les données
en ligne, plus récentes.

| Donnée | Hors connexion | Avec connexion |
|---|---|---|
| Fonds de carte | zones téléchargées et zones déjà parcourues | tuiles de l'IGN |
| Adresses | base nationale intégrée (26 millions d'adresses) | géocodage de l'IGN |
| Caméras | fichier intégré | la zone affichée est relue dans OpenStreetMap |
| Radars | liste intégrée | — |
| Photos de rue | celles déjà vues (cache) | Panoramax |

**Mise à jour mensuelle.** Le 1er de chaque mois, une tâche GitHub Actions
(`.github/workflows/data.yml`) refabrique les adresses, les caméras et les radars et les publie
dans la release `data`. Au lancement, au plus une fois par mois, l'appli ne télécharge que ce qui
a changé ; la base d'adresses (environ 190 Mo) et la revérification des cartes téléchargées
attendent le Wi-Fi. Les téléphones n'interrogent donc jamais les serveurs sources pour des jeux de
données entiers.

**Cache.** Photos et recherches en ligne sont gardées sur le téléphone (300 Mo au plus) et
réaffichées sans requête ; « Vider le cache » se trouve dans le menu des calques.

## Confidentialité

Caméras ne collecte rien : ni statistiques, ni publicité, ni traceur. La localisation, si vous
l'autorisez, sert seulement à afficher votre position sur la carte. Les requêtes réseau vont aux
sources de données ci-dessous (IGN, OpenStreetMap, Panoramax une fois activé) et à la release
`data` de ce dépôt pour la mise à jour mensuelle.

## Compiler

```
python tools/build_data.py addresses DOSSIER_DE_CACHE
gradlew.bat :app:assembleDebug
```

La première commande fabrique la base d'adresses (358 Mo, trop lourde pour le dépôt) dans
`app/src/main/assets/` ; `radars` et `cameras` refabriquent de même les deux autres fichiers.
L'APK sort dans `app/build/outputs/apk/debug/` (environ 290 Mo). Tests :
`gradlew.bat :app:testDebugUnitTest`.

## Crédits et licences

- **Icône** : caméra dôme de [Tabler Icons](https://github.com/tabler/tabler-icons) (`device-cctv-filled`), licence MIT.

### Sources des données

| Donnée | Source | Licence |
|---|---|---|
| Fonds de carte | [Géoplateforme IGN](https://cartes.gouv.fr/) | Licence Ouverte 2.0 |
| Adresses | [Base Adresse Nationale](https://adresse.data.gouv.fr/) | Licence Ouverte 2.0 |
| Caméras | © contributeurs [OpenStreetMap](https://www.openstreetmap.org/copyright) | ODbL |
| Radars | [Ministère de l'Intérieur](https://www.data.gouv.fr/datasets/liste-des-radars-fixes-en-france) | Licence Ouverte 2.0 |
| Photos de rue | [Panoramax](https://panoramax.fr/) | licences ouvertes |

La carte est affichée par [MapLibre Native](https://maplibre.org/), sans clé d'API.

Projet sous [licence MIT](LICENSE). La licence couvre le code seulement : les données gardent les
licences indiquées ci-dessus.
