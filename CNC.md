# Computer Numerical Control pour Printed Circuit Board
## Comparaison CAM (Computer Assisted Manifacturing)
### FlatCam

| Avantages                         | Inconvénients |
| ---                               | --- |
| Gratuit et open-source            | Installation parfois difficile (Python/PyQt) |
| Conçu spécifiquement pour les PCB | Versions instables selon OS |
| Très préçis pour l'isolation      | Interface viellissante |
| Réglages CAM très avancés         | Peut nécessiter des corrections manuelles |
| Compatible KiCad nativement       | Pas compatible avec les dernières versions de Python |

=> Très puissant et excellent une fois configuré correctement mais très complexe à installer et nécessite une version antérieur de python donc risqué.

### pcb2gcode

| Avantages                         | Inconvénients |
| ---                               | --- |
| Fonctionne en ligne de commande   | Pas d'interface graphique (nécessite pcb2gcodeGUI)|
| Très fiable sur les Gerbers       | Configuration initiale technique |
| Automatisable via scripts         | Moins visuel pour débutant |
| Léger et rapide                   |  |
| Résultats reproductibles          |  |

=> La solution la plus robuste techniquement.

### CopperCam

| Avantages                         | Inconvénients |
| ---                               | --- |
| Très simple d'utilisation         | Payant (licence hobby) |
| Stable                            | Windows uniquement |
| Import direct Gerber + Excellon   | Moins flexible que FlatCAM |
| Paramétrage rapide                |  |
| Idéal CNC 3018                    |  |

=> Le meilleur compromis simplicité/fiabilité et si le prix n'est pas un frein.

### Fusion 360 (manufacturing workspace)

| Avantages                         | Inconvénients |
| ---                               | --- |
| Interface moderne                 | Non conçu pour PCB |
| Simulation d'usinage              | Préparation très longue |
| Gestion d'outils avancée          | Gestion d'outils avancée |
| Post‑processeur GRBL              | Post‑processeur GRBL |

=> Fonctionne pour cartes simples uniquement. Pas recommandé pour PCB complexes.

### [EasyTrace 5000](https://cam.eltryus.design/)

| Avantages                         | Inconvénients |
| ---                               | --- |
| Interface web, rien à installer   | Projet récent, moins éprouvé |
| Import direct Gerber + Excellon   | Nécessite une connexion internet |
| Génération G-code rapide          | Moins de documentation disponible |
| Pensé pour CNC type 3018          | Moins de paramétrage avancé |
| Gratuit                           |  |

=> Solution moderne et accessible. Idéal pour débuter rapidement sans installation.

## Workflow 1

`Fusion 360/Eagle → OpenBuilds CONTROL → CNC`

### Utilisation

#### Schéma

- Conception électronique
- Nouveau schéma

<details>
<summary>Voir Image</summary>
<img src="image/nouveau_schema.png" alt="Création d'un nouveau schéma" width="800">
</details>

- Créer le schéma voulu (les bons composants sont un peu dur à trouver. Dans la partie détail ci-dessous, voici un problème que j'ai rencontré):

<details>
<summary>Voir Image</summary>

Dans la partie `Placer des composants`, pour les résistances, il faut changer le type de variante en **AXIAL-x.xMM**.

<img src="image/resistor.png" alt="Choix des résistances" width="800">

</details>

#### PCB
1. Quand le schéma est terminé, il faut cliquer sur `Basculer` pour créer le PCB.

<details>
<summary>Voir Image</summary>
<img src="image/basculer.png" alt="Bouton Basculer" width="800">
</details>

2. Placer correcteent les composants.

3. Quand tout les composants sont bien placés, place au routage manuel (càd dessiner les chemins entre les composants).

<details>
<summary>Voir Image</summary>
<img src="image/routage.png" alt="Bouton routage" width="800">
</details>

Mettez la largeur de piste à 12 mil. Ensuite, reliez vos différents composants selon les lignes jaunes.

>[!WARNING]
>Il ne faut pas que les routes s'entrecroisent.

4. Ajouter dossier pcb-gcode master.

Afin de pouvoir créer le fichier `gcode` en lien avec le pcb crée à l'instant, il faut modifier le chemin de répertoire pour UPL. Choississez le répertoire `pcb-gcode-master`.

<details>
<summary>Voir Image</summary>
<img src="image/path_ULP.png" alt="Choix du répoertoire" width="800">
</details>

5. Configuration.

Si dessous, se trouvent les configurations recommandées pour la CNC du makerlab. À adapter en fonction de la machine utilisée.

<details>
<summary>Voir Images</summary>
<img src="image/single_pass.png" alt="Isolation single pass" width="800">

<img src="image/option_ULP.png" alt="Option ULP" width="800">

<img src="image/gcode_option.png" alt="Option gcode" width="800">
</details>

Pour plus d'explications, il faut se référer à la [documentation de Victor Grand-Jean](./documentationVictorGRANDJEAN.pdf).

6. Emplacement fichier.

>[!TIP]
>Contrairement à *Eagle* qui stocke les projets localement, *Fusion 360* lui les stocke dans son cloud. Ils se trouvent dans un dossier local caché qu’Autodesk appelle le *cache de travail*. Tu peux retrouver ton dossier à cet emplacement : `C:\Users\<user>\AppData\Local\Temp\Neutron\ElectronFileOutput`. Il faudra encore trouver lequel correspond au bon projet. Quand il est trouvé, copie le dossier à un endroit plus facile à retrouver et renomme le.

#### Problèmes
En plus des soucis rencontrés ci-dessus, un autre est que *Fusion 360* ne support pas `pcb-gcode-master`. Il génère les fichiers mais ils sont vides car une des dépendances nécessaire est obsolète. En chipotant, il est possible de garder ce workflow mais ça devient très technique.

## Workflow 2
`KiCad → FlatCam → OpenBuilds CONTROL → CNC`

### Utilisation
#### Schéma
#### PCB
#### CAM (FlatCam)
##### Installation
- [Librairie](https://www.lfd.uci.edu/~gohlke/pythonlibs/)
- [Installation Python3.8.2.exe](https://www.python.org) //Activé la route dans Path.
- Ouvrir `Cmd.exe` en *admin* et lancer ces commandes :
<details>
<summary>Voir les commandes</summary>

```bash
pip install PyQt5
python -m pip install --upgrade pip
pip install Matplotlib
pip install Shapely
pip install GEOS
pip install svg.path
pip install scipy
pip install simplejson
pip install Rtree‑0.9.4‑cp38‑cp38‑win32.whl
pip install numpy‑1.18.4+mkl‑cp38‑cp38‑win32.whl
```
</details>

- [Install x64 redistribuable VC++](https://aka.ms/vs/16/release/vc_redist.x64.exe)
- [Install FlatCam](https://bitbucket.org/jpcgt/flatcam/downloads/)

>[!TIP]
>Intègre le langage Français.

>[!WARNING]
>Les virgules sont à placé au format Anglais c'est-à-dire avec un point-virgule `;`.

##### Raison arrêt d'installation

Certains packages nécessitent une ancienne version de Python (Version antérieure à Python3)

## Workflow 3

`KiCad → pcb2gcode → OpenBuilds CONTROL → CNC`

### Utilisation

#### Schéma (Kicad)
- Faites votre schéma comme bon vous semble.
- Choisissez judicieusement les footprints des composants pour la suite
- Taille trou : 1mm diamètre

#### PCB (Kicad)
- Taille des routes minimales : 0.8mm
- Taille max schéma 90mm x 70mm
- Se mettre dans la face `edge-cut` et entourer les composants d'un rectangle (pas besoin de plot cette face par après)

1. Aller dans `File` :

- Désactiver l'option `Use extended X2 format`.

2. Plot : Cocher les différentes couches désirées parmis les suivantes :

- `nom-F_Cu.gbr`
- `nom-B_Cu.gbr` => Puis cliquer sur `Plot`.

3. Drill :

- Pour les fichiers Drill, cliquer sur `Generate Drill Files...`
- Cocher `PTH` and `NPTH` in single file
- `Generate`

### CAM (pcb2gcode)
#### Installation de pcb2gcodeGUI
1. [Télécharger pcb2gcodeGUI](https://github.com/pcb2gcode/pcb2gcodeGUI/releases)
2. Extraire le `.zip`.

#### Utilisation de pcb2gcodeGUI

1. Lancer `pcb2gcodeGUI.exe`.
2. Importer les fichiers `.gbr`.
3. Définir un dossier pour les outputs.
4. Set up paramètres pour `common, mill, drill et outline`.
5. Start.

#### Utilisation de pcb2gcodeLaunch

Le script `pcb2gcodeLaunch.py` automatise l'appel à `pcb2gcode` (fourni par pcb2gcodeGUI) et ajoute des vérifications et nettoyages pour produire du G-code compatible GRBL.

#### Prérequis
- Python3 installé
- `pcb2gcode.exe` (du package pcb2gcodeGUI) accessible — son chemin est défini dans `pcb2gcode_config.json`.
- Fichiers Gerber (`-F_Cu.gbr`, `-B_Cu.gbr`) et Drill (`.drl`) exportés depuis *KiCad*
- [Cloner le projet github](https://docs.github.com/fr/repositories/creating-and-managing-repositories/cloning-a-repository):  https://github.com/ddolbecke/makerlab

#### Lancement

```bash
python pcb2gcodeLaunch.py
```

#### Que fait le script ?

- Recherche automatique du fichier `Edge.Cuts` pour extraire les dimensions du PCB => sinon il demande la saisie manuelle.
- Vérifie la présence des fichiers front/back/drill et affiche lesquels sont présents ou manquants.
- Ignore la couche back si elle ne contient pas de pistes, ignore le `drill` s'il n'y a pas de perçages.
- Lance `pcb2gcode` avec les options définies dans `pcb2gcode_config.json` pour générer les fichiers `.ngc` dans output/.
- Génère un fichier `cuts.ngc` contenant une découpe rectangulaire autour du PCB (taille automatique ou saisie).
- Nettoie le G-code produit pour GRBL (suppression des commandes incompatibles comme G64, M6, M0, G04 P0, etc.).
- Si `pcb2gcode.exe` n'est pas trouvé, le script demande son chemin et le mémorise dans la configuration.

#### Menu (résumé)

1. Lancer pcb2gcode — traiter un projet
2. Modifier les paramètres — éditer `pcb2gcode_config.json`
3. Afficher les paramètres
4. Lancer `pcb2gcode` sur plusieurs projets — parcourt les sous-dossiers et lance la génération pour chacun
5. Quitter

##### pcb2gcode sur plusieurs projets

Pour cette option, il faut une architecture précise :
```
projets-pcb/
├─ projet1/
│  ├─ projet1-F_Cu.gbr
│  ├─ projet1-B_Cu.gbr
│  ├─ projet1.drl
│  ├─ projet1-Edge_Cuts.gbr   # optionnel — permet extraction automatique des dimensions
│  └─ output/                 # créé par le script (cuts.ngc, *.ngc...)
├─ projet2/
│  ├─ projet2-F_Cu.gbr
│  ├─ projet2-B_Cu.gbr
│  ├─ projet2.drl
│  └─ output/
└─ projetN/
   ├─ ...
   └─ output/
```

Chaque sous-dossier (`projet1`, `projet2`, ...) doit contenir les fichiers Gerber/Drill nommés avec la même base. Le script parcourt les sous-dossiers et lance la génération pour chacun, en plaçant les résultats dans output/. 
>[!WARNING]
>Attention au nommage des fichiers. S'ils n'ont pas le même début que le nom du dossier dans lequel ils sont, le script ne les trouvera pas.

#### Fichier de configuration

`pcb2gcode_config.json` doit contenir au minimum :

- `pcb2gcode_exe`: chemin vers l'exécutable
- Parametres: dictionnaire d'options (ex. `zsafe`, `zwork`, `zcut`, `cutter-diameter`, `drill-feed`, `metric`, `vectorial`, `voronoi`, `zero-start`, ...).

Utilisez l'option 2 du menu pour modifier et sauvegarder ces paramètres.

#### Résultat

Les fichiers générés se trouvent dans `[projet]/output/` (dont `cuts.ngc` et les `.ngc` produits par `pcb2gcode`).

### CNC
#### Préparation

1. Connecter l’*Arduino* à l’ordinateur à l’aide du câble USB.
2. Lancer [OpenBuilds Control](https://software.openbuilds.com/) sur l’ordinateur.
3. Sélectionner le port `COM` correspondant à l’*Arduino*, puis cliquer sur `Connect`.

<details>
<summary>Voir Image</summary>

<img src="image/connectCNC.png" alt="Port COM" width="800">

</details>

4. À l’arrière de la CNC, relever le disjoncteur afin de mettre la machine sous tension.
5. Installer la plaque de cuivre sur le support prévu à cet effet.
6. Serrer les deux clamps à l’aide d’une clé plate.

#### Calibration

7. Refermer la porte de la machine avec le loquet. 

>[!WARNING]
>Il faut que le switch en haut à gauche de la porte soit actif. Petit *clic* audible.

8. Cliquer sur le bouton `Home All`.

- La machine monte en Z puis se positionne en `X0,Y0`.

<details>
<summary>Voir Image</summary>

<img src="image/homeAll.png" alt="Bouton homeALL" width="800">

</details>

9. Vérifier que la mise à zéro est correcte.

- Si nécessaire, cliquer sur les coordonnées et entrer 0 manuellement.

<details>
<summary>Voir Image</summary>

<img src="image/initManuelle.png" alt="Remplissage coordonées" width="800">

</details>

10. S’éloigner du bord du PCB (minimum `X4,Y4`). C'est pour éviter de tailler dans le support lors de l'étape pour découper le PCB. Puis appuyer sur set `x/y 0`.

11. Ouvrir la porte et connecter l’aimant du palpeur sur la broche, puis refermer la porte.
>[!CAUTION]
>Le bouton de drill doit être sur off !

12. Descendre manuellement via les flèches de *OpenBuilds Control* pour rapprocher la fraiseuse de la plaque de cuivre (sinon, le probe retournera une erreur car le temps sera trop long).

<details>
<summary>Voir Image</summary>

<img src="image/palpeur.png" alt="Photo du palpeur" width="800">

</details>

13. Cliquer sur `Probe`.

<details>
<summary>Voir Image</summary>

<img src="image/probe.png" alt="Bouton probe" width="800">

</details>

14. Dans la fenêtre qui s’ouvre :

- Sélectionner le palpeur utilisé
- Indiquer une taille de 0 mm dans notre cas (si un autre type de palpeur est utilisé, entrer la valeur la plus précise possible, *par exemple:* 0,01 mm).

15. Valider la procédure.
>[!NOTE]
>Il faut que le bouton bleu affiche le message suivant pour que le test se fasse correctement : `Confirm Probe Position`).

16. Une fois la calibration terminée, ouvrir la porte et retirer l’aimant de la broche.

#### Usinage
17. Ouvrir le fichier G-Code généré par `pcb2gcode`.

<details>
<summary>Voir Image</summary>

<img src="image/openGCODE.png" alt="Bouton open G-CODE" width="800">

</details>

18. Vérifier la visualisation du tracé afin de confirmer que le parcours correspond bien au PCB.

19. Allumer la broche d’usinage.

<details>
<summary>Voir Image</summary>

<img src="image/on_probe.jpg" alt="Photo du bouton ON" width="800">

</details>

20. Refermer la porte.

21. Lancer l’usinage.

22. Une fois la gravure terminée :
- Ouvrir la porte
- Changer d’outil
    - Pour les routes (0,1mm diamètre):
<details>
<summary>Voir Image</summary>

<img src="image/routes.jpg" alt="Photo de l'outil pour les routes" width="800">

</details>
    - Pour le perçage (1mm diamètre):
<details>
<summary>Voir Image</summary>

<img src="image/percage.jpg" alt="Photo de l'outil pour le perçage" width="800">

</details>
    - Pour la découpe (3mm diamètre):
<details>
<summary>Voir Image</summary>

<img src="image/decoupe.jpg" alt="Photo de l'outil pour le découpage" width="800">

</details>
- Procéder au perçage (même opération que pour la gravure mais pas le même outil)

23. Pour découper le PCB, entrer dans la console du G-code

Cette étape n'est plus utile car elle se fait lors de la création des fichiers `g-code`. L'équivalent des commandes ci-dessous se trouvent dans le fichier `<nom>_cuts.ngc`.

Valeurs du rectangle à changer : `G01 X aa` et `G01 Y bb`.
>[!NOTE]
>aa et bb étant la taille du pcb.
```
G21         		; mm
G90        		; absolu
G00 X-2 Y-2 Z5
; --- Passe 1 ---	; Optionnelle
G01 Z-0.4 F300 	; F = vitesse en mm/s
G01 X60 		; longueur du PCB + 2
G01 Y55		; largeur du PCB + 2
G01 X-2
G01 Y-2
; --- Passe 2 ---
G01 Z-0.8
G01 X60
G01 Y55
G01 X-2
G01 Y-2
; --- Passe 3 ---
G01 Z-2
G01 X60
G01 Y55
G01 X-2
G01 Y-2
G00 Z5
G00 X0 Y0
```
>[!CAUTION]
>ATTENTION après chaque changement d’outil, il est obligatoire de recalibrer l’axe Z à l’aide du palpeur.

#### Fin de l’opération

24. Éteindre la broche d’usinage.
25. Couper l’alimentation générale à l’aide du disjoncteur.
26. Retirer le PCB.

