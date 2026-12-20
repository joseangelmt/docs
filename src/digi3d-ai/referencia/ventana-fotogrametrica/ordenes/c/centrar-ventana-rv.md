# CENTRAR\_VENTANA\_RV
<!-- id: centrar-ventana-rv -->

Solicita colocar la ventana de realidad virtual delante de la cabeza en el siguiente fotograma que se dibuje. Si en ese fotograma la posición o la orientación de la cabeza no son válidas y la ventana ya estaba colocada, la ventana conserva la colocación anterior. Sin sesión de realidad virtual, muestra un aviso.

## Parámetros

No admite parámetros.

## Observaciones

Al atender la solicitud en un fotograma con una posición y una orientación válidas de la cabeza, la sesión coloca el centro de la ventana a la altura de la cabeza, a la distancia de la opción [Distancia a la ventana de realidad virtual (m)](/digi3d-ai/referencia/cuadros-de-dialogo/configuracion/ventana-fotogrametrica/distancia-a-la-ventana-de-realidad-virtual.md), en la dirección horizontal hacia la que mira la cabeza. La cara de la ventana que muestra la imagen mira hacia la posición de la cabeza. Después de colocarla, la ventana permanece en esa posición aunque muevas la cabeza.

Según el estado de la sesión, la orden muestra uno de estos mensajes:

* Si hay una sesión de realidad virtual en marcha, la orden imprime el mensaje «Se ha solicitado centrar la ventana de realidad virtual en el siguiente fotograma que se dibuje. Si en ese fotograma la posición o la orientación de la cabeza no son válidas, la ventana conserva la colocación anterior.» y lo muestra en un globo informativo.
* Si no hay ninguna sesión en marcha, la orden imprime el mensaje «No hay ninguna sesión de realidad virtual en marcha. Iníciala con la orden iniciar\_sesion\_rv.», lo muestra en un globo de advertencia y reproduce el sonido de error.

La orden solicita el centrado, pero no lo hace al ejecutarse: la sesión coloca la ventana en el siguiente fotograma que se dibuje. Si en ese fotograma la posición o la orientación de la cabeza no son válidas y la ventana ya estaba colocada, la ventana conserva la colocación anterior y la solicitud se descarta.

## Características de la orden

| Tipo de orden | [Orden inmediata](/digi3d-ai/referencia/ordenes/ordenes-no-interactivas.md) |
| :--- | :--- |
| Repite automáticamente | No |
| Opción del menú donde aparece la orden | _Esta orden no tiene asociada ninguna opción de menú_ |
| Barra de herramientas en la que aparece la orden | _Esta orden no tiene asociado ningún botón en ninguna barra de herramientas_ |
| Extensión | Digi3D.CommonCommands.dll |
| Implementación | Nativa |
| Variables relacionadas | No tiene variables relacionadas |
| Órdenes relacionadas | [INICIAR\_SESION\_RV](/digi3d-ai/referencia/ventana-fotogrametrica/ordenes/i/iniciar-sesion-rv.md)<br>[ANCHO\_VENTANA\_RV](/digi3d-ai/referencia/ventana-fotogrametrica/ordenes/a/ancho-ventana-rv.md)<br>[DISTANCIA\_VENTANA\_RV](/digi3d-ai/referencia/ventana-fotogrametrica/ordenes/d/distancia-ventana-rv.md) |
| Nombre interno | {C8A197C0-CF37-4734-92F5-C743C168891D} |
