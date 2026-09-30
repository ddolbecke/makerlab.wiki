# Laser cutting

## Logiciel
[LightBurn](https://lightburnsoftware.com/)

## Création
Deux possibilités :
- Créer ton propre schéma. [(Il existe beacoup de tutoriels *youtube* pour prendre l'outil en main)](https://www.youtube.com/playlist?list=PLwL4iB6JZSDxdnUKPOY-Qpv1DnUoLxHue)
- Utiliser un site pour exporter des fichiers déjà fait. (_exemple :_ [card holder](https://boxes.hackerspace-bamberg.de/?language=fr))

## Utilisaton
- Branche le cable USB de la découpeuse laser sur ton ordinateur.
- Normalement, *LightBurn* détectera la découpeuse laser. Si ce n'est pas le cas, éteinds et rallume la machine et/ou débranche le câble USB-A. Si le problème persiste, teste avec un autre ordinateur.

<details>
<summary>Détails</summary>
<img src="image/detecter_laser.png" alt="Trouver une découpeuse laser" width="800">
</details>

- Le laser doit automatiquement se placer en bas à gauche, dans la console tape `g92 x0 y0 z0` pour remettre les axes à zero. Sans cette commande, le laser ne sera pas centré correctement et se déplacera au delà des limites physiques de la machine.
- Place ta planche sur la surface de travail.
- Dans la section `Déplacer`, dirige le laser pour le positionner à ta convenance. Le bouton `home` permet de positionner le laser en `0,0,0`.

<details>
<summary>Détails</summary>
<img src="image/deplacer_laser.png" alt="Section Déplacer" width="750">
</details>

- Descends le laser (via `Lightburn` ou les molettes de la machines) jusqu'à ce que le cache rouge effleure la cale transparente puis enlève la cale.
- Gère tes calques (d'abord dessiner , puis découper).

<details>
<summary>Détails</summary>
<img src="image/opti_decoupe.png" alt="Gestion des calques" width="800">
</details>

- Avec le bouton `Cadrer`, tu peux vérifier si ta zone de découpe est bien mise. Dans les options d'optimisation, il est possible de changer l'ordre des coupes. (Voir la section dédiées dans [Fonctionnalité utile](https://github.com/ddolbecke/makerlab/wiki/Laser-Cutting#fonctionnalit%C3%A9s-utiles))

<details>
<summary>Détails</summary>
<img src="image/cadrage.png" alt="Cadrage" width="750">
</details>

- Si tout est bon, tu peux démarrer la découpe.

<details>
<summary>Détails</summary>
<img src="image/demarrer.png" alt="Cadrage" width="750">
</details>

## Paramètres d'utilisation
Voici quelques recommandations pour chaque nombre de passage pour éviter au maximum les brûlures. À adapter en fonction des préférences. Il y a les mesures pour du bois de 4 mm et de 3 mm.

Voir aussi les planches de tests qui trainent dans le makerlab.

### Bois 4mm
#### Recommandations

<details>
<summary>Voir le tableau</summary>

| nom        | vitesse     | puissance(%)    | nb passage|
| :---:      | :---        | :---            | :--- |
| découpes   | 300         | 60              | 4 |
|            | 300         | 80              | 3 |
| lignes     | 3000        | 40              | 4 |
|            | 3000        | 40              | 3 |
|            | 3000        | 60              | 2 |
|            | 1000        | 40              | 1 |

</details>

#### Toute les possibilités

<details>
<summary>Détails</summary>
<img src="image/metrique4mm.jpg" alt="Métrique 4mm" width="750">
</details>

### Bois 3mm
#### Recommandations

<details>
<summary>Voir le tableau</summary>

| nom       |vitesse    |puissance(%)   |nb passage|
| :---:     | :---      | :---          | :---|
| découpes  | 300       | 60            | 4 |
|           | 300       | 80            | 3 |
| lignes    | 300       | 60            | 2 |
|           | 300       | 50            | 3 |
|           | 600       | 70            | 4 |
|           | 1000      | 40            | 1 |

</details>

#### Toute les possibilités

<details>
<summary>Détails</summary>
<img src="image/metrique3mm.jpg" alt="Métrique 3mm" width="750">
</details>

#### Remplissage

<details>
<summary>Détails</summary>
<img src="image/remplissage.jpg" alt="Remplissage" width="750">
</details>

## Fonctionnalités utiles
### Tracer l'image
Grâce à l'option `Tracer l'image`, il possible de transformer une image en un format compréhensible par `Ligthburn`. L'option se trouve dans `Outils` >  `Tracer l'image` ou après avoir sélectionner l'image, `alt + t`;

### Aperçu
L'option `Aperçu` permet de visualiser comment la découpeuse laser va faire son parcours. Une info utile visible dans cette option est le temps que cela va prendre. Un remplissage d'une forme augmente fortement le temps de découpe.

### Paramètre d'optimisation
Dans l'onglet `Laser`, il y a un bouton `Paramètre d'optimisation` qui permet de gagner un peu de temps et/ou éviter des pertes de bois. *Par exemple*, il est possible de faire chaque groupe de forme une par une (tracer + découpe) à la place de tout tracer puis tout découper. Ce qui permet d'éviter de perdre toute une planche à cause d'un imprévu. (Voir [Vidéo explicative](https://www.youtube.com/watch?v=w1hG1wv8tS4))

### Sélection groupée
- Le groupe permet de lier plusieurs formes pour les manipuler en même temps.
- En vert, tu vois la sélection active. (Déplacer la souris vers la gauche)
- En rouge, tu vois les autres éléments liés au même groupe. (Déplacer la souris vers la droite)

### Remplissage décalé
En plus des modes `lignes` et `remplissage` pour les calques, il y a aussi l'option `remplissage décalé` qui peut être utile pour des formes arrondies. Ce qui permet de gagner du temps sur le temps de découpe.

### Booléen
En sélectionnant plusieurs formes, il est possible de les fusionner de différentes manières (`union`, `intersection`, `soustraire`). Une fonctionnalité utile liée, c'est l'assistant qui au survol de chaque type, montre le résultat attendu. (`ctrl + b`)

### Décaler les formes
`Décaler les formes` permet, en sélectionnant une forme, de la dupliquer vers l'extérieur ou l'intérieur pour imbriquer une même forme mais de tailles différentes sans devoir manuellement la dupliquer, changer la tailler, faire attention que les proportions restent correctes et centrer les formes (`ctrl + o`)

### Répétition matricielle/circulaire
Via les options répétition matricielle et circulaire, il est possible de dupliquer une forme pour créer une matrice contenant la forme sélectionnée. *Par exemple*, après avoir finit de désigner un jeton de jeu, à la place de le dupliquer via `ctrl + d` et de replacer le tout pour prendre la place voulue, la répétition matricielle permet de choisir le nombre d'entité sur l'axe x et y désiré, ou indiquer la place maximum que cela doit prendre.

### Appliquer le chemin au texte
Il possible de faire suivre un chemin à un texte en sélection la forme et le texte désirés. `Clique droit` après la sélection, l'option `Appliquer le chemin` au texte sera proposé. Dans `Option de texte`, il est possible de changer l'alignement du texte avec la forme, l'espace qu'il prend, etc.

### Afficher le laser lors du cadrage
Voir le laser lors du cadrage facilite le placement de la planche ou vérifier que le laser n'aille pas à un endroit non désiré. Pour ça, il faut aller dans `Paramètre du périphérique` > `Paramètre de base` > `Autres options` > et activer :
- Activer le bouton de déclenchement du laser
- Laser activé lors du cadrage : x,00% (de préférence une petite valeur)
