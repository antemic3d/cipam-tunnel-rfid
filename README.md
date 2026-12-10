# CIPAM — Tunnel de lecture RFID : visionneuse 3D

Visionneuse 3D web (three.js) du tunnel de lecture RFID UHF de CIPAM, à intégrer en iframe.
Le visiteur saisit les dimensions de son contenant : le tunnel se reconstruit (rouleaux, lanières, convoyeurs),
puis « Lancer la lecture » montre le colis traverser le tunnel, les ondes UHF et l'écran qui compte les articles lus.

| Dossier | Contenu |
| --- | --- |
| `visionneuse/` | Moteur (ANTEMIC) : à copier tel quel sur le serveur |
| `projets/tunnel-rfid/` | Projet client : `tunnel-rfid.glb`, `tunnel-rfid.json`, `theme.css`, `logo.svg`, module `tunnel.js` et écran `ecran.js` |
| `projets/tunnel-rfid-edition-…/` | Version d'édition (même projet, éditeur `#reglages` autorisé) |
| `docs/` | Référence de la configuration (`CONFIGURATION.md`, schéma JSON) |
| `serveur/` | Module d'édition côté client (PHP, facultatif) |
| `outils/` | `optimiser_glb.mjs` (allège un GLB exporté de Blender) |

## Liens (GitHub Pages)

- Démo client : `https://antemic3d.github.io/cipam-tunnel-rfid/visionneuse/?projet=../projets/tunnel-rfid/tunnel-rfid.json`
- Édition : `https://antemic3d.github.io/cipam-tunnel-rfid/visionneuse/?projet=../projets/tunnel-rfid-edition-…/tunnel-rfid.json#reglages`

L'éditeur enregistre sur la démo client avec un jeton GitHub à granularité fine, limité à ce dépôt
(Contents : lecture et écriture). Ce jeton est distinct de celui des autres visionneuses.

## Tester en local

```
python -m http.server 8000
```
puis ouvrir http://localhost:8000.

## Licences

three.js r186 (MIT), police Geist (SIL OFL), HDRI Poly Haven (CC0, versions réduites @pmndrs/assets, MIT).
Moteur et module : ANTEMIC. Modèle, marque et logo : CIPAM, pour démonstration.
