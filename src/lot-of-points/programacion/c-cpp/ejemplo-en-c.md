# Ejemplo en C
<!-- id: lot-of-points-sdk-ejemplo-c -->

Este ejemplo declara **Borrar por intensidad** con el kit de desarrollo de software (SDK) 0.11. El comando inicia una
tarea en segundo plano que consulta las nubes abiertas, elige las que tienen registro de ediciones e índices en el
archivo original y borra con `process_tiles` los puntos cuya intensidad es menor que un umbral.

## Código

Guarda el siguiente contenido como `intensity_filter.c`:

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

`lop_register_extension` declara el comando. La declaración y sus textos son estáticos porque Lot Of Points los lee
mientras la DLL está cargada. El ejemplo declara textos en español para cualquier idioma recibido.

`create` copia el umbral, porque `values` solo es válido hasta que `create` retorna, y guarda `host`, que sigue siendo
válido hasta que `destroy` retorna.

Al recibir `LOP_EVENT_START`, `on_event` inicia la tarea y llama a `finish`. Lot Of Points no llama a `destroy` hasta
que la tarea retorna, por lo que la tarea puede leer la instancia.

La tarea no filtra por `visible`: procesa también las nubes ocultas que cumplan las condiciones.
`process_tiles` espera a que terminen las teselas antes de retornar, por lo que el puntero al umbral que reciben las
teselas permanece válido durante todo el procesamiento.

`LOP_TILES_CONCURRENT` permite ejecutar `process_tile` para varias teselas a la vez. El cálculo lee el umbral compartido
y escribe únicamente en el resultado de su tesela. La estimación de 1 byte por punto corresponde a un cálculo que no
reserva memoria adicional. Con 0, el programa aplicaría la estimación predeterminada de 1024 bytes por punto.

El ejemplo escribe con `log_error` los motivos por los que no completa el borrado que ha pedido el usuario.
`log_error` existe desde el SDK 0.11, incluido en Lot Of Points 1.0.35: al
[publicar la extensión](../publicar-en-la-tienda.md#publicar-una-versión), declara 1.0.35 como versión mínima de Lot Of Points.

## Compilar con CMake

Guarda este `CMakeLists.txt` junto al archivo C:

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

Ejecuta estos comandos desde PowerShell en la carpeta del ejemplo:

```powershell
cmake -S . -B build -A x64 -DLOP_SDK_DIR="C:\ruta\al\Sdk\include"
cmake --build build --config Release
```

Con el generador de Visual Studio, la DLL queda en `build\Release\intensity_filter.dll`.
La opción `-A x64` selecciona 64 bits y `/utf-8` conserva los textos con tildes en la codificación que lee Lot Of Points.

## Instalar y comprobar

1. Copia la DLL en `%AppData%\lop\algorithms` con Lot Of Points cerrado.
2. Abre Lot Of Points y comprueba el botón **Borrar por intensidad**, en **Filtros** de **Clasificación de puntos**.
3. Abre una nube y ajusta **Intensidad mínima** en **Configuración**, dentro de **Filtros**.
4. Pulsa **Borrar por intensidad** y sigue su progreso en el panel **Tareas en segundo plano**.
5. Pulsa **Deshacer** en la barra de título para revertir el evento confirmado.

Consulta [Instalar y comprobar una DLL](instalar-y-comprobar.md) si el comando no se carga.
