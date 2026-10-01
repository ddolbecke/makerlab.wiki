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
<summuray>Voir Image</summary>
<img src="image/nouveau_schema.png" alt="Création d'un nouveau schéma" width="800">
</details>

- Créer le schéma voulu (les bons composants sont un peu dur à trouver. Dans la partie détail ci-dessous, voici un problème que j'ai rencontré):

<details>
<summuray>Voir Image</summary>

Dans la partie `Placer des composants`, pour les résistances, il faut changer le type de variante en **AXIAL-x.xMM**.

<img src="image/resistor.png" alt="Choix des résistances" width="800">

</details>

#### PCB
1. Quand le schéma est terminé, il faut cliquer sur `Basculer` pour créer le PCB.

<details>
<summuray>Voir Image</summary>
<img src="image/basculer.png" alt="Bouton Basculer" width="800">
</details>

2. Placer correcteent les composants.

3. Quand tout les composants sont bien placés, place au routage manuel (càd dessiner les chemins entre les composants).

<details>
<summuray>Voir Image</summary>
<img src="image/routage.png" alt="Bouton routage" width="800">
</details>

Mettez la largeur de piste à 12 mil. Ensuite, reliez vos différents composants selon les lignes jaunes.

>[!WARNING]
>Il ne faut pas que les routes s'entrecroisent.

4. Ajouter dossier pcb-gcode master.

Afin de pouvoir créer le fichier `gcode` en lien avec le pcb crée à l'instant, il faut modifier le chemin de répertoire pour UPL. Choississez le répertoire `pcb-gcode-master`.

<details>
<summuray>Voir Image</summary>
<img src="image/path_ULP.png" alt="Choix du répoertoire" width="800">
</details>

5. Configuration.

Si dessous, se trouvent les configurations recommandées pour la CNC du makerlab. À adapter en fonction de la machine utilisée.

<details>
<summuray>Voir Images</summary>
<img src="image/single_pass.png" alt="Isolation single pass" width="800">

<img src="image/option_ULP.png" alt="Option ULP" width="800">

<img src="image/gcode_option.png" alt="Option gcode" width="800">
</details>

Pour plus d'explications, il faut se référer à la doc de Victor Grand-Jean.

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
>Les virgules sont à placé au format Anglais c'est-à-dire avec un point: `;`.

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

- désactiver l'option `Use extended X2 format`.

2. Plot : Cocher les différentes couches désirées parmis les suivantes :

- nom-F_Cu.gbr
- nom-B_Cu.gbr Puis cliquer sur `Plot`

3. Drill :

- Pour les fichiers Drill, cliquer sur `Generate Drill Files...`
- cocher `PTH` and `NPTH` in single file
- Generate

### CAM (pcb2gcode)
#### Installation de pcb2gcodeGUI
1. [Télécharger pcb2gcodeGUI](https://github.com/pcb2gcode/pcb2gcodeGUI/releases)
2. Extraire le `.zip`.

#### Utilisation de pcb2gcodeGUI

1. Lancer `pcb2gcodeGUI.exe`.
2. Importer les fichiers `.gbr`.
3. Définir un dossier pour les outputs.
4. Set up paramètres pour common, mill, drill et outline.
5. Start.

#### Utilisation de pcb2gcodeLaunch

Le script `pcb2gcodeLaunch.py` automatise l'appel à `pcb2gcode` (fourni par pcb2gcodeGUI) et ajoute des vérifications et nettoyages pour produire du G-code compatible GRBL.

#### Prérequis
- Python3 installé
- `pcb2gcode.exe` (du package pcb2gcodeGUI) accessible — son chemin est défini dans pcb2gcode_config.json.
- Fichiers Gerber (-F_Cu.gbr, -B_Cu.gbr) et Drill (`.drl`) exportés depuis KiCad
- Cloner le projet github:  https://github.com/ddolbecke/makerlab

#### Lancement

```bash
python pcb2gcodeLaunch.py
```

#### Que fait le script ?

- Recherche automatique du fichier `Edge.Cuts` pour extraire les dimensions du PCB ; sinon demande la saisie manuelle.
- Vérifie la présence des fichiers front/back/drill et affiche lesquels sont présents ou manquants.
- Ignore la couche back si elle ne contient pas de pistes, ignore le drill s'il n'y a pas de perçages.
- Lance pcb2gcode avec les options définies dans pcb2gcode_config.json pour générer les fichiers .ngc dans output/.
- Génère un fichier cuts.ngc contenant une découpe rectangulaire autour du PCB (taille automatique ou saisie).
- Nettoie le G-code produit pour GRBL (suppression des commandes incompatibles comme G64, M6, M0, G04 P0, etc.).
- Si pcb2gcode.exe n'est pas trouvé, le script demande son chemin et le mémorise dans la configuration.

Menu (résumé)

    Lancer pcb2gcode — traiter un projet
    Modifier les paramètres — éditer pcb2gcode_config.json
    Afficher les paramètres
    Lancer pcb2gcode sur plusieurs projets — parcourt les sous-dossiers et lance la génération pour chacun
    Quitter

pcb2gcode sur plusieurs projets

Pour cette option, il faut une architecture précise :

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

Chaque sous-dossier (projet1, projet2, ...) doit contenir les fichiers Gerber/Drill nommés avec la même base. Le script parcourt les sous-dossiers et lance la génération pour chacun, en plaçant les résultats dans output/. Attention au nommage des fichiers. S'ils n'ont pas le même début que le nom du dossier dans lequel ils sont, le script ne les trouvera pas.
Fichier de configuration

pcb2gcode_config.json doit contenir au minimum :

    pcb2gcode_exe: chemin vers l'exécutable
    parametres: dictionnaire d'options (ex. zsafe, zwork, zcut, cutter-diameter, drill-feed, metric, vectorial, voronoi, zero-start...)

Utilisez l'option 2 du menu pour modifier et sauvegarder ces paramètres.
Résultat

Les fichiers générés se trouvent dans [projet]/output/ (dont cuts.ngc et les .ngc produits par pcb2gcode).
CNC
Préparation

    Connecter l’Arduino à l’ordinateur à l’aide du câble USB.
    Lancer OpenBuilds Control sur l’ordinateur. download OpenBuilds Control
    Sélectionner le port COM correspondant à l’Arduino, puis cliquer sur Connect.

