# Stéréoscopie
<!-- id: stereosat.config.estereoscopia -->
<!-- origen: 8b5f4755f6a0ab695d3bfcc155cb879c1f896c49 -->

La section « Stéréoscopie » permet de choisir comment la fenêtre principale affiche les deux images d'une
paire (une paire comprend deux images du même terrain, une pour chaque œil).

## Disposition

Choisissez une option dans « Disposition ».

| Option | Affichage des images |
|---|---|
| « Monoscopique » (par défaut) | Une seule image dans toute la zone d'affichage |
| « Division horizontale » | Celle de l'œil gauche dans la moitié gauche et celle de l'œil droit dans la moitié droite, comprimées horizontalement de moitié |
| « Stéréoscope » | Celle de l'œil gauche dans la moitié gauche et celle de l'œil droit dans la moitié droite, sans compression |
| « Division verticale » | Celle de l'œil gauche dans la partie inférieure et celle de l'œil droit dans la partie supérieure |
| « Anaglyphe » | Les deux dans toute la zone d'affichage, chacune dans ses canaux de couleur ; à regarder avec des lunettes anaglyphes rouge et cyan |

La disposition s'applique immédiatement et sera utilisée au démarrage de StereoSat. Tant que la fenêtre
[« Stéréo SBS »](../pestana-inicio/vision-estereoscopica.md) (lunettes côte à côte) est ouverte, la fenêtre
principale affiche une seule image.

## Nord dans la moitié supérieure

Lors de la formation d'une paire, StereoSat fait pivoter les images pour que le décalage entre les deux vues
d'un même point, qui produit le relief, soit horizontal à l'écran. Cette rotation peut placer le nord du
terrain dans la moitié inférieure.

Si vous activez « Nord dans la moitié supérieure » et que le nord se trouve en bas, StereoSat fait pivoter
les deux images de 180° et les intervertit entre les deux yeux pour que le relief reste correct. L'option
est désactivée par défaut. La commande « Nord dans la moitié supérieure » (`north_in_upper_half`) l'active
ou la désactive depuis la [boîte de commandes](../cuadro-de-comandos.md).
