# Documentation Imprimante 3D PrusaSlicer

Nous allons utiliser PursaSlicer mais il faut savoir qu'il existe d'autres logiciel. Cura est une autre alternative qui est un peu plus simple, elle utilise plein de différentes machines et on peu rajouter beaucoup de plugins.
Pluraslicer lui offre un contrôle granulaire, permet de faire des impressions complexes et du remplissage avancé, des ajustements performants et un paramètrages de qualité.

## Installation sur votre appareil :

Il faut commencer par installer l’application [PrusaSlicer](https://www.prusa3d.com/fr/p/prusaslicer/)

Ensuite, suivre le Wizard d’installation et ajouter le/les Nozzle de l’imprimante (Ici, le nozzle 4mm standard de la machine MK4S).

<details>
<summary>Voir image</summary>
<img src="image/mk4_family_nozzle.png" alt="MK4S Nozzle 4mm" width="327" height="268">
</details>

Terminer l’installation avec le Wizard, toutes les options par défaut sont correctes.

## Type de fichiers supportés

Vous pouvez importer vos modèles 3D sous ces différentes extensions de fichier pour les ouvrir dans l’application PrusaSlicer.

- 3MF
- STL
- STEP
- OBJ
- AMF

Il faut choisir le type de filament par rapport à celui que vous comptez utiliser avec l’imprimante.

*Exemple : Je veux utiliser un filament PLA noir basique, il faut donc changer le paramètre Generic PLA dans la catégorie `Filament`:* 

<details>
<summary>Voir image</summary>
<img src="image/choix_filament.png" alt="Choix du filament" width="410" height="249">
</details>

Une fois le paramètrage fait, on peut exporter le modèle sous forme de G-code : 

<details>
<summary>Voir image</summary>
<img src="image/bgcode.png" alt="Exportation g-code" width="404" height="237">
</details>
On peut ensuite ajouter ce fichier `.bgcode` sur la clé USB et la remettre dans l’imprimante. Il suffit ensuite de choisir *impression* sur l’imprimante et choisir le fichier que l’on a ajouté à la clé USB.

# Setup Pour Imprimante Ender-3 S1 Pro

On peut aussi utiliser PrusaSlicer pour cette imprimante, comme il faut de toute façon créer un profil customisé peut importe l’application.

Il faut commencer par ajouter une imprimante sur PrusaSlicer.

<details>
<summary>Voir image</summary>
<img src="image/choix_imprimante.png" alt="Choix de l'imprimante" width="318" height="97">
</details>

On peut ensuite la paramétrer : 

<details>
<summary>Voir image</summary>
<img src="image/ajout_imprimante.png" alt="Ajout d'une nouvelle imprimante Creality" width="369" height="302">
<img src="image/creality_ender3_s1_pro.png" alt="Choix du nozzle de la nouvelle imprimante (4mm)" width="407" height="296">
</details>

On peut ensuite continuer normalement l’installation, les options par défaut sont aussi bonnes ici et on procède de la même façon pour les fichiers.
La seule différence ici c'est qu'on ne travail plus avec une clé USB mais avec une carte SD.





