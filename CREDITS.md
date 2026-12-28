# Crédits et licences — Gluckose (skin Sucralose)

Ce fichier liste les composants distribués avec Gluckose et les outils qui ont servi à fabriquer le skin.

Après installation, les textes des licences des composants distribués sont dans `Tequila\Sucralose\Licences` : `LICENCE-VicePeds.txt`, `LICENCES-TIERCES.md`, `NOTICE-wardrobe.md`, `NOTICE-Z-ROX.md`, `LICENCE-Tequila.txt`, `ATTRIBUTION-Tequila.md`, `LICENCE-VISE.txt`, `LICENCE-vicehook.txt`, `LICENCE-Kerosene.txt` et `LICENCE-Luau.txt`. Les fichiers de licence et `ATTRIBUTION.md` de Tequila sont aussi fournis dans le dossier Tequila.

## Composants distribués ou installés

### Tequila 0.8.1

- Auteurs : recompdev, Xmarc et les contributeurs.
- Licence : GPL-3.0-or-later. Source : https://github.com/recompdev/tequila/tree/v0.8.1
- Rôle : launcher et moteur Native. Fichiers officiels de la version `tequila-win64.zip`.
- Texte de licence : `LICENCE-Tequila.txt` ; attributions amont : `ATTRIBUTION-Tequila.md`.

Tequila s'appuie sur des projets amont open source, dont VK (skuzadev et contributeurs), larp-more-better, Whiskey (nerofrizzy), NEAT (clemthohere), Hustler (CoinTosser), Darner (TrustNo1), COROQ, PengVIn, Fidelity (808squigg), Beer (Beer-XOF), RenoDX (clshortfuse, MIT), D3D12 Memory Allocator (AMD, MIT), SDL3 et Opus 1.5.2. La liste complète des auteurs, des projets et des licences est dans le fichier `ATTRIBUTION.md` livré avec Tequila. Les textes des licences amont sont dans le dossier `licenses` de Tequila.

### VISE 1.2.0

- Auteur : letilav0.
- Licence : MIT. Copyright (c) 2026 letilav0.
- Lien : https://github.com/letilav0/VISE
- Rôle : exécute le script `sucralose_tenue.luau`, qui applique les cheveux et la tenue.
- Fichiers distribués : `vise_core.dll`, `ViceHook.dll`, `xinput1_4.dll`, `vise-bundle.json`, `vise.ini`, `ViceHook.ini`, `plugins/vise-luau.asi`, `plugins/vise-mnk.asi`, `plugins/vise-textures.asi`, `plugins/vise-vfs.asi`, `profiles/1.0.2.1.json`, `profiles/natives.1.0.2.1.json`.
- Textes de licence : `LICENCE-VISE.txt`, `LICENCE-vicehook.txt`, `LICENCE-Kerosene.txt`, `LICENCE-Luau.txt` et `NOTICE-wardrobe.md`.

### ViceHook

- Auteur : Ethan Aldrich.
- Licence : MIT. Copyright (c) 2026 Ethan Aldrich.
- Lien : https://github.com/0x000NULL/vicehook
- Rôle : bibliothèque de compatibilité fournie avec VISE (`ViceHook.dll`). Texte de licence : `LICENCE-vicehook.txt`.

### Chargeur d'archives vicerpf_mods.dll

- vicerpf : Ethan Aldrich. Licence MIT. Copyright (c) 2026 Ethan Aldrich.
  Lien : https://github.com/0x000NULL/vicerpf
- Version modifiée par VicePeds (FrosttysBots), licence MIT.
  Lien : https://github.com/FrosttysBots/VicePeds
- ViceHook : Ethan Aldrich. Licence MIT. Copyright (c) 2026 Ethan Aldrich.
  Lien : https://github.com/0x000NULL/vicehook

`vicerpf_mods.dll` contient ou adapte aussi :

- MinHook v1.3.3, par Tsuda Kageyu. Licence BSD 2-Clause. Copyright (C) 2009-2017 Tsuda Kageyu. Portions : Hacker Disassembler Engine, Copyright (c) 2008-2009 Vyacheslav Patkov.
- forge9, par nineforge0. Licence MIT. Copyright (c) 2026 nineforge0. https://github.com/nineforge0/forge9
- bcpack-rs, par Ahmet Dedeler. Licence MIT OR Apache-2.0. Copyright (c) 2026 Ahmet Dedeler. https://github.com/Ahmet-Dedeler/bcpack-rs
- Des crates Rust dont la liste est dans `licenses/rust-crates.txt` des notices de VicePeds.

Les textes complets sont dans `LICENCE-VicePeds.txt` et `LICENCES-TIERCES.md`.

### VicePeds

- Auteur : FrosttysBots.
- Licence : MIT. Copyright (c) 2026 FrosttysBots.
- Lien : https://github.com/FrosttysBots/VicePeds
- Rôle : fournit le chargeur `vicerpf_mods.dll` modifié et ses notices.

Le texte de la licence est dans `LICENCE-VicePeds.txt`.

### Z-ROX — KLVS and Z-ROX

- Crédit obligatoire : **KLVS and Z-ROX** (KLVS et les contributeurs Z-ROX).
- Licence : GPL-3.0-or-later.
- Terme additionnel (GPL-3.0, section 7(b), préservation des attributions d'auteur) : toute copie, port, traduction, adaptation ou autre oeuvre qui reprend du code, des tables, des adresses ou des textes de Z-ROX doit conserver cette notice et créditer visiblement « KLVS and Z-ROX » dans sa documentation et dans ses textes de crédits. Si le code de Z-ROX a seulement été étudié, il est aussi demandé de créditer « KLVS and Z-ROX » comme source de la méthode.
- Application à Gluckose : les numéros des vêtements et des coiffures utilisés par `sucralose_tenue.luau` viennent du catalogue de Modmee, établi d'après les travaux de KLVS and Z-ROX. Le crédit visible « KLVS and Z-ROX » figure ici et dans le README.

La notice complète est dans `NOTICE-Z-ROX.md`.

### Kerosene

- Auteurs : ACDevkit et les contributeurs Kerosene.
- Licence : MIT. Copyright (c) 2026 ACDevkit and the Kerosene contributors (https://github.com/ACDevkit/Kerosene, https://kerosene.gg).
- Rôle : le catalogue de vêtements et de coiffures de VISE dérive du catalogue de Kerosene. Les numéros utilisés par Sucralose viennent de cette chaîne.

Le texte de la licence est dans `NOTICE-wardrobe.md` et `LICENCE-Kerosene.txt`.

### Luau

- Auteurs : Roblox Corporation et Lua.org, PUC-Rio.
- Licence : MIT. Copyright (c) 2019-2026 Roblox Corporation ; Copyright (c) 1994-2019 Lua.org, PUC-Rio.
- Rôle : exécution du script VISE (`vise-luau.asi`). Texte de licence : `LICENCE-Luau.txt`.

### Modmee Character Editor

- Auteur : Modmee. https://github.com/Modmee/modmee-character-editor
- Licence : GPL-3.0.
- Rôle : Modmee n'est pas installé ni distribué par Sucralose. Les numéros des vêtements et des coiffures du script viennent de son catalogue (version 0.43.3), issu des travaux de KLVS and Z-ROX et du catalogue de VISE et de Kerosene.

### Inno Setup

- Outil : Inno Setup 6. https://jrsoftware.org/isinfo.php
- Licence : Inno Setup License.
- Rôle : construit l'installeur `Sucralose-Setup-v1.1.0.exe`.

## Outils utilisés pour fabriquer le skin (non redistribués)

| Outil | Auteur ou éditeur | Lien | Licence | Usage |
| --- | --- | --- | --- | --- |
| Blender 5.3.0 | Blender Foundation et contributeurs | https://www.blender.org | GPL-3.0-or-later | Modélisation, textures, rendus, export |
| MPFB 2.0.18 | Joel Palmius / MakeHuman Community | http://static.makehumancommunity.org/mpfb.html | GPL-3.0-or-later | Base humaine et squelette (extension Blender) |
| Sollumz 2.9.1 | Skylumz, Colton et alexguirre | https://docs.sollumz.org | GPL-3.0-or-later | Extension Blender pour les fichiers RAGE (export YDR, essais) |
| KeenTools FaceBuilder 2026.4.0 | KeenTools | https://keentools.com | Licence commerciale (essai gratuit), non redistribué | Reconstruction 3D de la tête |
| MediaPipe (Face Landmarker) | Google et contributeurs | https://mediapipe.dev | Apache-2.0 | Points de repère du visage (478 points) |
| YuNet | OpenCV Zoo | https://github.com/opencv/opencv_zoo/tree/main/models/face_detection_yunet | Licence non vérifiée | Détection du visage |
| SFace | OpenCV Zoo | https://github.com/opencv/opencv_zoo/tree/main/models/face_recognition_sface | Licence non vérifiée | Mesure de ressemblance |
| OpenCV | OpenCV Foundation et contributeurs | https://opencv.org | Apache-2.0 | Traitement d'image et calcul de pose |
| onnxruntime | Microsoft Corporation | https://github.com/microsoft/onnxruntime | MIT | Exécution des modèles YuNet et SFace |
| numpy | NumPy Developers | https://numpy.org | BSD-3-Clause | Calculs numériques |
| Pillow | Secret Labs AB, Fredrik Lundh et contributeurs Pillow | https://python-pillow.org | MIT-CMU | Lecture et écriture des images |
| Python 3.12 | Python Software Foundation | https://www.python.org | PSF-2.0 | Scripts de fabrication |
| Ollama | Ollama | https://ollama.com | MIT | Revue visuelle locale |
| Modèle qwen3.8:27b | — | — | Licence non vérifiée | Revue visuelle locale |
| Baku 0.7.5 | Baku | https://anoma.ly/baku/ | GPL-3.0-or-later | Pilotage de Blender et rendus |
| OpenSix 1.7.2 | OpenSix (cyberpulse2077) | https://github.com/cyberpulse2077/OpenSix | Licence non vérifiée | Lecture des fichiers de référence de Jason dans le jeu local |
| Jasonifier Fix6 | Jasonifier Contributors | Lien non vérifié | MIT. Copyright (c) 2026 Jasonifier Contributors | Injection de la tête dans une copie des archives |
| Modmee Character Editor 0.43.3 | Modmee | https://github.com/Modmee/modmee-character-editor | GPL-3.0 | Extraction du catalogue des pièces |
| ShutterSix | — | — | Licence non vérifiée | Captures en jeu |

Ces outils ne sont pas distribués avec Gluckose.
