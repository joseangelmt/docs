# VR\_WINDOW\_DISTANCE
<!-- id: distancia-ventana-rv -->
<!-- origen: 61b71652da6af68f4caf7d678c141084a604a737 -->

Sets the distance in meters from the head position recorded when the window is centered to the center of the virtual reality window, from 0.5 m to 5 m, both included. Parameter: the distance written with a decimal point (for example, 1.2), or the meters to add to the current distance or subtract from it, preceded by + or - (for example, -0.2). The value is limited to the allowed range and saved in the configuration, and the running session uses it in the next frame that it draws. Without a parameter, it shows the current distance.

## Parameters

| Parameter number | Description | Optional |
| :--- | :--- | :--- |
| 1 | Distance between the head position recorded when the window is centered and the center of the virtual reality window in meters, written with a decimal point, for example `1.2`. If the number has `+` or `-` in front of it, the command adds or subtracts those meters to or from the current distance, for example `-0.2`. | Yes |

Without a parameter, the command does not change the distance and shows the current distance. The command uses only the first parameter. The number cannot have a thousands separator or a decimal comma. You cannot write a negative distance, because `-` in front of the number indicates a subtraction.

### Examples:

```
VR_WINDOW_DISTANCE 1.2
VR_WINDOW_DISTANCE -0.2
```

## Remarks

The command changes and saves the value of the [Virtual reality window distance (m)](/digi3d-ai/referencia/cuadros-de-dialogo/configuracion/ventana-fotogrametrica/distancia-a-la-ventana-de-realidad-virtual.md) option. The command does not need a virtual reality session to be running: if one is running, the session applies the new distance in the next frame. Digi3D.AI measures the distance from the head position recorded when the window was placed; to measure it from the current position of the head, run [CENTER\_VR\_WINDOW](/digi3d-ai/referencia/ventana-fotogrametrica/ordenes/c/centrar-ventana-rv.md).

If the value, or the sum or the subtraction with the current distance, falls outside the range from 0.5 m to 5 m, the command uses the nearest end of the range.

If no parameter is supplied or the parameter is a valid number, the command prints the message “Distance to the virtual reality window: *distance* m (from *minimum* m to *maximum* m).”, with the three numbers written with two decimals, and shows it in an informational balloon. *distance* is the value already limited to the range.

If the parameter is not a number, the command does not change the distance, plays the error sound and shows in an error balloon the message “The parameter must be a number of meters written with a decimal point, optionally preceded by + or - to add that number to the current value or subtract it from the current value, and "*text*" was received.”, where *text* is the parameter that you wrote.

## Command characteristics

| Command type | [Immediate command](/digi3d-ai/referencia/ordenes/ordenes-no-interactivas.md) |
| :--- | :--- |
| Repeats automatically | No |
| Menu option | _This command has no associated menu option_ |
| Toolbar | _This command has no associated toolbar button_ |
| Extension | Digi3D.CommonCommands.dll |
| Implementation | Native |
| Related variables | No related variables |
| Related commands | [VR\_WINDOW\_WIDTH](/digi3d-ai/referencia/ventana-fotogrametrica/ordenes/a/ancho-ventana-rv.md)<br>[CENTER\_VR\_WINDOW](/digi3d-ai/referencia/ventana-fotogrametrica/ordenes/c/centrar-ventana-rv.md)<br>[START\_VR\_SESSION](/digi3d-ai/referencia/ventana-fotogrametrica/ordenes/i/iniciar-sesion-rv.md) |
| Internal name | {E52324C4-DCB0-4A33-81D3-DBF210B1D008} |
