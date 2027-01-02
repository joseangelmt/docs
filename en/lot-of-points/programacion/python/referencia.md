# lop module reference
<!-- id: lot-of-points-python-referencia -->
<!-- origen: c9b56bddd531a86d568ac786df7c4aa608fd3e2d -->

The `lop` module provides the Python application programming interface (API) for the viewer and software development kit (SDK) commands. A script imports it with:

```python
import lop
```

| Member | Type | Description |
|---|---|---|
| `lop.viewer` | `IViewer` | The view: camera, points, selection, edits, spherical images and visual state. |
| `lop.run_command(id)` | function | Launches the command with identifier `id` (`str`), as if its button were clicked. |
| `lop.language` | `str` | Two-letter interface language code, such as `"es"`. |

Each `lop.viewer` and `lop.run_command` call runs on the Lot Of Points interface thread, and the script waits for it to finish. Lists returned by `lop.viewer` are copies: the script does not traverse a collection the application might change meanwhile.

## lop.run_command

`lop.run_command(id)` launches the command like its ribbon button and returns without waiting for completion: an interactive command (measurement, selection) waits for user clicks, and an algorithm continues in the background. The function does nothing when:

* The identifier does not exist.
* The command needs an open cloud and none is open.
* The command button is currently disabled.

| Identifier | Command |
|---|---|
| `lop.view.top`, `lop.view.bottom`, `lop.view.front`, `lop.view.back`, `lop.view.left`, `lop.view.right` | **Top**, **Bottom**, **Front**, **Back**, **Left** and **Right** views. |
| `lop.view.zoom-extents` | **Zoom extents**. |
| `lop.view.origin` | **Go to origin**. |
| `lop.view.deselect` | **Deselect point**. |
| `lop.view.points`, `lop.view.spheres` | **View points** and **View spheres**: toggle point and sphere visibility, respectively. |
| `lop.view.save-viewpoint`, `lop.view.open-viewpoint` | **Save view** and **Open view**. |
| `lop.measure.distance`, `lop.measure.height`, `lop.measure.azimuth`, `lop.measure.angle` | **Draw distance**, **Draw height**, **Draw azimuth** and **Draw angle**. |
| `lop.measure.copy-coordinates` | **Copy coordinates**. |
| `lop.draw.point`, `lop.draw.line` | **Point** and **Line** on **Drawing**. |
| `lop.draw.undo`, `lop.draw.redo` | Drawing **Undo** and **Redo**. |
| `lop.edit.sphere`, `lop.edit.polyline`, `lop.edit.box`, `lop.edit.plumbed-box`, `lop.edit.cylinder` | **Sphere**, **Polyline**, **Box**, **Plumbed box** and **Cylinder selection** tools. |
| `lop.edit.delete`, `lop.edit.classify`, `lop.edit.isolate` | **Delete**, **Classify** and **Isolate**, on a selected region or point selection. |
| `lop.edit.restore` | **Restore**, only on a selected region. |
| `lop.edit.unisolate` | **Show everything**, on **Isolated view**. |
| `lop.edit.undo`, `lop.edit.redo` | Title bar **Undo** and **Redo**. |
| `lop.edit.export` | **Export cloud**. |
| `lop.algorithm.` + algorithm identifier | A [tile-based algorithm](../../algoritmos/README.md) button: `lop.algorithm.lop.example.height_classifier` is **Classify by height**. |

## lop.viewer

`lop.viewer` is a .NET object. Its members retain .NET `PascalCase` names. World coordinates are absolute in the cloud's system. Screen coordinates use physical pixels of the drawing area, with the origin at the top left.

### Camera and framing

| Member | Type | Description |
|---|---|---|
| `Camera(position, lookDirection, up)` | method, `Point3D` × 3 | Positions the viewer camera for the next frame. See below. |
| `Fov` | `float`, read/write | Camera vertical field of view, in degrees. |
| `SizeInPixels` | `ValueTuple[Int32, Int32]` | Drawing area width (`Item1`) and height (`Item2`) in pixels. |
| `Domain` | `Box3D` | Open clouds' bounding box. |
| `NavigationReferencePoint` | `Point3D` or `None` | A point from the first cloud's root node for camera positioning, if available. |
| `NearClipDistanceCloudUnits`, `FarClipDistanceCloudUnits` | `float`, read/write | Camera distances to near and far clipping planes, in cloud units. |

`Camera` applies position and orientation to the next frame without updating the camera state used by navigation tools: the next click, wheel turn or command returns the view to their camera position. To change the view persistently, use view commands through `lop.run_command` (`lop.view.top`, `lop.view.zoom-extents`...).

### Points under the cursor

| Member | Type | Description |
|---|---|---|
| `LocatePoint(x, y, radius)` | method → `Point3D` or `None` | Cloud point visible at pixel (`x`, `y`), searched within `radius` pixels. |
| `SelectedPoint` | `Point3D` or `None`, read/write | Point marked in the viewer. `None` removes the mark. |
| `PixelRay(x, y)` | method → `Ray3D` | Ray from the camera through pixel (`x`, `y`). |
| `PixelToCamera(x, y, cameraZ)` | method → `Point3D` | Pixel (`x`, `y`) at depth `cameraZ`, in camera coordinates. |
| `CameraToPixel(point)` | method → `Point3D` | `point` projected onto the screen. |
| `FirstPointInCylinder(p1, p2, radius)` | method → `Point3D` or `None` | Loaded point nearest `p1` inside the cylinder with axis `p1`–`p2` and radius `radius`. |

`LocatePoint` and `FirstPointInCylinder` search points currently loaded in the viewer, rather than every point in the file.

### Selection and edits

| Member | Type | Description |
|---|---|---|
| `SelectBySphere(center, radius)` | method | Selects points in a sphere, replacing the previous selection. |
| `SelectByCylinder(p1, p2, radius)` | method | Selects points in a cylinder with axis `p1`–`p2` and radius `radius`. |
| `SelectByOrientedBox(origin, u, v, w)` | method | Selects points in an oriented box: vertex `origin` and its three edges `u`, `v` and `w`. |
| `SelectByPolyline(vertices, radius)` | method | Selects points within `radius` of a polyline: one cylinder per segment. `vertices` is a .NET list of `Point3D` ([Lists](#lists)). |
| `ClearSelection()` | method | Clears selection. |
| `HasPointSelection` | `bool`, read | Indicates a point selection left by a command. |
| `LoadedSelectedPointCount` | `int`, read | Selected point count in the loaded level of detail. The drawing thread counts points: immediately after selection, the value may not yet be updated. |
| `ConfirmEdit(eventCode, actionKind, classCode)` | method → `int` | Records selection as an editing event with action `actionKind` (`EditAction`) and class `classCode` (0–255, only for `EditAction.AssignClass`). Returns the number of clouds recorded. Throws if the edit log cannot be written. |
| `IsolateSelection()` | method → `bool` | Isolates the selected region or points and limits subsequent edits to the isolation. |
| `RemoveIsolation()` | method | Removes isolation. |
| `HasIsolation` | `bool`, read | Whether a region or points are isolated. |
| `EditingHistory` | list of `WrittenEvent` | Events written to open clouds' edit logs. |
| `EditableClouds` | list of `str` | Paths or URLs of clouds with edit logs. Exporting the edited original supports local clouds only. |
| `ExportEditedOriginal(originalPath, outputLasPath, percent)` | method → `int` | Writes a LAS file (point cloud interchange format) to `outputLasPath`, applying edits to the original. Returns the point count written. `percent` can be `None`. |

`eventCode` is the log's event code; history translates selection codes and looks up current command names. Lot Of Points selection tools use `"Sphere"`, `"Cylinder"`, `"Box"` and `"Polyline"`.

`ExportEditedOriginal` reads the entire original file. From a script it runs on the interface thread, so the interface does not respond until it finishes.

### Spherical images

| Member | Type | Description |
|---|---|---|
| `SphericalPhotos` | list of `ISphericalPhoto` | Open clouds' spherical images. |
| `LocateSphere(x, y)` | method → `ISphericalPhoto` or `None` | Sphere intersecting the ray of pixel (`x`, `y`). |
| `SphereRadius` | `float`, read/write | Sphere drawing radius in cloud units. |

### Visual state

| Member | Type | Description |
|---|---|---|
| `PointsVisibility` | `bool` | **View points**. |
| `SphericalPhotoVisibility` | `bool` | **View spheres**. |
| `PointSizeScale` | `float` | **Point size** factor. |
| `PointShape` | `int` | **Point shape**: 0 square, 1 round, 2 paraboloid. |
| `MaxProjectedPointSpacingPixels` | `float` | **Level of detail**: maximum projected point spacing, in pixels. |
| `ColorAttribute` | `int` | **Points color**: a `ColorAttribute` value. |
| `ColorRamp` | `int` | **Colour scale**: a `ColorRamp` value. |
| `EdlEnabled` | `bool` | **Depth shading (EDL)**, *Eye-Dome Lighting*: darkens each pixel according to its depth difference from neighboring pixels. |
| `EdlStrength` | `float` | **Shading intensity**. |
| `MinimumMeasurementTextHeightPixels` | `float` | Measurement **Text size (px)**, in pixels. |
| `DimensionLabelFlags` | `int` | Measurement **Labels**, as a sum of values: 1 3D distance, 2 horizontal distance, 4 height difference, 8 coordinates. |
| `SetStretch(automatic, min, max)` | method | Scalar attribute's **Value range for colour**: automatic (`True`), or manual between `min` and `max`. |
| `Stretch` | `ValueTuple[Boolean, Single, Single]` | Last stretch applied with `SetStretch`: automatic, minimum and maximum (`Item1`, `Item2`, `Item3`). |
| `ActualStretchRange(attribute)` | method → `ValueTuple[Double, Double]` | Range automatic stretch would use for `attribute`, measured in the cloud. |
| `HasCloudsWithColor` | `bool`, read | Whether an open cloud has color. |
| `SetBackgroundColor(color)`, `BackgroundColor` | method, `ColorRgba` | Background color and last applied value. |
| `SetSphereColor(color)`, `SphereColor` | method, `ColorRgba` | Sphere color and last applied value. |
| `SetEditingVolumeColor(color)` | method | Selection volume color. |

Properties without “read” are readable and writable. Lot Of Points does not save script changes to visual state in its settings.

| `ColorAttribute` | Value | In the ribbon |
|---|---|---|
| `Rgb` | 0 | RGB (red, green and blue components) |
| `Classification` | 1 | Classification |
| `Intensity` | 2 | Intensity |
| `Elevation` | 3 | Elevation |
| `RgbByIntensity` | 4 | RGB × Intensity |
| `ByCloud` | 5 | By cloud |
| `ReturnNumber` | 6 | Return number |
| `RgbWithClassification` | 7 | RGB + Classification |
| `IntensityWithClassification` | 8 | Intensity + Classification |

`RgbWithClassification` and `IntensityWithClassification` exist starting with Lot Of Points 1.0.36.

| `ColorRamp` | Value | In the ribbon |
|---|---|---|
| `Gray` | 0 | Grayscale |
| `Rainbow` | 1 | Rainbow |
| `Viridis` | 2 | Viridis |
| `Turbo` | 3 | Turbo |
| `BlueRed` | 4 | Blue-red |

### Other members

These members are used by Lot Of Points interactive tools:

| Member | Description |
|---|---|
| `TemporaryGeometry` | Active tool preview: a `Geometries` geometry (`Point`, `Polyline`, `Dimension`, `Azimuth`, `Angle`) or `None`. |
| `SelectedGeometry` | Selected geometry, drawn animated in the viewer, or `None`. |
| `ShowEditingGuide(vertices)` | Line following the cursor while the user specifies points delimiting a selection region. |
| `ShowEditingArrows(arrows, highlighted)` | Arrows moving the faces of a selection box. |
| `RequestFirstLevelFraming(onArrive)` | Requests the framing dimensions of the entire cloud; delivers them to `onArrive` in a later frame. |
| `IsolatedExtentOnAxes(right, up, front)` | Isolated region measured along camera axes, or `None` if no isolation. |

## Types

| Type | Import with | Members |
|---|---|---|
| `Point3D` | `from Geometries import Point3D` | `Point3D(x, y, z)`; `X`, `Y`, `Z` and `Length` (vector length). |
| `Box3D` | `from Lop.Core.Services import Box3D` | `Min` and `Max` (`Point3D`). |
| `Ray3D` | `from Lop.Core.Services import Ray3D` | `Origin` and `Direction` (`Point3D`). |
| `ColorRgba` | `from Lop.Core.Services import ColorRgba` | `ColorRgba(r, g, b, a)` with values 0 to 255; `ColorRgba.FromHex("#rrggbb")` or `"#aarrggbb"`; `R`, `G`, `B`, `A`; `ToHex()`. |
| `EditAction` | `from Lop.Core.Services import EditAction` | `EditAction.Delete`, `EditAction.Restore`, `EditAction.AssignClass`. |
| `WrittenEvent` | | `EventId` (identifier in milliseconds since January 1, 1970 at 00:00:00 UTC), `EventCode` (event code) and `Clouds` (cloud count). |
| `ISphericalPhoto` | | `Name`, `WorkingImagePath`, `Coordinates` (`Point3D`), `HasWorkingImages`, `HasThumbnail`, `OriginalPaths` (list of `str`) and `ShowSphere` (`bool`, read/write: whether its sphere is drawn). |
| `ColorAttribute`, `ColorRamp` | `from Lop.Core.Models import ColorAttribute, ColorRamp` | Values in the [Visual state](#visual-state) tables. `int(ColorAttribute.Classification)` gives the number expected by properties. |

## .NET types in Python

`lop.viewer` is a .NET object exposed to Python by pythonnet. Members retain the types declared in `IViewer`, and collections are adapted through `UiProxy`:

### Lists

* A list returned by `lop.viewer` (`EditingHistory`, `EditableClouds`, `SphericalPhotos`) supports `for`, indexing (`h[0]`), `Count` and `list(...)`. Use `.Count` or `len(list(...))` for its count.
* A list parameter (`SelectByPolyline`) does not accept a Python list. Pass a .NET array:

```python
import System
from Geometries import Point3D

vertices = System.Array[Point3D]([Point3D(0, 0, 0), Point3D(10, 0, 0)])
```

### Tuples

`SizeInPixels`, `Stretch` and `ActualStretchRange` return .NET tuples (`ValueTuple`). Read elements through `Item1`, `Item2` and `Item3`.

### Numbers, enumerations and None

* A Python `int` works where .NET expects a `float`, `byte` or unsigned integer.
* `ColorAttribute` and `ColorRamp` properties are integers: assign `int(ColorAttribute.Classification)` or the number.
* `None` works where .NET expects a null object (`SelectedPoint = None`, `percent=None`), and methods that may find nothing return `None`.

### Errors

A Lot Of Points error within a call reaches the script as an exception. If uncaught, **Output** shows its type and message.

## Python commands

### Declaration

```python
@lop.command(id, name, *, existing_tab_id="", new_tab_title="",
             ribbon_section="", description="", parameters=(), icon="",
             requirements=0, module="", cancels_previous=False)
class MyCommand(lop.Command):
    def on_start(self):
        ...
```

`@lop.command` declares a class derived from `lop.Command`; decorating a function raises `TypeError`. Lot Of Points creates an instance of the class, without arguments, each time the user launches the command. The command keeps running until it calls `self.finish()` or the user presses **Esc**.

At most one of `existing_tab_id` and `new_tab_title` can contain text. A command without a tab has no button: a control of a pane launches it. Existing tab identifiers are `lop.tab.view`, `lop.tab.draw`, `lop.tab.edit` and `lop.tab.classification`. `ribbon_section` determines the plugin section. `icon` is a PNG (*Portable Network Graphics*) path relative to the script folder. The image must be 32 × 32 pixels, with black artwork on a transparent background. Its maximum size is 1,048,576 bytes. An unreadable or invalid icon produces a warning and the button uses the default icon.

`requirements` combines `lop.REQUIRES_OPEN_CLOUD`, `lop.REQUIRES_VISIBLE_CLOUD` and `lop.REQUIRES_EDITABLE_CLOUD`. The program enables the button and permits execution when all declared requirements are met. With 0, the button does not depend on these requirements. An editable cloud for this requirement needs an edit log and original-file indices.

`module` is the licensed module required by the command, `prefijo.nombre` with letters from `a` to `z`, digits, `.` and `-`. With `""`, no license is required. If module contains text, Lot Of Points only shows and executes the command if a license activated on the computer includes it. See [Publish in the extension store](../publicar-en-la-tienda.md).

With `cancels_previous=False`, launching the command does not finish the running commands. With `cancels_previous=True`, it finishes them first, except those that have a pane or keep themselves below new commands with `set_kept_below_new_commands`. `cancels_previous` is available from Lot Of Points 1.0.35.

```python
lop.Parameter(id, name, default=None, minimum=None, maximum=None, unit="",
              description="", settings_group=None, type="real",
              file_extensions=())
```

`type` accepts `"real"`, `"integer"`, `"boolean"`, `"file_path"` and `"text"`. The first three require `default`, `minimum` and `maximum`. `settings_group` groups controls in **Settings**. The command reads the value that the program took when launching it with `self.host.parameter_value(id)`, or with `parameter_file_path(id)` and `parameter_text(id)` for the last two types.

### lop.Command

The program calls the command methods on the interface thread, one at a time. The mouse and keyboard methods return `True` to consume the event. `self.host` is available from `on_start`, not in the constructor.

| Method | When it is called |
|---|---|
| `on_start()` | When the command is launched. |
| `on_set_focus()`, `on_lost_focus()`, `on_focus_restored()` | When the command receives the focus, when it is removed from the stack and when it returns to the top of the stack. |
| `on_mouse_button_down(button, position, double_click)`, `on_mouse_button_up(button, position)` | When a button is pressed and released. |
| `on_mouse_move(position, is_any_mouse_button_pressed)`, `on_mouse_wheel(delta, position, control, shift)` | When the pointer moves and when the wheel turns. |
| `on_key_down(key)` | When a key is pressed; if it does not consume **Esc**, the command finishes. |
| `on_panel_action(panel_id, action)`, `on_panel_value_changed(panel_id, key, value)` | When the command pane is used. |
| `on_view_frame(frame)`, `on_banner_action(action_name)` | In the requested frames and when a banner button is pressed. |
| `on_finish()` | Last event of the command. |

`on_start`, `on_panel_action`, `on_panel_value_changed` and `on_banner_action` can be declared with `async def` to wait for host requests with `await`.

### lop.Host

The program supplies the host in `self.host`. None of its methods waits. Requests are awaited with `await` and return `None` if they are cancelled or the command finishes; they raise `lop.RequestFailed` if they fail. The command receives other events while it waits for the response.

| Request | Result |
|---|---|
| `ask_point(prompt, preview=None)` | `Point3` of the click or of the point confirmed with the snap. |
| `ask_cloud_point(prompt, preview=None, accept=None)` | `Point` of a cloud. |
| `ask_geometry(prompt)` | `Geometry`. |
| `points_in_sphere(center, radius, cloud_ids=None)` | `Points`. |
| `clouds()` | List of `Cloud` in **Layers** order. |
| `ask_file(extensions=())`, `ask_save_file_path(suggested_file_name, file_type_name, extension)` | File path. |
| `ask_crs(prompt, initial_crs_wkt="")` | Reference system in WKT (*Well-Known Text*). |
| `show_dialog(dialog_id, check_acceptance=None)` | `True` if the user presses the primary button. |
| `ask_original_to_world_transform_change(cloud_id, original_to_world_transform, crs_wkt="")`, `animate_camera(pose)` | `True` if the user accepts the change or the camera reaches the position. |

| Method | Result and conditions |
|---|---|
| `log(message)` | Writes a line to **Output**; if contents are hidden, the tab flashes until the user shows **Output**. |
| `log_error(message)` | Writes a line to **Output** as an error; if contents are hidden, the tab flashes red until the user shows **Output**. |
| `status(message)` | Writes to the status bar; an empty string clears the message. |
| `finish()` | Removes the command from the stack; background tasks keep running. |
| `run_in_background(name, work)` | Runs `work(task)` with a `TaskHost` on a background thread; raises `RuntimeError` if the program does not start the task. |
| `run_in_background_and_wait(name, work)` | Request: runs `work(task)` like `run_in_background`, and `await` returns the result of `work`. |
| `select_points(points, indices)` | Replaces selection; returns `False` if the command has finished or a cloud containing those points has closed. |
| `show_temporary_line(vertices, closed=False)` | Draws a temporary polyline from `(x, y, z)` sequences; an empty list removes it. |
| `class_name(classification)` | Current **Classifications** class name, or empty string; requires an integer from 0 to 255. |
| `parameter_value(id)` | Parameter value that the program took when launching the command; raises `KeyError` if the identifier does not exist. |

`lop.Host` also offers methods for temporary geometries, panes and dialog boxes, the camera, the banner and the extension data folders, such as `show_temporary_geometries`, `show_panel`, `set_camera_pose`, `show_banner` and `get_extension_data_directory_path`.

Use `log_error` when the operation requested by the user has not been completed. Use `log` for results, progress, cancellations and operations completed with limitations. The background task, tile and cloud notice hosts also have `log_error(message)`.

Lot Of Points writes as an error the traceback of an exception that the extension does not catch in a command, a background task, a tile or a cloud notice. If the user has cancelled the task, the program writes the tracebacks of the task and its tiles as information, and the tab of the **Output** pane does not flash red.

`log_error` is available from SDK 0.11, included in Lot Of Points 1.0.35: when you [publish the extension](../publicar-en-la-tienda.md#publish-a-version), declare 1.0.35 as the minimum Lot Of Points version.

`ask_cloud_point` returns the undeleted point of a visible cloud nearest to the clicked point, within 0.05 cloud units. With an `accept(point, cloud)` filter, the program offers it the undeleted candidates of all open clouds, including hidden ones, nearest first, until the filter returns `True`. A filter exception propagates to the command. If no candidate qualifies, the program waits for another click.

`points_in_sphere` accepts a `Point`, a `Point3` or an `(x, y, z)` sequence as center. Radius must be finite and at least 0, in cloud units. With `cloud_ids=None` or an empty list, visible clouds are queried. Explicit identifiers query specified clouds still open, including hidden ones. The query retrieves full detail, applies edits and isolation, and excludes deleted points.

`select_points` receives integer indices into a `points_in_sphere` result. Use `numpy.flatnonzero(mask)` to convert a Boolean mask to indices. Negative indices or those at least as large as the point count are rejected. Selection remains when the command ends for **Delete**, **Classify** or **Isolate**. An empty index list clears selection.

### run_in_background_and_wait

`result = await self.host.run_in_background_and_wait(name, work)` runs `work(task)` with a `TaskHost` on a background thread, shows `name` in the **Background tasks** pane and returns the same object that `work` returns. Await `self.host.run_in_background_and_wait(name, work)` in `on_start` or in another coroutine of the command. The task does not start until the `await`. The command keeps receiving events while it waits. `run_in_background` starts the task, does not wait for it to end and does not return the result of `work`.

* If the command finishes before the task, for example with **Esc**, `await` returns `None` and Lot Of Points cancels the task. Check for `None` before unpacking the result.
* If the user cancels the task in the pane, `await` raises `lop.TaskCancelledError`, also when `work` returns without an exception after the cancellation. The changes that the task committed before the cancellation remain.
* If `work` raises an exception and the task is not cancelled, `await` raises the same exception.
* If Lot Of Points does not start the task, for example after `finish()` or with an empty name, `await` raises `RuntimeError`. If `work` is not callable, `run_in_background_and_wait` raises `TypeError`.

`run_in_background_and_wait` exists since Lot Of Points 1.0.36: if the extension uses the function, declare 1.0.36 as the minimum Lot Of Points version when [publishing it](../publicar-en-la-tienda.md#publish-a-version). The function exists only in Python, not in the C and C++ SDK.

This command selects the points of a sphere of radius 5, in cloud units, that lie above the center:

```python
import lop
import numpy as np

@lop.command("example.select_sphere_points_above_center", "Select sphere points above the center",
             existing_tab_id="lop.tab.edit", ribbon_section="My commands",
             requirements=lop.REQUIRES_VISIBLE_CLOUD)
class SelectSpherePointsAboveCenterCommand(lop.Command):
    async def on_start(self):
        center = await self.host.ask_point("Click the sphere center; Esc to cancel")
        if center is None:
            return
        points = await self.host.points_in_sphere(center, 5.0)
        if points is None:
            return
        # Calculates on a background thread the indices of the points above the center.
        sphere_point_indices = await self.host.run_in_background_and_wait(
            "Find sphere points above the center", lambda task: np.flatnonzero(points.z > center.z))
        if sphere_point_indices is None:
            return  # The command has finished before the task.
        self.host.select_points(points, sphere_point_indices)
        self.finish()
```

### lop.TaskHost

`run_in_background(name, work)` and `run_in_background_and_wait(name, work)` show `name` in the **Background tasks** pane and pass a `TaskHost` to `work`. After calling `run_in_background`, the command can call `finish()` while the background task continues running. `TaskHost` methods can wait.

| Method | Result and conditions |
|---|---|
| `log(message)`, `log_error(message)` | As in `lop.Host`. |
| `report_state(state)`, `report_progress(fraction)` | Status text and completed fraction of the task. |
| `cancelled()` | `True` if the user has cancelled the task or, with `run_in_background_and_wait`, if the command has finished. |
| `clouds()` | List of `Cloud` in **Layers** order, or `None` on cancellation. |
| `points_in_sphere(center, radius, cloud_ids=None)` | `Points`, or `None` on cancellation. |
| `process_tiles(cloud_ids, options, process_tile)` | `TilesSummary` on completion, `None` on cancellation; raises `ProcessTilesFailed` on failure. |
| `read_cloud_points(cloud_ids, process_point_block, required_extra_fields=0, max_block_point_count=0)` | Reads the points in blocks; `None` on cancellation. |
| `add_points(cloud_id, x, y, z, ...)`, `commit_point_changes(cloud_id, original_point_index, classification=None, deleted=None)` | `add_points` adds points and commits the edit. `commit_point_changes` changes the classification of the specified points or deletes them, and commits the edit. |
| `start_editing_event(cloud_ids)` | Groups the following edits into one event; `end_editing_event()` closes it. |
| `load_geopackage(geopackage_file_path)` | `True` if the file loads as layers; `False` on cancellation or failure. **Output** records failure reasons. |
| `export_cloud(cloud_id, file_path, format="las", coordinates="world", only_isolated_points=False, target_crs_wkt=None)` | `ExportSummary` on completion, `None` on cancellation or failure; raises `ValueError` or `TypeError` if an argument is invalid. **Output** records failure reasons. |

`export_cloud` writes the cloud `cloud_id` with its confirmed edits and added points to `file_path`. `format` is `"las"`, `"laz"` or `"e57"`. `coordinates` is `"world"` (world coordinates, with the cloud's transformation) or `"original"` (the coordinates of the cloud file). With `only_isolated_points=True`, the function writes only the document's isolated points that are not deleted, and fails without creating or modifying the file specified by `file_path` if the document has no isolation or the isolation contains no undeleted point of the cloud; with `False`, isolation does not limit the export. When a local E57 file is exported to E57 with `only_isolated_points=False`, the output file contains all the images of the original; [Export cloud](../../introduccion.md#export-cloud) lists the cases in which the images are not written. Starting with Lot Of Points 1.0.36, an E57 file written with `only_isolated_points=True` contains no image of the original. `target_crs_wkt` contains the target reference system definition in WKT (*Well-Known Text*): with `None` or `""`, the function does not reproject the coordinates; with a WKT, it reprojects every written coordinate with the most accurate transformation operation whose grid files are installed, without showing dialogs, and the file declares that system. The function returns an `ExportSummary` with `written_point_count` (points in the file, added points included), `written_added_point_count`, `deleted_point_count` (points that the edits delete and the file does not contain) and `from_level_of_detail` (`True` if lop read the level of detail instead of the original file). It returns `None` if the task is cancelled or the export fails; the reason for a failure goes to the **Output** panel. If the calculation indicates that the export needs more space than is free on the disk of the output file or on the disk of the temporary folder, `export_cloud` writes a warning to **Output** and continues with the export. It throws `ValueError` if `format` or `coordinates` has another value, and `TypeError` if `target_crs_wkt` is neither `str` nor `None`. Without the `lop.exportacion` license, the function exports a cloud only if the command belongs to a store extension with the cloud export permission and the task has confirmed changes in that cloud.

### Point, Points and Cloud

`Point` contains `x`, `y`, `z`, `original_point_index`, `cloud_id`, `intensity`, `classification`, `return_number`, `number_of_returns`, `red`, `green`, `blue` and `classification_flags`. The cloud identifier remains valid while open. Original indices start at 0; `lop.UNKNOWN_ORIGINAL_POINT_INDEX` indicates that the cloud does not retain that data.

`Points` exposes those properties, except `classification_flags`, as read-only `numpy` columns. `len(points)` returns the count and `points[i]` returns a `Point`. Columns share result memory without copying and retain it while any column or the `Points` object exists. Python releases the result without an explicit `release_points` call. `points.complete` is `False` if loading has not finished completely, for example if a node could not be read or did not arrive within 2 minutes.

`Cloud` is a copy with `cloud_id`, `name`, `original_path`, `visible`, `remote`, `editable`, `has_original_point_indices`, `extra_fields`, `box_min`, `box_max`, `original_to_world_transform`, `original_point_count` and `added_point_count`. Bounds are three-coordinate tuples. The copy remains valid after another `clouds` call, although cloud state can change.

| Additional field | Contents |
|---|---|
| `crs_wkt` | Reference system used during the session, in WKT (*Well-Known Text*). |
| `horizontal_unit_name`, `vertical_unit_name` | Unit names of the first axis of horizontal and vertical components. |
| `horizontal_metres_per_unit`, `vertical_metres_per_unit` | Meters per unit; 0 for angular units or local or absent components. |
| `vertical_axis_points_down` | Indicates a downward vertical axis, where Z represents depth. |

The system used is the cloud's if known and nonlocal; otherwise the document's, if present. If neither is available, the cloud's local system or the unknown local system is used. A local or absent component leaves the unit name empty. If retrieving the system or units fails, affected text fields are empty and affected meters-per-unit factors are 0.

### TileOptions and process_tiles

```python
lop.TileOptions(tile_core_side_length_cloud_units=0.0,
                tile_overlap_width_cloud_units=0.0, required_extra_fields=0,
                point_order=lop.ORDER_ORIGINAL_POINT_INDEX,
                concurrent=False, read_only=False,
                estimated_peak_bytes_per_point=0.0)
```

Core side must be greater than 0 and at most 10,000,000 cloud units. Overlap accepts 0 to 10,000,000 cloud units inclusive. Replace the default side of 0 before running `process_tiles`.

`required_extra_fields` combines `lop.FIELD_GPS_TIME` (Global Positioning System, GPS, time), `lop.FIELD_POINT_SOURCE_ID` (flight line identifier) and `lop.FIELD_CLASSIFICATION_FLAGS`. `point_order` accepts `lop.ORDER_ORIGINAL_POINT_INDEX` and `lop.ORDER_SOURCE_AND_GPS_TIME`; the latter requires the first two attributes.

The task passes identifiers chosen from `clouds()` to `process_tiles`, including hidden clouds. Every cloud must be open and provide requested attributes. Modifying points requires an edit log and original indices for every cloud. With `read_only=True`, neither is required and `result=None` is supplied.

`process_tile(tile, result, host)` receives a `Tile`, `TileResult` and `TileHost`. It returns no status code. An exception causes processing to fail; `KeyboardInterrupt` or host cancellation cancels the tile.

`concurrent=True` permits tiles on different threads, taking turns executing Python under the Global Interpreter Lock (GIL). `estimated_peak_bytes_per_point` estimates peak memory allocated by the calculation per point. The value 0 applies `lop.DEFAULT_PEAK_BYTES_PER_POINT`, which is 1024 bytes per point.

Results appear during processing. A call that commits changes adds one history event, unless the task has an event open with `start_editing_event`. History shows the command name, or the task name if no command started it. `TilesSummary` contains `reclassified_point_count`, `deleted_point_count`, `changed_cloud_count`, `added_point_count` and `discarded_added_point_count`. Cancellation discards that call's results. A saving failure can leave committed changes in some clouds.

During the call, the user cannot close reserved clouds; others can be opened and unreserved clouds closed. When closing Lot Of Points with tasks running, the program asks for confirmation; if the user confirms the close, it requests cancellation of the tasks and waits up to 3 seconds for the extension tasks to end.

### Tile, TileResult and TileHost

`Tile` contains point columns, without a `cloud_id` column, and adds `in_core`, `gps_time`, `point_source_id` and `classification_flags`. The last three columns are `None` unless requested in options. `point_count`, `core_min`, `core_max`, `tile_index`, `tile_count` and `cloud_id` identify the tile. `len(tile)` returns `point_count`.

Each `Tile` column is a read-only copy created on first access. A copy already read remains valid when the tile function ends. First reading an existing column of a nonempty tile after the function ends raises `RuntimeError`.

`TileResult.classification` starts with tile classes and `deleted` starts with zeros. The function can modify arrays or replace them with arrays of the same length. Classes must be integers from 0 to 255; a nonzero `deleted` value marks a point for deletion. On normal completion, the program validates and copies read or assigned columns into the native result. Only core-point results are saved. `result.add_points(x, y, z, ...)` adds new points; the program keeps those that fall in the core of the tile.

`TileHost` provides `report_tile_progress(fraction)`, `cancelled()`, `log(message)`, `log_error(message)` and `max_worker_thread_count()`. `report_tile_progress` accepts a progress fraction from 0 to 1 inclusive. After the tile function ends, `cancelled()` returns `True`, `report_tile_progress`, `log` and `log_error` do nothing, and `max_worker_thread_count()` retains its value.
