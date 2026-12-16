# Animar los cambios de zoom
<!-- id: animar-los-cambios-de-zoom -->

Si esta opción está activada, al cambiar el zoom de un modelo de imágenes la ventana fotogramétrica dibuja durante un máximo de 200 ms fotogramas intermedios entre el zoom actual y el nuevo.

## Valores posibles

* **Sí**. La ventana fotogramétrica anima los cambios de zoom de los modelos de imágenes. Es el valor por defecto.
* **No**. La ventana fotogramétrica aplica cada cambio de zoom inmediatamente, sin animación.

## Cambios de zoom que se animan

La ventana fotogramétrica anima el cambio de zoom de los modelos de imágenes: los de los sensores cónico y satelital y los de los demás sensores que muestran las imágenes del modelo. La ventana fotogramétrica anima los cambios de zoom que se solicitan de estas formas:

* Las órdenes de zoom, por ejemplo [REST\_ZOOM\_IN](../../../ventana-fotogrametrica/ordenes/r/rest-zoomin.md), [REST\_ZOOM\_OUT](../../../ventana-fotogrametrica/ordenes/r/rest-zoomout.md) y [REST\_ZOOME](../../../ventana-fotogrametrica/ordenes/r/rest-zoome.md).
* La rueda del ratón.
* La lista de zoom de la barra de la ventana fotogramétrica.
* El zoom memorizado, que aplica la orden [ZOOM\_MEMORIA](../../../ventana-fotogrametrica/ordenes/z/zoom_memoria.md).

La ventana fotogramétrica aplica el cambio de zoom sin animación en estos casos:

* Al abrir la ventana fotogramétrica.
* Al asignar la propiedad `zoom` de la ventana fotogramétrica en los guiones de Python.
* Al abrir las ventanas de los puntos de vista.
* En los modelos que dibuja el propio sensor: las nubes de puntos, los modelos 3D y la ortofoto estereoscópica.
* Si la ventana fotogramétrica está minimizada.
* Si el zoom nuevo es igual al zoom actual.

## Desarrollo de la animación

* La animación dura como máximo 200 ms. Durante la animación, la escala de la imagen cambia de forma progresiva y la velocidad del cambio disminuye al final.
* Al alejar el zoom, las teselas del nivel de la pirámide que todavía no se han cargado aparecen cuando terminan de cargarse.
* Con los zooms sincronizados mediante la orden [SINCRONIZAR\_ZOOMS](../../../ventana-fotogrametrica/ordenes/s/sincronizar-zooms.md), las ventanas fotogramétricas que muestran imágenes y cambian de factor de zoom animan el cambio a la vez, salvo las que están minimizadas.

## Interrupción de la animación

* Pulsar una tecla o un botón del ratón, o girar la rueda del ratón, durante la animación la interrumpe y aplica inmediatamente el zoom final.
* Soltar la tecla con la que se solicitó el cambio de zoom no interrumpe la animación.

<details>
<summary>Dónde se almacena</summary>

| Registro | `HKEY_CURRENT_USER\Software\Digi21\Digi3D.NET\Digi3D\Configuration` |
| :--- | :--- |
| Valor | `AnimarCambiosDeZoom` |
| Tipo | `REG_DWORD` |
| Valor por defecto | 1 |

Es un valor de cada usuario de _Windows_: no está en el archivo Digi3DNET.db y las sentencias SQL del cuadro de diálogo [Configuración avanzada](../../configuracion-avanzada.md) no lo modifican. Digi3D.AI lee el valor en cada cambio de zoom, así que usa el valor nuevo de `AnimarCambiosDeZoom` en el primer cambio de zoom posterior a guardarlo, sin reiniciar Digi3D.AI.

</details>
