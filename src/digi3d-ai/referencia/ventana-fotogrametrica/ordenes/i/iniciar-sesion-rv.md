# INICIAR\_SESION\_RV
<!-- id: iniciar-sesion-rv -->

Inicia la sesión de OpenXR que muestra la ventana fotogramétrica activa en un visor de realidad virtual, si el tipo de estéreo de la ventana es **Realidad virtual** y no hay otra sesión en marcha. Al abrir una ventana fotogramétrica con el tipo de estéreo **Realidad virtual**, Digi3D.AI intenta iniciar la sesión si no hay otra sesión en marcha; usa esta orden después de conectar el visor o cuando la sesión haya terminado. Si la sesión no se inicia, muestra el motivo.

## Parámetros

No admite parámetros.

## Observaciones

La orden actúa sobre la ventana fotogramétrica activa. Según el resultado, muestra uno de estos mensajes:

* Si la sesión se inicia, la orden imprime el mensaje «Se ha iniciado la sesión de realidad virtual. Ponte el visor para ver la ventana fotogramétrica.» y lo muestra en un globo informativo.
* Si la ventana no usa el tipo de estéreo **Realidad virtual**, si ya hay una sesión en marcha o si OpenXR no puede iniciar la sesión, la orden muestra el aviso correspondiente de la tabla de avisos de la página [Realidad virtual](/digi3d-ai/referencia/ventana-fotogrametrica/realidad-virtual.md). Cada proceso de Digi3D.AI tiene como máximo una sesión de realidad virtual, aunque haya varias ventanas fotogramétricas con este tipo de estéreo.

## Características de la orden

| Tipo de orden | [Orden inmediata](/digi3d-ai/referencia/ordenes/ordenes-no-interactivas.md) |
| :--- | :--- |
| Repite automáticamente | No |
| Opción del menú donde aparece la orden | _Esta orden no tiene asociada ninguna opción de menú_ |
| Barra de herramientas en la que aparece la orden | _Esta orden no tiene asociado ningún botón en ninguna barra de herramientas_ |
| Extensión | Digi3D.CommonCommands.dll |
| Implementación | Nativa |
| Variables relacionadas | No tiene variables relacionadas |
| Órdenes relacionadas | [CENTRAR\_VENTANA\_RV](/digi3d-ai/referencia/ventana-fotogrametrica/ordenes/c/centrar-ventana-rv.md)<br>[ANCHO\_VENTANA\_RV](/digi3d-ai/referencia/ventana-fotogrametrica/ordenes/a/ancho-ventana-rv.md)<br>[DISTANCIA\_VENTANA\_RV](/digi3d-ai/referencia/ventana-fotogrametrica/ordenes/d/distancia-ventana-rv.md) |
| Nombre interno | {AEB1D578-9F6D-48DC-BC58-D69A34CE3D52} |
