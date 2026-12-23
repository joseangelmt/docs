# CENTER\_VR\_WINDOW
<!-- id: centrar-ventana-rv -->
<!-- origen: 23878c7c5bf63536b430702c17ebce508e470937 -->

Requests that the virtual reality window be placed in front of the head in the next frame that is drawn. If the position or the orientation of the head is not valid in that frame and the window was already placed, the window keeps its previous placement. Without a virtual reality session, it shows a warning.

## Parameters

This command takes no parameters.

## Remarks

When it processes the request in a frame with a valid head position and orientation, the session places the center of the window at head height, at the distance of the [Virtual reality window distance (m)](/digi3d-ai/referencia/cuadros-de-dialogo/configuracion/ventana-fotogrametrica/distancia-a-la-ventana-de-realidad-virtual.md) option, in the horizontal direction the head faces. The side of the window that shows the image faces the position of the head. After it is placed, the window stays in that position even if you move your head.

Depending on the state of the session, the command shows one of these messages:

* If a virtual reality session is running, the command prints the message “Centering of the virtual reality window has been requested for the next frame that is drawn. If the position or the orientation of the head is not valid in that frame, the window keeps its previous placement.” and shows it in an informational balloon.
* If no session is running, the command prints the message “There is no virtual reality session running. Start it with the START\_VR\_SESSION command.”, shows it in a warning balloon and plays the error sound.

The command requests the centering but does not perform it when it runs: the session places the window in the next frame that is drawn. If the position or the orientation of the head is not valid in that frame and the window was already placed, the window keeps its previous placement and the request is discarded.

## Command characteristics

| Command type | [Immediate command](/digi3d-ai/referencia/ordenes/ordenes-no-interactivas.md) |
| :--- | :--- |
| Repeats automatically | No |
| Menu option | _This command has no associated menu option_ |
| Toolbar | _This command has no associated toolbar button_ |
| Extension | Digi3D.CommonCommands.dll |
| Implementation | Native |
| Related variables | No related variables |
| Related commands | [START\_VR\_SESSION](/digi3d-ai/referencia/ventana-fotogrametrica/ordenes/i/iniciar-sesion-rv.md)<br>[VR\_WINDOW\_WIDTH](/digi3d-ai/referencia/ventana-fotogrametrica/ordenes/a/ancho-ventana-rv.md)<br>[VR\_WINDOW\_DISTANCE](/digi3d-ai/referencia/ventana-fotogrametrica/ordenes/d/distancia-ventana-rv.md) |
| Internal name | {C8A197C0-CF37-4734-92F5-C743C168891D} |
