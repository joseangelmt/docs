# Animate zoom changes
<!-- id: animar-los-cambios-de-zoom -->
<!-- origen: e1e5f6f044f44c7ae06200cf8a04980d1cd0ecc3 -->

If this option is enabled, when the zoom of an image model changes, the photogrammetric window draws intermediate frames between the current zoom and the new one for up to 200 ms.

## Possible values

* **Yes**. The photogrammetric window animates the zoom changes of image models. This is the default value.
* **No**. The photogrammetric window applies each zoom change immediately, without animation.

## Zoom changes that are animated

The photogrammetric window animates the zoom changes of image models: those of the conic and satellite sensors and of the other sensors that display the model's images. The photogrammetric window animates the zoom changes requested in these ways:

* The zoom commands, for example [REST\_ZOOM\_IN](../../../ventana-fotogrametrica/ordenes/r/rest-zoomin.md), [REST\_ZOOM\_OUT](../../../ventana-fotogrametrica/ordenes/r/rest-zoomout.md) and [PLOT\_ZOOME](../../../ventana-fotogrametrica/ordenes/r/rest-zoome.md).
* The mouse wheel.
* The zoom list in the photogrammetric window bar.
* The remembered zoom, which the [ZOOM\_MEMORY](../../../ventana-fotogrametrica/ordenes/z/zoom_memoria.md) command applies.

The photogrammetric window applies the zoom change without animation in these cases:

* When the photogrammetric window opens.
* When the zoom property of the photogrammetric window is assigned in Python scripts.
* When the viewpoint windows open.
* In the models that the sensor itself draws: point clouds, 3D models and the stereo orthophoto.
* If the photogrammetric window is minimized.
* If the new zoom is equal to the current zoom.

## How the animation runs

* The animation lasts up to 200 ms. During the animation, the image scale changes progressively and the rate of change decreases at the end.
* When zooming out, the tiles of the pyramid level that have not been loaded yet appear when they finish loading.
* With the zooms synchronized by the [SYNC\_ZOOMS](../../../ventana-fotogrametrica/ordenes/s/sincronizar-zooms.md) command, the photogrammetric windows that display images and change their zoom factor animate the change at the same time, except the minimized ones.

## Interrupting the animation

* Pressing a key or a mouse button, or turning the mouse wheel, during the animation interrupts it and applies the final zoom immediately.
* Releasing the key used to request the zoom change does not interrupt the animation.

<details>
<summary>Where it is stored</summary>

| Registry | `HKEY_CURRENT_USER\Software\Digi21\Digi3D.NET\Digi3D\Configuration` |
| :--- | :--- |
| Value | `AnimarCambiosDeZoom` |
| Type | `REG_DWORD` |
| Default value | 1 |

This is a per-user _Windows_ value: it is not in the Digi3DNET.db file, and SQL statements in the [Advanced configuration](../../configuracion-avanzada.md) dialog do not modify it. Digi3D.AI reads the value on every zoom change, so it uses the new `AnimarCambiosDeZoom` value on the first zoom change after the value is saved, without restarting Digi3D.AI.

</details>