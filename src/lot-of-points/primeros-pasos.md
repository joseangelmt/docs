# Primeros pasos
<!-- id: lot-of-points-primeros-pasos -->

Lot Of Points incluye un tutorial guiado. El tutorial muestra un cuadro que señala un elemento de la ventana y explica la acción que tienes que hacer con ese elemento. El cuadro puede mostrar los botones **Siguiente**, **Omitir este paso**, **Terminar** y **Salir del tutorial**.

## Iniciar el tutorial

Lot Of Points inicia el tutorial inicial automáticamente la primera vez que arranca. El tutorial inicial vuelve a aparecer en los arranques siguientes hasta que llegas al último paso o pulsas **Salir del tutorial**.

Para iniciar un tutorial en otro momento:

1. Pulsa el botón «?» de la barra de título, que tiene el texto emergente **Tutoriales**.
2. Elige una entrada del menú.

| Entrada del menú | Qué hace |
|---|---|
| **Tutorial de primeros pasos** | Inicia el tutorial inicial desde el primer paso. |
| **Recorrido de la pestaña seleccionada** | Explica botones y controles de la pestaña seleccionada del ribbon (la barra de pestañas y botones). Tienen recorrido las pestañas [Visualización](pestanas/visualizacion/README.md), [Dibujar](pestanas/dibujar/README.md) y [Selección](pestanas/seleccion/README.md). En las demás pestañas, la barra de estado indica que la pestaña no tiene recorrido. Si no hay ninguna nube abierta, el recorrido empieza por los pasos que abren una nube. |
| **Recorrido de los paneles** | Explica cada panel y los botones de la barra de título. |

El tutorial inicial trata estos temas:

1. Abrir el panel **Capas**.
2. Abrir las nubes de ejemplo.
3. El propietario de los datos de ejemplo.
4. Los gestos del ratón configurados.
5. La ventana **Configuración**.
6. **Zoom extensión**, el color de los puntos y el aspecto de los puntos.
7. El botón «?» y la tecla de la ayuda.

El tutorial omite los pasos que abren las nubes de ejemplo si ya hay una nube abierta.

## Datos de ejemplo

El catálogo de ejemplo es un fichero `.json` con la lista de las nubes de puntos de ejemplo publicadas en Azure, el servicio de nube de Microsoft. Cada nube de un catálogo puede declarar un propietario. Si el catálogo de ejemplo declara un propietario para una nube, los datos de esa nube pertenecen al propietario declarado.

Debajo del nombre de la nube, el panel **Capas** muestra «Propietario:» seguido del nombre del propietario. Si el catálogo declara la dirección de la página del propietario, «Propietario:» y el nombre del propietario forman un enlace a esa página.

## Abrir una nube del equipo

1. Muestra el panel **Capas**.
2. Pulsa **Abrir nubes de puntos o capas vectoriales**.
3. Elige el fichero.

La página [Introducción](introduccion.md) enumera los formatos que puedes abrir.

## Abrir nubes de Azure

1. Muestra el panel **Capas**.
2. Pulsa **Añadir nubes de puntos remotas (Azure)**.
3. Escribe la ruta o la URL (la dirección web) del catálogo. El cuadro muestra la dirección del catálogo de ejemplo si todavía no has abierto ningún catálogo o si hay un tutorial en curso.
4. Pulsa **Aceptar**.

Lot Of Points añade al panel **Capas** las nubes del catálogo que todavía no están abiertas.

## Mover la cámara con el ratón

Estas son las acciones predeterminadas cuando la cámara no está dentro de una foto esférica:

| Gesto | Acción |
|---|---|
| Arrastrar con el botón izquierdo | [Orbitar](pestanas/visualizacion/orbitar.md) alrededor del punto de la nube en el que empieza el arrastre. |
| Arrastrar con el botón medio | [Rotar la cámara](pestanas/visualizacion/rotar-la-camara.md) sin desplazar la cámara. |
| Arrastrar con el botón derecho | [Desplazar la cámara](pestanas/visualizacion/desplazar-la-camara.md). |
| Doble clic con el botón izquierdo | [Desplazar la cámara al objetivo](pestanas/visualizacion/desplazar-la-camara-al-objetivo.md): el punto o la foto esférica señalados. |
| Girar la rueda | Acercar o alejar la cámara respecto al punto situado bajo el cursor. |
| `Ctrl` y girar la rueda | Cambiar el ángulo de visión. |

Las teclas `W` y `S` hacen avanzar y retroceder la cámara. Las teclas `A` y `D` desplazan la cámara hacia los lados.

Puedes cambiar las acciones de los botones del ratón en la sección **Ratón** de la ventana [Configuración](configuracion.md).

## Ejecutar un comando por su nombre

Pulsa `Intro` cuando el comando activo no use esa tecla. Lot Of Points abre el cuadro de comandos, en el que puedes buscar y ejecutar un comando, también los comandos sin botón.

## Guardar una vista

El botón **Guardar vista** guarda en un fichero `.lopview` las capas abiertas, la posición de la cámara y los ajustes de visualización. El botón **Abrir vista** sustituye las capas actuales por las capas del fichero.

Una vista guardada de los datos de ejemplo contiene la dirección del catálogo de ejemplo y la posición de la cámara. Si el catálogo de ejemplo cambia, al abrir la vista guardada Lot Of Points puede no abrir las nubes, o la cámara puede quedar apuntando a una zona sin puntos.

## Abrir la ayuda de un comando

La tecla de la ayuda abre en el navegador la página de ayuda del comando activo. Sin ningún comando activo, la tecla de la ayuda abre la página de la pestaña seleccionada. La tecla predeterminada es `F1`, sin `Ctrl`, `Alt` ni `Mayús`. Puedes cambiar la tecla en la sección **Atajos de teclado** de la ventana [Configuración](configuracion.md).
