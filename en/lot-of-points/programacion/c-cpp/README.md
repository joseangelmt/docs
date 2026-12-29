# C and C++
<!-- id: lot-of-points-c-cpp -->
<!-- origen: f1824841e25315898bc3dd72c9183986c7ce820e -->

A C or C++ extension is a 64-bit Windows dynamic-link library (DLL) built with the Lot Of Points software development kit (SDK). The extension can declare commands, panes and dialog boxes, and receive a notice when Lot Of Points opens a cloud or is about to close it.

The application binary interface (ABI) is defined in the C header `lop_sdk.h`. The C++ header `lop/sdk.hpp` provides C++20 classes over that interface. The [Python API](../python/referencia.md#python-commands) lets you declare commands in Python.

## SDK files

| File or folder | Contents |
|---|---|
| `Sdk/include/lop_sdk.h` | Types, constants and functions of the C interface. |
| `Sdk/include/lop/sdk.hpp` | C++20 classes with coroutines; the implementation is in the header. |
| `Sdk/example/` | Eight commands, a pane and a dialog box of `lop_examples.dll`, with their `CMakeLists.txt` file. |
| `Sdk/example/python/` | The same examples written in Python. |
| `Sdk/tools/png_to_header.ps1` | Conversion of a PNG (*Portable Network Graphics*) icon into a C header. |

## How an extension works

1. When it loads the DLL, Lot Of Points calls the exported function `lop_register_extension`, which declares the commands, panes and dialog boxes.
2. When the user launches a command, Lot Of Points calls the command's `create` function, which creates an instance.
3. Lot Of Points delivers the events to the instance's `on_event` function: first the start (`LOP_EVENT_START`) and then, depending on what happens, the mouse, the keyboard, the responses to requests and the pane actions.
4. The command finishes when it calls `finish`, when the user presses **Esc** and `on_event` does not consume the key, or when Lot Of Points finishes it, for example when the user launches a command that cancels the previous ones. Lot Of Points delivers `LOP_EVENT_FINISH` and calls `destroy` after the command's background tasks return.

Lot Of Points calls `create`, `on_event` and `destroy` on the interface thread, so these functions must not wait. The command obtains data that takes time in two ways:

| Way | Use | Response |
|---|---|---|
| Request: `request_*` functions in C and `co_await` in C++ | Ask for a click, a geometry or a file, and query the open clouds or the points in a sphere. | The function returns without waiting. The response arrives later in the `LOP_EVENT_REQUEST_COMPLETED` event; in C++, the coroutine continues. |
| Background task: `start_background_task` in C and `run_in_background` in C++ | Long calculations, such as processing clouds by tiles. | The task function runs on a Lot Of Points thread and can wait. The **Background tasks** pane shows its state and progress, and lets the user cancel it. |

## Operations

| Operation | C interface | C++ layer |
|---|---|---|
| Ask for a point, a point of a cloud or a geometry | `request_point`, `request_cloud_point`, `request_geometry` | `ask_point`, `ask_cloud_point`, `ask_geometry` |
| Query the open clouds | `request_clouds` in the command, `clouds` in the task | `clouds` |
| Get the points in a sphere | `request_points_in_sphere` in the command, `points_in_sphere` in the task | `points_in_sphere` |
| Leave points selected for **Delete**, **Classify** or **Isolate** | `select_points` | `select_points` |
| Run a calculation in the background | `start_background_task` | `run_in_background` |
| Process clouds by tiles | `process_tiles` in the task | `process_tiles` |
| Read, modify and add points | `read_cloud_points`, `commit_point_changes`, `add_points` in the task | `read_cloud_points`, `commit_point_changes`, `add_points` |
| Export clouds | `export_cloud`, `export_thinned_cloud` in the task | `export_cloud`, `export_thinned_cloud` |
| Load a GeoPackage or an orthophoto | `load_geopackage`, `load_orthophoto` in the task | `load_geopackage`, `load_orthophoto` |
| Show a pane or a dialog box | `show_panel`, `show_dialog` | `show_panel`, `show_dialog` |

The command combines `LOP_REQUIRES_*` in `requirements` to declare when its button is enabled, and checks the specific data it needs when it runs.

## C or C++

Write commands in C++: the C++ layer lets commands await request responses with `co_await`, releases the point memory when the object holding the points is destroyed and catches the exceptions that the command code does not catch. Use the C interface if the project cannot compile C++20 or if the DLL is written in another language that calls C functions.

## Version compatibility

`LOP_SDK_API_VERSION` identifies the SDK version of the header, which is 0.11. Lot Of Points 1.0.35 calls `lop_register_extension` with version 0.11 and, if the DLL does not accept it, with version 0.10. The function must return `LOP_FAILED` if the received version is not that of its header; the C++ layer does this automatically.

| DLL | Behaviour of Lot Of Points 1.0.35 |
|---|---|
| Compiled with SDK 0.11 | Loads the DLL. |
| Compiled with SDK 0.10 | Loads the DLL; each of its commands finishes the running commands when launched. |
| Compiled with an SDK earlier than 0.10 | Does not load the DLL and writes a warning to **Output**. Compile the DLL with SDK 0.11. |

Lot Of Points 1.0.34 and earlier versions do not load a DLL compiled with SDK 0.11. When you [publish the extension](../publicar-en-la-tienda.md#publish-a-version), declare 1.0.35 as the minimum Lot Of Points version.

To develop an extension, see the [C example](ejemplo-en-c.md), the [C++ layer](cpp.md) and the [lop_sdk.h reference](referencia.md). [Install and check a DLL](instalar-y-comprobar.md) describes installation and loading diagnostics.
