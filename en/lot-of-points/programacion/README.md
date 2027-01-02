# Programming
<!-- id: lot-of-points-programacion -->
<!-- origen: 8eef18dda2e8de1b9246c715d8b86ee6da18ecf1 -->

Lot Of Points lets you add C, C++ and Python commands through its software development kit (SDK). Each command can query open clouds, ask the user for a point, select points, process clouds by tiles and load a GeoPackage as layers. The program calls commands on the interface thread. Requests to the user are asynchronous and calculations run in background tasks.

The [C and C++](c-cpp/README.md) SDK distributes commands as 64-bit Windows dynamic-link libraries (DLLs). The C header is `lop_sdk.h`; `lop/sdk.hpp` provides the C++ classes.

[Python](python/README.md) offers the same host operations through `lop.Host` and `lop.TaskHost`, and declares buttons with `@lop.command`. Command files are installed in `%AppData%\lop\commands`.

Starting with Lot Of Points 1.0.36, if the Lot Of Points process ends while an extension is loading, for example because of a failure in the module-level code of a script or in `lop_register_extension`, the program does not load the extension at the next startup. If the user closes Lot Of Points during a load that has lasted 60 seconds or more, the program treats the load as blocked and does not load the extension either. See [Extensions whose last load did not finish](../gestor-de-extensiones.md#extensions-whose-last-load-did-not-finish).

To distribute commands to other users, publish them in the lotofpoints.xyz [extension store](publicar-en-la-tienda.md). Users install extensions from the **Store** panel. For commands declaring a module, Lot Of Points checks that a license activated on the computer includes that module.

The **Python** panel runs scripts controlling the viewer through `lop.viewer` and launching commands with `lop.run_command`. The panel runs the editor text; installed commands run from their ribbon buttons.

An external [artificial intelligence agent](../agentes-de-ia.md), such as Claude Code, can write and install Python extensions through the MCP (Model Context Protocol) server of Lot Of Points, starting with version 1.0.36.
