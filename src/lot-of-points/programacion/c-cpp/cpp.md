# C++
<!-- id: lot-of-points-sdk-cpp -->

La cabecera `lop/sdk.hpp` ofrece clases de C++20 sobre `lop_sdk.h`, la interfaz de C del kit de desarrollo
de software (SDK). Un comando es una clase derivada de `lop::Command`. La biblioteca de enlace dinámico (DLL)
declara cada comando con `lop::declare` y exporta las declaraciones con `LOP_SDK_EXTENSION`. Lot Of Points crea un
objeto del comando cada vez que el usuario lo lanza.

## Un comando completo

El comando **Cambiar clase** pide un punto y cambia a otra clase los puntos de la misma nube que tienen la clase
del punto pulsado. Guarda este ejemplo como `replace_class.cpp`:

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

`LOP_SDK_EXTENSION` exporta `lop_register_extension` a partir de una función que recibe el código del idioma de la
interfaz y devuelve las declaraciones de los comandos (`std::vector<lop::Declaration>`) o un `lop::Extension` con
comandos, paneles, cuadros de diálogo y la función de los avisos de nube. El ejemplo declara textos en español para
cualquier idioma.

Con `.cancels_previous = true`, lanzar el comando finaliza antes los comandos en marcha, salvo los que tienen un panel
o se mantienen debajo de los nuevos. Con `false`, el valor inicial, Lot Of Points apila el comando nuevo sobre ellos.

## Peticiones con co_await

`on_start` es una corrutina. Cada `co_await` de una petición del anfitrión (`lop::Host`) suspende la corrutina sin
bloquear la interfaz, y Lot Of Points la reanuda cuando tiene la respuesta.

| Método de `lop::Host` | Respuesta |
|---|---|
| `ask_point(prompt, preview = {})` | `std::optional<lop::Point3>`: las coordenadas del clic. |
| `ask_cloud_point(prompt, preview = {})` | `std::optional<lop::Point>`: el punto de una nube visible. |
| `ask_cloud_point(prompt, accept)` | `std::optional<lop::Point>`: el primer punto que acepta `accept(point, cloud)`. |
| `ask_geometry(prompt)` | La geometría vectorial pulsada. |
| `points_in_sphere(center, radius, cloud_ids)` | `std::optional<lop::Points>`. Sin identificadores, consulta las nubes visibles. |
| `clouds()` | `std::optional<std::vector<lop::Cloud>>` con los datos de [lop_cloud](referencia.md#lop_cloud-y-clouds). |
| `ask_file`, `ask_save_file_path`, `ask_crs` | La ruta del archivo o el sistema de referencia que elige el usuario. |
| `show_dialog`, `animate_camera`, `ask_original_to_world_transform_change` | El resultado del cuadro de diálogo, de la animación o del cambio de transformación. |
| `capture_view(png_file_path, maximum_wait_seconds = 10.0)` | `std::optional<bool>`: `true` si los puntos necesarios y la foto esférica solicitada habían terminado de cargarse; `false` si la imagen se ha guardado sin que se cumpla esa condición. |

La respuesta es `std::nullopt` si el usuario cancela la petición o el comando termina antes de que se complete la
petición. Si la petición falla, la corrutina recibe la excepción `lop::RequestFailed`. La función de aceptación de
`ask_cloud_point` recibe los puntos de todas las nubes abiertas,
incluidas las ocultas, que estén a 0,05 unidades de la nube o menos del punto pulsado, del más cercano al más lejano.

El anfitrión del comando solo se puede usar desde el hilo de la interfaz. Un comando tiene como máximo una petición
pendiente de punto, de punto de nube o de geometría.

`capture_view` guarda la vista 3D en un archivo PNG. Este fragmento de `on_start` escribe una imagen y espera como máximo
30 segundos a que se carguen los puntos y la foto esférica:

```cpp
auto const points_and_spherical_photo_loaded = co_await host().capture_view("C:\\informe\\frontal.png", 30.0);
if (points_and_spherical_photo_loaded && !*points_and_spherical_photo_loaded)
    host().log("La imagen se ha guardado sin todos los puntos o sin la foto esférica.");
```

La carpeta `C:\informe` tiene que existir. La ruta va en UTF-8: en Windows, `std::filesystem::path::string()` devuelve la
ruta en la página de códigos activa y `u8string()` la devuelve en UTF-8. Si la ruta no es UTF-8 u otro argumento no es
válido, `capture_view` lanza `std::invalid_argument`. Si la petición falla, la corrutina recibe `lop::RequestFailed`. El
contenido de la imagen, el límite de 4 capturas pendientes por comando y las condiciones de fallo están en
[Capturar la vista](referencia.md#capturar-la-vista). `capture_view` existe desde Lot Of Points 1.0.35.
## Tareas en segundo plano

`run_in_background(name, work)` ejecuta `work` en un hilo de Lot Of Points y retorna sin esperar. La función recibe un
`lop::TaskHost`, cuyas funciones pueden esperar la carga de datos. El panel **Tareas en segundo plano** muestra el
nombre, el estado (`report_state`) y el progreso (`report_progress` o el avance de las teselas), y permite cancelar la
tarea, que debe comprobar `cancelled()`.

El comando puede llamar a `finish` después de iniciar la tarea: la tarea continúa y Lot Of Points conserva el comando
hasta que la tarea retorna. La función de la tarea no debe usar `host()`; recibe por copia los datos que necesita.

## Procesar teselas

`task.process_tiles(cloud_ids, options, process_tile)` llama a `process_tile` con las teselas de las nubes indicadas:

```cpp
void process_tile(lop::Tile const& tile, lop::TileResult* result,
                  lop::TileHost const& host);
```

`lop::TileOptions` contiene los campos de [lop_tile_options](referencia.md#lop_tile_options), con `concurrent` y
`read_only` como booleanos. La función de procesamiento se pasa aparte. Con `read_only = true`, `result` es nulo.
Con `concurrent = true`, el programa puede llamar a la función desde varios hilos a la vez.

`result->classification(tile)` devuelve la columna modificable de clases y `result->deleted(tile)` devuelve la
columna modificable de marcas de borrado de la tesela. `result->add_points` añade puntos nuevos. `lop::TileHost`
proporciona `report_tile_progress(fraction)`, `cancelled()`, `log(message)`, `log_error(message)` y
`max_worker_thread_count()`. El cálculo debe comprobar `cancelled()` y retornar cuando se solicite la cancelación.

`process_tiles` devuelve un `std::optional<lop::TilesSummary>` vacío si la tarea se cancela y lanza
`lop::ProcessTilesFailed` si el procesamiento falla. Una excepción del cálculo se escribe como error en **Salida** y
provoca ese fallo.

## log y log_error

Usa `log_error` cuando la operación que ha pedido el usuario no se ha completado. Usa `log` para resultados,
avances, cancelaciones y operaciones completadas con limitaciones.

Los anfitriones de comando, tarea en segundo plano, tesela y aviso de nube tienen `log_error`.
La capa de C++ escribe como error las excepciones que la extensión no captura. Si el usuario ha cancelado
una tarea en segundo plano, la capa de C++ escribe como información las excepciones de la tarea y de sus teselas,
y la pestaña del panel **Salida** no parpadea en rojo.
`log_error` existe desde el SDK 0.11, incluido en Lot Of Points 1.0.35: al
[publicar la extensión](../publicar-en-la-tienda.md#publicar-una-versión), declara 1.0.35 como versión mínima de Lot Of Points.

## Memoria y excepciones

`lop::Points` libera la memoria de los puntos al destruirse y admite movimiento, pero no copia. Sus métodos de columna,
como `x()` o `classification()`, devuelven `std::span` de solo lectura.

Una excepción que `on_start` no captura se escribe en **Salida** y finaliza el comando. Las excepciones de
`on_panel_action`, `on_panel_value_changed` y `on_banner_action` se escriben en **Salida** y en la barra de estado, y
el comando sigue en marcha. Una excepción en un hilo que cree la extensión debe capturarse en ese hilo.

## Compilar con CMake

Guarda este archivo como `CMakeLists.txt` junto al ejemplo:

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

Ejecuta los comandos de [compilación del ejemplo en C](ejemplo-en-c.md#compilar-con-cmake).
Después, sigue [Instalar y comprobar una DLL](instalar-y-comprobar.md).
