# Referencia de lop_sdk.h
<!-- id: lot-of-points-sdk-referencia -->

`Sdk/include/lop_sdk.h` define la interfaz binaria de aplicaciones (ABI) entre Lot Of Points y las bibliotecas de
enlace dinámico (DLL) de extensiones, en la versión 0.11 del kit de desarrollo de software (SDK). Todas las cadenas
usan la codificación Unicode UTF-8. Ninguna excepción de C++ debe cruzar la interfaz.

Esta página resume las estructuras y funciones. La cabecera contiene las condiciones y los límites de cada campo.

## Versión y registro

```c
LOP_SDK_EXPORT int lop_register_extension(uint32_t api_version, char const* language,
    lop_extension* extension);
```

`LOP_SDK_API_VERSION` vale `LOP_SDK_MAKE_API_VERSION(0, 11)`: la versión mayor ocupa los 16 bits altos y la menor,
los 16 bits bajos. Lot Of Points 1.0.35 llama a la función con la versión 0.11 y, si no devuelve `LOP_OK`, con la 0.10.
La función devuelve `LOP_FAILED` si `api_version` no es el `LOP_SDK_API_VERSION` de la cabecera con la que se compiló.

`language` es el código ISO 639-1 en minúsculas del idioma de la interfaz, como `es` o `en`. Los textos declarados
deben usar ese idioma, o el inglés si la DLL no lo tiene.

Lot Of Points rellena `extension` con ceros antes de la llamada y registra la DLL una vez por carga. Los arrays y las
cadenas declarados deben permanecer válidos hasta que se descargue la DLL.

| Valor de retorno | Significado |
|---|---|
| `LOP_OK` (0) | La operación ha terminado. |
| `LOP_CANCELLED` (1) | El usuario o el programa han cancelado la operación. |
| `LOP_FAILED` (2) | La operación ha fallado. |

### lop_extension

| Campos | Contenido |
|---|---|
| `commands`, `command_count` | Comandos, en el orden de sus botones. |
| `panels`, `panel_count` | Paneles acoplables. |
| `dialogs`, `dialog_count` | Cuadros de diálogo. |
| `on_cloud_event`, `user_data` | Función de los avisos de nube y su primer argumento; puntero nulo si la extensión no recibe avisos. |
| `command_panels`, `command_panel_count` | Paneles que pertenecen a un comando. |
| `virtual_reality_dialog_layouts`, `virtual_reality_dialog_layout_count` | XAML alternativo de cuadros de diálogo para el visor de realidad virtual. |
| `command_start_options`, `command_start_option_count` | Forma de lanzar cada comando. |

## lop_command

| Campo | Contrato |
|---|---|
| `id` | Identificador estable y único entre las DLL: letras de ASCII (código de caracteres estadounidense), dígitos, `.`, `_` y `-`. |
| `name`, `description` | Nombre del botón y texto de ayuda. |
| `existing_tab_id` | Identificador de una pestaña existente: `lop.tab.view`, `lop.tab.draw`, `lop.tab.edit` o `lop.tab.classification`. |
| `new_tab_title` | Título de una pestaña nueva. Como máximo uno de `existing_tab_id` y `new_tab_title` contiene texto. |
| `ribbon_section` | Título de la sección del ribbon. Si está vacío, el programa usa el nombre del archivo de la DLL. |
| `icon_png`, `icon_png_size` | Bytes de un icono en formato PNG (*Portable Network Graphics*) y su tamaño, hasta 1.048.576 bytes; puntero nulo y tamaño 0 para el icono predeterminado. |
| `parameters`, `parameter_count` | Array de parámetros y número de elementos. |
| `create`, `on_event`, `destroy` | Funciones obligatorias que crean, atienden y destruyen cada instancia del comando. |
| `user_data` | Puntero de la DLL; `create` lo recibe dentro de `command`. |
| `requirements` | Combinación de los requisitos que habilitan el botón. |
| `module` | Módulo con licencia que requiere el comando, `prefijo.nombre` con letras de `a` a `z`, dígitos, `.` y `-`; puntero nulo o cadena vacía si el comando no requiere licencia. Si `module` contiene texto, Lot Of Points solo muestra y ejecuta el comando si una licencia activada en el equipo incluye el módulo indicado. Consulta [Publicar en la tienda de extensiones](../publicar-en-la-tienda.md). |

Un comando sin pestaña no tiene botón en el ribbon: lo lanza un control de un panel enlazado a `Commands[id]`.
Los comandos que declaran el mismo `new_tab_title` comparten pestaña. Las pestañas nuevas aparecen después
de las propias de Lot Of Points. Cada DLL conserva sus secciones, aunque otra DLL use el mismo título de sección.
Si un comando indica una pestaña inexistente o contextual en `existing_tab_id`, Lot Of Points muestra un aviso y no muestra el botón de ese comando.

El icono debe medir 32 × 32 píxeles, con dibujo negro sobre fondo transparente. El programa utiliza el canal
alfa del PNG para dibujar el icono con el color del tema; un alfa del 25 % reproduce el tono secundario de los iconos
de Lot Of Points.

Con el comando activo, `F1` abre `https://www.digi21.net/Ayuda/p/<id>`, donde `<id>` es `lop_command::id`.

### Funciones del comando

```c
void* create(lop_command const* command, double const* parameters,
             lop_command_host const* host);
int on_event(void* instance, lop_event const* event);
void destroy(void* instance);
```

Lot Of Points llama a las tres funciones en el hilo de la interfaz.

`create` recibe en `parameters` un `double` por parámetro declarado, en el orden de la declaración; el array es válido
hasta que `create` retorna. `host` es válido hasta que `destroy` retorna. La función devuelve el puntero de la instancia,
o `NULL` después de escribir el motivo con `host->log_error`.

`on_event` devuelve 1 si consume el evento y 0 en otro caso, también para los tipos de evento que no conozca.

`destroy` libera la instancia después de `LOP_EVENT_FINISH` y después de que retornen las tareas en segundo plano del comando.

### Requisitos del botón

| Bandera | Condición |
|---|---|
| `LOP_REQUIRES_OPEN_CLOUD` | Al menos una nube abierta. |
| `LOP_REQUIRES_VISIBLE_CLOUD` | Al menos una nube abierta visible; `request_point` necesita esa condición. |
| `LOP_REQUIRES_EDITABLE_CLOUD` | Al menos una nube abierta con registro de ediciones e índices de sus puntos en el original. |

El programa exige todas las condiciones de la combinación. Con `requirements = 0`, el botón no depende de
estos requisitos. Estos requisitos no seleccionan las nubes que recibirá `process_tiles`.

### lop_command_start_options

| Campo | Contrato |
|---|---|
| `command_id` | `id` de un comando de la misma extensión. |
| `cancels_previous` | 0: lanzar el comando lo apila sin finalizar los comandos en marcha. Distinto de 0: finaliza antes los comandos en marcha, salvo los que tienen un panel o se mantienen debajo de los nuevos (`set_kept_below_new_commands`). |

Un comando sin entrada se lanza como con `cancels_previous = 0`. El comando que queda debajo no recibe el ratón, el
teclado ni **Esc**, y recibe `LOP_EVENT_FOCUS_RESTORED` cuando vuelve a la cima de la pila. En una DLL registrada con
el SDK 0.10, lanzar cualquiera de sus comandos finaliza antes los comandos en marcha.

## lop_parameter

| Campo | Contrato |
|---|---|
| `id` | Identificador estable en ASCII. |
| `name`, `description` | Textos que muestra la página de configuración. |
| `type` | Tipo del parámetro. |
| `default_value`, `minimum`, `maximum` | Valor inicial y límites, ambos incluidos. |
| `unit` | Unidad que se muestra; una cadena vacía la omite. |
| `settings_group` | Grupo de controles dentro de la página, o puntero nulo. |
| `file_extensions`, `file_extension_count` | Extensiones que muestra el selector de archivos, con su punto; con `file_extension_count` = 0, el selector muestra todos los archivos. |
| `default_text` | Texto inicial de un parámetro `LOP_PARAMETER_TEXT`. |

| Tipo | Valor |
|---|---|
| `LOP_PARAMETER_REAL` | Número. |
| `LOP_PARAMETER_INTEGER` | Número sin decimales. |
| `LOP_PARAMETER_BOOLEAN` | 0 o 1. |
| `LOP_PARAMETER_FILE_PATH` | Ruta de un archivo; `create` recibe 0 y la ruta se lee con `parameter_file_path`. |
| `LOP_PARAMETER_TEXT` | Una línea de texto de hasta 1.024 bytes (`LOP_MAX_PARAMETER_TEXT_BYTES`) sin caracteres de control; `create` recibe 0 y el texto se lee con `parameter_text`. |

El programa muestra los controles en **Configuración**, en la página de la sección de la extensión.
Las secciones de una DLL con el mismo título comparten página aunque estén en pestañas distintas. `settings_group` agrupa
controles dentro de esa página; no determina la sección del ribbon. El comando recibe los valores guardados en el momento
de lanzarse.

## lop_event

`on_event` recibe un `lop_event`. `size_bytes` indica el tamaño de la estructura con la que se compiló Lot Of Points:
no leas los campos que queden fuera. Lot Of Points puede añadir tipos de evento sin cambiar la versión del SDK.

| Tipo | Cuándo llega | Campos |
|---|---|---|
| `LOP_EVENT_START` | Una vez, al apilar el comando. | — |
| `LOP_EVENT_SET_FOCUS` | Después de `START`, si el comando no ha terminado. | — |
| `LOP_EVENT_LOST_FOCUS` | Al retirar el comando de la pila. | — |
| `LOP_EVENT_FOCUS_RESTORED` | Al volver el comando a la cima de la pila. | — |
| `LOP_EVENT_MOUSE_BUTTON_DOWN`, `LOP_EVENT_MOUSE_BUTTON_UP` | Pulsación y suelta de un botón del ratón o del mando derecho de realidad virtual. | `mouse_button`, `double_click`, campos `pointer_*`. |
| `LOP_EVENT_MOUSE_MOVE` | Movimiento del puntero. | `is_any_mouse_button_pressed`, campos `pointer_*`. |
| `LOP_EVENT_MOUSE_WHEEL` | Giro de la rueda: 120 unidades por paso. | `wheel_delta`, `control`, `shift`, campos `pointer_*`. |
| `LOP_EVENT_KEY_DOWN` | Pulsación de una tecla. Si no se consume **Esc**, el comando termina. | `key` |
| `LOP_EVENT_REQUEST_PREVIEW` | Mientras espera una petición de punto con previsualización. | `request_id`, `request_type`, `has_coordinates`, `coordinates` |
| `LOP_EVENT_REQUEST_COMPLETED` | Respuesta de una petición. | `request_id`, `request_type`, `result` y el campo de la petición. |
| `LOP_EVENT_PANEL_ACTION` | Al activar un control de un panel o cuadro de diálogo enlazado a `Actions[name]`. | `panel_id`, `panel_action_name` |
| `LOP_EVENT_PANEL_VALUE_CHANGED` | El usuario cambia un valor de un panel o cuadro. | `panel_id`, `panel_value_key`, `panel_value` |
| `LOP_EVENT_VIEW_FRAME` | Antes de dibujar un fotograma, según `set_view_frame_notices`. | `camera_pose`, `frame_time_seconds`, `camera_changed`, `camera_pose_set_by_this_command` |
| `LOP_EVENT_BANNER_ACTION` | Al pulsar un botón del banner del comando. | `banner_action_name` |
| `LOP_EVENT_DIALOG_PRIMARY_BUTTON_PRESSED` | Al pulsar el botón principal de un cuadro de diálogo abierto con `show_dialog_with_acceptance_check`. | `request_id` |
| `LOP_EVENT_FINISH` | Una vez, después de `LOST_FOCUS` y de completar con `LOP_CANCELLED` las peticiones pendientes. | — |

Los punteros del evento son válidos hasta que `on_event` retorna. Los botones son `LOP_MOUSE_BUTTON_LEFT`,
`LOP_MOUSE_BUTTON_MIDDLE` y `LOP_MOUSE_BUTTON_RIGHT`. Las teclas son `LOP_KEY_ESCAPE`, `LOP_KEY_ENTER`,
`LOP_KEY_BACKSPACE`, `LOP_KEY_DELETE`, `LOP_KEY_SPACE`, `LOP_KEY_TAB`, `LOP_KEY_LEFT`, `LOP_KEY_RIGHT`, `LOP_KEY_UP`,
`LOP_KEY_DOWN` y las letras mayúsculas de `A` a `Z`.

## lop_command_host

Todas sus funciones exigen el hilo de la interfaz y retornan sin esperar. Una llamada desde otro hilo no hace nada y
devuelve el valor de fallo. Lot Of Points entrega los eventos que produce una llamada después de que retorne `on_event`.
Antes de `LOP_EVENT_START`, `finish`, `start_background_task` y las funciones de petición fallan.

### Peticiones

Cada función de petición devuelve un `request_id` distinto de 0, o 0 si los argumentos no son válidos o el comando ha
terminado. La respuesta llega en `LOP_EVENT_REQUEST_COMPLETED`, con `result` igual a `LOP_OK`, `LOP_CANCELLED` o
`LOP_FAILED`. El motivo de un fallo aparece en **Salida**.

| Función | Respuesta con `LOP_OK` |
|---|---|
| `request_point(context, prompt, preview)` | `coordinates`: el clic sobre un punto o el punto confirmado con el tentativo. |
| `request_cloud_point(context, prompt, preview)` | `point`: el punto no borrado de una nube visible situado a una distancia del punto pulsado menor o igual que 0,05 unidades de la nube. |
| `request_geometry(context, prompt)` | `geometry`: la geometría vectorial visible que pulsa el usuario. |
| `request_points_in_sphere(context, center, radius, cloud_ids, cloud_count)` | `points`; libéralos con `release_points`. |
| `request_clouds(context)` | `clouds`, `cloud_count` |
| `request_file(context, extensions, extension_count)` | `file_path` |
| `request_save_file_path(context, suggested_file_name, file_type_name, extension)` | `file_path`; el comando escribe el archivo. |
| `request_crs(context, prompt, initial_crs_wkt)` | `crs_wkt` |
| `show_dialog(context, dialog_id)`, `show_dialog_with_acceptance_check(context, dialog_id)` | `accepted` |
| `request_original_to_world_transform_change(context, cloud_id, original_to_world_transform, crs_wkt)` | `accepted`; si cambia alguna transformación, el comando termina. |
| `request_camera_animation(context, pose)` | La cámara ha llegado a la posición pedida. |
| `request_view_capture(context, png_file_path, maximum_wait_seconds)` | `view_capture_has_all_required_data`; el archivo PNG (*Portable Network Graphics*) está escrito. |

Un comando tiene como máximo una petición pendiente entre `request_point`, `request_cloud_point` y `request_geometry`:
una segunda se completa con `LOP_FAILED`. `cancel_point_or_geometry_request` cancela la pendiente sin terminar el comando.

### Capturar la vista

```c
uint64_t request_view_capture(void* context, char const* png_file_path, double maximum_wait_seconds);
```

La petición, de tipo `LOP_REQUEST_VIEW_CAPTURE`, escribe en `png_file_path` una imagen PNG opaca de la vista 3D. La
imagen tiene el tamaño de la vista en píxeles físicos y contiene todo lo que Lot Of Points dibuja en ella: nubes, fondo,
foto esférica, ortofotos, modelos, vectores, mediciones y geometrías temporales. Los paneles no aparecen.

#### Momento de la captura

Lot Of Points captura el primer fotograma, dibujado después de la llamada, en el que los puntos necesarios y la foto
esférica solicitada han terminado de cargarse o ya no se pueden cargar. Si antes transcurren `maximum_wait_seconds`
segundos (de 0 a 60, ambos incluidos), captura el fotograma siguiente. Un `set_camera_pose` anterior a la llamada se
aplica al fotograma capturado. Mientras se abre un documento, la captura espera a que Lot Of Points coloque la cámara de
ese documento.

#### Resultado

`view_capture_has_all_required_data` solo es válido en `LOP_EVENT_REQUEST_COMPLETED` con `result` igual a `LOP_OK`:

- Es distinto de 0 si los puntos necesarios y la foto esférica solicitada habían terminado de cargarse.
- Es 0 si alguno de esos datos seguía cargándose al vencer la espera, si no se pudo leer parte de los puntos de una nube
  visible o si no se pudo descargar la foto esférica. El archivo se escribe igualmente.

Después de editar puntos, Lot Of Points dibuja las clases anteriores hasta que recarga los puntos.
`view_capture_has_all_required_data` no indica si Lot Of Points ha recargado los puntos editados antes de dibujar el fotograma capturado.

#### Archivo y capturas pendientes

`png_file_path` es una ruta absoluta en UTF-8, con unidad de disco o recurso compartido de red, y con la extensión
`.png` en mayúsculas o minúsculas. La carpeta tiene que existir. Lot Of Points sustituye un archivo existente después de
escribir la imagen completa y lo deja sin cambios si la petición termina con `LOP_FAILED`.

Cada comando puede tener como máximo 4 capturas pendientes, contadas desde la llamada hasta que Lot Of Points entrega la
respuesta. Cada petición de captura se completa por separado. Para guardar una secuencia de imágenes, solicita cada
captura cuando se haya completado la petición de captura anterior.

#### Fallos y cancelación

La petición termina con `LOP_FAILED`, y el motivo aparece en **Salida**, en estos casos:

- El comando ya tiene 4 capturas pendientes. El motivo de este límite se escribe una sola vez hasta que el comando tiene
  menos de 4 capturas pendientes.
- No hay un documento abierto, u otro documento sustituye al abierto mientras el comando sigue en marcha.
- La vista se muestra en un casco de realidad virtual o en gafas lado a lado.
- Ningún fotograma completa la captura durante los 5 segundos posteriores al vencimiento del plazo de
  `maximum_wait_seconds`, contado desde la llamada a `request_view_capture`.
- El archivo no se puede escribir.

Si el comando termina antes de que se complete la petición de captura, la petición se completa con `LOP_CANCELLED` y
Lot Of Points descarta la captura, salvo que ya haya escrito el archivo. Lot Of Points finaliza los comandos en marcha antes de cerrar el documento o de quitar una
nube del documento, por lo que esas dos acciones cancelan la petición.

La función devuelve 0, sin iniciar la petición y sin escribir ningún mensaje, si un argumento no es válido.

`request_view_capture` existe desde el SDK 0.11, incluido en Lot Of Points 1.0.35: al
[publicar la extensión](../publicar-en-la-tienda.md#publicar-una-versión), declara 1.0.35 como versión mínima de Lot Of Points.
### Otras funciones del comando

| Grupo | Funciones |
|---|---|
| Mensajes y final | `log`, `log_error`, `status`, `finish` |
| Selección y geometrías temporales | `select_points`, `release_points`, `get_points_classification_flags`, `show_temporary_line`, `show_temporary_geometries` |
| Tareas, parámetros y comandos | `start_background_task`, `parameter_file_path`, `parameter_text`, `run_command` |
| Paneles y cuadros de diálogo | `show_panel`, `set_ui_value`, `get_ui_value`, `set_ui_rows`, `mark_panel_for_attention`, `keep_dialog_open` |
| Cámara y vista | `bring_camera`, `get_camera_pose`, `set_camera_pose`, `set_view_frame_notices`, `show_banner`, `hide_banner`, `set_kept_below_new_commands`, `set_requesting_pointer_input`, `enter_spherical_photo_near` |
| Documento y carpetas | `class_name`, `get_document_domain`, `get_navigation_reference_point`, `get_camera_approach_distance_meters`, `get_extension_data_directory_path`, `get_cloud_extension_data_directory_path` |

`select_points(context, points, indices, index_count)` sustituye la selección por los puntos indicados de un resultado
de `request_points_in_sphere` que aún no se haya liberado. Con `index_count = 0`, limpia la selección. La selección
permanece al terminar el comando para aplicar **Borrar**, **Clasificar** o **Aislar**.

### Límites

| Constante | Valor |
|---|---|
| `LOP_MAX_TEMPORARY_GEOMETRIES` | 1.024 geometrías por llamada. |
| `LOP_MAX_TEMPORARY_GEOMETRY_VERTICES` | 1.048.576 vértices por llamada. |
| `LOP_MAX_BANNER_BUTTONS` | 8 botones por banner. |
| `LOP_MAX_BANNER_MESSAGE_BYTES`, `LOP_MAX_BANNER_BUTTON_TEXT_BYTES` | 1.024 y 128 bytes de UTF-8. |
| `LOP_MAX_FILE_TYPE_NAME_BYTES` | 128 bytes de UTF-8. |
| `LOP_MAX_CLASS_NAME_BYTES` | 255 bytes de UTF-8. |
| `LOP_MAX_ORTHOPHOTO_PIXELS` | 268.435.456 píxeles. |

## lop_task_host

```c
int work(void* user_data, lop_task_host const* task);
```

`start_background_task` ejecuta una función con esta firma en un hilo de Lot Of Points. La función devuelve `LOP_OK`,
`LOP_CANCELLED` o `LOP_FAILED`; antes de devolver `LOP_FAILED`, escribe el motivo con `log_error`. Si `cancelled`
devuelve un valor distinto de 0, la función debe devolver `LOP_CANCELLED`.

Las funciones de `lop_task_host` pueden esperar y admiten llamadas desde el hilo de la tarea y desde los hilos que cree
la tarea, hasta que la función de la tarea retorna.

| Grupo | Funciones |
|---|---|
| Estado | `log`, `log_error`, `report_state`, `report_progress`, `cancelled` |
| Nubes y puntos | `clouds`, `points_in_sphere`, `release_points`, `get_points_classification_flags`, `read_cloud_points` |
| Edición | `process_tiles`, `add_points`, `commit_point_changes`, `start_editing_event`, `end_editing_event`, `class_name`, `set_class_name` |
| Exportación | `export_cloud`, `can_export_cloud`, `export_thinned_cloud` |
| Capas | `load_geopackage`, `close_geopackage`, `load_orthophoto`, `close_orthophoto` |
| Paneles y carpetas | `set_ui_value`, `get_ui_value`, `set_ui_rows`, `mark_panel_for_attention`, `get_extension_data_directory_path`, `get_cloud_extension_data_directory_path`, `find_cloud_extension_data_directory_path` |

`export_cloud` y `export_thinned_cloud` exigen la licencia `lop.exportacion`, o la del módulo de la extensión junto con
el permiso `exportacion_de_nubes` del manifiesto de la tienda. Con la licencia del módulo, `export_cloud` exige además que
la tarea haya confirmado cambios o puntos añadidos en la nube. Exportar una nube remota con `export_cloud` requiere que
su propietario lo permita.

Al cerrar Lot Of Points con tareas en marcha, el programa pide confirmación. Si el usuario confirma el cierre,
el programa solicita la cancelación de las tareas y espera hasta 3 segundos a que terminen las tareas de las
extensiones.

## lop_extension_host

```c
void on_cloud_event(void* user_data, uint32_t type, lop_cloud const* cloud,
                    lop_extension_host const* host);
```

Lot Of Points llama a esta función en el hilo de la interfaz. `type` es `LOP_CLOUD_ADDED` después de abrir una nube, y
para cada nube abierta al cargar o habilitar la extensión; es `LOP_CLOUD_CLOSING` antes de cerrar la nube y antes de
deshabilitar o recargar la extensión. Lot Of Points no envía el aviso de cierre cuando el programa termina.
La función debe ignorar los tipos que no conozca.

El anfitrión es válido hasta que la función retorna y ofrece `log`, `log_error`, `start_background_task`,
`load_geopackage`, `close_geopackage`, `get_cloud_extension_data_directory_path`,
`find_cloud_extension_data_directory_path`, `get_extension_data_directory_path`, `set_ui_value`, `set_ui_rows` y
`mark_panel_for_attention`. `load_geopackage` inicia la lectura y retorna sin esperarla.

## Paneles y cuadros de diálogo

| Estructura | Campos |
|---|---|
| `lop_panel` | `id` (`prefijo.nombre`), `title`, `xaml`, `initial_dock_side` (`LOP_PANEL_DOCK_LEFT`, `LOP_PANEL_DOCK_RIGHT` o `LOP_PANEL_DOCK_BOTTOM`) y `module`. |
| `lop_dialog` | `id`, `title`, `xaml`, `primary_button_text`, `close_button_text` y `module`. |
| `lop_command_panel` | `owner_command_id` y `panel_id`: el panel pertenece al comando. |
| `lop_virtual_reality_dialog_layout` | `dialog_id` y `xaml`: XAML que sustituye al del cuadro en el visor de realidad virtual. |

El XAML tiene un único elemento raíz, sin `x:Class`, `x:Bind` ni atributos de evento, y se enlaza con `Values[key]`,
`Lists[key]`, `Commands[id]` y `Actions[name]`. El panel de un comando se abre después de `LOP_EVENT_START`; al cerrar
el usuario el panel, el comando termina. La cabecera enumera los elementos y atributos que dibuja el visor de realidad
virtual.

## Puntos y nubes

### lop_point y lop_points

`lop_point` contiene `x`, `y`, `z`, `original_point_index`, `cloud_id`, `intensity`,
`classification`, `return_number`, `number_of_returns`, `red`, `green`, `blue` y `classification_flags`.

Las coordenadas son absolutas y usan el sistema de la nube. `original_point_index` es la posición del punto
en el archivo original, empezando en 0; en un punto añadido es `original_point_count` más su posición de adición.
Si el nivel de detalle no conserva esa posición, el valor es `LOP_UNKNOWN_ORIGINAL_POINT_INDEX` (`UINT64_MAX`).
`cloud_id` nunca vale 0 y sigue identificando la nube mientras permanezca abierta, aunque se abran o cierren otras.
Cerrar y abrir esa nube asigna un identificador nuevo.

La clasificación incluye las ediciones. La intensidad se reconstruye en la escala original a partir del valor
normalizado que se guarda y del máximo de la nube. Los retornos usan 1–15, o 0 si el archivo no aporta ese dato.
Los componentes de color rojo, verde y azul usan 0–255.

`lop_points` almacena esas propiedades, salvo `classification_flags`, en columnas de `point_count` elementos; la columna
de indicadores se obtiene con `get_points_classification_flags`. `complete` vale 0 si la carga no ha terminado
completa, por ejemplo si algún nodo no se ha podido leer o no ha llegado en el plazo de 2 minutos. La memoria es válida
hasta `release_points` o hasta que termina el anfitrión que entregó los puntos.

### lop_cloud y clouds

```c
int clouds(void* context, lop_cloud const** clouds, uint32_t* cloud_count);
```

`clouds` (en la tarea) y `request_clouds` (en el comando) entregan las nubes abiertas en el orden del panel **Capas**.
El array de `clouds` permanece válido hasta la siguiente llamada a `clouds` o hasta que retorna la función de la tarea.

| Campo | Contenido |
|---|---|
| `cloud_id`, `name` | Identificador de la nube y nombre del panel **Capas**. |
| `original_path` | Ruta original o dirección de la nube remota sin la consulta de acceso. |
| `visible`, `remote` | Indicadores de visibilidad y de lectura remota desde Azure. |
| `editable` | La nube tiene registro de ediciones. |
| `has_original_point_indices` | El nivel de detalle conserva los índices de los puntos en el original. |
| `extra_fields` | Atributos adicionales disponibles: `LOP_FIELD_GPS_TIME`, `LOP_FIELD_POINT_SOURCE_ID` y `LOP_FIELD_CLASSIFICATION_FLAGS`. |
| `box_min[3]`, `box_max[3]` | Límites de la nube en coordenadas del mundo. |
| `crs_wkt` | Sistema de referencia utilizado para la nube durante la sesión, expresado en WKT (*Well-Known Text*). |
| `horizontal_unit_name`, `vertical_unit_name` | Nombres de las unidades del primer eje de las componentes horizontal y vertical. |
| `horizontal_metres_per_unit`, `vertical_metres_per_unit` | Metros por unidad de cada componente. |
| `vertical_axis_points_down` | 1 si el eje vertical apunta hacia abajo y Z representa una profundidad. |
| `original_to_world_transform[16]` | Matriz de semejanza de 4×4, por filas, de las coordenadas del archivo a las del mundo. |
| `original_point_count`, `added_point_count` | Número de puntos del archivo original y de puntos añadidos con ediciones confirmadas. |

`crs_wkt` contiene el sistema conocido y no local de la nube o, si no lo tiene, el del documento.
Si no están disponibles ni el sistema conocido y no local de la nube ni el sistema del documento, `crs_wkt` contiene el sistema local de la nube o el sistema local desconocido.
Si falla la obtención del sistema de referencia, `crs_wkt` queda vacío.
Una componente ausente o local deja su nombre de unidad vacío y su factor de metros por unidad a 0.
El factor de una unidad angular también es 0.

`gps_time` representa el tiempo del sistema de posicionamiento global (GPS);
`point_source_id` identifica la pasada. Para modificar puntos, la nube necesita tanto
`editable` como `has_original_point_indices`.

## Procesar teselas

```c
int process_tiles(void* context, uint32_t const* cloud_ids, uint32_t cloud_count,
    lop_tile_options const* options, lop_tiles_summary* summary);
```

Es una función de `lop_task_host`. La tarea entrega los identificadores de las nubes que quiere procesar, incluidas las
ocultas. Hasta que la llamada termina, el usuario no puede cerrar esas nubes; puede abrir otras y cerrar las demás.
Sin `LOP_TILES_READ_ONLY`, la llamada falla si otra tarea ha reservado una de las nubes para editarla.

### lop_tile_options

| Campo | Contrato |
|---|---|
| `tile_core_side_length_cloud_units` | Lado del núcleo: mayor que 0 y hasta 10.000.000 de unidades de la nube. |
| `tile_overlap_width_cloud_units` | Ancho del solape: de 0 a 10.000.000 de unidades de la nube, ambos incluidos. |
| `required_extra_fields` | Combinación de `LOP_FIELD_GPS_TIME`, `LOP_FIELD_POINT_SOURCE_ID` y `LOP_FIELD_CLASSIFICATION_FLAGS`. |
| `point_order` | `LOP_ORDER_ORIGINAL_POINT_INDEX`, o `LOP_ORDER_SOURCE_AND_GPS_TIME`, que requiere `LOP_FIELD_GPS_TIME` y `LOP_FIELD_POINT_SOURCE_ID`. |
| `flags` | Combinación de `LOP_TILES_CONCURRENT` y `LOP_TILES_READ_ONLY`. |
| `estimated_peak_bytes_per_point` | Estimación de memoria máxima que reserva el cálculo, en bytes por punto; 0 aplica `LOP_DEFAULT_PEAK_BYTES_PER_POINT`, 1024. |
| `process_tile`, `user_data` | Función de procesamiento y su primer argumento. |

`process_tiles` falla si una nube pedida no está abierta o carece de un atributo requerido.
Para modificar puntos, cada nube necesita registro de ediciones e índices en el original.
Con `LOP_TILES_READ_ONLY`, el programa no exige esos dos datos y entrega `result = NULL`.

El programa divide las nubes en cuadrados en planta cuya rejilla comienza en múltiplos del lado del núcleo.
Las teselas abarcan toda la altura. El programa omite las teselas sin puntos en el núcleo y entrega los puntos
sin borrados, con las clases editadas.

### lop_tile, lop_tile_result y lop_tile_host

```c
int process_tile(void* user_data, lop_tile const* tile,
    lop_tile_result* result, lop_tile_host const* host);
```

`lop_tile` contiene `point_count` y las columnas de puntos, además de `in_core`, `core_min[3]`,
`core_max[3]`, `tile_index`, `tile_count` y `cloud_id`.
`gps_time`, `point_source_id` y `classification_flags` son nulos si las opciones no solicitan esas columnas.
`tile_index` empieza en 0 y recorre las teselas de todas las nubes de la llamada, nube tras nube y por filas
de Y creciente.

`lop_tile_result.classification` comienza con las clases de la tesela; `deleted` comienza con ceros.
El programa guarda únicamente los resultados de puntos con `in_core = 1`.
`result->add_points(result->add_points_context, points)` añade puntos nuevos (`lop_added_points`); el programa conserva
los que caen en el núcleo de la tesela, con `core_min` incluido y `core_max` excluido, en coordenadas X e Y.
La función devuelve `LOP_OK`, `LOP_CANCELLED` o `LOP_FAILED`.

| Miembro de `lop_tile_host` | Función |
|---|---|
| `report_tile_progress(context, fraction)` | Comunica la fracción completada de esa tesela, de 0 a 1, ambos incluidos. |
| `cancelled(context)` | Indica que la función debe detenerse y devolver `LOP_CANCELLED`. |
| `log(context, message)` | Escribe una línea en **Salida**. |
| `max_worker_thread_count` | Número máximo de hilos simultáneos que debe usar el cálculo de esa tesela; como mínimo, 1. |
| `log_error(context, message)` | Como `log`, para el mensaje de un error. |

Las funciones del anfitrión de la tesela admiten llamadas desde cualquier hilo durante `process_tile`.
Con `LOP_TILES_CONCURRENT`, el programa puede ejecutar `process_tile` simultáneamente para varias teselas, con datos y resultados
propios. El cálculo debe proteger el estado compartido y respetar `max_worker_thread_count`.

### Confirmación y errores

El visor muestra las clases y los borrados mientras se procesan las teselas. Una llamada que confirma cambios
registra un evento de edición que el usuario puede deshacer con una acción, salvo que la tarea tenga abierto un evento
con `start_editing_event`. El historial muestra el nombre del comando, o el de la tarea si la inició un aviso de nube.

Con `LOP_OK`, `summary`, si no es nulo, recibe `reclassified_point_count`, `deleted_point_count`,
`changed_cloud_count`, `added_point_count` y `discarded_added_point_count`. Esos recuentos solo son válidos con `LOP_OK`.
Una ejecución sin cambios en puntos no añade un evento.

La cancelación devuelve `LOP_CANCELLED` y descarta los resultados de esa llamada.
Un error de opciones, datos o cálculo devuelve `LOP_FAILED` sin registrar cambios.
Un error al guardar puede dejar el evento confirmado en algunas nubes; **Salida** indica el motivo.

## Leer, modificar y añadir puntos

| Función de `lop_task_host` | Contrato |
|---|---|
| `read_cloud_points(context, cloud_ids, cloud_count, options, summary)` | Entrega a `process_point_block` los puntos actuales en bloques (`lop_point_block`) de hasta `max_block_point_count` puntos; 0 aplica 65.536. `process_point_block` devuelve `LOP_OK` para continuar la lectura, `LOP_CANCELLED` para detenerla o `LOP_FAILED` para indicar un fallo. |
| `commit_point_changes(context, cloud_id, changes, summary)` | Cambia la clase o borra los puntos identificados por `original_point_index` (`lop_point_changes`). |
| `add_points(context, cloud_id, points)` | Añade puntos (`lop_added_points`) a una nube fuera de `process_tiles`. |
| `start_editing_event(context, cloud_ids, cloud_count)`, `end_editing_event(context)` | Reúnen los cambios de varias llamadas en un único evento que el usuario deshace de una vez. |

## log y log_error

Usa `log_error` cuando la operación que ha pedido el usuario no se ha completado. Usa `log` para resultados,
avances, cancelaciones y operaciones completadas con limitaciones.

`lop_command_host`, `lop_task_host` (tareas en segundo plano), `lop_tile_host` (teselas) y
`lop_extension_host` (avisos de nube) declaran `log_error`, con esta firma:

```c
void (*log_error)(void* context, char const* message);
```

`log` escribe una línea en **Salida**; si el contenido del panel está oculto, su pestaña parpadea hasta que el usuario
muestra el panel. Con `log_error`, la pestaña parpadea en rojo. Lot Of Points escribe como error los motivos por los que
rechaza una llamada de la extensión, como los de `process_tiles` y `load_geopackage`.
`log_error` existe desde el SDK 0.11, incluido en Lot Of Points 1.0.35: al
[publicar la extensión](../publicar-en-la-tienda.md#publicar-una-versión), declara 1.0.35 como versión mínima de Lot Of Points.
