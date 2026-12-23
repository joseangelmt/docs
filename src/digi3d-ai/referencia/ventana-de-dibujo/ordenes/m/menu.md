# MENU
<!-- id: menu -->

Muestra un menú de usuario de Digi3D a partir de su número.

## Parámetros

| Número de parámetro | Descripción | Valores | Opcional |
| :--- | :--- | :--- | :--- |
| 1 | Número del menú | Entero a partir de 0. Si no se especifica el número del menú o no existe un menú con el número indicado, la orden muestra el último menú mostrado | Sí |

## Observaciones

La orden muestra el menú como un menú contextual de hasta 25 opciones. Si no hay menús de usuario cargados, la orden muestra un mensaje de error.

Digi3D.AI carga los menús de usuario del archivo `digi.mnu` cuando abre la ventana de dibujo. Busca el archivo en estas carpetas, por este orden, y carga el primero que encuentra:

1. La carpeta del archivo de dibujo.
2. El [directorio de macroinstrucciones](../../../cuadros-de-dialogo/configuracion/diging/directorio-de-macroinstrucciones.md).
3. La carpeta `C:\digi\`.
4. La carpeta del ejecutable de Digi3D.AI.

Cada línea de `digi.mnu` define una opción con tres campos separados por espacios, tabuladores, comas o signos igual:

| Campo | Contenido |
| :--- | :--- |
| 1 | Texto de la opción. Digi3D.AI usa los 11 primeros caracteres |
| 2 | Tipo de opción: `1` abre otro menú de usuario y `2` ejecuta una orden |
| 3 | En una opción de tipo `1`, el número del menú que se abre. En una opción de tipo `2`, la orden y sus parámetros. Digi3D.AI usa los 79 primeros caracteres |

Escribe entre comillas dobles cada campo que contenga alguno de los separadores. Digi3D.AI omite las líneas con menos de tres campos.

Las 25 primeras opciones forman el menú 0, las 25 siguientes, el menú 1, y así sucesivamente. El último menú puede tener menos de 25 opciones.

En este ejemplo, la primera opción ejecuta la orden [CREA_MDS](../c/crea-mds.md), la segunda ejecuta la orden MENU con el valor 0 para el número del menú y la tercera abre el menú 1:

```
"Crear MDS" 2 CREA_MDS
"Menu 0" 2 "MENU=0"
"Menu 1" 1 1
```

## Características de la orden

| Tipo de orden | [Orden inmediata](/digi3d-ai/referencia/ordenes/ordenes-no-interactivas.md) |
| :--- | :--- |
| Repite automáticamente | No |
| Opción del menú donde aparece la orden | Ventana/Otras ventanas/Menú |
| Barra de herramientas en la que aparece la orden | _Esta orden no tiene asociado ningún botón en ninguna barra de herramientas_ |
| Extensión | DigiNG.OrdenesStandard.dll |
| Implementación | Nativa |
| Variables relacionadas | No tiene variables relacionadas |
| Órdenes relacionadas | No tiene órdenes relacionadas |
| Nombre interno | {10109740-D66E-46B9-9102-5769FD8ACE4C} |
