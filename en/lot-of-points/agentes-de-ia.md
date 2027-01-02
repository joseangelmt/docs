# AI agents
<!-- id: lot-of-points-agentes-de-ia -->
<!-- origen: 18610612d3396fd5d6d5edc686372614477b70fb -->

An external artificial intelligence (AI) agent, such as Claude Code, can connect to the MCP (Model Context Protocol) server of Lot Of Points. The agent runs Python code to query and change the open clouds, the selection and the view, and to launch commands. Starting with Lot Of Points 1.0.36, the agent can also create and install Python extensions, read the **Output** panel and request an image of the 3D view.

## Enable the server

1. Click **Settings**, the gear on the title bar.
2. Select **AI assistant** in the side menu.
3. Turn on the **Enabled** switch of the **MCP server** group.
4. Check that the **Output** panel shows “MCP server listening on http://127.0.0.1:4458/mcp”.

Lot Of Points remembers the setting and starts the server each time it opens. The server responds only while the program is open, and it does not use the provider or the API (application programming interface) key configured for the AI assistant.

If **Output** shows “Port 4458 of 127.0.0.1 is in use. The MCP server has not started.”, close the program that uses that port, which may be another instance of Lot Of Points, or type another number in **Port**.

## Connect Claude Code

Install Claude Code on the same computer as Lot Of Points.

1. In the **MCP server** group, click the **Copy** button of **Claude Code**. Lot Of Points copies to the clipboard a command with the configured port and the authentication token, the credential that the server requires:

   ```
   claude mcp add --transport http lop http://127.0.0.1:4458/mcp --header "Authorization: Bearer <token>"
   ```

2. Open a console in the folder where you are going to work with Claude Code.
3. Paste the command and run it. Claude Code saves the server with the name `lop` for that folder only. To use the server from any folder, add `--scope user` at the end of the command.
4. Open Claude Code in that folder and type a request about the open cloud.

## Connect another MCP client

The client must run on the same computer and support the HTTP (Hypertext Transfer Protocol) transport of MCP. Configure the client with these values:

| Item | Value |
|---|---|
| Address | `http://127.0.0.1:4458/mcp`, with the number configured in **Port** |
| Port | The one in **Port**; the default is 4458 |
| Header | `Authorization: Bearer <token>` |

The **Token** card does not show the token. To get the token, click **Copy** in **Claude Code**, paste the command into a text editor and copy the text between `Bearer ` and the closing quotation mark.

The server handles HTTP POST requests. It does not support Server-Sent Events (SSE) or MCP sessions.

## Request an extension

An [extension](gestor-de-extensiones.md) adds commands to the Lot Of Points ribbon.

1. Open Lot Of Points with the server enabled.
2. Describe to the agent the command you need. For example:
   * “Create a Lot Of Points extension with a button that classifies as high vegetation the unclassified points more than 2 meters above the ground”.
   * “Add to Lot Of Points a button that asks me for two points and writes the horizontal distance and the height difference between them in the Output panel”.
3. In Lot Of Points, read the **Install the extension “name”?** dialog box. The text under **Description written by the AI agent:** comes from the agent and may not match what the code does.
4. Click **View the code** and review the code. **Back** shows the description again.
5. Click **Install** to accept the extension or **Cancel** to reject it.

> **Warning:** the extension is Python code that runs with the permissions of your Windows account, when it is installed and whenever Lot Of Points starts while the extension is enabled. Review the code before you click **Install**.

Lot Of Points asks for this confirmation on every installation, even if **Confirm dangerous operations** is off. The commands of an installed extension do not ask for confirmation of dangerous operations, not even when the agent launches them.

If the extension replaces another one with the same file name, the dialog box says so. If the replaced extension is disabled, the dialog box also warns that the installation enables the new version.

The commands appear on the ribbon without restarting, except those you have disabled in **Extensions**. The panels and dialog boxes of an extension appear or are updated when you restart Lot Of Points.

If the extension needs packages that Lot Of Points does not include, see [Python packages](programacion/python/paquetes.md).

## Extension file

Lot Of Points saves each extension installed by an agent in a `.py` file in `%AppData%\lop\commands`. The agent chooses the name, which starts with a letter and contains lowercase unaccented letters, digits and underscores.

To change an extension, ask the agent for the change; the agent installs the new version with the same file name. To edit the extension file by hand:

1. Open the file with a text editor.
2. Save your changes.
3. Restart Lot Of Points.

If the agent installs an extension with the same file name, the installation replaces your changes.

To disable an extension:

1. Click **Settings**, the gear on the title bar.
2. Select **Extensions** in the side menu.
3. Turn off the **Enabled** switch of the extension file.

To delete an extension:

1. Close Lot Of Points.
2. Delete the `.py` file of the extension.
3. Open Lot Of Points.

## If the installation fails

The installation fails if the script does not load or if a command identifier (ID) is repeated. In that case, Lot Of Points restores the previous version of the file or, if the extension is new, deletes the file. The **Output** panel shows the reason, and the agent receives the errors, which it can use to correct the code and request another installation.

If you change or delete the file while Lot Of Points is loading it, the program does not undo your change. When there was a previous version, Lot Of Points keeps it in a file ending in `.previous` and shows its path in **Output**.

If Lot Of Points cannot restore or delete the file, or closes before finishing the installation, it tries to undo the installation at the next startup.

## Loading time limits

The limits apply when an extension is installed, not when Lot Of Points starts:

| Time | What happens |
|---|---|
| 60 seconds from when the script starts running | Lot Of Points requests an interruption of the code that the script runs while loading. |
| Up to 60 more seconds | If the script is importing a library, the interruption is postponed. |
| 150 seconds from when the extensions start loading | If the load has not finished, the installation fails. |

Lot Of Points cannot interrupt a call blocked in native code, such as a library call that does not return. When the installation fails at 150 seconds:

1. Wait for the load to finish. Lot Of Points then undoes the installation.
2. If the load does not finish, close Lot Of Points and open it again. The program undoes the installation before loading the extensions.

Lot Of Points rejects other installations while the load remains blocked. If an interruption arrives while the script is importing a library, you may have to restart Lot Of Points.

If an extension that is already installed blocks the load when the program starts, wait until at least 60 seconds have elapsed since the extension started loading, close Lot Of Points and open it again. The program [does not load that extension](gestor-de-extensiones.md#extensions-whose-last-load-did-not-finish).

In a session [opened without extensions](gestor-de-extensiones.md#open-lot-of-points-without-extensions), Lot Of Points does not install the extensions that the agent requests.

## Security

* The server is disabled by default.
* The server only accepts connections from the computer itself (`127.0.0.1`) and rejects requests sent by web pages from other sites.
* Every request must include the token. Any program that has the token can use the server tools, so do not publish or share the token.

With **Confirm dangerous operations** on, Lot Of Points asks for confirmation in the **Lot Of Points: security confirmation** dialog box before running agent code that deletes or classifies points, writes or deletes files, runs programs or accesses the network. The program detects these operations by their names in the code, so it does not detect every way of calling them. If you click **Allow the Python scripts and downloads that the assistant requests without further confirmation during this conversation**, the permission of the external agent lasts until the server stops.

When the agent requests an image of the 3D view with `capture_view`, Lot Of Points asks for permission in the **Lot Of Points: security confirmation** dialog box. It asks for every capture, even if **Confirm dangerous operations** is off. The image shows the view as it is displayed at the time of the capture, with a maximum of 1600 pixels on its longer side. The agent can send the image to its AI provider. Lot Of Points does not save the image to any file.

Starting with Lot Of Points 1.0.36, if an external agent asks for permission and the Lot Of Points window that shows the permission dialog box is not the active window, the button of that window on the Windows taskbar flashes until you activate the window.

Starting with version 1.0.36, the assistant in the **AI chat** panel of Lot Of Points can also capture the 3D view. The assistant asks for permission to send images of the 3D view the first time it captures the view in each conversation. For each image captured by the assistant, Lot Of Points adds the line “Image of the view captured for sending to *recipient*” to the **AI chat** panel. The recipient is the AI provider followed, in parentheses, by the server name in the provider’s address, for example “Claude (api.anthropic.com)”. When an external agent requests a capture of the 3D view, Lot Of Points asks for permission for that capture and does not add a message to the **AI chat** panel.

To regenerate the token:

1. Open **Settings** > **AI assistant**.
2. Click **Regenerate** in **Token**. Lot Of Points restarts the server, which rejects the previous token.
3. Open a console in the folder where you registered the server and run `claude mcp remove lop`.
4. Click **Copy** in **Claude Code** and run the new command. If you use another client, change its token.

## Tools available to the agent

| Tool | What it does |
|---|---|
| `run_python` | Runs Python code in the Lot Of Points interpreter and returns what it prints and the errors. |
| `list_commands` | Lists the commands with their ID, caption, origin, whether they can run now and their help page. Starting with version 1.0.36, it also reports the extensions that Lot Of Points has not loaded because their last loading did not finish, except those that you have disabled. |
| `get_api_reference` | Returns the reference of the Python API of the running program. |
| `install_extension_script` | Installs a Python extension, with your confirmation, and loads it without restarting. Starting with version 1.0.36. |
| `read_output` | Returns the last lines of the **Output** panel. Starting with version 1.0.36. |
| `capture_view` | Returns an image of the 3D view, with your permission. Starting with version 1.0.36. |
| `list_sdk_examples` | Lists the files of the official software development kit (SDK) examples. |
| `read_sdk_example` | Returns the text of one file of the examples. |
| `search_sdk_examples` | Searches for a text in the examples. |

The three example tools are available only if **Consult the software development kit (SDK) examples** is on when the server starts.
