# Capas de vectores
<!-- id: stereosat.panel.layers.vectors -->

StereoSat dibuja sobre el par estereoscópico las geometrías de un GeoPackage (fichero `.gpkg`). StereoSat
no modifica el fichero. Cada tabla de geometrías del fichero es una capa del [panel «Capas»](panel-capas.md).

## Cargar un GeoPackage

1. Pulsa «Añadir ficheros…» en el panel «Capas».
2. Selecciona el fichero `.gpkg`. Puedes seleccionar a la vez imágenes, modelos digitales de superficies y
   GeoPackage.
3. Pulsa «Abrir» en el selector de ficheros.

StereoSat carga todas las capas del fichero, sin preguntar cuáles. Las 20 primeras se muestran y las demás
quedan ocultas; para verlas, marca su casilla o pulsa «Todas» (ver
[Buscar capas y mostrarlas u ocultarlas a la vez](#buscar-capas-y-mostrarlas-u-ocultarlas-a-la-vez)). Un
fichero que ya tiene capas en el panel no se vuelve a cargar. Sin un par abierto, las capas se cargan y no
se dibujan.

StereoSat dibuja puntos, líneas y contornos de polígonos. No dibuja el relleno de los polígonos. Omite las
curvas, las superficies curvas, los triángulos y las redes irregulares de triángulos.

Cada capa necesita un sistema de referencia de coordenadas (SRC) que StereoSat admita. StereoSat no carga las
capas sin un SRC admitido y muestra el cuadro «No se pudieron cargar los vectores» con el motivo.

## De dónde sale la altura de cada punto

Para dibujar un punto en estéreo, StereoSat necesita su altura. La altura sale del fichero (coordenada Z) o
del terreno.

| El fichero | Altura que usa StereoSat |
|---|---|
| Tiene Z y declara que son alturas elipsoidales (medidas sobre el elipsoide) | La Z del fichero |
| Tiene Z y declara que son alturas EGM2008 (referidas al geoide del modelo gravitatorio terrestre de 2008) | La Z del fichero |
| Tiene Z y no declara su sistema vertical | La que elijas en el cuadro «¿Qué alturas tiene este fichero?»: la Z del fichero o la del terreno |
| No tiene Z, o no declara su sistema vertical y todas sus Z son 0 | La del terreno |
| Declara un sistema vertical que no es ni elipsoidal ni EGM2008 | La del terreno; la fila muestra «sistema vertical del fichero no admitido» |

### Fichero con Z sin sistema vertical

StereoSat muestra una vez por fichero el cuadro «¿Qué alturas tiene este fichero?». Elige una respuesta y
pulsa «Aceptar». Si pulsas «Cancelar», StereoSat no carga ninguna capa del fichero.

| Respuesta | Cuándo elegirla |
|---|---|
| «Alturas elipsoidales» (marcada al abrirse el cuadro) | Las Z se miden sobre el elipsoide, como las alturas de los coeficientes polinómicos racionales (RPC) de las imágenes, o las de un receptor GNSS (navegación por satélite) sin corrección de geoide |
| «Alturas sobre el nivel del mar (EGM2008)» | Las Z son alturas sobre el nivel del mar, como las de los mapas |
| «No usar las alturas del fichero: usar las del terreno» | No conoces el sistema de las Z, o las Z no son fiables |

### Cambiar las alturas de una capa

1. Haz clic con el botón derecho en la fila de la capa.
2. Selecciona «Alturas».
3. Elige «Del fichero: elipsoidales», «Del fichero: EGM2008» o «Del terreno». Las dos primeras opciones no
   aparecen en una capa sin Z, ni en una capa sin sistema vertical con todas sus Z a 0.

Para las alturas EGM2008 se necesita la malla del geoide (933 MB). Si la malla no está descargada, StereoSat
muestra el cuadro «Malla del geoide EGM2008 no descargada», que ofrece descargarla. La malla también se puede
descargar en la sección [«Geoide»](configuracion/geoide.md) de la configuración.

### Alturas del terreno

Cuando una capa usa las alturas del terreno, StereoSat calcula la altura de cada punto así:

1. Toma la altura del primer [modelo digital de superficies](modelos-digitales-de-superficies.md) (MDS, una
   rejilla de alturas) cargado que tiene altura en ese punto.
2. Donde ningún MDS tiene altura, calcula la altura por correlación, es decir, buscando el mismo detalle del
   terreno en las dos imágenes.

La correlación puede tardar varios minutos. La capa aparece por partes y la fila muestra el avance: «calculando las alturas… N %».
StereoSat calcula las capas de una en una; las que esperan muestran «a la espera de calcular las alturas…».
Para usar las alturas de un MDS sin esperar a la correlación, carga un MDS de la zona: StereoSat usa sus
alturas. Donde no consigue ninguna altura, la línea queda interrumpida.

Al empezar la correlación, StereoSat muestra como máximo una vez por fichero cargado el aviso «Calculando
las alturas de los vectores»:

> StereoSat está calculando, a partir de las dos imágenes, las alturas de «nombre del fichero» que no da ningún MDS cargado. Los vectores aparecen poco a poco. Si cargas un MDS de la zona, StereoSat usa sus alturas.

Cierra el aviso con «×».

## Buscar capas y mostrarlas u ocultarlas a la vez

Encima de la lista de capas hay un cuadro de búsqueda y dos botones:

| Elemento | Acción |
|---|---|
| «Buscar capas» | Deja en la lista solo las capas cuyo nombre contiene el texto que escribes, sin distinguir mayúsculas ni acentos. No muestra ni oculta ninguna capa en la imagen |
| «Todas» | Muestra todas las capas que están en la lista |
| «Ninguna» | Oculta todas las capas que están en la lista |

«Todas» y «Ninguna» no cambian las capas que la búsqueda ha dejado fuera de la lista. Por ejemplo, para ver
solo las curvas de nivel:

1. Borra el texto de «Buscar capas» y pulsa «Ninguna».
2. Escribe en «Buscar capas» una parte del nombre de las capas de curvas de nivel, como `curva`.
3. Pulsa «Todas».

Para volver a ver la lista completa, borra el texto del cuadro.

## Fila de una capa

Las capas aparecen debajo de las imágenes y encima de los MDS, en el orden de carga. La primera capa de la
lista se dibuja encima de las demás.

| Elemento | Acción |
|---|---|
| Casilla («Mostrar u ocultar la capa») | Muestra u oculta la capa; la capa sigue cargada |
| Cuadro de color («Color de la capa») | Abre el selector de color |
| Nombre | Nombre de la tabla del GeoPackage. Al detener el puntero sobre el nombre, muestra la ruta del fichero, el SRC, el número de entidades y el de vértices sin altura. Si StereoSat ha elegido entre varios cambios de datum (sistema geodésico de referencia), muestra también el elegido |
| Estado | Número de entidades, SRC, tipo de alturas y avance del cálculo o motivo por el que la capa no se dibuja |
| «×» («Quitar la capa») | Quita la capa; no borra el fichero |
| Menú contextual: «Zoom a la capa» | Ajusta la vista a la capa; está habilitada cuando la capa está calculada y tiene alguna parte dentro del par |
| Menú contextual: «Color…» | Abre el selector de color |
| Menú contextual: «Alturas» | Elige de dónde salen las alturas con las que se dibuja la capa |
| Menú contextual: «Quitar todas las capas de este fichero» | Quita las capas del mismo GeoPackage |
| Doble clic en la fila | Ejecuta «Zoom a la capa» |

StereoSat no guarda la visibilidad, el color ni las alturas elegidas cuando lo cierras.

## Color y grosor

StereoSat toma el color, el grosor de línea y el tamaño del punto del estilo por defecto que el GeoPackage
guarda para la capa (tabla `layer_styles`, en formato SLD, Styled Layer Descriptor). Si el fichero no indica
un color, StereoSat asigna uno de cinco colores. Si el fichero no indica el grosor o el tamaño en píxeles,
StereoSat usa líneas de 2 píxeles y puntos de 7 píxeles. El grosor de línea va de 1 a 10 píxeles y el tamaño
del punto, de 3 a 32 píxeles, con los extremos incluidos.

Para cambiar el color, pulsa el cuadro de color de la fila y elige otro. El grosor no se puede cambiar en
StereoSat.

Con la disposición «Anaglifo», StereoSat dibuja para el ojo izquierdo los componentes rojo y verde del color
y para el ojo derecho, los componentes verde y azul. Un rojo puro solo se dibuja para el ojo izquierdo, y un
azul puro, solo para el derecho. El blanco se dibuja para los dos ojos.

## Si la capa no se ve

Comprueba que la casilla de la capa está marcada y lee el estado de su fila. Si la capa no está en la lista,
borra el texto de «Buscar capas».

| Estado de la fila | Causa | Solución |
|---|---|---|
| «necesita un par estereoscópico» | No hay un par abierto | Abre un par (ver [Panel «Capas»](panel-capas.md)) |
| «en espera…», «leyendo…», «calculando… N %» o «calculando las alturas… N %» | StereoSat no ha terminado de leer o de calcular la capa | Espera |
| «fuera del par» | La capa no tiene geometrías en la zona de las imágenes | Abre un par de la zona de la capa, o comprueba el SRC del fichero |
| «sin alturas: carga un MDS» | La capa necesita alturas del terreno y StereoSat no puede obtenerlas | Carga un MDS de la zona |
| «alturas no compatibles con el par» | StereoSat no puede convertir las alturas al sistema vertical del par | Elige «Del terreno» en «Alturas» |
| «malla no descargada» | La capa usa alturas EGM2008 y falta la malla del geoide | Descarga la malla en [«Geoide»](configuracion/geoide.md) |
| «no se pudo calcular» | Ha fallado el cálculo de la capa | Detén el puntero en la fila para leer el detalle |
| «sin dibujar: límite de vectores alcanzado» | Las capas visibles superan el número máximo de tramos que StereoSat dibuja | Oculta o quita otras capas |

La fila también puede mostrar «dibujada en parte: límite de vectores alcanzado», «dibujada en parte: falta
memoria de la tarjeta gráfica», «N entidades omitidas» (geometrías que StereoSat no puede leer o no admite) y
«N vértices sin altura».

Los problemas del fichero no aparecen en la fila, sino en el cuadro «No se pudieron cargar los vectores»:

| Motivo del cuadro | Solución |
|---|---|
| «está bloqueado por otro programa» | Cierra ese programa o espera a que termine y vuelve a añadir el fichero |
| «no define su sistema de referencia de coordenadas» | Asigna un SRC a la capa con el programa que creó el fichero |
| «su sistema de referencia de coordenadas no está admitido» | Convierte la capa a un SRC admitido por StereoSat |
| «no es un GeoPackage», «no se puede abrir como GeoPackage» o «No se puede leer el GeoPackage» | Comprueba que el fichero es un GeoPackage y que tienes permiso para leerlo |
| «no tiene capas de vectores» | Elige un fichero con tablas de geometrías |
