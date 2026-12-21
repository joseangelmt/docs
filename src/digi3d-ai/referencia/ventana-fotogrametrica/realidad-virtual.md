# Realidad virtual
<!-- id: realidad-virtual -->

El tipo de estéreo **Realidad virtual** muestra la ventana fotogramétrica en un visor de realidad virtual mediante OpenXR, la interfaz estándar de Khronos Group que conecta los programas con los visores. El visor muestra el par estereoscópico del modelo en una ventana rectangular situada delante de ti: el ojo izquierdo del visor recibe la imagen del ojo izquierdo del modelo y el ojo derecho del visor recibe la imagen del ojo derecho. El monitor del ordenador sigue mostrando la ventana fotogramétrica.

## Requisitos

* Un visor y su software, que incluye un entorno de ejecución de OpenXR (*OpenXR runtime*): el componente del fabricante del visor que recibe las imágenes de Digi3D.AI y las envía al visor. Instala el software del visor (por ejemplo, Meta Quest Link) y configúralo como entorno de ejecución de OpenXR activo.
* El visor conectado cuando se inicia la sesión de realidad virtual.
* Un entorno de ejecución que ofrezca la extensión `XR_KHR_opengl_enable` (entrega de imágenes de OpenGL) y cuya versión mínima de OpenGL no supere la del contexto de OpenGL que Digi3D.AI crea para la sesión. Digi3D.AI crea el contexto de OpenGL para la sesión de realidad virtual con la versión más alta que admite el controlador de la tarjeta gráfica en el intervalo de versiones de OpenGL de la 4.0 a la 4.6, ambas incluidas, aunque la ventana fotogramétrica use una versión anterior. Si el controlador no admite ninguna de las versiones de OpenGL de la 4.0 a la 4.6, Digi3D.AI usa la versión de la ventana fotogramétrica.
* Un modelo cuyo sensor admita estereoscopía. Si el sensor no la admite, Digi3D.AI muestra el modelo en visualización monoscópica, sea cual sea el tipo de estéreo.

El programa de instalación de Digi3D.AI copia en la carpeta de instalación el cargador de OpenXR (`openxr_loader.dll`) y la biblioteca `jsoncpp.dll`, que este cargador necesita.

## Elegir el tipo de estéreo

1. Abre el cuadro de diálogo **Configuración** y ve a la categoría **Ventana fotogramétrica**.
2. Elige **Realidad virtual** en la lista **[Estereoscopía](../cuadros-de-dialogo/configuracion/ventana-fotogrametrica/estereoscopia.md)**.
3. Si quieres cambiar el ancho de la ventana, su distancia o el *passthrough* (la visualización de la imagen de los alrededores del visor detrás de la ventana), modifica las opciones [Ancho de la ventana de realidad virtual (m)](../cuadros-de-dialogo/configuracion/ventana-fotogrametrica/ancho-de-la-ventana-de-realidad-virtual.md), [Distancia a la ventana de realidad virtual (m)](../cuadros-de-dialogo/configuracion/ventana-fotogrametrica/distancia-a-la-ventana-de-realidad-virtual.md) y [Passthrough en realidad virtual](../cuadros-de-dialogo/configuracion/ventana-fotogrametrica/passthrough-en-realidad-virtual.md).
4. Pulsa **Aceptar**.
5. Conecta el visor.
6. Abre un modelo.

Digi3D.AI elige el tipo de estéreo al abrir cada ventana fotogramétrica, así que el cambio afecta a las ventanas que abres después de pulsar **Aceptar**. Cuando se abre una ventana fotogramétrica con el tipo de estéreo **Realidad virtual**, Digi3D.AI intenta iniciar la sesión de realidad virtual si no hay otra sesión en marcha. Ponte el visor para ver la ventana.

## Qué muestra cada pantalla

| Pantalla | Contenido |
| :--- | :--- |
| Visor | Una ventana rectangular con las imágenes de los dos ojos del modelo. El ojo izquierdo del visor ve la imagen del ojo izquierdo y el ojo derecho del visor ve la imagen del ojo derecho. |
| Monitor | La ventana fotogramétrica, que muestra la imagen del ojo izquierdo. |

En el visor, la ventana tiene estas características:

* Su ancho es el de la opción [Ancho de la ventana de realidad virtual (m)](../cuadros-de-dialogo/configuracion/ventana-fotogrametrica/ancho-de-la-ventana-de-realidad-virtual.md). Su alto es ese ancho multiplicado por el alto del área cliente de la ventana fotogramétrica y dividido por el ancho de esa área, ambos en píxeles; así, conserva su relación de aspecto. Si cambias el tamaño de la ventana fotogramétrica, Digi3D.AI recalcula el alto de la ventana del visor.
* Su centro está a la altura de la cabeza y a la distancia de la opción [Distancia a la ventana de realidad virtual (m)](../cuadros-de-dialogo/configuracion/ventana-fotogrametrica/distancia-a-la-ventana-de-realidad-virtual.md), en la dirección horizontal hacia la que mira la cabeza cuando Digi3D.AI coloca la ventana. La cara de la ventana que muestra la imagen mira hacia la posición que tenía la cabeza en ese momento.
* Permanece en esa posición cuando mueves la cabeza. Para colocarla de nuevo delante de la cabeza, ejecuta [CENTRAR\_VENTANA\_RV](ordenes/c/centrar-ventana-rv.md).
* La imagen del visor tiene la resolución del área de la ventana fotogramétrica. Si esa resolución supera el máximo que admiten el entorno de ejecución y OpenGL, Digi3D.AI reduce la imagen manteniendo su proporción.

Digi3D.AI coloca la ventana cuando el visor comunica por primera vez una posición y una orientación de la cabeza válidas después de iniciar la sesión. Después, la coloca de nuevo en el siguiente fotograma que se dibuja tras ejecutar CENTRAR\_VENTANA\_RV, si en ese fotograma la posición y la orientación de la cabeza son válidas; si no lo son, la ventana conserva la colocación anterior. Antes de la primera colocación, y mientras el entorno de ejecución no pide dibujar fotogramas, el visor no muestra la ventana.

Los cambios de ancho y de distancia, sea con el cuadro de diálogo **Configuración** o con las órdenes [ANCHO\_VENTANA\_RV](ordenes/a/ancho-ventana-rv.md) y [DISTANCIA\_VENTANA\_RV](ordenes/d/distancia-ventana-rv.md), se aplican a la sesión en marcha en el siguiente fotograma. Digi3D.AI mide la distancia desde la posición de la cabeza registrada al colocar la ventana, no desde su posición actual.

## Passthrough

Si la opción [Passthrough en realidad virtual](../cuadros-de-dialogo/configuracion/ventana-fotogrametrica/passthrough-en-realidad-virtual.md) está activada y el entorno de ejecución ofrece el modo de fusión con el entorno `ALPHA_BLEND`, la ventana se muestra sobre la imagen de los alrededores que compone el entorno de ejecución, por ejemplo la de las cámaras del visor. En los demás casos, Digi3D.AI usa el modo opaco (`OPAQUE`) o, si el entorno de ejecución no lo ofrece, el primer modo que ofrece, y la ventana se muestra sobre el fondo del visor. Con Meta Quest Link, el entorno de ejecución no ofrece `ALPHA_BLEND`, así que el *passthrough* no funciona y la ventana se ve sobre el fondo del visor.

## Iniciar y terminar la sesión

* **Inicio automático**: Digi3D.AI intenta iniciar la sesión de realidad virtual cada vez que se abre una ventana fotogramétrica con el tipo de estéreo **Realidad virtual**. Si no hay otra sesión en marcha y Digi3D.AI no consigue iniciar la sesión, la ventana fotogramétrica se abre igualmente y Digi3D.AI muestra un aviso con el motivo.
* **Inicio con una orden**: [INICIAR\_SESION\_RV](ordenes/i/iniciar-sesion-rv.md) inicia la sesión de la ventana fotogramétrica activa. Úsala después de conectar el visor o cuando la sesión haya terminado.
* **Final**: la sesión termina cuando se cierra la ventana fotogramétrica que la inició, o cuando el entorno de ejecución de OpenXR la termina o falla. En el segundo caso, Digi3D.AI muestra un aviso con el motivo. Ninguna orden termina la sesión sin cerrar la ventana.
* **Una sola sesión por proceso**: cada proceso de Digi3D.AI tiene como máximo una sesión de realidad virtual. Si abres una segunda ventana fotogramétrica con este tipo de estéreo mientras hay una sesión en marcha, la segunda ventana no inicia ninguna sesión y no muestra ningún aviso. Si ejecutas INICIAR\_SESION\_RV en ella, Digi3D.AI muestra el aviso «Ya hay una sesión de realidad virtual en marcha.». Para que la sesión muestre la segunda ventana, cierra la ventana que tiene la sesión y ejecuta INICIAR\_SESION\_RV en la segunda.
* **Cierre pendiente**: si intentas iniciar una sesión mientras el entorno de ejecución todavía está cerrando la sesión anterior, Digi3D.AI muestra el aviso «El entorno de ejecución de OpenXR no ha terminado de cerrar la sesión de realidad virtual anterior. Vuelve a intentarlo dentro de unos segundos.».

## Avisos

Digi3D.AI muestra los avisos de la sesión de realidad virtual en un globo de advertencia con el título «Realidad virtual». En los mensajes de la tabla, *detalle* es un texto en inglés que indica la llamada de OpenXR que ha fallado o el motivo del fallo.

| Mensaje | Causa y solución |
| :--- | :--- |
| No se ha podido iniciar la sesión de realidad virtual porque no hay un entorno de ejecución de OpenXR disponible (*detalle*). Instala el software del visor (por ejemplo, Meta Quest Link), configúralo como entorno de ejecución de OpenXR activo y ejecuta la orden iniciar\_sesion\_rv. | Digi3D.AI no puede cargar `openxr_loader.dll`, o OpenXR informa de que no hay un entorno de ejecución disponible, o el entorno de ejecución falla al enumerar sus extensiones o al crear la instancia de OpenXR. Instala el software del visor, configúralo como entorno de ejecución de OpenXR activo y ejecuta INICIAR\_SESION\_RV |
| No se ha podido iniciar la sesión de realidad virtual porque el entorno de ejecución de OpenXR no tiene un visor disponible (*detalle*). Conecta el visor y ejecuta la orden iniciar\_sesion\_rv. | El entorno de ejecución de OpenXR no encuentra ningún visor. Conecta el visor y ejecuta INICIAR\_SESION\_RV |
| No se ha podido iniciar la sesión de realidad virtual (*detalle*). | La sesión falla por otro motivo; por ejemplo, el entorno de ejecución no ofrece la extensión `XR_KHR_opengl_enable`, exige una versión de OpenGL superior a la del contexto que Digi3D.AI crea para la sesión, no ofrece un formato de imagen compatible o no ofrece un espacio de referencia. El texto *detalle* indica la llamada que ha fallado |
| El entorno de ejecución de OpenXR no ha terminado de cerrar la sesión de realidad virtual anterior. Vuelve a intentarlo dentro de unos segundos. | Un cierre anterior todavía está en curso. Espera unos segundos y ejecuta INICIAR\_SESION\_RV |
| Ya hay una sesión de realidad virtual en marcha. | Ejecutas INICIAR\_SESION\_RV mientras hay una sesión en marcha, en la misma ventana o en otra. Digi3D.AI no muestra este aviso al abrir una ventana |
| La ventana fotogramétrica activa no usa el tipo de estéreo «Realidad virtual». | Ejecutas INICIAR\_SESION\_RV en una ventana que no usa este tipo de estéreo. Elige **Realidad virtual** en la opción [Estereoscopía](../cuadros-de-dialogo/configuracion/ventana-fotogrametrica/estereoscopia.md) y abre otra ventana fotogramétrica |
| El entorno de ejecución de OpenXR ha terminado la sesión de realidad virtual (*detalle*). | El entorno de ejecución cambió el estado de la sesión a `EXITING` o `LOSS_PENDING`, o notificó la pérdida de la instancia de OpenXR, sin que Digi3D.AI solicitara terminar la sesión. Comprueba el software del visor y ejecuta INICIAR\_SESION\_RV |
| El entorno de ejecución de OpenXR no ha terminado la espera de fotograma pendiente en los 3 segundos siguientes a la entrada de la sesión en el estado STOPPING. La sesión de realidad virtual ha terminado. | Después de que la sesión entrara en el estado `STOPPING`, la espera de fotograma del entorno de ejecución no retornó en 3 segundos y Digi3D.AI terminó la sesión. Ejecuta INICIAR\_SESION\_RV cuando el entorno de ejecución haya terminado de cerrar la sesión |
| La sesión de realidad virtual ha terminado por un error: *detalle* | Una llamada de OpenXR ha fallado, o se ha producido una excepción, al procesar los eventos o los fotogramas de la sesión. Ejecuta INICIAR\_SESION\_RV |

## Órdenes

| Orden | Función |
| :--- | :--- |
| [INICIAR\_SESION\_RV](ordenes/i/iniciar-sesion-rv.md) | Inicia la sesión de realidad virtual de la ventana fotogramétrica activa. |
| [CENTRAR\_VENTANA\_RV](ordenes/c/centrar-ventana-rv.md) | Solicita colocar la ventana delante de la cabeza. |
| [ANCHO\_VENTANA\_RV](ordenes/a/ancho-ventana-rv.md) | Asigna o muestra el ancho de la ventana en metros. |
| [DISTANCIA\_VENTANA\_RV](ordenes/d/distancia-ventana-rv.md) | Asigna o muestra la distancia a la ventana en metros. |
