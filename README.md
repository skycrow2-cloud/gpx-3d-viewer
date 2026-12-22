# GPX 3D — visualiseur de trace

Visualiseur de traces GPX en 3D, dans un seul fichier HTML autonome : relief, photo aérienne, profil altitude/vitesse et lecture animée du parcours avec suivi caméra.

**Démo :** https://skycrow2-cloud.github.io/gpx-3d-viewer/

## Fonctionnalités

- Terrain 3D (MapLibre GL, exagération du relief 1,6)
- Fond photo aérienne Esri ou plan randonnée OpenTopoMap ; superposition chasse du SPW (Wallonie) ; bouton légende
- Recherche de lieu ou d'adresse (Nominatim)
- Profil altitude / vitesse (et extensions GPX : fréquence cardiaque, cadence, température)
- Lecture animée avec suivi caméra (échelle 1:500), orientation selon le cap, vue générale
- Guidage GPS sur le terrain : annonce des changements de direction majeurs (affichage, voix, vibration) et alerte hors trace, avec une tolérance adaptée à la précision du GPS
- Panneau latéral redimensionnable, interface FR / EN
- Envoi de la trace vers OpenStreetMap (OAuth 2, facultatif)

## Utilisation

Ouvrir `index.html` dans un navigateur récent, puis charger ou glisser-déposer un fichier `.gpx`. Aucune installation ni clé d'API n'est nécessaire.

La connexion OpenStreetMap exige une page servie en `https://` (GitHub Pages convient) ou sur `http://localhost` ; elle ne fonctionne pas en ouvrant le fichier en local (`file://`). Lors de la déclaration de l'application OAuth sur openstreetmap.org, utiliser comme URI de redirection l'adresse exacte de la page (par ex. `https://skycrow2-cloud.github.io/gpx-3d-viewer/`).

### Application Android (APK)

Le dossier `android/` contient une petite application qui ouvre le site publié en plein écran (elle suit donc chaque mise à jour du site). L'APK est construit par GitHub Actions à chaque modification de `android/` et publié dans la release **android-latest** (`GPX3D.apk`) ; on peut aussi le relancer depuis l'onglet Actions (*APK Android* → *Run workflow*).

### Publier avec GitHub Pages

Settings → Pages → *Deploy from a branch* → branche `main`, dossier `/ (root)`.

## Confidentialité

Le fichier GPX est lu localement dans le navigateur et n'est envoyé à aucun serveur, sauf envoi volontaire vers OpenStreetMap. Pour afficher le nom du lieu et la météo, la position courante est transmise à Nominatim (OpenStreetMap) et Open-Meteo ; le texte d'une recherche de lieu est envoyé à Nominatim.

## Sources de données

Imagerie © Esri, Maxar, Earthstar Geographics · Relief © AWS Open Data Terrain Tiles / Mapzen · Fond de carte © OpenStreetMap contributors, SRTM · Style © OpenTopoMap (CC-BY-SA) · Géocodage Nominatim · Météo Open-Meteo.

Bibliothèques : [MapLibre GL JS](https://maplibre.org/) 5.12, [proj4js](http://proj4js.org/) 2.9.2 (CDN cdnjs).

## Auteur

© A.Legat — v1.5.29
