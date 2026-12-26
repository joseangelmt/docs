# Estereoscòpia
<!-- id: stereosat.config.estereoscopia -->
<!-- origen: 8b5f4755f6a0ab695d3bfcc155cb879c1f896c49 -->

La secció «Estereoscòpia» permet triar com dibuixa la finestra principal les dues imatges d'un parell (un parell són dues
imatges del mateix terreny, una per a cada ull).

## Disposició

Tria una opció a «Disposició».

| Opció | Com es dibuixen les imatges |
|---|---|
| «Monoscòpica» (per defecte) | Una sola imatge a tota la zona de la imatge |
| «Divisió horitzontal» | La de l'ull esquerre a la meitat esquerra i la del dret a la meitat dreta, comprimides horitzontalment a la meitat |
| «Estereoscopi» | La de l'ull esquerre a la meitat esquerra i la del dret a la meitat dreta, sense compressió |
| «Divisió vertical» | La de l'ull esquerre a la franja inferior i la del dret a la franja superior |
| «Anàglif» | Totes dues a tota la zona de la imatge, cadascuna als seus canals de color; es veu amb ulleres d'anàglif vermell i cian |

La disposició s'aplica al moment i és la disposició amb què s'inicia StereoSat. Mentre la finestra
d'[«Estèreo SBS»](../pestana-inicio/vision-estereoscopica.md) (ulleres costat a costat) està oberta, la finestra
principal mostra una sola imatge.

## Nord a la meitat superior

En formar un parell, StereoSat gira les imatges perquè el desplaçament entre les dues vistes d'un mateix
punt, que produeix el relleu, sigui horitzontal a la pantalla. Aquest gir pot deixar el nord del terreny a la meitat inferior.

Si actives «Nord a la meitat superior» i el nord queda a baix, StereoSat gira les dues imatges 180° i canvia quina veu cada ull, de manera que el
relleu continua sent correcte. L'opció està desactivada per defecte. L'ordre «Nord a la meitat
superior» (`north_in_upper_half`) l'activa i la desactiva des del [quadre
d'ordres](../cuadro-de-comandos.md).
