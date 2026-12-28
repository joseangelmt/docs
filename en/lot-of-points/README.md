# Lot Of Points
<!-- id: lot-of-points -->
<!-- origen: 4f4a535a2dbbbc123b1b7f4e72a0ecdf61a2f3c0 -->

![Lot Of Points icon](../images/lot-of-points-icono.png){width=128}

**Lot Of Points** is a point cloud viewer and editor for Windows. It lets you explore a cloud in three dimensions, view its accompanying spherical photographs and measure its points. You can open several clouds in the same view and combine them with GeoPackage vector layers to draw on them.

Start in the **Layers** panel, where you can open local files and clouds published on Azure with [Lot Of Points Studio](../lot-of-points-studio/README.md). After opening clouds, you can adjust how points are displayed, zoom to an area of interest or save a view to return to it. The [introduction](introduccion.md) explains how to open clouds, adjust their display and save views, and introduces navigation, measurement and editing tools.

To correct a cloud, select a region or use the points selected by a command and apply Delete, Classify or Isolate. Lot Of Points saves edits separately from the original and supports undo. [**Export cloud**](introduccion.md#export-cloud) writes the cloud with its edits to a LAS, LAZ or E57 file (point cloud interchange formats), also if the cloud is remote and its catalog allows exporting it. Edits to remote clouds are stored on the user's computer.

[Tile-based commands](algoritmos/README.md) can query clouds, change classifications or delete points. Each command chooses the clouds and can also process hidden ones. The [extension manager](gestor-de-extensiones.md) lets you enable installed commands.

Lot Of Points also provides [programming](programacion/README.md) tools. The [Python](programacion/python/README.md) panel lets you write scripts that control the viewer and run its commands; the [C and C++](programacion/c-cpp/README.md) software development kit (SDK) and Python commands let you request points, select points, process tiles and load GeoPackage layers.

## Computer licenses

The **Licenses** page in **Settings** registers the computer with a lotofpoints.xyz account through the lotofpoints.xyz licensing system. The program displays a code and opens the activation page in the browser so the user can approve or deny the computer's registration. Registration continues if Settings is closed; if the user reopens **Settings** during registration, they can cancel it from that window.

The page shows the authorization status, key provider and each module's license type (purchase, rental or trial), use end date and support end date. **My licenses on lotofpoints.xyz** opens the account's licenses in the browser. Authorization is bound to a nonexportable signing key on the computer, created in the Trusted Platform Module (TPM) or, if that provider is unavailable, in the Windows software key store.

The program saves the authorization credential in `%LOCALAPPDATA%\lop\argos\token.jwt` and uses `reloj.json` to store the signed time record. The credential expires at the end of the license revalidation period, 30 days by default. Its expiration date determines how long the program can be used offline. The program requests renewal when less than a third of the credential's validity period remains. If the credential has expired or time must be synchronized with the licensing server, the program retries renewal every 5 minutes.

Authorization requires time synchronization with the licensing server if there is no valid time record or if the estimated server time is more than 5 minutes earlier than the stored minimum time. If a Windows clock error of more than 5 minutes present when the credential was received is corrected, authorization may continue to require time synchronization with the licensing server until the next credential renewal.

## Create a support ticket

1. Open **Settings** > **About** and note the Lot Of Points version.
2. Click the **Create support ticket** button on the title bar, to the left of the “?” button. Lot Of Points opens the lotofpoints.xyz page for creating tickets in the browser.
3. Sign in with your lotofpoints.xyz account if the page prompts you to.
4. In the list, choose **Lot Of Points** or the extension that has the problem. Digi21 answers Lot Of Points tickets; the developer of an extension answers the tickets for that extension.
5. Enter the subject, describe the problem and include the Lot Of Points version. You can attach screenshots and the files with which the program fails.
6. Create the ticket with the button at the end of the form.

The command box also contains **Create support ticket**. The virtual reality headset menu does not contain **Create support ticket**. If Windows cannot open the browser, Lot Of Points shows the page address.

## About

**About**, in **Settings**, shows the version of the EPSG (*European Petroleum Survey Group*) dataset, its attribution, links to epsg.org and its terms of use, and the warranty disclaimer. The text states that the application does not charge for EPSG data. Credits include Digi21.WinUI.CrsPicker, Digi21.CrsKit.Interop, crskit and SQLite.
