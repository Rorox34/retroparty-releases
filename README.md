# RetroParty — installeurs

Ce dépôt ne contient que les installeurs Windows de RetroParty (onglet **Releases**). L'application s'y met à jour automatiquement.

RetroParty ne fournit aucun jeu : chaque joueur utilise sa propre copie.

## Dolphin (GPL-2.0-or-later)

L'installeur inclut une version modifiée de l'émulateur [Dolphin](https://github.com/dolphin-emu/dolphin), sous licence GPL-2.0-or-later.

- Base : `dolphin-emu/dolphin`, commit `3a5b374` (version 2609b).
- Modifications : [`dolphin/0001-retroparty-netplay-cli.patch`](dolphin/0001-retroparty-netplay-cli.patch), aussi présent dans le dossier `resources/dolphin` de l'installation.
