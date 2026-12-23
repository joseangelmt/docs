# VR\_WINDOW\_WIDTH
<!-- id: ancho-ventana-rv -->
<!-- origen: f87b853bec299b2a26f5d447c23f0628d1fcedce -->

Sets the width of the virtual reality window in meters, from 0.3 m to 3 m, both included. Parameter: the width written with a decimal point (for example, 1.5), or the meters to add to the current width or subtract from it, preceded by + or - (for example, +0.1). The value is limited to the allowed range and saved in the configuration, and the running session uses it in the next frame that it draws. Without a parameter, it shows the current width.

## Parameters

| Parameter number | Description | Optional |
| :--- | :--- | :--- |
| 1 | Width of the virtual reality window in meters, written with a decimal point, for example `1.5`. If the number has `+` or `-` in front of it, the command adds or subtracts those meters to or from the current width, for example `+0.1`. | Yes |

Without a parameter, the command does not change the width and shows the current width. The command uses only the first parameter. The number cannot have a thousands separator or a decimal comma. You cannot write a negative width, because `-` in front of the number indicates a subtraction.

### Examples:

```
VR_WINDOW_WIDTH 1.5
VR_WINDOW_WIDTH +0.1
```

## Remarks

The command changes and saves the value of the [Virtual reality window width (m)](/digi3d-ai/referencia/cuadros-de-dialogo/configuracion/ventana-fotogrametrica/ancho-de-la-ventana-de-realidad-virtual.md) option. The command does not need a virtual reality session to be running: if one is running, the session applies the new width in the next frame.

If the value, or the sum or the subtraction with the current width, falls outside the range from 0.3 m to 3 m, the command uses the nearest end of the range.

If no parameter is supplied or the parameter is a valid number, the command prints the message “Width of the virtual reality window: *width* m (from *minimum* m to *maximum* m).”, with the three numbers written with two decimals, and shows it in an informational balloon. *width* is the value already limited to the range.

If the parameter is not a number, the command does not change the width, plays the error sound and shows in an error balloon the message “The parameter must be a number of meters written with a decimal point, optionally preceded by + or - to add that number to the current value or subtract it from the current value, and "*text*" was received.”, where *text* is the parameter that you wrote.

## Command characteristics

| Command type | [Immediate command](/digi3d-ai/referencia/ordenes/ordenes-no-interactivas.md) |
| :--- | :--- |
| Repeats automatically | No |
| Menu option | _This command has no associated menu option_ |
| Toolbar | _This command has no associated toolbar button_ |
| Extension | Digi3D.CommonCommands.dll |
| Implementation | Native |
| Related variables | No related variables |
| Related commands | [VR\_WINDOW\_DISTANCE](/digi3d-ai/referencia/ventana-fotogrametrica/ordenes/d/distancia-ventana-rv.md)<br>[CENTER\_VR\_WINDOW](/digi3d-ai/referencia/ventana-fotogrametrica/ordenes/c/centrar-ventana-rv.md)<br>[START\_VR\_SESSION](/digi3d-ai/referencia/ventana-fotogrametrica/ordenes/i/iniciar-sesion-rv.md) |
| Internal name | {63ADF384-9725-4865-ADF4-A4DA3B43560C} |
