# MENU
<!-- id: menu -->
<!-- origen: 8dee62d51db2abb8c5dc5539b91ffa0efdcda26c -->

Display a Digi3D user menu by its number.

## Parameters

| Parameter number | Description | Values | Optional |
| :--- | :--- | :--- | :--- |
| 1 | Menu number | Integer starting at 0. If no menu number is specified, or no menu has the specified number, the command displays the last menu shown | Yes |

## Notes

The command displays the menu as a context menu with up to 25 options. If no user menus are loaded, it displays an error message.

Digi3D.AI loads the user menus from the `digi.mnu` file when it opens the drawing window. It searches for the file in these folders, in this order, and loads the first one it finds:

1. The drawing file folder.
2. The [macro directory](../../../cuadros-de-dialogo/configuracion/diging/directorio-de-macroinstrucciones.md).
3. The `C:\digi\` folder.
4. The Digi3D.AI executable folder.

Each line of `digi.mnu` defines an option with three fields separated by spaces, tabs, commas or equals signs:

| Field | Content |
| :--- | :--- |
| 1 | Option text. Digi3D.AI uses the first 11 characters |
| 2 | Option type: `1` opens another user menu and `2` runs a command |
| 3 | For a type `1` option, the number of the menu to open. For a type `2` option, the command and its parameters. Digi3D.AI uses the first 79 characters |

Enclose in double quotes each field that contains any of the separators. Digi3D.AI skips lines with fewer than three fields.

The first 25 options form menu 0, the next 25 form menu 1, and so on. The last menu can have fewer than 25 options.

In this example, the first option runs the [CREATE_DSM](../c/crea-mds.md) command, the second runs the MENU command with the menu number set to 0 and the third opens menu 1:

```
"Create DSM" 2 CREATE_DSM
"Menu 0" 2 "MENU=0"
"Menu 1" 1 1
```

## Command characteristics

| Command type | [Immediate command](/digi3d-ai/referencia/ordenes/ordenes-no-interactivas.md) |
| :--- | :--- |
| Repeats automatically | No |
| Menu option | Window/Other windows/Menu |
| Toolbar | _This command has no associated toolbar button_ |
| Extension | DigiNG.OrdenesStandard.dll |
| Implementation | Native |
| Related variables | No related variables |
| Related commands | No related commands |
| Internal name | {10109740-D66E-46B9-9102-5769FD8ACE4C} |
