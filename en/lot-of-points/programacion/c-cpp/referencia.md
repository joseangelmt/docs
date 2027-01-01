# lop_sdk.h reference
<!-- id: lot-of-points-sdk-referencia -->
<!-- origen: 52fa8157c1c81eb86e36de06d5d9ac0bc3ede99c -->

`Sdk/include/lop_sdk.h` defines the application binary interface (ABI) between Lot Of Points and extension dynamic-link libraries (DLLs), in version 0.11 of the software development kit (SDK). All strings use UTF-8 Unicode encoding. No C++ exception may cross the interface.

This page summarizes the structures and functions. The header contains the conditions and limits of each field.

## Version and registration

```c
LOP_SDK_EXPORT int lop_register_extension(uint32_t api_version, char const* language,
    lop_extension* extension);
```

`LOP_SDK_API_VERSION` is `LOP_SDK_MAKE_API_VERSION(0, 11)`: the major version occupies the high 16 bits and the minor version the low 16 bits. Lot Of Points 1.0.35 calls the function with version 0.11 and, if it does not return `LOP_OK`, with 0.10. The function returns `LOP_FAILED` if `api_version` is not the `LOP_SDK_API_VERSION` of the header it was compiled with.

`language` is the lowercase ISO 639-1 code of the interface language, such as `es` or `en`. The declared texts must use that language, or English if the DLL does not have it.

Lot Of Points fills `extension` with zeros before the call and registers the DLL once per load. The declared arrays and strings must remain valid until the DLL is unloaded.

| Return value | Meaning |
|---|---|
| `LOP_OK` (0) | The operation has finished. |
| `LOP_CANCELLED` (1) | The user or the program has cancelled the operation. |
| `LOP_FAILED` (2) | The operation has failed. |

### lop_extension

| Fields | Contents |
|---|---|
| `commands`, `command_count` | Commands, in the order of their buttons. |
| `panels`, `panel_count` | Dockable panes. |
| `dialogs`, `dialog_count` | Dialog boxes. |
| `on_cloud_event`, `user_data` | Cloud notice function and its first argument; a null pointer if the extension receives no notices. |
| `command_panels`, `command_panel_count` | Panes that belong to a command. |
| `virtual_reality_dialog_layouts`, `virtual_reality_dialog_layout_count` | Alternative XAML of dialog boxes for the virtual reality headset. |
| `command_start_options`, `command_start_option_count` | How each command is launched. |

## lop_command

| Field | Contract |
|---|---|
| `id` | Stable identifier, unique across DLLs: ASCII (American Standard Code for Information Interchange) letters, digits, `.`, `_` and `-`. |
| `name`, `description` | Button name and help text. |
| `existing_tab_id` | Identifier of an existing tab: `lop.tab.view`, `lop.tab.draw`, `lop.tab.edit` or `lop.tab.classification`. |
| `new_tab_title` | Title of a new tab. At most one of `existing_tab_id` and `new_tab_title` contains text. |
| `ribbon_section` | Title of the ribbon section. If empty, the program uses the DLL file name. |
| `icon_png`, `icon_png_size` | Bytes of an icon in PNG (*Portable Network Graphics*) format and their size, up to 1,048,576 bytes; a null pointer and size 0 for the default icon. |
| `parameters`, `parameter_count` | Parameter array and number of elements. |
| `create`, `on_event`, `destroy` | Required functions that create, serve and destroy each instance of the command. |
| `user_data` | DLL pointer; `create` receives it within `command`. |
| `requirements` | Combination of the requirements that enable the button. |
| `module` | Licensed module required by the command, `prefijo.nombre` with letters from `a` to `z`, digits, `.` and `-`; a null pointer or empty string if the command requires no license. If `module` contains text, Lot Of Points only shows and executes the command if a license activated on the computer includes that module. See [Publish in the extension store](../publicar-en-la-tienda.md). |

A command without a tab has no button in the ribbon: a control of a pane bound to `Commands[id]` launches it. Commands that declare the same `new_tab_title` share a tab. New tabs appear after the built-in tabs of Lot Of Points. Each DLL keeps its sections, even if another DLL uses the same section title. If a command specifies a nonexistent or contextual tab in `existing_tab_id`, Lot Of Points shows a warning and does not show that command's button.

The icon must be 32 × 32 pixels, with black artwork on a transparent background. The program uses the PNG alpha channel to draw the icon in the theme color; an alpha of 25 % reproduces the secondary tone of the Lot Of Points icons.

With the command active, `F1` opens `https://www.digi21.net/Ayuda/p/<id>`, where `<id>` is `lop_command::id`.

### Command functions

```c
void* create(lop_command const* command, double const* parameters,
             lop_command_host const* host);
int on_event(void* instance, lop_event const* event);
void destroy(void* instance);
```

Lot Of Points calls the three functions on the interface thread.

`create` receives in `parameters` one `double` per declared parameter, in declaration order; the array is valid until `create` returns. `host` is valid until `destroy` returns. The function returns the instance pointer, or `NULL` after writing the reason with `host->log_error`.

`on_event` returns 1 if it consumes the event and 0 otherwise, also for event types it does not know.

`destroy` releases the instance after `LOP_EVENT_FINISH` and after the command's background tasks return.

### Button requirements

| Flag | Condition |
|---|---|
| `LOP_REQUIRES_OPEN_CLOUD` | At least one open cloud. |
| `LOP_REQUIRES_VISIBLE_CLOUD` | At least one visible open cloud; `request_point` needs this condition. |
| `LOP_REQUIRES_EDITABLE_CLOUD` | At least one open cloud with an edit log and the indices of its points in the original. |

The program demands all the conditions of the combination. With `requirements = 0`, the button does not depend on these requirements. These requirements do not select the clouds that `process_tiles` receives.

### lop_command_start_options

| Field | Contract |
|---|---|
| `command_id` | `id` of a command of the same extension. |
| `cancels_previous` | 0: launching the command pushes it onto the stack without finishing the running commands. Other than 0: it first finishes the running commands, except those that have a pane or keep themselves below new ones (`set_kept_below_new_commands`). |

A command without an entry is launched as with `cancels_previous = 0`. The command that stays below receives no mouse, keyboard or **Esc** events, and receives `LOP_EVENT_FOCUS_RESTORED` when it returns to the top of the stack. In a DLL registered with SDK 0.10, launching any of its commands first finishes the running commands.

## lop_parameter

| Field | Contract |
|---|---|
| `id` | Stable ASCII identifier. |
| `name`, `description` | Texts shown by the settings page. |
| `type` | Parameter type. |
| `default_value`, `minimum`, `maximum` | Initial value and limits, both inclusive. |
| `unit` | Displayed unit; an empty string omits it. |
| `settings_group` | Group of controls within the page, or a null pointer. |
| `file_extensions`, `file_extension_count` | Extensions shown by the file picker, with their period; with `file_extension_count` = 0, the file picker shows all files. |
| `default_text` | Initial text of a `LOP_PARAMETER_TEXT` parameter. |

| Type | Value |
|---|---|
| `LOP_PARAMETER_REAL` | Number. |
| `LOP_PARAMETER_INTEGER` | Number without decimals. |
| `LOP_PARAMETER_BOOLEAN` | 0 or 1. |
| `LOP_PARAMETER_FILE_PATH` | Path of a file; `create` receives 0 and the path is read with `parameter_file_path`. |
| `LOP_PARAMETER_TEXT` | One line of text of up to 1,024 bytes (`LOP_MAX_PARAMETER_TEXT_BYTES`) without control characters; `create` receives 0 and the text is read with `parameter_text`. |

The program shows the controls in **Settings**, on the page of the extension's section. Sections of a DLL with the same title share a page even if they are on different tabs. `settings_group` groups controls within that page; it does not determine the ribbon section. The command receives the values saved at the moment it is launched.

## lop_event

`on_event` receives a `lop_event`. `size_bytes` gives the size of the structure Lot Of Points was compiled with: do not read fields beyond it. Lot Of Points can add event types without changing the SDK version.

| Type | When it arrives | Fields |
|---|---|---|
| `LOP_EVENT_START` | Once, when the command is pushed. | — |
| `LOP_EVENT_SET_FOCUS` | After `START`, if the command has not finished. | — |
| `LOP_EVENT_LOST_FOCUS` | When the command is removed from the stack. | — |
| `LOP_EVENT_FOCUS_RESTORED` | When the command returns to the top of the stack. | — |
| `LOP_EVENT_MOUSE_BUTTON_DOWN`, `LOP_EVENT_MOUSE_BUTTON_UP` | Press and release of a button of the mouse or of the right virtual reality controller. | `mouse_button`, `double_click`, `pointer_*` fields. |
| `LOP_EVENT_MOUSE_MOVE` | Pointer movement. | `is_any_mouse_button_pressed`, `pointer_*` fields. |
| `LOP_EVENT_MOUSE_WHEEL` | Wheel turn: 120 units per notch. | `wheel_delta`, `control`, `shift`, `pointer_*` fields. |
| `LOP_EVENT_KEY_DOWN` | Key press. If **Esc** is not consumed, the command finishes. | `key` |
| `LOP_EVENT_REQUEST_PREVIEW` | While a point request with preview waits. | `request_id`, `request_type`, `has_coordinates`, `coordinates` |
| `LOP_EVENT_REQUEST_COMPLETED` | Response of a request. | `request_id`, `request_type`, `result` and the field of the request. |
| `LOP_EVENT_PANEL_ACTION` | When a control of a pane or dialog box bound to `Actions[name]` is activated. | `panel_id`, `panel_action_name` |
| `LOP_EVENT_PANEL_VALUE_CHANGED` | The user changes a value of a pane or dialog box. | `panel_id`, `panel_value_key`, `panel_value` |
| `LOP_EVENT_VIEW_FRAME` | Before drawing a frame, according to `set_view_frame_notices`. | `camera_pose`, `frame_time_seconds`, `camera_changed`, `camera_pose_set_by_this_command` |
| `LOP_EVENT_BANNER_ACTION` | When a button in the command's banner is pressed. | `banner_action_name` |
| `LOP_EVENT_DIALOG_PRIMARY_BUTTON_PRESSED` | When the primary button of a dialog box opened with `show_dialog_with_acceptance_check` is pressed. | `request_id` |
| `LOP_EVENT_FINISH` | Once, after `LOST_FOCUS` and after completing pending requests with `LOP_CANCELLED`. | — |

The event pointers are valid until `on_event` returns. The buttons are `LOP_MOUSE_BUTTON_LEFT`, `LOP_MOUSE_BUTTON_MIDDLE` and `LOP_MOUSE_BUTTON_RIGHT`. The keys are `LOP_KEY_ESCAPE`, `LOP_KEY_ENTER`, `LOP_KEY_BACKSPACE`, `LOP_KEY_DELETE`, `LOP_KEY_SPACE`, `LOP_KEY_TAB`, `LOP_KEY_LEFT`, `LOP_KEY_RIGHT`, `LOP_KEY_UP`, `LOP_KEY_DOWN` and the uppercase letters from `A` to `Z`.

## lop_command_host

All its functions require the interface thread and return without waiting. A call from another thread does nothing and returns the failure value. Lot Of Points delivers the events that a call produces after `on_event` returns. Before `LOP_EVENT_START`, `finish`, `start_background_task` and the request functions fail.

### Requests

Each request function returns a nonzero `request_id`, or 0 if the arguments are not valid or the command has finished. The response arrives in `LOP_EVENT_REQUEST_COMPLETED`, with `result` equal to `LOP_OK`, `LOP_CANCELLED` or `LOP_FAILED`. The reason for a failure appears in **Output**.

| Function | Response with `LOP_OK` |
|---|---|
| `request_point(context, prompt, preview)` | `coordinates`: the click on a point or the point confirmed with the snap. |
| `request_cloud_point(context, prompt, preview)` | `point`: the undeleted point of a visible cloud at a distance of at most 0.05 cloud units from the clicked point. |
| `request_geometry(context, prompt)` | `geometry`: the visible vector geometry that the user clicks. |
| `request_points_in_sphere(context, center, radius, cloud_ids, cloud_count)` | `points`; release them with `release_points`. |
| `request_clouds(context)` | `clouds`, `cloud_count` |
| `request_file(context, extensions, extension_count)` | `file_path` |
| `request_save_file_path(context, suggested_file_name, file_type_name, extension)` | `file_path`; the command writes the file. |
| `request_crs(context, prompt, initial_crs_wkt)` | `crs_wkt` |
| `show_dialog(context, dialog_id)`, `show_dialog_with_acceptance_check(context, dialog_id)` | `accepted` |
| `request_original_to_world_transform_change(context, cloud_id, original_to_world_transform, crs_wkt)` | `accepted`; if any transformation changes, the command finishes. |
| `request_camera_animation(context, pose)` | The camera has reached the requested pose. |
| `request_view_capture(context, png_file_path, maximum_wait_seconds)` | `view_capture_has_all_required_data`; the PNG (*Portable Network Graphics*) file is written. |

A command has at most one pending request among `request_point`, `request_cloud_point` and `request_geometry`: a second one completes with `LOP_FAILED`. `cancel_point_or_geometry_request` cancels the pending one without finishing the command.

### Capture the view

```c
uint64_t request_view_capture(void* context, char const* png_file_path, double maximum_wait_seconds);
```

The request, of type `LOP_REQUEST_VIEW_CAPTURE`, writes to `png_file_path` an opaque PNG image of the 3D view. The image has the size of the view in physical pixels and contains everything that Lot Of Points draws in it: clouds, background, spherical photo, orthophotos, models, vectors, measurements and temporary geometries. The panes do not appear.

#### When the view is captured

Lot Of Points captures the first frame, drawn after the call, in which the required points and the requested spherical photo have finished loading or can no longer be loaded. If `maximum_wait_seconds` seconds (from 0 to 60, both included) elapse first, it captures the next frame. A `set_camera_pose` made before the call applies to the captured frame. While a document is being opened, the capture waits until Lot Of Points has placed the camera for that document.

#### Result

`view_capture_has_all_required_data` is valid only in `LOP_EVENT_REQUEST_COMPLETED` with `result` equal to `LOP_OK`:

- It is nonzero if the required points and the requested spherical photo had finished loading.
- It is 0 if some of that data was still loading when the wait expired, if some points of a visible cloud could not be read or if the spherical photo could not be downloaded. The file is written anyway.

After editing points, Lot Of Points draws the previous classes until it reloads the points. `view_capture_has_all_required_data` does not indicate whether Lot Of Points has reloaded the edited points before drawing the captured frame.

#### File and pending captures

`png_file_path` is an absolute UTF-8 path, with a drive or a network share, and with the `.png` extension in upper or lower case. The folder must exist. Lot Of Points replaces an existing file after writing the whole image and leaves it unchanged if the request completes with `LOP_FAILED`.

Each command can have at most 4 captures pending, counted from the call until Lot Of Points delivers the response. Each capture request completes separately. To save a sequence of images, submit each capture request after the previous capture request has completed.

#### Failures and cancellation

The request completes with `LOP_FAILED`, and the reason appears in **Output**, in these cases:

- The command already has 4 pending captures. The reason for this limit is written only once until the command has fewer than 4 pending captures.
- No document is open, or another document replaces the open one while the command keeps running.
- The view is shown in a virtual reality headset or in side-by-side glasses.
- No frame completes the capture within 5 seconds after the `maximum_wait_seconds` timeout expires, measured from the call to `request_view_capture`.
- The file cannot be written.

If the command finishes before the capture request completes, the request completes with `LOP_CANCELLED` and Lot Of Points discards the capture, unless it has already written the file. Lot Of Points finishes the running commands before it closes the document or removes a cloud from it, so those two actions cancel the request.

The function returns 0, without starting the request and without writing a message, if an argument is not valid.

`request_view_capture` is available from SDK 0.11, included in Lot Of Points 1.0.35: when you [publish the extension](../publicar-en-la-tienda.md#publish-a-version), declare 1.0.35 as the minimum Lot Of Points version.
### Other command functions

| Group | Functions |
|---|---|
| Messages and end | `log`, `log_error`, `status`, `finish` |
| Selection and temporary geometries | `select_points`, `release_points`, `get_points_classification_flags`, `show_temporary_line`, `show_temporary_geometries` |
| Tasks, parameters and commands | `start_background_task`, `parameter_file_path`, `parameter_text`, `run_command` |
| Panes and dialog boxes | `show_panel`, `set_ui_value`, `get_ui_value`, `set_ui_rows`, `mark_panel_for_attention`, `keep_dialog_open` |
| Camera and view | `bring_camera`, `get_camera_pose`, `set_camera_pose`, `set_view_frame_notices`, `show_banner`, `hide_banner`, `set_kept_below_new_commands`, `set_requesting_pointer_input`, `enter_spherical_photo_near` |
| Document and folders | `class_name`, `get_document_domain`, `get_navigation_reference_point`, `get_camera_approach_distance_meters`, `get_extension_data_directory_path`, `get_cloud_extension_data_directory_path` |

`select_points(context, points, indices, index_count)` replaces the selection with the specified points of a `request_points_in_sphere` result that has not yet been released. With `index_count = 0`, it clears the selection. The selection remains when the command finishes, to apply **Delete**, **Classify** or **Isolate**.

### Limits

| Constant | Value |
|---|---|
| `LOP_MAX_TEMPORARY_GEOMETRIES` | 1,024 geometries per call. |
| `LOP_MAX_TEMPORARY_GEOMETRY_VERTICES` | 1,048,576 vertices per call. |
| `LOP_MAX_BANNER_BUTTONS` | 8 buttons per banner. |
| `LOP_MAX_BANNER_MESSAGE_BYTES`, `LOP_MAX_BANNER_BUTTON_TEXT_BYTES` | 1,024 and 128 bytes of UTF-8. |
| `LOP_MAX_FILE_TYPE_NAME_BYTES` | 128 bytes of UTF-8. |
| `LOP_MAX_CLASS_NAME_BYTES` | 255 bytes of UTF-8. |
| `LOP_MAX_ORTHOPHOTO_PIXELS` | 268,435,456 pixels. |

## lop_task_host

```c
int work(void* user_data, lop_task_host const* task);
```

`start_background_task` runs a function with this signature on a Lot Of Points thread. The function returns `LOP_OK`, `LOP_CANCELLED` or `LOP_FAILED`; before returning `LOP_FAILED`, it writes the reason with `log_error`. If `cancelled` returns a nonzero value, the function must return `LOP_CANCELLED`.

The `lop_task_host` functions can wait and can be called from the task thread and from the threads that the task creates, until the task function returns.

| Group | Functions |
|---|---|
| State | `log`, `log_error`, `report_state`, `report_progress`, `cancelled` |
| Clouds and points | `clouds`, `points_in_sphere`, `release_points`, `get_points_classification_flags`, `read_cloud_points` |
| Editing | `process_tiles`, `add_points`, `commit_point_changes`, `start_editing_event`, `end_editing_event`, `class_name`, `set_class_name` |
| Export | `export_cloud`, `can_export_cloud`, `export_thinned_cloud` |
| Layers | `load_geopackage`, `close_geopackage`, `load_orthophoto`, `close_orthophoto` |
| Panes and folders | `set_ui_value`, `get_ui_value`, `set_ui_rows`, `mark_panel_for_attention`, `get_extension_data_directory_path`, `get_cloud_extension_data_directory_path`, `find_cloud_extension_data_directory_path` |

`export_cloud` and `export_thinned_cloud` require the `lop.exportacion` license, or that of the extension's module together with the `exportacion_de_nubes` permission of the store manifest. With the module license, `export_cloud` also requires that the task has committed changes or added points in the cloud. Exporting a remote cloud with `export_cloud` requires that its owner allows it.

When closing Lot Of Points with tasks running, the program asks for confirmation. If the user confirms the close, the program requests cancellation of the tasks and waits up to 3 seconds for the extension tasks to end.

## lop_extension_host and cloud notices

```c
void on_cloud_event(void* user_data, uint32_t type, lop_cloud const* cloud,
                    lop_extension_host const* host);
```

Lot Of Points calls this function on the interface thread. `type` is `LOP_CLOUD_ADDED` after opening a cloud, and for each open cloud when the extension is loaded or enabled; it is `LOP_CLOUD_CLOSING` before closing the cloud and before disabling or reloading the extension. Lot Of Points does not send the closing notice when the program exits. The function must ignore the types it does not know.

The host is valid until the function returns and offers `log`, `log_error`, `start_background_task`, `load_geopackage`, `close_geopackage`, `get_cloud_extension_data_directory_path`, `find_cloud_extension_data_directory_path`, `get_extension_data_directory_path`, `set_ui_value`, `set_ui_rows` and `mark_panel_for_attention`. `load_geopackage` starts the read and returns without waiting for it.

## Panes and dialog boxes

| Structure | Fields |
|---|---|
| `lop_panel` | `id` (`prefijo.nombre`), `title`, `xaml`, `initial_dock_side` (`LOP_PANEL_DOCK_LEFT`, `LOP_PANEL_DOCK_RIGHT` or `LOP_PANEL_DOCK_BOTTOM`) and `module`. |
| `lop_dialog` | `id`, `title`, `xaml`, `primary_button_text`, `close_button_text` and `module`. |
| `lop_command_panel` | `owner_command_id` and `panel_id`: the pane belongs to the command. |
| `lop_virtual_reality_dialog_layout` | `dialog_id` and `xaml`: XAML that replaces that of the dialog box in the virtual reality headset. |

The XAML has a single root element, without `x:Class`, `x:Bind` or event attributes, and binds to `Values[key]`, `Lists[key]`, `Commands[id]` and `Actions[name]`. The pane of a command opens after `LOP_EVENT_START`; when the user closes the pane, the command finishes. The header lists the elements and attributes that the virtual reality headset draws.

## Points and clouds

### lop_point and lop_points

`lop_point` contains `x`, `y`, `z`, `original_point_index`, `cloud_id`, `intensity`, `classification`, `return_number`, `number_of_returns`, `red`, `green`, `blue` and `classification_flags`.

Coordinates are absolute and use the cloud's system. `original_point_index` is the position of the point in the original file, starting at 0; for an added point it is `original_point_count` plus its position in addition order. If the level of detail does not retain that position, the value is `LOP_UNKNOWN_ORIGINAL_POINT_INDEX` (`UINT64_MAX`). `cloud_id` is never 0 and keeps identifying the cloud while it remains open, even if others are opened or closed. Closing and opening that cloud assigns a new identifier.

The classification includes the edits. Intensity is reconstructed on the original scale from the stored normalized value and the cloud maximum. Returns use 1–15, or 0 if the file does not provide that data. The red, green and blue color components use 0–255.

`lop_points` stores those properties, except `classification_flags`, in columns of `point_count` elements; the flags column is obtained with `get_points_classification_flags`. `complete` is 0 if loading has not finished completely, for example if a node could not be read or did not arrive within 2 minutes. The memory is valid until `release_points` or until the host that delivered the points ends.

### lop_cloud and clouds

```c
int clouds(void* context, lop_cloud const** clouds, uint32_t* cloud_count);
```

`clouds` (in the task) and `request_clouds` (in the command) deliver the open clouds in the order of the **Layers** pane. The `clouds` array remains valid until the next call to `clouds` or until the task function returns.

| Field | Contents |
|---|---|
| `cloud_id`, `name` | Cloud identifier and name in the **Layers** pane. |
| `original_path` | Original path, or address of the remote cloud without the access query. |
| `visible`, `remote` | Visibility and remote reading from Azure indicators. |
| `editable` | The cloud has an edit log. |
| `has_original_point_indices` | The level of detail retains the indices of the points in the original. |
| `extra_fields` | Available additional attributes: `LOP_FIELD_GPS_TIME`, `LOP_FIELD_POINT_SOURCE_ID` and `LOP_FIELD_CLASSIFICATION_FLAGS`. |
| `box_min[3]`, `box_max[3]` | Cloud bounds in world coordinates. |
| `crs_wkt` | Reference system used for the cloud during the session, in WKT (*Well-Known Text*). |
| `horizontal_unit_name`, `vertical_unit_name` | Unit names of the first axis of the horizontal and vertical components. |
| `horizontal_metres_per_unit`, `vertical_metres_per_unit` | Meters per unit of each component. |
| `vertical_axis_points_down` | 1 if the vertical axis points down and Z represents depth. |
| `original_to_world_transform[16]` | 4×4 similarity matrix, row-major, from file coordinates to world coordinates. |
| `original_point_count`, `added_point_count` | Number of points of the original file and of points added with committed edits. |

`crs_wkt` contains the known, nonlocal system of the cloud or, if it has none, that of the document. If neither the known, nonlocal system of the cloud nor the document system is available, `crs_wkt` contains the local system of the cloud or the unknown local system. If retrieving the reference system fails, `crs_wkt` is empty. An absent or local component leaves its unit name empty and its meters-per-unit factor at 0. The factor of an angular unit is also 0.

`gps_time` is the Global Positioning System (GPS) time; `point_source_id` identifies the flight line. To modify points, the cloud needs both `editable` and `has_original_point_indices`.

## Process tiles

```c
int process_tiles(void* context, uint32_t const* cloud_ids, uint32_t cloud_count,
    lop_tile_options const* options, lop_tiles_summary* summary);
```

It is a `lop_task_host` function. The task passes the identifiers of the clouds it wants to process, including hidden ones. Until the call ends, the user cannot close those clouds; they can open others and close the rest. Without `LOP_TILES_READ_ONLY`, the call fails if another task has reserved one of the clouds for editing.

### lop_tile_options

| Field | Contract |
|---|---|
| `tile_core_side_length_cloud_units` | Core side: greater than 0 and up to 10,000,000 cloud units. |
| `tile_overlap_width_cloud_units` | Overlap width: 0 to 10,000,000 cloud units, both inclusive. |
| `required_extra_fields` | Combination of `LOP_FIELD_GPS_TIME`, `LOP_FIELD_POINT_SOURCE_ID` and `LOP_FIELD_CLASSIFICATION_FLAGS`. |
| `point_order` | `LOP_ORDER_ORIGINAL_POINT_INDEX`, or `LOP_ORDER_SOURCE_AND_GPS_TIME`, which requires `LOP_FIELD_GPS_TIME` and `LOP_FIELD_POINT_SOURCE_ID`. |
| `flags` | Combination of `LOP_TILES_CONCURRENT` and `LOP_TILES_READ_ONLY`. |
| `estimated_peak_bytes_per_point` | Estimate of the peak memory allocated by the calculation, in bytes per point; 0 applies `LOP_DEFAULT_PEAK_BYTES_PER_POINT`, 1024. |
| `process_tile`, `user_data` | Processing function and its first argument. |

`process_tiles` fails if a requested cloud is not open or lacks a required attribute. To modify points, each cloud needs an edit log and indices in the original. With `LOP_TILES_READ_ONLY`, the program requires neither and passes `result = NULL`.

The program divides the clouds into plan squares whose grid starts at multiples of the core side. Tiles span the whole height. The program skips tiles without points in the core and delivers the points without the deleted ones, with the edited classes.

### lop_tile, lop_tile_result and lop_tile_host

```c
int process_tile(void* user_data, lop_tile const* tile,
    lop_tile_result* result, lop_tile_host const* host);
```

`lop_tile` contains `point_count` and the point columns, plus `in_core`, `core_min[3]`, `core_max[3]`, `tile_index`, `tile_count` and `cloud_id`. `gps_time`, `point_source_id` and `classification_flags` are null if the options do not request those columns. `tile_index` starts at 0 and runs over the tiles of all the clouds of the call, cloud after cloud and by rows of increasing Y.

`lop_tile_result.classification` starts with the tile classes; `deleted` starts with zeros. The program saves only the results of points with `in_core = 1`. `result->add_points(result->add_points_context, points)` adds new points (`lop_added_points`); the program keeps those that fall in the core of the tile, with `core_min` included and `core_max` excluded, in X and Y coordinates. The function returns `LOP_OK`, `LOP_CANCELLED` or `LOP_FAILED`.

| `lop_tile_host` member | Function |
|---|---|
| `report_tile_progress(context, fraction)` | Reports the completed fraction of that tile, from 0 to 1, both inclusive. |
| `cancelled(context)` | Indicates that the function must stop and return `LOP_CANCELLED`. |
| `log(context, message)` | Writes a line to **Output**. |
| `max_worker_thread_count` | Maximum number of simultaneous threads that the calculation of that tile should use; at least 1. |
| `log_error(context, message)` | Like `log`, for the message of an error. |

The tile host functions can be called from any thread during `process_tile`. With `LOP_TILES_CONCURRENT`, the program can run `process_tile` simultaneously for several tiles, with their own data and results. The calculation must protect shared state and respect `max_worker_thread_count`.

### Commit and errors

The viewer shows the classes and deletions while the tiles are processed. A call that commits changes records an editing event that the user can undo with one action, unless the task has an event open with `start_editing_event`. History shows the command name, or the task name if a cloud notice started it.

With `LOP_OK`, `summary`, if not null, receives `reclassified_point_count`, `deleted_point_count`, `changed_cloud_count`, `added_point_count` and `discarded_added_point_count`. Those counts are only valid with `LOP_OK`. A run without point changes adds no event.

Cancellation returns `LOP_CANCELLED` and discards the results of that call. An error in options, data or calculation returns `LOP_FAILED` without recording changes. A saving error can leave the event committed in some clouds; **Output** gives the reason.

## Read, modify and add points

| `lop_task_host` function | Contract |
|---|---|
| `read_cloud_points(context, cloud_ids, cloud_count, options, summary)` | Delivers the current points to `process_point_block` in blocks (`lop_point_block`) of up to `max_block_point_count` points; 0 applies 65,536. `process_point_block` returns `LOP_OK` to continue reading, `LOP_CANCELLED` to stop reading or `LOP_FAILED` to report a failure. |
| `commit_point_changes(context, cloud_id, changes, summary)` | Changes the class of, or deletes, the points identified by `original_point_index` (`lop_point_changes`). |
| `add_points(context, cloud_id, points)` | Adds points (`lop_added_points`) to a cloud outside `process_tiles`. |
| `start_editing_event(context, cloud_ids, cloud_count)`, `end_editing_event(context)` | Group the changes of several calls into a single event that the user undoes at once. |

## log and log_error

Use `log_error` when the operation requested by the user has not been completed. Use `log` for results, progress, cancellations and operations completed with limitations.

`lop_command_host`, `lop_task_host` (background tasks), `lop_tile_host` (tiles) and `lop_extension_host` (cloud notices) declare `log_error`, with this signature:

```c
void (*log_error)(void* context, char const* message);
```

`log` writes a line to **Output**; if the pane contents are hidden, its tab flashes until the user shows the pane. With `log_error`, the tab flashes red. Lot Of Points writes as errors the reasons why it rejects a call of the extension, such as those of `process_tiles` and `load_geopackage`. `log_error` is available from SDK 0.11, included in Lot Of Points 1.0.35: when you [publish the extension](../publicar-en-la-tienda.md#publish-a-version), declare 1.0.35 as the minimum Lot Of Points version.
