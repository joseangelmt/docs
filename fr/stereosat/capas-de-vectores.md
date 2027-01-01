# Couches vectorielles
<!-- id: stereosat.panel.layers.vectors -->
<!-- origen: 19ab2cf6e5f1974560ec0dd4f6ee47007dfc3c07 -->

StereoSat dessine sur la paire stéréoscopique les géométries d'un GeoPackage (fichier `.gpkg`). StereoSat
ne modifie pas le fichier. Dans le [panneau « Couches »](panel-capas.md), chaque fichier est un nœud d'une arborescence et chaque table
de géométries du fichier constitue une couche dans ce nœud. Vous pouvez charger plusieurs fichiers à la fois.

## Charger un GeoPackage

1. Cliquez sur « Ajouter des fichiers… » dans le panneau « Couches ».
2. Sélectionnez le fichier `.gpkg`. Vous pouvez sélectionner à la fois des images, des modèles numériques de surface et des
   GeoPackage.
3. Cliquez sur « Ouvrir » dans le sélecteur de fichiers.

StereoSat ajoute au panneau un nœud replié portant le nom du fichier. Pour voir ses couches, cliquez sur la flèche du nœud.
StereoSat charge toutes les couches du fichier, sans vous demander lesquelles. Les 20 premières sont affichées et les autres
restent masquées ; pour les afficher, cochez leur case ou cliquez sur « Toutes » (voir
[Rechercher des couches et les afficher ou les masquer ensemble](#rechercher-des-couches-et-les-afficher-ou-les-masquer-ensemble)). Un
fichier dont des couches figurent déjà dans le panneau n'est pas chargé à nouveau. Sans paire ouverte, les couches sont chargées mais
ne sont pas dessinées.

StereoSat dessine les points, les lignes et les contours des polygones. StereoSat ne dessine pas le remplissage des polygones. StereoSat ignore les
courbes, les surfaces courbes, les triangles et les réseaux triangulés irréguliers.

Chaque couche doit disposer d'un système de référence de coordonnées (SRC) pris en charge par StereoSat. StereoSat ne charge pas les
couches sans SRC pris en charge et affiche la boîte de dialogue « Impossible de charger les vecteurs » en indiquant la raison.

## D'où vient la hauteur de chaque point

Pour dessiner un point en stéréo, StereoSat a besoin de sa hauteur. La hauteur provient du fichier (coordonnée Z) ou
du terrain.

| Le fichier | Hauteur utilisée par StereoSat |
|---|---|
| Contient des Z et déclare qu'il s'agit de hauteurs ellipsoïdales (mesurées par rapport à l'ellipsoïde) | La Z du fichier |
| Contient des Z et déclare qu'il s'agit d'altitudes EGM2008 (référencées au géoïde du modèle gravitationnel terrestre de 2008) | La Z du fichier |
| Contient des Z sans déclarer leur système vertical | Celle que vous choisissez dans la boîte de dialogue « Quelles hauteurs contient ce fichier ? » : la Z du fichier ou celle du terrain |
| Ne contient pas de Z, ou ne déclare pas son système vertical et toutes ses Z sont à 0 | Celle du terrain |
| Déclare un système vertical qui n'est ni ellipsoïdal ni EGM2008 | Celle du terrain ; la ligne indique « système vertical du fichier non pris en charge » |

### Fichier avec Z sans système vertical

StereoSat affiche une fois par fichier la boîte de dialogue « Quelles hauteurs contient ce fichier ? ». Choisissez une réponse et
cliquez sur « OK ». Si vous cliquez sur « Annuler », StereoSat ne charge aucune couche du fichier.

| Réponse | Quand la choisir |
|---|---|
| « Hauteurs ellipsoïdales » (sélectionnée à l'ouverture de la boîte de dialogue) | Les Z sont mesurées par rapport à l'ellipsoïde, comme les hauteurs des coefficients polynomiaux rationnels (RPC) des images, ou celles d'un récepteur GNSS (navigation par satellite) sans correction du géoïde |
| « Altitudes au-dessus du niveau de la mer (EGM2008) » | Les Z sont des altitudes au-dessus du niveau de la mer, comme celles des cartes |
| « Ignorer les hauteurs du fichier : utiliser celles du terrain » | Vous ne connaissez pas le système des Z, ou les Z ne sont pas fiables |

### Modifier les hauteurs d'une couche

1. Faites un clic droit sur la ligne de la couche.
2. Sélectionnez « Hauteurs ».
3. Choisissez « Du fichier : ellipsoïdales », « Du fichier : EGM2008 » ou « Du terrain ». Les deux premières options
   n'apparaissent pas pour une couche sans Z, ni pour une couche sans système vertical dont toutes les Z sont à 0.

Les altitudes EGM2008 nécessitent la grille du géoïde (933 Mo). Si la grille n'est pas téléchargée, StereoSat
affiche la boîte de dialogue « Grille du géoïde EGM2008 non téléchargée », qui propose de la télécharger. Vous pouvez aussi
télécharger la grille dans la section [« Géoïde »](configuracion/geoide.md) des paramètres.

### Hauteurs du terrain

Lorsqu'une couche utilise les hauteurs du terrain, StereoSat calcule la hauteur de chaque point ainsi :

1. StereoSat prend la hauteur du premier [modèle numérique de surface](modelos-digitales-de-superficies.md) (MNS, une
   grille de hauteurs) chargé qui fournit une hauteur à cet endroit.
2. Là où aucun MNS ne fournit de hauteur, StereoSat calcule la hauteur par corrélation, c'est-à-dire en recherchant le même détail du
   terrain dans les deux images.

La corrélation peut prendre plusieurs minutes. La couche apparaît progressivement et sa ligne affiche un cercle qui se remplit à mesure
que le calcul avance. Lorsque vous laissez le pointeur sur le cercle, le pourcentage s'affiche.
StereoSat calcule les couches une par une ; celles qui attendent indiquent « en attente du calcul des hauteurs… ».
Pour utiliser les hauteurs d'un MNS sans attendre la corrélation, chargez un MNS de la zone : StereoSat utilise ses
hauteurs. Là où StereoSat n'obtient aucune hauteur, la ligne est interrompue.

Au début de la corrélation, StereoSat affiche au maximum une fois par fichier chargé le message « Calcul des hauteurs des vecteurs » :

> StereoSat calcule, à partir des deux images, les hauteurs de « nom du fichier » qu'aucun MNS chargé ne fournit. Les vecteurs apparaissent progressivement. Si vous chargez un MNS de la zone, StereoSat utilise ses hauteurs.

Fermez le message avec « × ».

## Rechercher des couches et les afficher ou les masquer ensemble

Au-dessus de la liste des couches se trouvent un champ de recherche et deux boutons :

| Élément | Action |
|---|---|
| « Rechercher » | Ne laisse dans la liste que les couches dont le nom contient le texte saisi, sans tenir compte des majuscules ni des accents, et déplie les nœuds des fichiers qui contiennent ces couches. N'affiche et ne masque aucune couche sur l'image |
| « Toutes » | Coche toutes les couches qui figurent dans la liste, y compris celles des fichiers dont le nœud est replié, ainsi que la case de leurs fichiers |
| « Aucune » | Décoche toutes les couches qui figurent dans la liste. Ne modifie pas la case des fichiers |

« Toutes » et « Aucune » ne modifient pas la visibilité des couches que la recherche a exclues de la liste. Par exemple, pour afficher
uniquement les courbes de niveau :

1. Effacez le texte de « Rechercher » et cliquez sur « Aucune ».
2. Saisissez dans « Rechercher » une partie du nom des couches de courbes de niveau, comme `courbe`.
3. Cliquez sur « Toutes ».

Pour retrouver la liste complète, effacez le texte du champ. Chaque nœud retrouve son état déplié ou replié,
tel qu'il était avant la recherche.

## Ligne d'un fichier

Les fichiers apparaissent sous les images et au-dessus des MNS, dans l'ordre de chargement.

| Élément | Action |
|---|---|
| Flèche | Déplie ou replie le nœud pour afficher ou masquer la liste de ses couches |
| Case à cocher (« Afficher ou masquer les couches cochées de ce fichier ») | Affiche ou masque sur l'image les couches cochées du fichier. Ne modifie pas les cases des couches |
| Nom | Nom du fichier. Lorsque vous laissez le pointeur sur le nom, StereoSat affiche le chemin du fichier |
| État | Nombre de couches cochées et, si une couche visible ne peut pas être dessinée, la raison ou le nombre de couches avec avertissements |
| Cercle | Progression du calcul des couches visibles du fichier. Tourne tant que la progression est à 0 % et se remplit à partir de 1 %. Disparaît lorsque le calcul est terminé |
| « × » (« Retirer le fichier ») | Retire le fichier du panneau ; ne le supprime pas du disque |
| Menu contextuel : « Zoom étendu » | Ajuste la vue aux couches visibles du fichier qui sont calculées et dont une partie au moins se trouve dans la paire |
| Menu contextuel : « Afficher toutes les couches de ce fichier » | Coche toutes les couches du fichier ainsi que la case du fichier |
| Menu contextuel : « Masquer toutes les couches de ce fichier » | Décoche toutes les couches du fichier |
| Menu contextuel : « Retirer toutes les couches de ce fichier » | Retire le fichier du panneau, comme « × » |
| Menu contextuel : « Propriétés… » | Ouvre la boîte de dialogue des propriétés du fichier (voir [Propriétés d'un fichier ou d'une couche](#propriétés-dun-fichier-ou-dune-couche)) |
| Double-clic sur la ligne | Exécute « Zoom étendu » |

## Ligne d'une couche

Pour que StereoSat dessine une couche, la case de la couche et celle de son fichier doivent être cochées. La première couche de la liste est dessinée
au-dessus des autres.

| Élément | Action |
|---|---|
| Case à cocher (« Afficher ou masquer la couche ») | Affiche ou masque la couche ; elle reste chargée |
| Case de couleur (« Couleur de la couche ») | Ouvre le sélecteur de couleur |
| Nom | Nom de la table du GeoPackage. Lorsque vous laissez le pointeur sur le nom, StereoSat affiche le chemin du fichier, le SRC, le nombre d'entités et celui des sommets sans hauteur. Si StereoSat a choisi entre plusieurs transformations de datum (système géodésique de référence), il affiche aussi celle retenue |
| État | Nombre d'entités, SRC, type de hauteurs et, si la couche n'est pas dessinée, la raison |
| Cercle | Tourne tant que la lecture ou le calcul de la couche est en attente ou que StereoSat la lit, et se remplit à mesure que le calcul progresse. Disparaît lorsque StereoSat termine le calcul de la couche. Une couche décochée dont la lecture ou le calcul est en attente n'a pas de cercle |
| « × » (« Retirer la couche ») | Retire la couche ; ne supprime pas le fichier |
| Menu contextuel : « Zoom sur la couche » | Ajuste la vue à la couche ; cette entrée est activée lorsque la couche est calculée et qu'une partie au moins se trouve dans la paire |
| Menu contextuel : « Aller à la première géométrie de cette couche » | Place le curseur sur la première géométrie de la couche, dans l'ordre du fichier, que StereoSat dessine à l'intérieur des deux images de la paire. Ne modifie pas l'échelle |
| Menu contextuel : « Aller à la dernière géométrie de cette couche » | Place le curseur sur la dernière géométrie de la couche, dans l'ordre du fichier, que StereoSat dessine à l'intérieur des deux images de la paire. Ne modifie pas l'échelle |
| Menu contextuel : « Couleur… » | Ouvre le sélecteur de couleur |
| Menu contextuel : « Hauteurs » | Permet de choisir la provenance des hauteurs utilisées pour dessiner la couche |
| Menu contextuel : « Propriétés… » | Ouvre la boîte de dialogue des propriétés de la couche |
| Double-clic sur la ligne | Exécute « Zoom sur la couche » |

« Aller à la première géométrie de cette couche » et « Aller à la dernière géométrie de cette couche » sont activées lorsque le calcul de la couche est
terminé, y compris celui des hauteurs par corrélation si elle en a besoin, et qu'une partie au moins de la couche se trouve dans la paire. StereoSat ignore les géométries qui n'ont
pas de hauteur, car il ne les dessine pas.

À la fermeture de StereoSat, le programme n'enregistre ni la visibilité, ni la couleur, ni l'option de hauteur choisie pour chaque couche.

## Propriétés d'un fichier ou d'une couche

1. Faites un clic droit sur la ligne du fichier ou de la couche.
2. Sélectionnez « Propriétés… ».

La boîte de dialogue affiche :

- le chemin du fichier ;
- le SRC ;
- le nombre d'entités et le nombre de géométries de type point, ligne ou polygone ;
- le type de hauteurs utilisé par StereoSat ;
- les coordonnées minimales et maximales de X, Y et Z des géométries du fichier ou de la couche. Si le SRC est géographique, la boîte de dialogue affiche
  la longitude et la latitude en degrés.

Pour un fichier, la boîte de dialogue affiche aussi le nombre de couches et combien sont cochées. Si les couches utilisent plusieurs SRC, la boîte de dialogue
affiche séparément les coordonnées minimales et maximales de chaque SRC.

StereoSat lit tout le fichier pour calculer les coordonnées minimales et maximales. Si le fichier est volumineux, la boîte de dialogue
affiche « Lecture du fichier… » jusqu'à ce que StereoSat ait terminé de le lire. Vous pouvez fermer la boîte de dialogue sans attendre.

## Couleur et épaisseur

StereoSat utilise la couleur, l'épaisseur des lignes et la taille des points du style par défaut enregistré dans le GeoPackage
pour la couche (table `layer_styles`, au format SLD, Styled Layer Descriptor). Si le fichier n'indique
pas de couleur, StereoSat en attribue une parmi cinq couleurs. Si le fichier n'indique pas l'épaisseur ou la taille en pixels,
StereoSat utilise des lignes de 2 pixels et des points de 7 pixels. L'épaisseur des lignes va de 1 à 10 pixels et la taille
des points, de 3 à 32 pixels, bornes comprises.

Pour modifier la couleur, cliquez sur la case de couleur de la ligne et choisissez-en une autre. L'épaisseur ne peut pas être modifiée dans
StereoSat.

Avec la disposition « Anaglyphe », StereoSat dessine pour l'œil gauche les composantes rouge et verte de la couleur
et pour l'œil droit, les composantes verte et bleue. Un rouge pur n'est dessiné que pour l'œil gauche, et un
bleu pur, que pour l'œil droit. Le blanc est dessiné pour les deux yeux.

## Si la couche n'est pas visible

Vérifiez que la case de la couche et celle de son fichier sont cochées, et lisez l'état de la ligne de la couche. Si la
couche ne figure pas dans la liste, dépliez le nœud de son fichier et effacez le texte de « Rechercher ».

| État de la ligne | Cause | Solution |
|---|---|---|
| « nécessite une paire stéréoscopique » | Aucune paire n'est ouverte | Ouvrez une paire (voir [Panneau « Couches »](panel-capas.md)) |
| « en attente… », « en attente du calcul des hauteurs… » ou un cercle de progression | StereoSat n'a pas terminé de lire ou de calculer la couche | Attendez |
| « hors de la paire » | La couche ne contient aucune géométrie dans la zone des images | Ouvrez une paire couvrant la zone de la couche, ou vérifiez le SRC du fichier |
| « aucune hauteur : chargez un MNS » | La couche a besoin des hauteurs du terrain et StereoSat ne peut pas les obtenir | Chargez un MNS de la zone |
| « hauteurs incompatibles avec la paire » | StereoSat ne peut pas convertir les hauteurs dans le système vertical de la paire | Choisissez « Du terrain » dans « Hauteurs » |
| « grille non téléchargée » | La couche utilise des altitudes EGM2008 et la grille du géoïde manque | Téléchargez la grille dans [« Géoïde »](configuracion/geoide.md) |
| « calcul impossible » | Le calcul de la couche a échoué | Laissez le pointeur sur la ligne pour lire le détail |
| « non dessinée : limite de vecteurs atteinte » | Les couches visibles dépassent le nombre maximal de segments que StereoSat dessine | Masquez ou retirez d'autres couches |

La ligne peut aussi indiquer « dessin partiel : limite de vecteurs atteinte », « dessin partiel : mémoire graphique insuffisante », « N entités omises » (géométries que StereoSat ne peut pas lire ou ne prend pas en charge) et
« N sommets sans hauteur ».

Les problèmes du fichier n'apparaissent pas sur la ligne, mais dans la boîte de dialogue « Impossible de charger les vecteurs » :

| Motif indiqué dans la boîte de dialogue | Solution |
|---|---|
| « est verrouillé par un autre programme » | Fermez ce programme ou attendez que le programme libère le verrou sur le fichier, puis ajoutez à nouveau le fichier |
| « son système de référence de coordonnées n'est pas défini » | Attribuez un SRC à la couche avec le programme qui a créé le fichier |
| « son système de référence de coordonnées n'est pas pris en charge » | Convertissez la couche dans un SRC pris en charge par StereoSat |
| « n'est pas un GeoPackage », « Impossible d'ouvrir » comme GeoPackage ou « Impossible de lire le GeoPackage » | Vérifiez que le fichier est un GeoPackage et que vous avez l'autorisation de le lire |
| « n'a pas de couches vectorielles » | Choisissez un fichier contenant des tables de géométries |
