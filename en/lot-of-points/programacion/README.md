# Programming
<!-- id: lot-of-points-programacion -->
<!-- origen: 67812159c132b604e4565ea81211e99b89d9f6ea -->

Lot Of Points lets you add C, C++ and Python commands through its software development kit (SDK). Each command can query open clouds, ask the user for a point, select points, process clouds by tiles and load a GeoPackage as layers. The program calls commands on the interface thread. Requests to the user are asynchronous and calculations run in background tasks.

The [C and C++](c-cpp/README.md) SDK distributes commands as 64-bit Windows dynamic-link libraries (DLLs). The C header is `lop_sdk.h`; `lop/sdk.hpp` provides the C++ classes.

[Python](python/README.md) offers the same host operations through `lop.Host` and `lop.TaskHost`, and declares buttons with `@lop.command`. Command files are installed in `%AppData%\lop\commands`.

To distribute commands to other users, publish them in the lotofpoints.xyz [extension store](publicar-en-la-tienda.md). Users install extensions from the **Store** panel. For commands declaring a module, Lot Of Points checks that a license activated on the computer includes that module.

The **Python** panel runs scripts controlling the viewer through `lop.viewer` and launching commands with `lop.run_command`. The panel runs the editor text; installed commands run from their ribbon buttons.

An external [artificial intelligence agent](../agentes-de-ia.md), such as Claude Code, can write and install Python extensions through the MCP (Model Context Protocol) server of Lot Of Points, starting with version 1.0.36.
