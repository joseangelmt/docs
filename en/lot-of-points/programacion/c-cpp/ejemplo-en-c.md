# C example
<!-- id: lot-of-points-sdk-ejemplo-c -->
<!-- origen: c08157aa98d6ac805e98afd8f700fa43817a6531 -->

This example declares **Borrar por intensidad** (Delete by intensity) with the software development kit (SDK) 0.11. The command starts a background task that queries the open clouds, chooses those with an edit log and original-file indices, and uses `process_tiles` to delete the points whose intensity is below a threshold.

## Code

Save the following as `intensity_filter.c`:

```c
#include "lop_sdk.h"
#include <stdlib.h>

typedef struct intensity_filter
{
    lop_command_host const* host;
    double minimum_intensity;
} intensity_filter;

static lop_parameter const parameters[] = {
    { "min_intensity", "Intensidad mínima", "Borra puntos de menor intensidad.",
      LOP_PARAMETER_INTEGER, 100.0, 0.0, 65535.0, "" }
};

static int process_tile(void* user_data, lop_tile const* tile,
    lop_tile_result* result, lop_tile_host const* host)
{
    double const minimum = *(double const*)user_data;
    uint64_t i;
    for (i = 0; i < tile->point_count; ++i)
    {
        if (0 == (i & 0xFFFF))
        {
            if (host->cancelled(host->context))
                return LOP_CANCELLED;
            host->report_tile_progress(host->context,
                (double)i / (double)tile->point_count);
        }
        if (tile->intensity[i] < minimum)
            result->deleted[i] = 1;
    }
    return LOP_OK;
}

static int delete_by_intensity(void* user_data, lop_task_host const* task)
{
    intensity_filter* filter = (intensity_filter*)user_data;
    lop_cloud const* clouds;
    uint32_t count, chosen = 0, i;
    uint32_t* ids;
    lop_tile_options options = {0};
    lop_tiles_summary summary = {0};
    int outcome;

    outcome = task->clouds(task->context, &clouds, &count);
    if (outcome != LOP_OK)
        return outcome;
    ids = (uint32_t*)malloc(sizeof(uint32_t) * (count ? count : 1));
    if (!ids)
    {
        task->log_error(task->context, "Borrar por intensidad: sin memoria.");
        return LOP_FAILED;
    }
    for (i = 0; i < count; ++i)
        if (clouds[i].editable && clouds[i].has_original_point_indices)
            ids[chosen++] = clouds[i].cloud_id;
    if (chosen == 0)
    {
        free(ids);
        task->log_error(task->context, "Borrar por intensidad: no hay nubes editables con índices originales.");
        return LOP_OK;
    }
    options.tile_core_side_length_cloud_units = 100.0;
    options.point_order = LOP_ORDER_ORIGINAL_POINT_INDEX;
    options.flags = LOP_TILES_CONCURRENT;
    options.estimated_peak_bytes_per_point = 1.0;
    options.process_tile = process_tile;
    options.user_data = &filter->minimum_intensity;
    outcome = task->process_tiles(task->context, ids, chosen, &options, &summary);
    free(ids);
    if (outcome == LOP_OK)
        task->log(task->context, "Borrar por intensidad: procesamiento terminado.");
    return outcome;
}

static void* create(lop_command const* command, double const* values,
    lop_command_host const* host)
{
    intensity_filter* filter = (intensity_filter*)malloc(sizeof(intensity_filter));
    (void)command;
    if (!filter)
    {
        host->log_error(host->context, "Borrar por intensidad: sin memoria.");
        return NULL;
    }
    filter->host = host;
    filter->minimum_intensity = values[0];
    return filter;
}

static int on_event(void* instance, lop_event const* event)
{
    intensity_filter* filter = (intensity_filter*)instance;
    lop_command_host const* host = filter->host;
    if (event->type == LOP_EVENT_START)
    {
        if (host->start_background_task(host->context, "Borrar por intensidad",
                delete_by_intensity, filter) != LOP_OK)
            host->log_error(host->context, "Borrar por intensidad: la tarea no se ha iniciado.");
        host->finish(host->context);
    }
    return 0;
}

static void destroy(void* instance)
{
    free(instance);
}

LOP_SDK_EXPORT int lop_register_extension(uint32_t api_version, char const* language,
    lop_extension* extension)
{
    static lop_command command;
    (void)language;
    if (api_version != LOP_SDK_API_VERSION)
        return LOP_FAILED;
    command.id = "example.intensity_filter";
    command.name = "Borrar por intensidad";
    command.existing_tab_id = "lop.tab.classification";
    command.ribbon_section = "Filtros";
    command.description = "Borra puntos cuya intensidad es menor que el umbral.";
    command.parameters = parameters;
    command.parameter_count = 1;
    command.create = create;
    command.on_event = on_event;
    command.destroy = destroy;
    command.requirements = LOP_REQUIRES_EDITABLE_CLOUD;
    extension->commands = &command;
    extension->command_count = 1;
    return LOP_OK;
}
```

`lop_register_extension` declares the command. The declaration and its text are static because Lot Of Points reads them while the DLL is loaded. The example declares Spanish text for every received language.

`create` copies the threshold, because `values` is only valid until `create` returns, and stores `host`, which remains valid until `destroy` returns.

On receiving `LOP_EVENT_START`, `on_event` starts the task and calls `finish`. Lot Of Points does not call `destroy` until the task returns, so the task can read the instance.

The task does not filter by `visible`: it also processes hidden clouds that meet the conditions. `process_tiles` waits for the tiles to finish before returning, so the pointer to the threshold that the tiles receive remains valid throughout processing.

`LOP_TILES_CONCURRENT` allows `process_tile` to run for several tiles at once. The calculation reads the shared threshold and writes only to the result of its tile. The estimate of 1 byte per point corresponds to a calculation that allocates no additional memory. With 0, the program would apply the default estimate of 1024 bytes per point.

The example writes with `log_error` the reasons why it does not complete the deletion requested by the user. `log_error` is available from SDK 0.11, included in Lot Of Points 1.0.35: when you [publish the extension](../publicar-en-la-tienda.md#publish-a-version), declare 1.0.35 as the minimum Lot Of Points version.

## Build with CMake

Save this `CMakeLists.txt` beside the C file:

```cmake
cmake_minimum_required(VERSION 3.20)
project(intensity_filter C)
set(LOP_SDK_DIR "" CACHE PATH "Carpeta de lop_sdk.h")
add_library(intensity_filter SHARED intensity_filter.c)
target_include_directories(intensity_filter PRIVATE ${LOP_SDK_DIR})
if (MSVC)
    target_compile_options(intensity_filter PRIVATE /utf-8)
endif()
```

Run these commands from PowerShell in the example folder:

```powershell
cmake -S . -B build -A x64 -DLOP_SDK_DIR="C:\ruta\al\Sdk\include"
cmake --build build --config Release
```

With the Visual Studio generator, the DLL is written to `build\Release\intensity_filter.dll`. `-A x64` selects 64 bits and `/utf-8` preserves accented text in the encoding read by Lot Of Points.

## Install and check

1. Copy the DLL to `%AppData%\lop\algorithms` with Lot Of Points closed.
2. Open Lot Of Points and check the **Borrar por intensidad** button, in **Filtros** on **Point classification**.
3. Open a cloud and adjust **Intensidad mínima** in **Settings**, under **Filtros**.
4. Click **Borrar por intensidad** and follow its progress in the **Background tasks** pane.
5. Click **Undo** on the title bar to undo the committed event.

See [Install and check a DLL](instalar-y-comprobar.md) if the command does not load.
