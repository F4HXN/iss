# ISS Tracker — F4HXN

Tracker temps réel de la Station Spatiale Internationale (ISS), en HTML autonome.

## Fichiers

| Fichier | Description |
|---|---|
| `index.html` | Tracker pleine page — carte satellite, trajectoire ±45 min, panneau de stats |
| `iss-tracker-wordpress-v4.html` | Bloc HTML pour intégration WordPress (Gutenberg), sans trajectoire |

## Fonctionnalités — index.html

- Position ISS en temps réel (rafraîchissement toutes les 10 s)
- Carte satellite Esri via Leaflet
- Trajectoire passée (45 min, cyan) et future (45 min, orange)
- Panneau de stats : latitude, longitude, altitude, vitesse, visibilité (jour/nuit)
- Thème sombre, responsive mobile

## Fonctionnalités — bloc WordPress

- Widget compact intégrable via bloc HTML personnalisé
- Carte Leaflet OpenStreetMap, fond clair
- Actualisation automatique toutes les 5 s
- Compatible Gutenberg, sans plugin tiers

## API utilisée

[wheretheiss.at](https://wheretheiss.at/) — API publique, sans clé, positions NORAD 25544.

## Usage

Ouvrir `index.html` directement dans un navigateur, aucune installation requise.

## Auteur

F4HXN — Jean-Paul Mansouri
