# Estereoscopía
<!-- id: stereosat.config.estereoscopia -->

La sección «Estereoscopía» elige cómo dibuja la ventana principal las dos imágenes de un par (un par son dos
imágenes del mismo terreno, una para cada ojo).

## Disposición

Elige una opción en «Disposición».

| Opción | Cómo se dibujan las imágenes |
|---|---|
| «Monoscópica» (por defecto) | Una sola imagen en toda la zona de la imagen |
| «Dividido horizontal» | La del ojo izquierdo en la mitad izquierda y la del derecho en la mitad derecha, comprimidas horizontalmente a la mitad |
| «Estereoscopio» | La del ojo izquierdo en la mitad izquierda y la del derecho en la mitad derecha, sin compresión |
| «Dividido vertical» | La del ojo izquierdo en la franja inferior y la del derecho en la franja superior |
| «Anaglifo» | Las dos en toda la zona de la imagen, cada una en sus canales de color; se ve con gafas anaglifo rojo y cian |

La disposición se aplica en el momento y es la disposición con la que arranca StereoSat. Mientras la ventana
de [«Estéreo SBS»](../pestana-inicio/vision-estereoscopica.md) (gafas lado a lado) está abierta, la ventana
principal muestra una sola imagen.

## Norte en la mitad superior

Al formar un par, StereoSat gira las imágenes para que el desplazamiento entre las dos vistas de un mismo
punto, que produce el relieve, sea horizontal en pantalla. Ese giro puede dejar el norte del terreno en la mitad inferior.

Si activas «Norte en la mitad superior» y el norte queda abajo, StereoSat gira las dos imágenes 180° y cambia cuál ve cada ojo, de modo que el
relieve sigue siendo correcto. La opción está desactivada por defecto. El comando «Norte en la mitad
superior» (`north_in_upper_half`) la activa y la desactiva desde el [cuadro de
comandos](../cuadro-de-comandos.md).
