# Getting started
<!-- id: lot-of-points-primeros-pasos -->
<!-- origen: 1e159116db66316ba521d24bfc154869bab203e8 -->

Lot Of Points includes a guided tutorial. The tutorial shows a box that points to an element of the window and explains the action you have to perform with that element. The box can show the **Next**, **Skip this step**, **Finish** and **Exit the tutorial** buttons.

## Start the tutorial

Lot Of Points starts the initial tutorial automatically the first time it runs. The initial tutorial appears again at subsequent startups until you reach the last step or click **Exit the tutorial**.

To start a tutorial at another time:

1. Click the "?" button in the title bar, which has the tooltip **Tutorials**.
2. Choose a menu entry.

| Menu entry | What it does |
|---|---|
| **Getting started tutorial** | Starts the initial tutorial from the first step. |
| **Tour of the selected tab** | Explains buttons and controls of the selected tab of the ribbon (the bar of tabs and buttons). The [Visualization](pestanas/visualizacion/README.md), [Drawing](pestanas/dibujar/README.md) and [Selection](pestanas/seleccion/README.md) tabs have a tour. On the other tabs, the status bar states that the tab has no tour. If no cloud is open, the tour begins with the steps that open a cloud. |
| **Tour of the panels** | Explains each panel and the buttons in the title bar. |

The initial tutorial covers these topics:

1. Opening the **Layers** pane.
2. Opening the sample clouds.
3. The owner of the sample data.
4. The configured mouse gestures.
5. The **Settings** window.
6. **Zoom extents**, the color of the points and the appearance of the points.
7. The "?" button and the help key.

The tutorial skips the steps that open the sample clouds if a cloud is already open.

## Sample data

The sample catalog is a `.json` file with the list of the sample point clouds published on Azure, the Microsoft cloud service. Each cloud of a catalog can declare an owner. If the sample catalog declares an owner for a cloud, the data of that cloud belong to the declared owner.

Below the name of the cloud, the **Layers** pane shows "Owner:" followed by the name of the owner. If the catalog declares the address of the owner's page, "Owner:" and the name of the owner form a link to that page.

## Open a cloud from your computer

1. Show the **Layers** pane.
2. Click **Open point clouds or vector layers**.
3. Choose the file.

The [Introduction](introduccion.md) page lists the formats you can open.

## Open clouds from Azure

1. Show the **Layers** pane.
2. Click **Add remote point clouds (Azure)**.
3. Type the path or the URL (web address) of the catalog. The box shows the address of the sample catalog if you have not opened any catalog yet or if a tutorial is in progress.
4. Click **OK**.

Lot Of Points adds to the **Layers** pane the clouds of the catalog that are not open yet.

## Move the camera with the mouse

These are the default actions when the camera is not inside a spherical photo:

| Gesture | Action |
|---|---|
| Drag with the left button | [Orbit](pestanas/visualizacion/orbitar.md) around the point of the cloud where the drag starts. |
| Drag with the middle button | [Rotate the camera](pestanas/visualizacion/rotar-la-camara.md) without moving the camera. |
| Drag with the right button | [Move the camera](pestanas/visualizacion/desplazar-la-camara.md). |
| Double-click with the left button | [Move the camera to the target](pestanas/visualizacion/desplazar-la-camara-al-objetivo.md): the point or spherical photo that is pointed at. |
| Turn the wheel | Move the camera closer to or farther from the point under the cursor. |
| `Ctrl` and turn the wheel | Change the field of view. |

The `W` and `S` keys move the camera forward and backward. The `A` and `D` keys move the camera sideways.

You can change the actions of the mouse buttons in the **Mouse** section of the [Settings](configuracion.md) window.

## Run a command by name

Press `Enter` when the active command does not use that key. Lot Of Points opens the command box, where you can search for and run a command, including the commands that have no button.

## Save a view

The **Save view** button saves to a `.lopview` file the open layers, the camera position and the display settings. The **Open view** button replaces the current layers with the layers of the file.

A saved view of the sample data contains the address of the sample catalog and the camera position. If the sample catalog changes, Lot Of Points may fail to open the clouds when you open the saved view, or the camera may point at an area with no points.

## Open the help of a command

The help key opens in the browser the help page of the active command. With no active command, the help key opens the page of the selected tab. The default key is `F1`, without `Ctrl`, `Alt` or `Shift`. You can change the key in the **Keyboard shortcuts** section of the [Settings](configuracion.md) window.
