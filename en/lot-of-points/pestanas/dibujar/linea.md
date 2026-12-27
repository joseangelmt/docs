# Line
<!-- id: lop.draw.line -->
<!-- origen: 6c10b24b66a52df588b4e2510e42e1de4b132e77 -->

**Line** draws a line in the selected line or polygon table. The button is in the **Geometries** group of the [Drawing tab](README.md) and is enabled if the table selected in the **Layers** pane is a line or polygon table.

## Usage

1. Select a line or polygon table in the **Layers** pane.
2. Click **Line**. The status bar shows "Click the vertices of the line. Esc cancels."
3. Click each vertex of the line.
4. Click with the right button when the line has at least two vertices to save the open line, or press the `C` key when the line has at least three vertices to close the line and save it.

## Keys and mouse

| Input | Effect |
|---|---|
| Left button | Adds a vertex. |
| `Backspace` | Removes the last vertex. |
| `C` | With three or more vertices, closes the line, saves it and ends the command. |
| Click with the right button | With two or more vertices, saves the open line. With fewer than two vertices, ends the command without saving. |
| Drag with the right button | With the default mouse settings, moves the camera. The command stays active. |
| `Esc` | Ends the command without saving the line. |

With the `lop.gis` license and a layer group saved in a file, Lot Of Points writes the line to the file; otherwise, the line stays only in memory.
