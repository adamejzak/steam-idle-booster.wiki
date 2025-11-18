# Getting Started

This page walks you through the **requirements**, **installation** and **first run** of Steam Idle Booster – both in the CLI version and the GUI.

## System requirements

- **Operating system**:
  - Windows 10/11,
  - Linux (distributions with Python 3.11+).
- **Software**:
  - Installed **Steam** with an active account.
  - **Python 3.11+** (check with `python --version` or `python3 --version`) if you plan to run from source.
- **Python libraries** (installed via `requirements.txt` – source version only):
  - `steam[client]` – Steam client,
  - `requests`,
  - `PySide6` (GUI, for Python `3.12.X` as specified in `requirements.txt`).

> ⚠️ **Security**  
> The `config.json` file stores your login and password in **plain text**. Make sure the project directory is not shared with other users.

---

## Quick start – prebuilt GUI app (.exe, Windows)

**If you are on Windows – this is the recommended way to use the app.**  
The easiest way on Windows is to use the prebuilt **GUI** executable:

1. Go to the [Releases](https://github.com/adamejzak/steam-idle-booster/releases/) page.
2. Download the latest `SteamIdleBooster-win.exe`.
3. Create a dedicated folder, e.g. `C:\Programs\SteamIdleBooster`, and **move** the downloaded `.exe` there.
   - The app creates a `config.json` file and a `.steam_credentials` directory next to the executable, so it is best to keep it in a separate folder.
4. Run `SteamIdleBooster-win.exe`:
   - on first run you will see a window to choose the language and enter your login/password,
   - afterwards you will land in the main GUI window where you can configure games.

> If you are on Windows and do not need the CLI version or source code access, you **do not need to install Python** – the `.exe` from Releases is enough.

If you prefer to run the app from source (including GUI) or you are on Linux/macOS, use the section below.

---

## Installation from source

### 1. Clone the repository

```bash
git clone https://github.com/adamejzak/steam-idle-booster.git
cd steam-idle-booster
```

### 2. Create and activate a virtual environment

**Windows (PowerShell)**:

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

**Linux / macOS (bash)**:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

If installing `PySide6` fails (e.g. on Python 3.13+), you can:

- use the CLI-only version, or
- install `PySide6` with a compatible Python version (e.g. 3.11–3.12).

---

## First run – GUI (from source)

> We assume you have already completed the steps in **Installation from source**, especially `pip install -r requirements.txt`.

1. Navigate to the project directory.
2. Ensure the virtual environment is active and `PySide6` is installed.
3. Start the GUI application:

```bash
python gui_main.py
```

4. On first launch:

   - you will see the **Steam Idle Booster** window with the main panel and settings panel,
   - a dialog appears asking you to:
     - choose a language,
     - provide your Steam login and password,
   - once you finish, you will enter the main window.

5. Click **Start** to begin idling (after adding games in the **Games** tab).

---

## First run – CLI

> As with the GUI, before using the CLI for the first time you **must install the dependencies** (`pip install -r requirements.txt`).

1. Go to the project directory (if you are not already there).
2. Make sure the virtual environment is active.
3. Run the CLI menu:

```bash
python main.py
```

4. In the menu:
   - configure your account (login/password),
   - optionally set `shared_secret`, `api_key`, `steam_id`,
   - add game AppIDs to the list (max. 33),
   - choose the option to start the idler.

> On the first run you can choose the **interface language**.

---

## Basic commands

| Purpose                     | Command                            |
|-----------------------------|------------------------------------|
| Run CLI                     | `python main.py`                   |
| Run GUI                     | `python gui_main.py`               |
| Idler diagnostics           | `python -m steam_hour.steam_idler` |
| Activate venv (Windows)     | `.venv\Scripts\Activate.ps1`       |
| Activate venv (Linux/mac)   | `source .venv/bin/activate`        |

---

## Updates

To update the project to the latest version:

```bash
git pull
pip install -r requirements.txt
```

The GUI can also notify you about a new version (update message with a link to the repository).


