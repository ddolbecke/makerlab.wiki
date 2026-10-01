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
1.Quand le schéma est terminé, il faut cliquer sur `Basculer` pour créer le PCB.

<details>
<summuray>Voir Image</summary>
<img src="image/basculer.png" alt="Bouton Basculer" width="800">
</details>

2.Placer correcteent les composants.

3.Quand tout les composants sont bien placés, place au routage manuel (càd dessiner les chemins entre les composants).

<details>
<summuray>Voir Image</summary>
<img src="image/routage.png" alt="Bouton routage" width="800">
</details>

Mettez la largeur de piste à 12 mil. Ensuite, reliez vos différents composants selon les lignes jaunes.

>[!WARNING]
>Il ne faut pas que les routes s'entrecroisent.

4.Ajouter dossier pcb-gcode master.

Afin de pouvoir créer le fichier `gcode` en lien avec le pcb crée à l'instant, il faut modifier le chemin de répertoire pour UPL. Choississez le répertoire `pcb-gcode-master`.

<details>
<summuray>Voir Image</summary>
<img src="image/path_ULP.png" alt="Choix du répoertoire" width="800">
</details>

5.Configuration.

Si dessous, se trouvent les configurations recommandées pour la CNC du makerlab. À adapter en fonction de la machine utilisée.

<details>
<summuray>Voir Images</summary>
<img src="image/single_pass.png" alt="Isolation single pass" width="800">

<img src="image/option_ULP.png" alt="Option ULP" width="800">

<img src="image/gcode_option.png" alt="Option gcode" width="800">
</details>

Pour plus d'explications, il faut se référer à la doc de Victor Grand-Jean.

6.Emplacement fichier.

[!TIP]
Contrairement à *Eagle* qui stocke les projets localement, *Fusion 360* lui les stocke dans son cloud. Ils se trouvent dans un dossier local caché qu’Autodesk appelle le *cache de travail*. Tu peux retrouver ton dossier à cet emplacement : `C:\Users\<user>\AppData\Local\Temp\Neutron\ElectronFileOutput`. Il faudra encore trouver lequel correspond au bon projet. Quand il est trouvé, copie le dossier à un endroit plus facile à retrouver et renomme le.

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

[!TIP]
Intègre le langage Français.

[!WARNING]
Les virgules sont à placé au format Anglais c'est-à-dire avec un point: `;`.

##### Raison arrêt d'installation

Certains packages nécessitent une vieille version de python (pré python3)


