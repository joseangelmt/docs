# Extension manager
<!-- id: lot-of-points-gestor-de-extensiones -->
<!-- origen: a93c2a7e1e0d0730d73ae4e73b5e904af5ce868a -->

Extensions add commands to Lot Of Points through dynamic-link libraries (DLLs) or Python files. A command can request points, select points or [process clouds by tiles](algoritmos/README.md). The manager lets you enable or disable each extension and its commands.

## Open the manager

1. Click **Settings**, the gear on the title bar.
2. Select **Extensions** in the side menu.

The page appears when there are commands from installed extensions and, starting with Lot Of Points 1.0.36, also without extensions, because it contains the [Python packages folder](programacion/python/paquetes.md#choose-the-packages-folder) setting. The manager groups commands by file and shows an **Enabled** switch and a switch for each command. Disabling an extension removes all its buttons; disabling a command removes that button. Command controls remain disabled while the extension is disabled.

The program applies changes without restarting and rebuilds the affected tabs. Lot Of Points keeps a command's DLL loaded while that command runs. A running Python command retains the global variables of its loaded file.

## Install extensions

To install a DLL:

1. Close Lot Of Points.
2. Create `%AppData%\lop\algorithms` if the folder does not exist.
3. Copy the DLL and its dependencies into that folder.
4. Open Lot Of Points.

The program searches that folder first, then `algorithms` in its installation. It loads DLLs alphabetically within each folder. DLLs must export `lop_register_extension`; Lot Of Points does not load extensions that export only `lop_register_commands` or `lop_register`. See [Install and check a DLL](programacion/c-cpp/instalar-y-comprobar.md).

To install Python commands:

1. Create `%AppData%\lop\commands` if the folder does not exist.
2. Copy the `.py` files and their icons into that folder.
3. Restart Lot Of Points.

The program loads enabled files on a background thread and adds their commands after the DLL commands. Python commands declaring the same section on the same tab share that section. See [Python](programacion/python/README.md).

## Extension store

The lotofpoints.xyz store publishes extensions from Digi21 and other developers. Digi21 reviews each version before publishing it. You do not need to register the computer to browse the catalog or to install a free extension. To install a paid extension or request a demo, the computer must be registered with a lotofpoints.xyz account (**Settings** > **Licenses** > **Activate this computer**). If the computer is not registered, Lot Of Points offers to activate it when you click **Install** on a paid extension or **Request a demo**.

1. Click the **Store** tab on the right edge of the main window to show the **Store** panel. You cannot close the panel; if you move it, the program keeps its position. The panel lists the extensions under **Installed** and **Available**.
2. Select an extension. The selected extension's details appear inside the panel, with the **Details**, **Instructions** and **What's new** tabs.
3. Click **Install** in the extension's row or in its details and confirm the installation. The button is called **Install version X** when the extension is already installed or version X is not the latest one in the catalog.
4. Close and reopen Lot Of Points. The program loads installed extensions at startup.

The **Search extensions** box filters both lists by the name, summary, developer and identifier of each extension. Hidden extensions do not appear in the catalog: click **Find with an access code** and type the code or paste the link that the developer sent you. The **Refresh the catalog** button downloads the catalog again.

A paid extension needs a license for its module activated on the computer. Until the store supports payments, the **Request a demo** button in the extension details creates a trial license for the computer if the extension offers one. Each account and each computer can have one trial of each module. The computer's licenses appear in **Settings** > **Licenses** and on the **My licenses** page of lotofpoints.xyz.

Lot Of Points stores each installed version in `%LocalAppData%\lop\extensions\<extensión>\<versión>`. At each startup, Lot Of Points checks the lotofpoints.xyz signature of each version's manifest and the cryptographic hash of every file, and does not load a version with modified, added or deleted files. For each extension, the program loads the newest verified version that supports the installed Lot Of Points version and that Digi21 has not withdrawn from the store.

A purchase permits use of extension versions published up to the end date of the support included in that purchase. If support ended before the installed version was published, the program does not show that version's command buttons.

**Uninstall** deletes all installed versions of the extension. If Lot Of Points has files from the extension loaded, it deletes them at the next startup.

## Enabling and configuration

New extensions are enabled. The program remembers disabled extensions and commands. Each extension is identified by its filename; keeping that name preserves its state when updating. At startup, the program removes settings for extensions that no longer exist in its folders.

A command enabled in the manager can have a disabled button if its declared requirements are not met. For example, a command requiring a visible cloud cannot start when all clouds are hidden. Built-in command buttons that require a document are disabled when no cloud is open.

## Extensions whose last load did not finish

Starting with Lot Of Points 1.0.36, if Lot Of Points closes while it is loading an extension (a Python script, a DLL or an extension from the store), at the next startup it does not load that extension and continues loading the other enabled extensions. The exception is when you close the window before the load has lasted 60 seconds and no unexpected error has occurred: in that case, the program loads the extension again.

The program shows this text in a notice in the main window and, at every startup, in the **Output** panel. In the text, *name* is the name of the extension file or, for an extension from the store, the name of the extension:

> Lot Of Points did not load the extension *name* because its last loading did not finish. The extension may have failed, or Lot Of Points may have closed at that moment.

If you close the notice, it does not appear again and the extension is still not loaded.

To load the extension again:

1. Click **Load it at the next start** in the notice. If you have closed the notice, open **Settings** > **Extensions** and turn on the extension's **Enabled** switch.
2. Restart Lot Of Points.

If you replace or fix the extension file, Lot Of Points loads it at the next startup without you requesting the load in the notice or enabling the extension in **Settings** > **Extensions**.

## Open Lot Of Points without extensions

Starting with Lot Of Points 1.0.36, if an extension closes the program after it has been loaded, open the program without extensions: Lot Of Points does not detect that case and loads the extension again at every startup.

1. Close Lot Of Points.
2. Hold down the `Ctrl` key while you open Lot Of Points.
3. In the question **Open Lot Of Points without extensions?**, click **Yes**.

In a session started without extensions, Lot Of Points does not load your Python scripts, your DLLs or the extensions from the store. The commands included in Lot Of Points remain available. The program does not save changes to the panel layout.

Opening the program without extensions does not change the settings: at the next startup with extensions, Lot Of Points loads the enabled extensions. If you know which extension closes the program, prevent Lot Of Points from loading it at the next startups. Before you close the session without extensions:

* If the extension is from the store, click **Uninstall** in the **Store** panel.
* If the extension is not from the store, open **Settings** > **Extensions** and turn off the **Enabled** switch of its file.
* If the extension is not from the store and its file does not appear in **Settings** > **Extensions**, delete the file from `%AppData%\lop\commands` or `%AppData%\lop\algorithms`.

## Diagnostics and shutdown

The **Output** panel shows loading problems with the prefix “Extensions:”. Lot Of Points keeps the first valid declaration of each identifier and displays a warning if it finds another declaration with that identifier. Each warning is issued once per session.

Extensions run their calculations in background tasks. When closing Lot Of Points with tasks running, the program asks for confirmation. If you click **Close and cancel the tasks**, the program requests their cancellation and displays “Cancelling the background tasks before closing Lot Of Points…”. The program waits up to 3 seconds for the extension tasks to finish.
