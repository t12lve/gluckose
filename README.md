# Raphaël Glucksmann - la droite sous couverture — skin Sucralose pour GTA VI

Raphaël Glucksmann - la droite sous couverture est un skin de personnage pour GTA VI (version 1.0.2.1) sous Tequila Native. Il remplace Jason : tête, cheveux et tenue. Le personnage s'appelle Sucralose.

<p align="center">
  <a href="https://www.youtube.com/watch?v=XJ1zsJM4lAE">
    <img src="https://img.youtube.com/vi/XJ1zsJM4lAE/maxresdefault.jpg" alt="Raphaël Glucksmann — Film officiel du mod GTA VI" width="800" />
  </a>
  <br />
  <em>▶ <a href="https://www.youtube.com/watch?v=XJ1zsJM4lAE">Regarder le film officiel sur YouTube (16:9)</a> · <a href="https://youtube.com/shorts/pBqDpaGUtWY">Version courte verticale (Short 9:16)</a> · <a href="https://github.com/t12lve/gluckose/releases/latest">Télécharger la v1.1.0</a></em>
</p>

## Aperçu

<p align="center">
  <img src="screenshots/sucralose_01_gauche.jpg" alt="Raphaël Glucksmann — La gauche… sans les contraintes." width="160" />
  <img src="screenshots/sucralose_02_zero_sucre.jpg" alt="Zéro sucre, zéro goût — comme lui" width="160" />
  <img src="screenshots/sucralose_03_a_la_place.jpg" alt="À la place de Jason — personne n'a rien remarqué" width="160" />
  <img src="screenshots/sucralose_04_ecoute_active.jpg" alt="Écoute active — regard dans le vide" width="160" />
  <img src="screenshots/sucralose_05_blender_gtavi.jpg" alt="Mod 3D Blender → GTA VI — jouable en temps réel à la place de Jason" width="160" />
</p>
<p align="center">
  <img src="screenshots/sucralose_06_53_os.jpg" alt="53 os, peau 4K, charisme 0" width="160" />
  <img src="screenshots/sucralose_07_faux.jpg" alt="Blender : faux — GTA VI : faux aussi" width="160" />
  <img src="screenshots/sucralose_08_austerite.jpg" alt="Austérité — piscine d'hôtel" width="160" />
  <img src="screenshots/sucralose_09_actionnaires.jpg" alt="Actionnaires préférentiels" width="160" />
  <img src="screenshots/sucralose_10_lutte.jpg" alt="La lutte continue — terrasse sud, 17 h 18" width="160" />
</p>

Captures verticales extraites de la vidéo promotionnelle (Director's Cut, 60 s) tournée en jeu sous GTA VI 1.0.2.1 et Tequila Native, avec la tête, les cheveux et la tenue finaux.

## Contenu du dépôt

- `Sucralose-Setup-v1.1.0.exe` : installeur Windows tout-en-un (Tequila, VISE et le mod).
- `gluckose-skin-gta6.zip` : pack prêt à télécharger (installeur, modèle 3D, script de tenue, aide et licences).
- `screenshots/` : captures d'écran verticales de la vidéo promotionnelle.
- `licenses/` : textes des licences des composants tiers.
- `README.md` : ce fichier.
- `CREDITS.md` : crédits, licences et outils de fabrication.

## Prérequis

- GTA VI version 1.0.2.1 installé.
- Windows x64.
- Runtime Microsoft Visual C++ 2015-2022 x64 (nécessaire à Tequila ; généralement déjà installé).
- Environ 7,4 Go d'espace libre sur le disque de Tequila.
- L'installeur fournit et installe les éléments nécessaires : Tequila 0.8.1 (moteur Native), VISE 1.2.0, le chargeur d'archives et le script de tenue. Il ne remplace jamais une installation Tequila ou VISE déjà présente.

## Installation

1. Fermez GTA VI et Tequila.
2. Lancez `Sucralose-Setup-v1.1.0.exe`.
3. Laissez l'installeur détecter le dossier de Tequila et le dossier du jeu. Sinon, choisissez-les. Si Tequila n'est pas installé, choisissez un dossier vide : l'installeur y installe Tequila et VISE.
4. Suivez les étapes de l'installeur.
5. Si Tequila vient d'être installé : ouvrez `tequila-launcher.exe`, indiquez le dossier du jeu, installez les runtimes officiels dans l'onglet Runtimes, activez le moteur Native (Native PC renderer) et lancez Prepare Shaders une première fois (30 minutes ou plus).
6. Lancez le jeu par Tequila. Sucralose remplace Jason, avec ses cheveux et sa tenue.

L'installeur refuse sans rien changer dans ces cas : jeu ouvert, autre version du jeu, autre mod sur les mêmes archives, place insuffisante, mauvais dossier. Il indique le motif du refus.

## Activer et désactiver

1. Fermez le jeu.
2. Ouvrez « Sucralose » dans le menu Démarrer, ou lancez `Tequila\Sucralose\Sucralose.exe`.
3. Cliquez sur le bouton. Le programme affiche l'état actif ou inactif.

L'activation et la désactivation déplacent les 4 archives entre `Tequila\mods\rpf` et `Tequila\Sucralose\inactif`. L'opération est immédiate. Le programme refuse de changer l'état si le jeu est ouvert.

## Désinstallation

Ouvrez Paramètres Windows > Applications > Sucralose > Désinstaller.

Le désinstalleur retire les fichiers de Sucralose. Il laisse `mods\vicerpf_mods.dll`, car un autre mod peut l'utiliser. Il laisse aussi Tequila et VISE en place, ainsi qu'une archive qu'un autre outil a modifiée ; il le signale le cas échéant.

## Ce qui est modifié

- L'installeur copie 4 archives du jeu dans `Tequila\mods\rpf` et y applique un correctif de 26 plages d'octets. Il contrôle les empreintes SHA-256 avant et après l'écriture.
- Il installe Tequila 0.8.1 s'il manque (fichiers officiels de la version `tequila-win64.zip`) et VISE 1.2.0 s'il manque (runtime minimal, dans le dossier de Tequila et dans `native\`). Il ne remplace aucun fichier déjà présent.
- Il ajoute `mods\vicerpf_mods.dll` s'il manque.
- Il installe le script VISE `sucralose_tenue.luau`, qui applique les cheveux et la tenue.
- Il installe les textes des licences dans `Tequila\Sucralose\Licences`.
- Il ne modifie jamais le dossier du jeu. Il ne modifie jamais les sauvegardes.
- Il ne contient aucun fichier du jeu.

## Contenu du zip `gluckose-skin-gta6.zip`

- `Sucralose-Setup-v1.1.0.exe` : l'installeur tout-en-un.
- `sucralose_tete_jason.glb` : le modèle 3D de la tête (glTF 2.0), pour réutilisation ou archivage.
- `sucralose_tenue.luau` : le script VISE des cheveux et de la tenue.
- `LISEZMOI.txt` : l'aide courte.
- `CREDITS.md` et les textes de licence.
- `captures/` : captures d'écran du skin en jeu.

## Après une mise à jour du jeu

Désinstallez Sucralose. Installez ensuite une version de Sucralose prévue pour la nouvelle version du jeu. La version actuelle ne fonctionne qu'avec GTA VI 1.0.2.1.

## Limites connues

- Fonctionne seulement avec Tequila Native et GTA VI 1.0.2.1.
- Mode histoire uniquement.
- Tequila demande l'installation de ses runtimes officiels dans son onglet Runtimes et une préparation des shaders (Prepare Shaders) au premier lancement.
- VODKA, Beddie et Darner ne sont pas pris en charge : ils rangent les archives autrement.
- Les cheveux et la tenue sont appliqués par un script VISE. Sans VISE, seule la tête change. Le script applique la tenue une fois au chargement du personnage. Le jeu peut ensuite la modifier, par exemple avec une tenue imposée par une mission.
- Le corps et les animations restent ceux de Jason.
- L'exécutable n'est pas signé. Windows peut afficher un avertissement SmartScreen.
- L'installeur v1.1.0 embarque Tequila 0.8.1 et VISE 1.2.0. Le parcours complet d'une installation neuve n'a pas été rejoué dans le jeu ; les dépendances ont été vérifiées par les essais automatisés de l'installeur.

## Crédits

- Tequila 0.8.1 : recompdev, Xmarc et les contributeurs (GPL-3.0-or-later). Source : https://github.com/recompdev/tequila/tree/v0.8.1
- VISE 1.2.0 : letilav0 (MIT). Source : https://github.com/letilav0/VISE
- ViceHook : Ethan Aldrich (MIT).
- Chargeur d'archives `vicerpf_mods.dll` : vicerpf par Ethan Aldrich, version modifiée par VicePeds / FrosttysBots (MIT).
- VicePeds : FrosttysBots (MIT).
- Kerosene : ACDevkit et les contributeurs Kerosene (MIT).
- Luau : Roblox Corporation et Lua.org, PUC-Rio (MIT).
- Modmee : GPL-3.0. Les numéros des vêtements et des coiffures viennent de son catalogue, établi d'après les travaux de **KLVS and Z-ROX**.
- **KLVS and Z-ROX** : GPL-3.0-or-later, avec terme additionnel d'attribution (GPL-3.0, section 7(b)).
- Inno Setup : Inno Setup License (jrsoftware.org).

Voir `CREDITS.md` pour les copyrights, les licences et les outils de fabrication.

## Mention légale

Projet de fan non affilié à Rockstar Games / Take-Two ; GTA VI est une marque de Take-Two Interactive ; aucun fichier du jeu n'est distribué.
