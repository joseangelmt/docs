# AUTO\_Z
<!-- id: z-automatica -->
<!-- origen: a8332f722e3d9dda2147b247ac6cbce9c15486bb -->

Enables or disables automatic Z for the sensor of the photogrammetric window.

With the **Conical (Stereoscopic)** and **RPC Satellite (stereoscopic)** (RPC: Rational Polynomial Coefficients) sensors, automatic Z calculates the surface height at the cursor position by image matching of the two images and assigns that height to the Z coordinate. It does not need a loaded digital terrain model (DTM) or digital surface model (DSM).

The [3D models](/digi3d-ai/referencia/ventana-fotogrametrica/sensores/modelos-3d.md), [PointCloud](/digi3d-ai/referencia/ventana-fotogrametrica/sensores/point-cloud.md), and [Stereoscopic Orthophoto](/digi3d-ai/referencia/ventana-fotogrametrica/sensores/ortofoto-estereoscopica.md) sensors also support the command, but they obtain Z from their own data. The rest of this page describes the calculation by image matching.

## Parameters

The command accepts one optional parameter.

| Parameter | Effect |
| :--- | :--- |
| No parameter | Toggles automatic Z between enabled and disabled. |
| `0` | Disables automatic Z. |
| A number other than `0` | Enables automatic Z. |

## Enabling and disabling the feature

Use one of these two methods:

* Run the **AUTO\_Z** command.
* Click the **Automatic Z** button on the sensor toolbar. The button appears checked while the feature is enabled.

When you open a model, automatic Z is disabled. If you switch models from the Photogrammetric project pane or with fast model switching and both models use the **Conical (Stereoscopic)** or **RPC Satellite (stereoscopic)** sensor, automatic Z retains in the new model the enabled or disabled state it had in the previous model.

## Cursor behavior

The calculation runs in the active photogrammetric window.

* **When you move the cursor**, Digi3D.AI uses an image pyramid level that matches the window zoom. If a height has been calculated for the cursor position, it assigns that height to Z.
* **When you stop the cursor**, once the cursor has been at the same position for 150 ms, Digi3D.AI requests the height at full resolution and assigns it when the calculation finishes, without you moving the cursor. The active command and the serial port receive the new Z with the next cursor movement or foot pedal press.
* **When you press the data pedal**, if there is no full-resolution height yet, Digi3D.AI waits for at most 300 ms for the calculation to finish. The point is recorded with the most detailed height available. If no height is available, the point keeps the cursor Z.
* **While you hold the pedal down**, Digi3D.AI does not change the cursor Z at the same position. If you move the cursor while holding down the data pedal, Digi3D.AI assigns the available height at each position to Z without waiting for the calculation to finish.

If a wait after pressing the pedal lasts the full 300 ms and the calculation of no area finishes, Digi3D.AI skips the wait for subsequent data pedal presses; the wait applies again once the calculation of an area finishes.

## The status bar

When the status bar displays ground coordinates (the [SEE\_COORDINATES](/digi3d-ai/referencia/ventana-fotogrametrica/ordenes/v/ver-coordenadas.md) command), Digi3D.AI adds these texts after the coordinates:

| Text | Meaning |
| :--- | :--- |
| `(image matching)` | The height at the cursor position was calculated by image matching. |
| `(no height)` | There is no height for the cursor position: the calculation is pending or finished without a result. The cursor keeps its Z. |
| `[last point: provisional Z]` | The last point recorded with the data pedal has a height that is not at full resolution. |
| `[last point: no height]` | The last point recorded with the data pedal has no calculated height. |

The two texts about the last point are displayed while the cursor remains at the position of that point.

## When automatic Z does not modify the Z coordinate

* The Z coordinate is locked with the [LOCK\_Z](/digi3d-ai/referencia/ventana-fotogrametrica/ordenes/b/bloquea-z.md) command.
* The **Photogrammetric window/Project coordinate Z using loaded DTMs** option is enabled and a loaded DTM or DSM provides Z at the cursor position. Outside that DTM or DSM, automatic Z applies.
* No height has been calculated for the cursor position.
* An interior, relative, or absolute orientation, an aerial triangulation measurement, a modification of the model parameters, or an RPC block adjustment is in progress.

## Model requirements

* **Orientation**. The Conical (Stereoscopic) sensor needs both cameras, the interior orientation of analog cameras, the relative orientation, the absolute orientation, and both images. The RPC Satellite (stereoscopic) sensor needs the RPC coefficients of both images and the absolute orientation.
* **Overlap**. The two images must be different and must overlap.
* **Coordinate reference system (CRS)**. The CRS of the absolute orientation must be horizontally projected or local, and it must use meters horizontally and, if it defines a vertical system, vertically. It does not need an EPSG (European Petroleum Survey Group) code. The Conical sensor accepts a model without a CRS and assumes that its coordinates are in meters. The RPC Satellite sensor needs a defined CRS and, if the CRS is local, an absolute orientation that has been calculated or read from a file.
* **Images**. The images need pyramid levels. Automatic Z cannot be enabled if the height range of the model exceeds the range that the pyramid levels of the left image allow. A remote image must be a tiled TIFF or a Cloud Optimized GeoTIFF (COG).

## Limitations

The height can be wrong on water, in areas without texture, in areas with repeated features, and at building edges. Digi3D.AI does not indicate that error. Check Z in stereo before recording a point.

## Warnings

When Digi3D.AI cannot enable the feature, it disables it and displays a balloon titled **Automatic Z**.

| Warning | Cause | Solution |
| :--- | :--- | :--- |
| Current sensor does not support automatic Z | You ran the command with a sensor that has no automatic Z. | Open a model of a sensor that supports it. |
| Automatic Z cannot be enabled. *reason* | The model does not meet a requirement or an image cannot be read. The reason is one of the texts in the next two tables. | Apply the solution for the reason. |
| Automatic Z cannot be enabled because the model has the same image for both eyes. | The two images of the model are the same. | Open a model with two different images. |
| Automatic Z cannot be enabled because the height range of the model is too large for the pyramid levels of the left image. Create more pyramid levels for both images or measure control points with Z in the absolute orientation. | Conical sensor: the height range exceeds the range that the pyramid levels allow. | Create more pyramid levels for both images or measure ground control points with Z in the absolute orientation. |
| Automatic Z cannot be enabled because the height range of the model is too large for the pyramid levels of the left image. Create more pyramid levels for both images. | RPC Satellite sensor: the height range exceeds the range that the pyramid levels allow. | Create more pyramid levels for both images. |
| Automatic Z cannot be enabled because the two images do not overlap or their orientations do not allow heights to be calculated. Check the orientations of the model. | The images do not overlap or the orientations are wrong. | Check the orientations of the model. |
| Automatic Z cannot be enabled due to an unexpected error: *description* | An error occurred that does not match the previous warnings. | Report the description to Digi21 support. |

Digi3D.AI can also display a balloon with the text "Automatic Z: heights are searched between *minimum* m and *maximum* m.". The balloon indicates that Digi3D.AI has reduced the height range; the feature stays enabled. Outside that range, the height is not calculated correctly.

If reading an image fails while the feature is enabled, Digi3D.AI does not display a warning: it uses the heights that it has already calculated and repeats the reading if it needs that area of the image again and at least 2 seconds have passed since the last failed reading in that area.

### Reasons related to the model

| Reason | Cause | Solution |
| :--- | :--- | :--- |
| Dense image matching cannot be performed because the model does not have both cameras, the relative orientation, the absolute orientation and both images loaded. | Conical sensor: some of that data is missing. | Open a model that has both cameras, both orientations and both images loaded. |
| Dense image matching cannot be performed because the interior orientation of an analog camera of the model has not been calculated. Measure the fiducial marks of both images. | The interior orientation of an analog camera is missing. | Measure the fiducial marks of both images. |
| Dense image matching cannot be performed because the relative orientation of the model has not been calculated. | The relative orientation is missing. | Calculate the relative orientation. |
| Dense image matching cannot be performed because the absolute orientation of the model has not been calculated, so the model is not in ground coordinates. | The absolute orientation is missing. | Calculate the absolute orientation. |
| Dense image matching cannot be performed because the Z coordinate of the model origin in a camera is not finite or is zero. Check the orientations of the model. | The orientations are not valid. | Check the orientations of the model. |
| Dense image matching cannot be performed because the ground coordinates of the projection center of a camera are not valid. Check the orientations of the model. | The orientations are not valid. | Check the orientations of the model. |
| Dense image matching cannot be performed because the ground coordinates of the absolute orientation are not in meters. The coordinate reference system must be horizontally projected or local, and it must use meters horizontally and, if it defines a vertical system, vertically. | Conical sensor: the CRS does not use meters or is geographic. | Assign to the absolute orientation a projected or local CRS in meters. |
| Dense image matching cannot be performed because the RPC of at least one of the two images or the absolute orientation is not loaded. | RPC Satellite sensor: some of that data is missing. | Load the missing RPC or absolute orientation. |
| Dense image matching cannot be performed because the ground coordinate reference system of the absolute orientation is not defined, does not use meters, or is local and the absolute orientation has not been calculated. It must be horizontally projected or local, and it must use meters horizontally and, if it defines a vertical system, vertically. | RPC Satellite sensor: the CRS does not meet the requirements. | Assign to the absolute orientation a projected CRS in meters or, if the CRS is local, calculate the absolute orientation. |
| Dense image matching cannot be performed because an unexpected error occurred while creating the stereo-pair geometry: *description* | An error occurred while preparing the calculation. | Report the description to Digi21 support. |
| Dense image matching cannot be performed because an unexpected error occurred while creating the stereo-pair geometry. | An error without a description occurred while preparing the calculation. | Report the warning to Digi21 support. |

### Reasons related to the images

| Reason | Cause | Solution |
| :--- | :--- | :--- |
| Cannot open the image *name*: it does not exist, its format is not supported or it is damaged. | The image cannot be opened. | Check that the image exists and has a supported format. |
| The image *name* is a TIFF organized in strips, which dense image matching cannot read. Convert it to a tiled TIFF. | The image is a striped TIFF. | Convert the image to a tiled TIFF. |
| Cannot read the remote image *name*. | There is a network error, the server rejects access, the file does not exist, or it changed during reading. | Check the address of the image and the connection to the server. |

## Command characteristics

| Command type | Toggle |
| :--- | :--- |
| Repeats automatically | No |
| Menu option | _This command has no associated menu option_ |
| Toolbar | Sensor toolbar, **Automatic Z** button |
| Extension | Digi3D.CommonCommands.dll |
| Implementation | Native |
| Related variables | No related variables |
| Related commands | [LOCK\_Z](/digi3d-ai/referencia/ventana-fotogrametrica/ordenes/b/bloquea-z.md)<br>[SEE\_COORDINATES](/digi3d-ai/referencia/ventana-fotogrametrica/ordenes/v/ver-coordenadas.md) |
| Internal name | {5E7C7E1B-8035-4051-B03D-89342CA92012} |
