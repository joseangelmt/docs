# START\_VR\_SESSION
<!-- id: iniciar-sesion-rv -->
<!-- origen: 35b2832cfa8b7c1837c8f919ef412d6609d6aa62 -->

Starts the OpenXR session that shows the active photogrammetric window in a virtual reality headset, if the stereo type of the window is **Virtual reality** and no other session is running. When a photogrammetric window with the **Virtual reality** stereo type opens, Digi3D.AI tries to start the session if no other session is running; use this command after connecting the headset or after the session ends. If the session does not start, it shows the reason.

## Parameters

This command takes no parameters.

## Remarks

The command acts on the active photogrammetric window. Depending on the result, it shows one of these messages:

* If the session starts, the command prints the message “The virtual reality session has started. Put on the headset to see the photogrammetric window.” and shows it in an informational balloon.
* If the window does not use the **Virtual reality** stereo type, if a session is already running or if OpenXR cannot start the session, the command shows the corresponding notice from the table of notices on the [Virtual reality](/digi3d-ai/referencia/ventana-fotogrametrica/realidad-virtual.md) page. Each Digi3D.AI process has at most one virtual reality session, even if there are several photogrammetric windows with this stereo type.

## Command characteristics

| Command type | [Immediate command](/digi3d-ai/referencia/ordenes/ordenes-no-interactivas.md) |
| :--- | :--- |
| Repeats automatically | No |
| Menu option | _This command has no associated menu option_ |
| Toolbar | _This command has no associated toolbar button_ |
| Extension | Digi3D.CommonCommands.dll |
| Implementation | Native |
| Related variables | No related variables |
| Related commands | [CENTER\_VR\_WINDOW](/digi3d-ai/referencia/ventana-fotogrametrica/ordenes/c/centrar-ventana-rv.md)<br>[VR\_WINDOW\_WIDTH](/digi3d-ai/referencia/ventana-fotogrametrica/ordenes/a/ancho-ventana-rv.md)<br>[VR\_WINDOW\_DISTANCE](/digi3d-ai/referencia/ventana-fotogrametrica/ordenes/d/distancia-ventana-rv.md) |
| Internal name | {AEB1D578-9F6D-48DC-BC58-D69A34CE3D52} |
