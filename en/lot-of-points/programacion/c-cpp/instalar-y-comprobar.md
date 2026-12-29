# Install and check a DLL
<!-- id: lot-of-points-sdk-instalar -->
<!-- origen: 15dd66264343eadfa3e61d583102b30d34df7155 -->

Lot Of Points 1.0.35 loads an extension dynamic-link library (DLL) that exports `lop_register_extension` and is compiled with version 0.11 or 0.10 of the software development kit (SDK).

If you have a DLL compiled with SDK 0.2, which exports `lop_register_commands`, Lot Of Points does not load it and writes to **Output** the warning “declara sus comandos con lop_register_commands, de la version 0.2 del SDK, que esta version no carga”.

## Install

1. Compile the DLL for 64-bit Windows.
2. Close Lot Of Points before replacing a loaded DLL.
3. Create `%AppData%\lop\algorithms` if the folder does not exist.
4. Copy the DLL and its dependencies into that folder.
5. Open Lot Of Points.

Lot Of Points searches for each DLL's dependencies with the Windows loading options that include the DLL's folder and the default system directories. The program loads the DLLs in `%AppData%\lop\algorithms` first, then those in the installation's `algorithms` and then those of the extensions installed from the store, in alphabetical order within each folder. The first valid declaration of a command identifier takes priority.

## Check

1. Open **Settings** and select **Extensions**.
2. Check that the extension and its commands are enabled.
3. Check the buttons on the declared tabs.
4. Open a cloud that meets the command requirements.
5. Launch the command and read **Output** and, if the command starts a task, the **Background tasks** pane.
6. Click **Undo** on the title bar if the command has committed an edit and you want to undo it.

The **Utilities** section of `lop_examples.dll` appears on **Visualization**, **Selection** and **Point classification**. A button enabled in the manager can be disabled in the ribbon by the `LOP_REQUIRES_*` requirements.

## If the DLL does not appear

1. Check the file location and its 64-bit architecture.
2. Check that the DLL exports `lop_register_extension` without name decoration.
3. Check that the function returns `LOP_OK` with the SDK version of its header and declares at least one valid command, pane or dialog box.
4. Read the warnings in **Output**.

To inspect the exports, run `dumpbin /exports mi_dll.dll` in an environment that has that tool. In C++, use `LOP_SDK_EXTENSION` as explained on the [C++ page](cpp.md).

Warnings have the “Extensions:” prefix and the file path. The program writes some warnings without accents; these fragments reproduce their text:

| Warning fragment | Cause |
|---|---|
| `no se puede cargar (error 126)` | Windows cannot find a dependency. |
| `no se puede cargar (error 193)` | Windows rejects the executable format; check its architecture. |
| `declara sus comandos con lop_register_commands, de la version 0.2 del SDK, que esta version no carga` | The DLL was compiled with SDK 0.2; compile it with SDK 0.11. |
| `declara algoritmos por teselas con lop_register, que esta version no carga` | Its commands must be declared with `lop_register_extension` and call `process_tiles`. |
| `lop_register_extension ha fallado al registrar los comandos con las versiones 0.11 y 0.10 del SDK` | The function returns a value other than `LOP_OK` with both versions, for example because the DLL was compiled with another SDK version. |
| `declara comandos, paneles, cuadros de dialogo, paneles de comando o disposiciones de cuadros del visor de realidad virtual con un array nulo` | A count of `lop_extension` is greater than 0 and its array is null. |
| `ya esta declarado, en esta DLL o en otra` | A command identifier is duplicated. |
| `un comando le falta el id o el nombre` | The declaration has no `id` or `name`. |
| `declara a la vez existing_tab_id y new_tab_title` | The declaration specifies two tabs. |
| `no tiene create, on_event o destroy` | One of the three command functions is missing. |
| `no tiene id, titulo o XAML` | A pane lacks one of those data. |

The warnings for other rejected declarations name the affected command, pane, dialog box or entry and give the reason.

A DLL that exports none of `lop_register_extension`, `lop_register_commands` and `lop_register` is treated as a dependency and produces no warning.

If the extension appears but a command button is missing, check the manager switches and the declared tab. A command without a tab has no button. The program warns if `existing_tab_id` names a tab that does not exist or a contextual tab.

## If processing fails

Read in **Output** the reason logged by `process_tiles`. The command chooses the clouds; the function does not automatically skip an invalid cloud in the requested list. Processing fails if a cloud is not open, lacks a requested attribute or does not meet the editing conditions. Read-only mode requires neither an edit log nor original indices.

If the index of each point in the original file is missing, regenerate the level of detail: close the local cloud, delete its cache folder and open the original. For a remote cloud, prepare and publish the level of detail again with Lot Of Points Studio; deleting the downloaded cache does not add attributes to the published data.
