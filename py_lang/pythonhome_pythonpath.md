# PYTHON_HOME SETTING

The PYTHONHOME environment variable tells the Python interpreter where to locate its standard libraries. In most standard installations, you do not need to set this variable manually because Python automatically finds its libraries relative to its executable.

## How PYTHONHOME Works

* **Single path format.** You can point PYTHONHOME to a single root directory where Python is installed. Python will look for both platform-independent libraries (prefix) and platform-specific binaries (exec_prefix) inside that folder.
* **Dual path format.** If your standard libraries and compiled extension modules live in separate locations, set PYTHONHOME using the format prefix:exec_prefix on macOS/Linux or prefix;exec_prefix on Windows.
* **When to avoid setting it.** Setting PYTHONHOME globally often breaks virtual environments (venv or conda) and multiple Python versions by forcing them to load the wrong standard library.

## How to Set PYTHONHOME by Operating System

## Windows

1. **Open Environment Variables.** Press the Windows key, type Edit the system environment variables, and open the control panel.
2. **Access the menu.** Click the Environment Variables button near the bottom of the window.
3. **Create the variable.** Under User variables or System variables, click New.
4. **Enter the details.** Set the Variable name to PYTHONHOME and the Variable value to your Python root folder (for example, C:\Users\YourName\AppData\Local\Programs\Python\Python312).
5. **Save and restart.** Click OK on all windows and restart your terminal or IDE to apply the change.

To set it temporarily in a single terminal session:

• Command Prompt: set PYTHONHOME=C:\Path\To\Python
• PowerShell: $env:PYTHONHOME="C:\Path\To\Python"

macOS and Linux

1. **Find your Python prefix.** Run python3 -c "import sys; print(sys.prefix)" in your terminal to get the exact installation path.
2. **Set it temporarily.** Run export PYTHONHOME="/path/to/python" in your current terminal session.
3. **Set it permanently.** Add that exact export PYTHONHOME=... line to your shell configuration file (~/.zshrc on modern macOS, or ~/.bashrc on most Linux distributions), then run source ~/.zshrc (or ~/.bashrc).

## Common Confusion: PYTHONHOME vs. PYTHONPATH

Developers frequently confuse these two variables when troubleshooting import errors or terminal issues.

| Variable | Purpose | Typical Value Example |
| --- | --- | --- |
| PYTHONHOME | Points to the core Python installation and built-in standard library. | /usr/local/python3 or C:\Python312 |
| PYTHONPATH | Adds extra directories where Python looks for your custom modules and third-party packages. | /Users/name/my_project/src |

If you are trying to run python from any folder in your terminal, you should add the Python folder to your system PATH variable rather than setting PYTHONHOME. If you are trying to fix a ModuleNotFoundError for your own scripts, use PYTHONPATH instead.

---

Fatal Python error: initfsencoding: unable to load the file system codec ModuleNotFoundError: No module named 'encodings'

This error means Python cannot locate its standard library directory during startup, usually because PYTHONHOME or PYTHONPATH environment variables point to a wrong or outdated Python folder, or your virtual environment is broken. Unlike standard module errors, encodings is a core built-in library that cannot be fixed with pip install.

### 1. Quick Check: Identify the Cause

Open your terminal or Command Prompt and run a quick check to see if environment variables are hijacking Python's startup path:

* **Windows (Command Prompt):** Run set PYTHON
* macOS / Linux (Terminal): Run env | grep PYTHON

If PYTHONHOME or PYTHONPATH appears in the output pointing to an old version or another program's bundled Python (such as PostgreSQL/EDB or an old install), that is the cause.

### 2. Fix Conflicting Environment Variables

Users on Stack Overflow agree that misconfigured PYTHONHOME variables are a primary trigger for this error. Removing them allows Python to find its own files automatically.

On Windows:

1. Press the Windows Key, type Environment Variables, and select Edit the system environment variables.
2. Click the Environment Variables... button near the bottom right.
3. Look under both User variables and System variables for PYTHONHOME and PYTHONPATH.
4. Select them and click Delete (back up the path string in a text file first just in case an older software suite relies on it).
5. Click OK to save, then restart your terminal or IDE.

On macOS / Linux:

1. Run unset PYTHONHOME and unset PYTHONPATH in your terminal to test if Python starts normally.
2. If that works, open your shell configuration file (such as ~/.zshrc or ~/.bashrc) and remove any export PYTHONHOME=... or export PYTHONPATH=... lines.

3. Fix Broken Virtual Environments or Embedded Tools

If no environment variables are set, the specific Python installation or virtual environment you are invoking is corrupted or incomplete.

* **Virtual Environments (venv / conda):** If this happens inside a project folder, the virtual environment's link to the base Python installation broke (often after a system Python update). Delete the venv folder and recreate it using your active Python installation (python -m venv venv), then reinstall your requirements.txt.
* **Arduino IDE / PlatformIO:** Embedded boards (like Raspberry Pi Pico/RP2040 or ESP32/ESP8266) bundle their own standalone Python tools. In the Arduino IDE, open Tools > Board > Boards Manager, remove the affected board package, manually delete its leftover folder inside your Arduino15/packages/ directory, and reinstall it.
* **Corrupted System Python:** If running the global python command outside any virtual environment still fails, run the official Python installer again and choose Repair (or uninstall and reinstall it).
