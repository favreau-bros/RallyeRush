# Rallye Rush

Jeu de rallye 3D jouable dans un navigateur, avec des spéciales chronométrées, des réglages de voiture et un circuit de freestyle.

## Captures d’écran

_Captures en cours d’ajout._

## Fonctionnalités

- 8 spéciales fixes sur asphalte, terre, sable et neige, avec versions longues
- Parcours aléatoire et route infinie
- Terrain vague de freestyle agrandi, avec tremplins, transferts, épaves, rochers et collisions
- Atelier : moteur, freins, pneus et suspension, trois niveaux chacun
- Chrono, records locaux, checkpoints et mini-carte
- Éclairage réglable selon l’heure, ombres, occlusion ambiante, tone mapping et lens flare
- PWA installable avec cache hors ligne après le premier chargement

## Commandes

| Action | Clavier |
| --- | --- |
| Accélérer | `Z` / `W` ou `↑` |
| Freiner | `S` ou `↓` |
| Tourner | `Q` / `A` ou `←`, `D` ou `→` |
| Frein à main | `Espace` |
| Recommencer | `R` |
| Menu | `Échap` |

Les boutons tactiles sont disponibles sur les écrans tactiles.

## Lancer le jeu

Ouvre `index.html` dans un navigateur pour jouer. Pour installer la PWA et profiter du cache hors ligne, publie le projet sur HTTPS, puis utilise l’option d’installation du navigateur. Une première connexion Internet est nécessaire pour charger Three.js et les polices web.

## Détails techniques

- Application statique, sans serveur applicatif ni étape de compilation.
- Rendu 3D avec Three.js r128 et WebGL.
- Voiture de rallye GLB intégrée au HTML, avec matériaux PBR, textures et normal maps.
- Terrains générés de façon procédurale : relief, végétation, rochers, brume et variations de surface.
- Physique de conduite arcade avec glisse, sauts, suspension et collisions.
- Records et réglages sauvegardés dans `localStorage`.
- `manifest.webmanifest` décrit l’application installable ; `sw.js` met en cache le jeu, ses fichiers essentiels et Three.js.

## Arborescence

```text
index.html             Jeu et rendu Three.js
manifest.webmanifest   Nom, couleurs et icône de la PWA
icon.svg               Icône Rallye Rush
sw.js                  Cache hors ligne et service worker
```

