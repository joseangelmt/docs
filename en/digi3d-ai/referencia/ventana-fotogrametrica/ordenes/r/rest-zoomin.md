# REST\_ZOOM\_IN
<!-- id: rest-zoomin -->
<!-- origen: a8858ee1b3704a954abaf741ef1e03f48db2c6da -->

Increases the zoom factor of the photogrammetric window's images.

## Parameters

None.

## Notes

Multiplies the zoom factor by 2. With the [Animate zoom changes](/digi3d-ai/referencia/cuadros-de-dialogo/configuracion/ventana-fotogrametrica/animar-los-cambios-de-zoom.md) option enabled, the photogrammetric window draws intermediate frames up to the new factor for up to 200 ms.

The maximum zoom factor is 128: results above that value are capped at 128. Below 1, the factor snaps to the nearest image pyramid level \(1/2, 1/4, 1/8...\).

With Point Cloud and Stereoscopic orthophoto sensors, the command does not change the zoom factor: those sensors manage their own views.

## Command characteristics

| Command type | Immediate command |
| :--- | :--- |
| Repeats automatically | No |
| Menu option | Photogrammetric window/Zoom In |
| Toolbar | _This command has no associated toolbar button_ |
| Extension | Digi3D.CommonCommands.dll |
| Implementation | Native |
| Related variables | No related variables |
| Related commands | [REST\_ZOOM\_OUT](/digi3d-ai/referencia/ventana-fotogrametrica/ordenes/r/rest-zoomout.md)<br>[PLOT\_ZOOM1X1](/digi3d-ai/referencia/ventana-fotogrametrica/ordenes/r/rest-zoom-1-x-1.md)<br>[PLOT\_ZOOME](/digi3d-ai/referencia/ventana-fotogrametrica/ordenes/r/rest-zoome.md)<br>[ZOOM\_MEMORY](/digi3d-ai/referencia/ventana-fotogrametrica/ordenes/z/zoom_memoria.md) |
| Internal name | {294C0E27-1FAB-4b10-A560-BE8516E7AE8E} |
