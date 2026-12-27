# Línea
<!-- id: lop.draw.line -->

**Línea** dibuja una línea en la tabla de líneas o de polígonos seleccionada. El botón está en el grupo **Geometrías** de la [pestaña Dibujar](README.md) y está habilitado si la tabla seleccionada en el panel **Capas** es de líneas o de polígonos.

## Uso

1. Selecciona una tabla de líneas o de polígonos en el panel **Capas**.
2. Pulsa **Línea**. La barra de estado muestra «Haz clic en los vértices de la línea. Esc cancela.»
3. Haz clic en cada vértice de la línea.
4. Haz clic con el botón derecho cuando la línea tenga al menos dos vértices para guardarla abierta, o pulsa la tecla `C` cuando la línea tenga al menos tres vértices para cerrarla y guardarla.

## Teclas y ratón

| Entrada | Efecto |
|---|---|
| Botón izquierdo | Añade un vértice. |
| `Retroceso` | Quita el último vértice. |
| `C` | Con tres vértices o más, cierra la línea, la guarda y termina el comando. |
| Clic con el botón derecho | Con dos vértices o más, guarda la línea abierta. Con menos de dos vértices, termina el comando sin guardar. |
| Arrastrar con el botón derecho | Con la configuración predeterminada del ratón, desplaza la cámara. El comando sigue activo. |
| `Esc` | Termina el comando sin guardar la línea. |

Con la licencia `lop.gis` y un grupo de capas guardado en un fichero, Lot Of Points escribe la línea en el fichero; en otro caso, la línea queda solo en memoria.
