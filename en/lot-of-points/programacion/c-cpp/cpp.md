# C++
<!-- id: lot-of-points-sdk-cpp -->
<!-- origen: 0857020311bb713c2701f3f2c02cff561c126469 -->

The `lop/sdk.hpp` header provides C++20 classes over `lop_sdk.h`, the C interface of the software development kit (SDK). A command is a class derived from `lop::Command`. The dynamic-link library (DLL) declares each command with `lop::declare` and exports the declarations with `LOP_SDK_EXTENSION`. Lot Of Points creates a command object each time the user launches it.

## A complete command

The **Cambiar clase** (Change class) command asks for a point and changes to another class the points of the same cloud that have the class of the clicked point. Save this example as `replace_class.cpp`:

```cpp
#include <lop/sdk.hpp>

#include <cstdint>
#include <format>
#include <string_view>
#include <utility>
#include <vector>

namespace
{
    void replace_class(lop::TaskHost& task, std::uint32_t const cloud_id,
        std::uint8_t const old_class, std::uint8_t const new_class)
    {
        task.report_state("Cambiando la clase");
        std::uint32_t const cloud_ids[]{ cloud_id };
        auto const summary = task.process_tiles(cloud_ids,
            { .tile_core_side_length_cloud_units = 1000.0, .concurrent = true,
              .estimated_peak_bytes_per_point = 1.0 },
            [old_class, new_class](lop::Tile const& tile, lop::TileResult* const result,
                lop::TileHost const& host)
            {
                auto const classification = result->classification(tile);
                for (std::uint64_t tile_point_index = 0; tile_point_index < tile.point_count; ++tile_point_index)
                {
                    if (0 == (tile_point_index & 0xFFFF))
                    {
                        if (host.cancelled())
                            return;
                        host.report_tile_progress(
                            static_cast<double>(tile_point_index) / static_cast<double>(tile.point_count));
                    }
                    if (classification[tile_point_index] == old_class)
                        classification[tile_point_index] = new_class;
                }
            });
        if (summary)
            task.log(std::format("Cambiar clase: {} puntos pasan a la clase {}.",
                summary->reclassified_point_count, new_class));
    }

    class ReplaceClassCommand final : public lop::Command
    {
    public:
        lop::Task<> on_start() override
        {
            lop::AcceptPoint accept = [](lop::Point const&, lop::Cloud const& cloud)
            {
                return cloud.editable && cloud.has_original_point_indices;
            };
            auto const point = co_await host().ask_cloud_point(
                "Pulsa un punto de la clase que quieres cambiar; Esc para cancelar",
                std::move(accept));
            if (!point)
                co_return;

            auto const cloud_id = point->cloud_id;
            auto const old_class = point->classification;
            auto const new_class = static_cast<std::uint8_t>(host().parameter_value("new_class"));
            if (old_class == new_class)
                host().log_error(std::format("Cambiar clase: el punto ya es de la clase {}.", new_class));
            else
                host().run_in_background("Cambiar clase",
                    [cloud_id, old_class, new_class](lop::TaskHost& task)
                    {
                        replace_class(task, cloud_id, old_class, new_class);
                    });
            finish();
        }
    };

    std::vector<lop::Declaration> declare_commands(std::string_view)
    {
        return { lop::declare<ReplaceClassCommand>({
            .id = "example.replace_class",
            .name = "Cambiar clase",
            .existing_tab_id = "lop.tab.classification",
            .ribbon_section = "Mis comandos",
            .description = "Cambia la clase de los puntos de la nube del punto pulsado que tienen la misma clase que ese punto.",
            .parameters = { { .id = "new_class", .name = "Clase nueva",
                              .description = "Clase que reciben los puntos.",
                              .type = LOP_PARAMETER_INTEGER,
                              .default_value = 1.0, .minimum = 0.0, .maximum = 255.0 } },
            .requirements = LOP_REQUIRES_EDITABLE_CLOUD,
            .cancels_previous = true,
        }) };
    }
}

LOP_SDK_EXTENSION(declare_commands)
```

`LOP_SDK_EXTENSION` exports `lop_register_extension` from a function that receives the interface language code and returns the command declarations (`std::vector<lop::Declaration>`) or a `lop::Extension` with commands, panes, dialog boxes and the cloud notice function. The example declares Spanish text for every language.

With `.cancels_previous = true`, launching the command first finishes the running commands, except those that have a pane or keep themselves below new commands. With `false`, the initial value, Lot Of Points pushes the new command on top of them.

## Requests with co_await

`on_start` is a coroutine. Each `co_await` of a request of the host (`lop::Host`) suspends the coroutine without blocking the interface, and Lot Of Points resumes it when it has the response.

| `lop::Host` method | Response |
|---|---|
| `ask_point(prompt, preview = {})` | `std::optional<lop::Point3>`: the coordinates of the click. |
| `ask_cloud_point(prompt, preview = {})` | `std::optional<lop::Point>`: the point of a visible cloud. |
| `ask_cloud_point(prompt, accept)` | `std::optional<lop::Point>`: the first point accepted by `accept(point, cloud)`. |
| `ask_geometry(prompt)` | The clicked vector geometry. |
| `points_in_sphere(center, radius, cloud_ids)` | `std::optional<lop::Points>`. Without identifiers, it queries the visible clouds. |
| `clouds()` | `std::optional<std::vector<lop::Cloud>>` with the data of [lop_cloud](referencia.md#lop_cloud-and-clouds). |
| `ask_file`, `ask_save_file_path`, `ask_crs` | The file path or the reference system chosen by the user. |
| `show_dialog`, `animate_camera`, `ask_original_to_world_transform_change` | The result of the dialog box, of the animation or of the transformation change. |
| `capture_view(png_file_path, maximum_wait_seconds = 10.0)` | `std::optional<bool>`: `true` if the required points and the requested spherical photo had finished loading; `false` if the image has been saved without meeting that condition. |

The response is `std::nullopt` if the user cancels the request or the command finishes before the request completes. If the request fails, the coroutine receives the `lop::RequestFailed` exception. The acceptance function of `ask_cloud_point` receives the points of all open clouds, including hidden ones, within 0.05 cloud units of the clicked point, nearest first.

The command host can only be used from the interface thread. A command has at most one pending request for a point, a cloud point or a geometry.

`capture_view` saves the 3D view to a PNG file. This fragment of `on_start` writes an image and waits at most 30 seconds for the points and the spherical photo to load:

```cpp
auto const points_and_spherical_photo_loaded = co_await host().capture_view("C:\\informe\\frontal.png", 30.0);
if (points_and_spherical_photo_loaded && !*points_and_spherical_photo_loaded)
    host().log("La imagen se ha guardado sin todos los puntos o sin la foto esférica.");
```

The `C:\informe` folder must exist. The path is in UTF-8: on Windows, `std::filesystem::path::string()` returns the path in the active code page and `u8string()` returns it in UTF-8. If the path is not UTF-8 or another argument is not valid, `capture_view` throws `std::invalid_argument`. If the request fails, the coroutine receives `lop::RequestFailed`. [Capture the view](referencia.md#capture-the-view) describes the image contents, the limit of 4 pending captures per command and the failure conditions. `capture_view` is available from Lot Of Points 1.0.35.
## Background tasks

`run_in_background(name, work)` runs `work` on a Lot Of Points thread and returns without waiting. The function receives a `lop::TaskHost`, whose functions can wait for data to load. The **Background tasks** pane shows the name, the state (`report_state`) and the progress (`report_progress` or the tile progress), and lets the user cancel the task, which must check `cancelled()`.

The command can call `finish` after starting the task: the task continues and Lot Of Points keeps the command until the task returns. The task function must not use `host()`; it receives by copy the data it needs.

## Process tiles

`task.process_tiles(cloud_ids, options, process_tile)` calls `process_tile` with the tiles of the specified clouds:

```cpp
void process_tile(lop::Tile const& tile, lop::TileResult* result,
                  lop::TileHost const& host);
```

`lop::TileOptions` contains the [lop_tile_options](referencia.md#lop_tile_options) fields, with Boolean `concurrent` and `read_only`. The processing function is passed separately. With `read_only = true`, `result` is null. With `concurrent = true`, the program can call the function from several threads at once.

`result->classification(tile)` returns the tile's writable classification column, and `result->deleted(tile)` returns its writable deletion flags column. `result->add_points` adds new points. `lop::TileHost` provides `report_tile_progress(fraction)`, `cancelled()`, `log(message)`, `log_error(message)` and `max_worker_thread_count()`. The calculation must check `cancelled()` and return when cancellation is requested.

`process_tiles` returns an empty `std::optional<lop::TilesSummary>` if the task is cancelled and throws `lop::ProcessTilesFailed` if processing fails. A calculation exception is written to **Output** as an error and causes that failure.

## log and log_error

Use `log_error` when the operation requested by the user has not been completed. Use `log` for results, progress, cancellations and operations completed with limitations.

The command, background task, tile and cloud notice hosts have `log_error`. The C++ layer writes as errors the exceptions that the extension does not catch. If the user has cancelled a background task, the C++ layer writes the exceptions of the task and its tiles as information, and the tab of the **Output** pane does not flash red. `log_error` is available from SDK 0.11, included in Lot Of Points 1.0.35: when you [publish the extension](../publicar-en-la-tienda.md#publish-a-version), declare 1.0.35 as the minimum Lot Of Points version.

## Memory and exceptions

`lop::Points` releases the point memory when destroyed and supports move but not copy. Its column methods, such as `x()` or `classification()`, return read-only `std::span` objects.

An exception that `on_start` does not catch is written to **Output** and finishes the command. Exceptions of `on_panel_action`, `on_panel_value_changed` and `on_banner_action` are written to **Output** and to the status bar, and the command keeps running. An exception in a thread created by the extension must be caught in that thread.

## Build with CMake

Save this file as `CMakeLists.txt` beside the example:

```cmake
cmake_minimum_required(VERSION 3.20)
project(replace_class CXX)
set(LOP_SDK_DIR "" CACHE PATH "Carpeta de lop_sdk.h")
add_library(replace_class SHARED replace_class.cpp)
target_include_directories(replace_class PRIVATE ${LOP_SDK_DIR})
target_compile_features(replace_class PRIVATE cxx_std_20)
if (MSVC)
    target_compile_options(replace_class PRIVATE /utf-8 /EHsc)
endif()
```

Run the [C example build commands](ejemplo-en-c.md#build-with-cmake). Then follow [Install and check a DLL](instalar-y-comprobar.md).
