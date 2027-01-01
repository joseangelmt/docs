# Vector layers
<!-- id: stereosat.panel.layers.vectors -->
<!-- origen: 19ab2cf6e5f1974560ec0dd4f6ee47007dfc3c07 -->

StereoSat draws the geometries of a GeoPackage (`.gpkg` file) over the stereo pair. StereoSat does not
modify the file. In the [“Layers” panel](panel-capas.md), each file is a node in a tree and each geometry
table in the file is a layer within that node. You can load several files at once.

## Load a GeoPackage

1. Click “Add files…” in the “Layers” panel.
2. Select the `.gpkg` file. You can select images, digital surface models, and GeoPackages at the same time.
3. Click “Open” in the file picker.

StereoSat adds a collapsed node with the file name to the panel. To see its layers, click the node's arrow.
StereoSat loads all the layers of the file, without asking which ones. The first 20 are shown and the others
remain hidden; to see them, select their checkbox or click “All” (see
[Search layers and show or hide them all at once](#search-layers-and-show-or-hide-them-all-at-once)). A file
that already has layers in the panel is not loaded again. Without an open pair, the layers are loaded and are
not drawn.

StereoSat draws points, lines, and polygon outlines, without the fill of the polygons. StereoSat omits
curves, curved surfaces, triangles, and triangulated irregular networks.

Each layer needs a coordinate reference system (CRS) that StereoSat supports. StereoSat does not load layers
without a supported CRS and shows the “The vectors could not be loaded” dialog with the reason.

## Where the height of each point comes from

To draw a point in stereo, StereoSat needs its height. The height comes from the file (Z coordinate) or from
the terrain.

| The file | Height that StereoSat uses |
|---|---|
| Has Z and declares ellipsoidal heights (measured above the ellipsoid) | The Z of the file |
| Has Z and declares EGM2008 heights (referenced to the geoid of the Earth Gravitational Model 2008) | The Z of the file |
| Has Z and does not declare its vertical system | The one you choose in the “What heights does this file have?” dialog: the Z of the file or the terrain height |
| Has no Z, or does not declare its vertical system and all its Z values are 0 | The terrain height |
| Declares a vertical system that is neither ellipsoidal nor EGM2008 | The terrain height; the row shows “vertical system of the file not supported” |

### File with Z and without a vertical system

StereoSat shows the “What heights does this file have?” dialog once per file. Choose an answer and click
“OK”. If you click “Cancel”, StereoSat does not load any layer of the file.

| Answer | When to choose it |
|---|---|
| “Ellipsoidal heights” (selected when the dialog opens) | The Z values are measured above the ellipsoid, like the heights of the rational polynomial coefficients (RPC) of the images, or those of a GNSS (satellite navigation) receiver without a geoid correction |
| “Heights above sea level (EGM2008)” | The Z values are heights above sea level, like those of maps |
| “Do not use the heights of the file: use those of the terrain” | You do not know the system of the Z values, or the Z values are not reliable |

### Change the heights of a layer

1. Right-click the layer row.
2. Select “Heights”.
3. Choose “From the file: ellipsoidal”, “From the file: EGM2008”, or “From the terrain”. The first two
   options do not appear for a layer without Z, or for a layer without a vertical system whose Z values are
   all 0.

EGM2008 heights need the geoid grid (933 MB). If the grid is not downloaded, StereoSat shows the “EGM2008
geoid grid not downloaded” dialog, which offers to download it. You can also download the grid in the
[“Geoid”](configuracion/geoide.md) section of Settings.

### Terrain heights

When a layer uses terrain heights, StereoSat calculates the height of each point as follows:

1. StereoSat takes the height of the first loaded
   [digital surface model](modelos-digitales-de-superficies.md) (DSM, a grid of heights) that has a height at
   that point.
2. Where no DSM has a height, StereoSat calculates the height by image matching, that is, by finding the same
   terrain detail in both images.

Image matching can take several minutes. The layer appears gradually and the row shows a circle that fills as
the computation progresses. Hover over the circle to see the percentage.
StereoSat computes the layers one at a time; the waiting layers show “waiting to compute heights…”. To use the
heights of a DSM without waiting for image matching, load a DSM of the area: StereoSat uses its heights. Where
StereoSat obtains no height, the line is interrupted.

When image matching starts, StereoSat shows the “Computing the heights of the vectors” message at most once
per loaded file:

> StereoSat is computing, from the two images, the heights of “file name” that no loaded DSM provides. The vectors appear gradually. If you load a DSM of the area, StereoSat uses its heights instead.

Close the message with “×”.

## Search layers and show or hide them all at once

Above the list of layers there is a search box and two buttons:

| Item | Action |
|---|---|
| “Search layers” | Keeps in the list only the layers whose name contains the text you type, ignoring case and accents, and expands the nodes of the files that contain those layers. Searching does not show or hide any layer in the image |
| “All” | Selects the checkboxes of all the layers in the list, including those in files whose nodes are collapsed, and the checkboxes of their files |
| “None” | Clears the checkboxes of all the layers in the list. Does not change the file checkboxes |

“All” and “None” do not change the layers that the search has left out of the list. For example, to see only
the contour lines:

1. Clear the text in “Search layers” and click “None”.
2. In “Search layers”, type part of the name of the contour layers, such as `contour`.
3. Click “All”.

To see the complete list again, clear the text in the box. Each node returns to its expanded or collapsed
state from before the search.

## File row

The files appear below the images and above the DSMs, in the order they were loaded.

| Item | Action |
|---|---|
| Arrow | Expands or collapses the node to show or hide its list of layers |
| Checkbox (“Show or hide the checked layers in this file”) | Shows or hides the file's checked layers in the image. Does not change the layer checkboxes |
| Name | File name. Hover over the name to see the file path |
| Status | Number of checked layers and, if any visible layer cannot be drawn, the reason or the number of layers with warnings |
| Circle | Progress of the computation of the file's visible layers. Spins while progress is at 0% and fills from 1% onwards. Disappears when computation is complete |
| “×” (“Remove file”) | Removes the file from the panel; does not delete it from disk |
| Context menu: “Zoom extents” | Fits the view to the file's visible layers that are computed and have some part inside the pair |
| Context menu: “Show all layers of this file” | Selects the checkboxes of all the file's layers and the file checkbox |
| Context menu: “Hide all layers of this file” | Clears the checkboxes of all the file's layers |
| Context menu: “Remove all layers of this file” | Removes the file from the panel, like “×” |
| Context menu: “Properties…” | Opens the file properties dialog (see [File or layer properties](#file-or-layer-properties)) |
| Double-click on the row | Runs “Zoom extents” |

## Layer row

For StereoSat to draw a layer, both the layer's checkbox and its file's checkbox must be selected. The first layer in
the list is drawn on top of the others.

| Item | Action |
|---|---|
| Checkbox (“Show or hide the layer”) | Shows or hides the layer; the layer remains loaded |
| Color square (“Layer color”) | Opens the color picker |
| Name | Name of the GeoPackage table. Hover over the name to see the file path, the CRS, the number of features, and the number of vertices without height. If StereoSat chose among several datum (geodetic reference system) transformations, the chosen one is also shown |
| Status | Number of features, CRS, height type, and, if the layer is not drawn, the reason |
| Circle | Spins while reading or computation of the layer is pending or StereoSat is reading it, and fills as computation progresses. Disappears when StereoSat finishes computing the layer. An unchecked layer with pending reading or computation has no circle |
| “×” (“Remove layer”) | Removes the layer; does not delete the file |
| Context menu: “Zoom to layer” | Fits the view to the layer; enabled when the layer is computed and has some part inside the pair |
| Context menu: “Go to the first geometry in this layer” | Places the cursor on the first geometry of the layer, in file order, that StereoSat draws inside both images of the pair. Does not change the scale |
| Context menu: “Go to the last geometry in this layer” | Places the cursor on the last geometry of the layer, in file order, that StereoSat draws inside both images of the pair. Does not change the scale |
| Context menu: “Color…” | Opens the color picker |
| Context menu: “Heights” | Chooses where the heights used to draw the layer come from |
| Context menu: “Properties…” | Opens the layer properties dialog |
| Double-click on the row | Runs “Zoom to layer” |

“Go to the first geometry in this layer” and “Go to the last geometry in this layer” are enabled when the layer is
computed, including heights from image matching if needed, and has some part inside the pair. StereoSat skips geometries
without height because it does not draw them.

StereoSat does not save the visibility, the color, or the chosen heights when you close it.

## File or layer properties

1. Right-click the file or layer row.
2. Select “Properties…”.

The dialog shows:

- the file path;
- the CRS;
- the number of features, and how many geometries are points, lines, or polygons;
- the height type StereoSat uses;
- the minimum and maximum X, Y, and Z coordinates of the geometries in the file or layer. If the CRS is geographic, the dialog shows
  longitude and latitude in degrees.

For a file, the dialog also shows the number of layers and how many are checked. If the layers use several CRSs,
the dialog shows the minimum and maximum coordinates for each CRS separately.

StereoSat reads the whole file to calculate the minimum and maximum coordinates. If the file is large, the dialog
shows “Reading the file…” until StereoSat finishes reading it. You can close the dialog without waiting.

## Color and thickness

StereoSat takes the color, the line thickness, and the point size from the default style that the GeoPackage
stores for the layer (`layer_styles` table, in SLD, Styled Layer Descriptor, format). If the file does not
specify a color, StereoSat assigns one of five colors. If the file does not specify the thickness or the size
in pixels, StereoSat uses lines of 2 pixels and points of 7 pixels. The line thickness ranges from 1 to 10
pixels and the point size from 3 to 32 pixels, both limits included.

To change the color, click the color square of the row and choose another one. You cannot change the
thickness in StereoSat.

With the “Anaglyph” layout, StereoSat draws the red and green components of the color for the left eye and
the green and blue components for the right eye. Pure red is drawn only for the left eye, and pure blue only
for the right eye. White is drawn for both eyes.

## If the layer is not visible

Make sure both the layer checkbox and its file's checkbox are selected, and read the status in the layer row. If the
layer is not in the list, expand its file's node and clear the text in “Search layers”.

| Row status | Cause | Solution |
|---|---|---|
| “needs a stereo pair” | No pair is open | Open a pair (see [“Layers” panel](panel-capas.md)) |
| “waiting…”, “waiting to compute heights…”, or a progress circle | StereoSat has not finished reading or computing the layer | Wait |
| “outside the pair” | The layer has no geometries in the area of the images | Open a pair of the area of the layer, or check the CRS of the file |
| “no heights: load a DSM” | The layer needs terrain heights and StereoSat cannot obtain them | Load a DSM of the area |
| “heights not compatible with the pair” | StereoSat cannot convert the heights to the vertical system of the pair | Choose “From the terrain” in “Heights” |
| “grid not downloaded” | The layer uses EGM2008 heights and the geoid grid is missing | Download the grid in [“Geoid”](configuracion/geoide.md) |
| “could not be calculated” | The computation of the layer failed | Hover over the row to read the detail |
| “not drawn: vector limit reached” | The visible layers exceed the maximum number of segments that StereoSat draws | Hide or remove other layers |

The row can also show “partially drawn: vector limit reached”, “partially drawn: not enough graphics memory”,
“N features omitted” (geometries that StereoSat cannot read or does not support), and “N vertices without
height”.

Problems with the file do not appear in the row, but in the “The vectors could not be loaded” dialog:

| Reason in the dialog | Solution |
|---|---|
| “is locked by another program” | Close that program or wait for it to finish, and add the file again |
| “it does not define its coordinate reference system” | Assign a CRS to the layer with the program that created the file |
| “its coordinate reference system is not supported” | Convert the layer to a CRS that StereoSat supports |
| “is not a GeoPackage”, “can't be opened as a GeoPackage”, or “can't be read” | Check that the file is a GeoPackage and that you have permission to read it |
| “has no vector layers” | Choose a file with geometry tables |
