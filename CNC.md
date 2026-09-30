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
