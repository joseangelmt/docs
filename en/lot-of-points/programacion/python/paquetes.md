# Python packages
<!-- id: lot-of-points-paquetes-de-python -->
<!-- origen: c30b02aaa7394d0910a82a140febcdab44554763 -->

Starting with Lot Of Points 1.0.36, Python scripts can import packages that Lot Of Points does not include, such as PyTorch (`torch`). You install packages that Lot Of Points does not include in a folder of your own with pip, the Python package installer, and select that folder in **Settings**. Lot Of Points and the extension store do not download or install packages.

## Included packages

Lot Of Points includes NumPy, SciPy, scikit-learn and ONNX Runtime, in the versions listed in the [Distributed environment](README.md#distributed-environment) section. Lot Of Points also includes the following dependencies of NumPy, SciPy, scikit-learn and ONNX Runtime: joblib 1.6.0, threadpoolctl 3.8.0, narwhals 2.31.0, cloudpickle 3.1.3, flatbuffers 26.12.11, protobuf 7.37.1 and packaging 26.4. You do not have to install the packages included with Lot Of Points.

## Choose the packages folder

1. Click **Settings**, the gear on the title bar.
2. Select **Extensions** in the side menu.
3. In the **Python packages** group, click **Browse...** and select the **Python packages folder**. The folder can be empty.
4. Restart Lot Of Points.

To see the full path of the folder, hold the pointer over the **Python packages folder** box: the path appears in a tooltip.

The scripts of the **Python** panel, the commands of the extensions and the [AI agent](../../agentes-de-ia.md) (artificial intelligence) can import the packages in the folder.

If the folder does not exist or does not respond within 3 seconds when the Python interpreter starts, **Output** shows “The Python packages folder “*folder*” does not exist. Lot Of Points loads scripts without using the Python packages folder.”.

Some packages install `.pth` files in the folder, which are Python path configuration files. The errors of a `.pth` file appear in **Output**, and Lot Of Points uses the folder. If a `.pth` file raises `SystemExit` or `KeyboardInterrupt`, Lot Of Points does not use the folder and **Output** shows “The Python packages folder “*folder*” could not be added. Lot Of Points loads scripts without using the Python packages folder: the file “*.pth file*” raised *exception*”.

> **Warning:** the code of the packages in the folder runs with the permissions of your Windows account. Install in the folder only packages that you trust.

## Install a package in the folder

Lot Of Points does not include pip. Use the pip of a 64-bit Python 3.13 installation.

1. Install 64-bit Python 3.13 from [python.org](https://www.python.org/downloads/windows/).
2. Open PowerShell.
3. Run this command, replacing `D:\PaquetesDeLop` with the path of your folder and `torch` with the name of the package:

   ```powershell
   py -3.13 -m pip install --upgrade --target "D:\PaquetesDeLop" torch
   ```

4. Restart Lot Of Points.

The `--target` option sets the folder in which pip installs the package and its dependencies. The `--upgrade` option replaces the files of a version of the package that is already in the folder.

## Remove the packages folder from Settings

1. Click **Settings** and select **Extensions**.
2. In the **Python packages** group, click **Remove**.
3. Restart Lot Of Points.

The **Remove** button does not delete the folder or its files.

## Which version is used

For each package imported by a script, Lot Of Points searches in the following order and uses the first match for the imported name:

1. The packages that Lot Of Points includes.
2. The folders of the loaded scripts: the folder of the script and those of the other extensions.
3. The Python packages folder.

If a package is both in Lot Of Points and in your folder, Lot Of Points uses the version that it includes. For example, pip can install another version of NumPy in your folder as a dependency of a package. Lot Of Points keeps using its own NumPy, and a package that needs the other version may fail.

A subfolder of the script that contains Python modules needs an `__init__.py` file. If the subfolder does not contain an `__init__.py` file, Python imports, instead of the subfolder, a package with the same name that is in the Python packages folder.

## Declare the packages in a script

Declare the packages that a script needs in a header of comment lines at the top of the file. The header format is that of Python Enhancement Proposal 723 (PEP 723), and its content is TOML 1.0 (*Tom's Obvious, Minimal Language*, a text format for configuration files):

```python
# /// script
# requires-python = ">=3.13"
# dependencies = ["torch>=2.6"]
# ///
import lop


@lop.command("example.torch-version", "PyTorch version", existing_tab_id="lop.tab.view")
class LogTorchVersionCommand(lop.Command):
    def on_start(self):
        import torch

        self.host.log(f"PyTorch {torch.__version__}")
        self.finish()
```

* `dependencies` is the list of packages. Each item has the package name and, if needed, its optional dependency groups (*extras*), version conditions and an environment marker, which is a condition that determines whether the requirement applies. For example, `dependencies = ['requests[socks]>=2.32; sys_platform == "win32"']`. Lot Of Points rejects requirements that contain URL (*Uniform Resource Locator*) addresses. Lot Of Points does not check a package whose marker is not met on 64-bit Windows with Python 3.13, such as `; sys_platform == 'linux'`.
* `requires-python` is optional and states the Python versions that the script supports. Lot Of Points includes Python 3.13.

Lot Of Points reads the header when it loads the command files: those in `%AppData%\lop\commands` and those in the root of each store extension. Lot Of Points does not read the header of the script in the **Python** panel or the headers of the modules that a script imports. Lot Of Points loads a file without a header without checking its packages.

## If a package is missing

If a requirement of the header is not met, Lot Of Points does not run the file, does not create its buttons and writes the reason in **Output**. For example, if `torch` is missing and the packages folder is `D:\PaquetesDeLop`, the reason is:

```text
The extension version_torch.py requires torch>=2.6, which Lot Of Points does not include.
You need 64-bit Python 3.13 (python.org).
Install the required packages in the Python packages folder set in Settings with this command, and restart Lot Of Points:
py -3.13 -m pip install --upgrade --target "D:\PaquetesDeLop" "torch>=2.6"
```

When pip can install the missing package or the required version, the last line of the reason is the pip command. Copy that line, run it in PowerShell and restart Lot Of Points. If you have not selected the folder, the line before the command is “First choose the Python packages folder in Settings > Extensions. Then run this command with the path of that folder, and restart Lot Of Points:”, and the command contains the text “<Python packages folder>” instead of the path.

| Reason | Message in **Output** |
|---|---|
| The version installed in your packages folder does not meet the condition. | “The extension … requires …, and version … is installed in the Python packages folder.” The line “You need 64-bit Python 3.13 (python.org).”, the instruction and the pip command follow, as in the example. |
| Lot Of Points includes a version that does not meet the condition. | “The extension … requires …, and Lot Of Points includes version …. Installing another version with pip has no effect, because Lot Of Points searches for packages in its installation first.” |
| A version that does not meet the condition is in a folder that Lot Of Points searches before the Python packages folder. | “The extension … requires …, and the folder “…” contains version …, which Lot Of Points loads before the one in the Python packages folder.” |
| `requires-python` does not allow Python 3.13. | “The extension … requires Python …, and Lot Of Points includes Python ….” |
| A requirement contains a URL address, or `===` followed by characters that are not accepted. | “The extension … declares “…”. A requirement must name a package and may include optional dependency groups (extras), version conditions and a condition that determines whether it applies (an environment marker). URLs are not allowed.” |
| The header is not valid. | “The “# /// script” header of the extension … is not valid: …” |

In the message of an invalid header, the text after “is not valid:” gives the reason in the language of the interface, such as “the block has no closing “# ///” line, or one of its lines does not start with “#””. If a Python library detects the error, the reason ends with the English text of the library, as in “the header content could not be parsed: …”.

In the **Store** panel, the page of an extension shows “Unmet Python package requirements: …” if your computer does not meet one of the extension's Python package requirements. The warning does not prevent installing the extension. When the page checks a version that is not installed, it does not take into account the packages that the ZIP of that version includes, so the warning may name a package that the extension includes.

Lot Of Points checks the declared packages and the dependencies of the declared *extras*. Lot Of Points does not check the mandatory dependencies of the declared packages: if one is missing, Python shows the error when it imports the package.

## Publish in the store with packages

Write the header in the `.py` files in the root of the ZIP. The [extension store](../publicar-en-la-tienda.md) reads the headers of the root `.py` files and merges the `dependencies` lists from those headers. The extension store does not read files in subfolders: declare in a root file the packages that the modules in the subfolders import.

The store rejects the submission for review in these cases:

* A header is not TOML 1.0, is not closed, is repeated in a file or contains a character that Python treats as a line break, such as a lone carriage return.
* `dependencies` is not a list of strings, or a requirement does not comply with Python Enhancement Proposal 508 (PEP 508).
* A requirement contains a URL address, has an environment marker that Lot Of Points cannot evaluate, or has `===` followed by characters that Lot Of Points does not accept, such as quotation marks or `&`.
* `requires-python` is not a list of version conditions or does not allow any Python 3.13 version, such as `>=3.14` or `==3.12.*`.
* The extension version has a requirement that applies in Lot Of Points and declares a minimum Lot Of Points version earlier than 1.0.36. Set 1.0.36 or later as the minimum version.

The store also rejects the submission if the root `.py` files exceed any of these maximums. A mebibyte (MiB) is 1,048,576 bytes. The first two maximums also apply to `.py` files without a header.

| Item | Maximum allowed |
|---|---|
| Each root `.py` file | 4 MiB |
| All root `.py` files, uncompressed | 16 MiB |
| TOML content of one header | 16,384 characters |
| TOML content of all headers | 65,536 characters |
| `requires-python` and each requirement | 200 characters |
| Distinct requirements | 50 |

The public page on lotofpoints.xyz shows for each version:

* “Requires Python packages that Lot Of Points does not include:”, followed by the requirements for packages that Lot Of Points does not include.
* “Version or optional dependency (“extras”) requirements for Python packages included in Lot Of Points:”, followed by the requirements of included packages that have version conditions or *extras*.

The page does not show the requirements that only name an included package. The store does not install the packages: each user of the extension installs them on their computer with the steps in the [Install a package in the folder](#install-a-package-in-the-folder) section.
