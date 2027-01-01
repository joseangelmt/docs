# Capas de vectores
<!-- id: stereosat.panel.layers.vectors -->

StereoSat dibuja sobre el par estereoscópico las geometrías de un GeoPackage (fichero `.gpkg`). StereoSat
no modifica el fichero. En el [panel «Capas»](panel-capas.md), cada fichero es un nodo de un árbol y cada tabla
de geometrías del fichero es una capa dentro de ese nodo. Puedes cargar varios ficheros a la vez.

## Cargar un GeoPackage

1. Pulsa «Añadir ficheros…» en el panel «Capas».
2. Selecciona el fichero `.gpkg`. Puedes seleccionar a la vez imágenes, modelos digitales de superficies y
   GeoPackage.
3. Pulsa «Abrir» en el selector de ficheros.

StereoSat añade al panel un nodo cerrado con el nombre del fichero. Para ver sus capas, pulsa la flecha del nodo.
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

La correlación puede tardar varios minutos. La capa aparece por partes y la fila muestra un círculo que se llena con
el avance. Al detener el puntero sobre el círculo, se ve el porcentaje.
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
| «Buscar capas» | Deja en la lista solo las capas cuyo nombre contiene el texto que escribes, sin distinguir mayúsculas ni acentos, y abre los nodos de los ficheros que contienen esas capas. No muestra ni oculta ninguna capa en la imagen |
| «Todas» | Marca todas las capas que están en la lista, también las de los ficheros cuyo nodo está cerrado, y la casilla de sus ficheros |
| «Ninguna» | Desmarca todas las capas que están en la lista. No cambia la casilla de los ficheros |

«Todas» y «Ninguna» no cambian las capas que la búsqueda ha dejado fuera de la lista. Por ejemplo, para ver
solo las curvas de nivel:

1. Borra el texto de «Buscar capas» y pulsa «Ninguna».
2. Escribe en «Buscar capas» una parte del nombre de las capas de curvas de nivel, como `curva`.
3. Pulsa «Todas».

Para volver a ver la lista completa, borra el texto del cuadro. Cada nodo vuelve a estar abierto o cerrado, como
estaba antes de la búsqueda.

## Fila de un fichero

Los ficheros aparecen debajo de las imágenes y encima de los MDS, en el orden de carga.

| Elemento | Acción |
|---|---|
| Flecha | Abre o cierra el nodo para mostrar u ocultar la lista de sus capas |
| Casilla («Mostrar u ocultar las capas marcadas de este fichero») | Muestra u oculta en la imagen las capas marcadas del fichero. No cambia las casillas de las capas |
| Nombre | Nombre del fichero. Al detener el puntero sobre el nombre, StereoSat muestra la ruta del fichero |
| Estado | Número de capas marcadas y, si alguna capa visible no se puede dibujar, el motivo o el número de capas con avisos |
| Círculo | Avance del cálculo de las capas visibles del fichero. Gira mientras el avance es del 0 % y se llena desde el 1 %. Desaparece cuando termina el cálculo |
| «×» («Quitar el fichero») | Quita el fichero del panel; no lo borra del disco |
| Menú contextual: «Zoom extendido» | Ajusta la vista a las capas visibles del fichero que están calculadas y tienen alguna parte dentro del par |
| Menú contextual: «Mostrar todas las capas de este fichero» | Marca todas las capas del fichero y la casilla del fichero |
| Menú contextual: «Ocultar todas las capas de este fichero» | Desmarca todas las capas del fichero |
| Menú contextual: «Quitar todas las capas de este fichero» | Quita el fichero del panel, como «×» |
| Menú contextual: «Propiedades…» | Abre el cuadro de propiedades del fichero (ver [Propiedades de un fichero o de una capa](#propiedades-de-un-fichero-o-de-una-capa)) |
| Doble clic en la fila | Ejecuta «Zoom extendido» |

## Fila de una capa

Para que StereoSat dibuje una capa, tienen que estar marcadas la casilla de la capa y la de su fichero. La primera capa de la lista se dibuja
encima de las demás.

| Elemento | Acción |
|---|---|
| Casilla («Mostrar u ocultar la capa») | Muestra u oculta la capa; la capa sigue cargada |
| Cuadro de color («Color de la capa») | Abre el selector de color |
| Nombre | Nombre de la tabla del GeoPackage. Al detener el puntero sobre el nombre, muestra la ruta del fichero, el SRC, el número de entidades y el de vértices sin altura. Si StereoSat ha elegido entre varios cambios de datum (sistema geodésico de referencia), muestra también el elegido |
| Estado | Número de entidades, SRC, tipo de alturas y, si la capa no se dibuja, el motivo |
| Círculo | Gira mientras la capa está pendiente de lectura o de cálculo o StereoSat la lee, y se llena con el avance del cálculo. Desaparece cuando StereoSat termina de calcular la capa. Una capa desmarcada pendiente de lectura o de cálculo no tiene círculo |
| «×» («Quitar la capa») | Quita la capa; no borra el fichero |
| Menú contextual: «Zoom a la capa» | Ajusta la vista a la capa; está habilitada cuando la capa está calculada y tiene alguna parte dentro del par |
| Menú contextual: «Ir a la primera geometría de esta capa» | Coloca el cursor en la primera geometría de la capa, en el orden del fichero, que StereoSat dibuja dentro de las dos imágenes del par. No cambia la escala |
| Menú contextual: «Ir a la última geometría de esta capa» | Coloca el cursor en la última geometría de la capa, en el orden del fichero, que StereoSat dibuja dentro de las dos imágenes del par. No cambia la escala |
| Menú contextual: «Color…» | Abre el selector de color |
| Menú contextual: «Alturas» | Elige de dónde salen las alturas con las que se dibuja la capa |
| Menú contextual: «Propiedades…» | Abre el cuadro de propiedades de la capa |
| Doble clic en la fila | Ejecuta «Zoom a la capa» |

«Ir a la primera geometría de esta capa» e «Ir a la última geometría de esta capa» están habilitadas cuando la capa está
calculada, incluidas las alturas por correlación si las necesita, y tiene alguna parte dentro del par. StereoSat omite las geometrías que no
tienen altura, porque no las dibuja.

StereoSat no guarda la visibilidad, el color ni las alturas elegidas cuando lo cierras.

## Propiedades de un fichero o de una capa

1. Haz clic con el botón derecho en la fila del fichero o de la capa.
2. Selecciona «Propiedades…».

El cuadro muestra:

- la ruta del fichero;
- el SRC;
- el número de entidades, y cuántas geometrías son puntos, líneas o polígonos;
- el tipo de alturas que usa StereoSat;
- las coordenadas mínimas y máximas de X, Y y Z de las geometrías del fichero o de la capa. Si el SRC es geográfico, el cuadro muestra
  la longitud y la latitud en grados.

En un fichero, el cuadro muestra también el número de capas y cuántas están marcadas. Si las capas usan varios SRC, el cuadro
muestra las coordenadas mínimas y máximas de cada SRC por separado.

StereoSat lee todo el fichero para calcular las coordenadas mínimas y máximas. Si el fichero es grande, el cuadro
muestra «Leyendo el fichero…» hasta que StereoSat termina de leerlo. Puedes cerrar el cuadro sin esperar.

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

Comprueba que están marcadas la casilla de la capa y la de su fichero, y lee el estado de la fila de la capa. Si la
capa no está en la lista, abre el nodo de su fichero y borra el texto de «Buscar capas».

| Estado de la fila | Causa | Solución |
|---|---|---|
| «necesita un par estereoscópico» | No hay un par abierto | Abre un par (ver [Panel «Capas»](panel-capas.md)) |
| «en espera…», «a la espera de calcular las alturas…» o un círculo de avance | StereoSat no ha terminado de leer o de calcular la capa | Espera |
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
