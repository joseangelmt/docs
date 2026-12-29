# C y C++
<!-- id: lot-of-points-c-cpp -->

Una extensión de C o C++ es una biblioteca de enlace dinámico (DLL) de Windows de 64 bits creada con el kit de
desarrollo de software (SDK) de Lot Of Points. La extensión puede declarar comandos, paneles y cuadros de diálogo,
y recibir un aviso cuando Lot Of Points abre una nube o está a punto de cerrarla.

La interfaz binaria de aplicaciones (ABI) está definida en la cabecera de C `lop_sdk.h`. La cabecera de C++
`lop/sdk.hpp` ofrece clases de C++20 sobre esa interfaz. La
[API de Python](../python/referencia.md#comandos-de-python) permite declarar comandos en Python.

## Archivos del SDK

| Archivo o carpeta | Contenido |
|---|---|
| `Sdk/include/lop_sdk.h` | Tipos, constantes y funciones de la interfaz de C. |
| `Sdk/include/lop/sdk.hpp` | Clases de C++20 con corrutinas; la implementación está en la cabecera. |
| `Sdk/example/` | Ocho comandos, un panel y un cuadro de diálogo de `lop_examples.dll`, con su archivo `CMakeLists.txt`. |
| `Sdk/example/python/` | Los mismos ejemplos escritos en Python. |
| `Sdk/tools/png_to_header.ps1` | Conversión de un icono en formato PNG (*Portable Network Graphics*) en una cabecera de C. |

## Cómo funciona una extensión

1. Al cargar la DLL, Lot Of Points llama a la función exportada `lop_register_extension`, que declara los
   comandos, los paneles y los cuadros de diálogo.
2. Cuando el usuario lanza un comando, Lot Of Points llama a la función `create` del comando, que crea una instancia.
3. Lot Of Points entrega los eventos a la función `on_event` de la instancia: primero el inicio
   (`LOP_EVENT_START`) y después, según lo que ocurra, el ratón, el teclado, las respuestas a las peticiones y
   las acciones de los paneles.
4. El comando termina cuando llama a `finish`, cuando el usuario pulsa **Esc** y `on_event` no consume la tecla,
   o cuando Lot Of Points lo finaliza, por ejemplo al lanzar el usuario un comando que cancela los anteriores.
   Lot Of Points entrega `LOP_EVENT_FINISH` y llama a `destroy` después de que retornen las tareas en segundo
   plano del comando.

Lot Of Points llama a `create`, `on_event` y `destroy` en el hilo de la interfaz, por lo que estas funciones no
deben esperar. El comando obtiene los datos que necesitan tiempo de dos formas:

| Forma | Uso | Respuesta |
|---|---|---|
| Petición: funciones `request_*` en C y `co_await` en C++ | Pedir un clic, una geometría o un archivo, y consultar las nubes abiertas o los puntos de una esfera. | La función retorna sin esperar. La respuesta llega después en el evento `LOP_EVENT_REQUEST_COMPLETED`; en C++, la corrutina continúa. |
| Tarea en segundo plano: `start_background_task` en C y `run_in_background` en C++ | Cálculos prolongados, como procesar nubes por teselas. | La función de la tarea se ejecuta en un hilo de Lot Of Points y puede esperar. El panel **Tareas en segundo plano** muestra su estado y su progreso, y permite cancelarla. |

## Operaciones

| Operación | Interfaz de C | Capa de C++ |
|---|---|---|
| Pedir un punto, un punto de una nube o una geometría | `request_point`, `request_cloud_point`, `request_geometry` | `ask_point`, `ask_cloud_point`, `ask_geometry` |
| Consultar las nubes abiertas | `request_clouds` en el comando, `clouds` en la tarea | `clouds` |
| Obtener los puntos de una esfera | `request_points_in_sphere` en el comando, `points_in_sphere` en la tarea | `points_in_sphere` |
| Dejar puntos seleccionados para **Borrar**, **Clasificar** o **Aislar** | `select_points` | `select_points` |
| Ejecutar un cálculo en segundo plano | `start_background_task` | `run_in_background` |
| Procesar nubes por teselas | `process_tiles` en la tarea | `process_tiles` |
| Leer, modificar y añadir puntos | `read_cloud_points`, `commit_point_changes`, `add_points` en la tarea | `read_cloud_points`, `commit_point_changes`, `add_points` |
| Exportar nubes | `export_cloud`, `export_thinned_cloud` en la tarea | `export_cloud`, `export_thinned_cloud` |
| Cargar un GeoPackage o una ortofoto | `load_geopackage`, `load_orthophoto` en la tarea | `load_geopackage`, `load_orthophoto` |
| Mostrar un panel o un cuadro de diálogo | `show_panel`, `show_dialog` | `show_panel`, `show_dialog` |

El comando combina `LOP_REQUIRES_*` en `requirements` para declarar cuándo se habilita su botón, y comprueba
al ejecutarse los datos concretos que necesita.

## C o C++

Escribe los comandos en C++: la capa de C++ permite esperar las respuestas a las peticiones con
`co_await`, libera la memoria de los puntos al destruirse el objeto que los contiene y captura las excepciones que el
código del comando no captura.
Usa la interfaz de C si el proyecto no puede compilar C++20 o si la DLL se escribe en otro lenguaje que llama a
funciones de C.

## Compatibilidad de versiones

`LOP_SDK_API_VERSION` identifica la versión del SDK de la cabecera, que es la 0.11. Lot Of Points 1.0.35 llama a
`lop_register_extension` con la versión 0.11 y, si la DLL no la acepta, con la versión 0.10. La función debe
devolver `LOP_FAILED` si la versión recibida no es la de su cabecera; la capa de C++ lo hace automáticamente.

| DLL | Comportamiento de Lot Of Points 1.0.35 |
|---|---|
| Compilada con el SDK 0.11 | Carga la DLL. |
| Compilada con el SDK 0.10 | Carga la DLL; cada uno de sus comandos finaliza los comandos en marcha al lanzarse. |
| Compilada con un SDK anterior al 0.10 | No carga la DLL y escribe un aviso en **Salida**. Compila la DLL con el SDK 0.11. |

Lot Of Points 1.0.34 y las versiones anteriores no cargan una DLL compilada con el SDK 0.11. Al
[publicar la extensión](../publicar-en-la-tienda.md#publicar-una-versión), declara 1.0.35 como versión mínima de Lot Of Points.

Para desarrollar una extensión, consulta el [ejemplo en C](ejemplo-en-c.md), la [capa de C++](cpp.md) y la
[referencia de lop_sdk.h](referencia.md). La página [Instalar y comprobar una DLL](instalar-y-comprobar.md)
describe la instalación y los diagnósticos de carga.
