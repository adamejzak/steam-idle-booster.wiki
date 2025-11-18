# Configuration

This page describes how to configure **Steam Idle Booster**:

- via the **CLI (text menu)**,
- via the **GUI**,
- directly in the `config.json` file and related files.

---

## Location of configuration files

Whether you use the **.exe version on Windows** or run the application via Python, the configuration is stored locally next to the program.

By default, the project uses the following files:

| File / directory            | Description                                                           |
|----------------------------|-----------------------------------------------------------------------|
| `config.json`              | Main application configuration (account, games list, language).       |
| `config.example.json`      | Example configuration with comments / structure of fields.           |

Depending on how you run the app:

- with **`SteamIdleBooster-win.exe` (Windows)** – `config.json` is located in the **same folder** as the `.exe`,
- from source (`python main.py` / `python gui_main.py`) – files are created in the directory you run the script from.

If `config.json` does not exist, it is created automatically with default values.

---

## Structure of `config.json`

Example (simplified):

```json
{
  "account": {
    "username": "your_login",
    "password": "your_password",
    "shared_secret": "BASE64_OR_NULL",
    "api_key": "STEAM_WEB_API_KEY_OR_NULL",
    "steam_id": "STEAMID64_OR_NULL"
  },
  "games": [730, 570, 440],
  "language": "en"
}
```

### `account` section

| Key            | Type         | Description                                                                 |
|----------------|--------------|-----------------------------------------------------------------------------|
| `username`     | string       | Steam account login.                                                        |
| `password`     | string       | Steam account password (stored in plain text).                              |
| `shared_secret`| string\|null | Optional `shared_secret` from Steam Guard mobile, for 2FA code generation. |
| `api_key`      | string\|null | Web API key from `https://steamcommunity.com/dev/apikey` (library import). |
| `steam_id`     | string\|null | Steam account ID in SteamID64 format.                                      |

### Top-level fields

| Key        | Type   | Description                                                          |
|------------|--------|----------------------------------------------------------------------|
| `games`    | int[]  | List of game AppIDs to idle (unique, positive, max. 33).            |
| `language` | string | Interface language code, e.g. `"pl"` or `"en"`.                      |

Validation in `AppConfig.validate()` ensures that, among other things:

- `username` and `password` are set,
- the `games` list is not empty.

---

## Configuration in the CLI

After starting:

```bash
python main.py
```

you will see the **main menu**. Key sections:

1. **Account configuration** – account data:
   - view current configuration,
   - change login,
   - change password (hidden input),
   - set / clear `shared_secret`,
   - configure `api_key` and `steam_id`,
   - reset configuration to defaults.
2. **Games configuration** – managing the games list:
   - show current list,
   - add a new AppID (validation for positive and non-duplicate values),
   - remove a selected AppID,
   - clear the entire list,
   - **add games from Steam library**:
     - requires `api_key`,
     - if `steam_id` is missing, the app will ask for a vanity URL and resolve it,
     - shows a grid where you can select multiple games at once.
3. **Language selection**:
   - shows supported languages,
   - lets you choose a language by number,
   - saves the value to `config.json`.
4. **Run** – starting the idler:
   - checks required fields (login, password, games list),
   - launches `SteamIdler`, which logs into Steam and reports the games as running.

---

## Configuration in the GUI

The GUI window is split into two main parts:

- **Main panel** – account status, games status, session timer, logs.
- **Settings panel** – **Account** and **Games** tabs.

### “Account” tab

Fields are grouped into:

- **Required data**:
  - **Login** – Steam account login.
  - **Password** – password (password field).
  - **Language** – dropdown with available languages.

- **Optional data**:
  - **Steam Web API Key** – API key for fetching your games library.
  - **SteamID64** – your Steam account ID.
  - **Shared secret** – key for generating 2FA codes.

Buttons:

- **Save** – writes the configuration to `config.json`.
- **Reset** – restores default configuration (also clears games).

### “Games” tab

- List of currently configured AppIDs (up to 33).
- Input for manually typing an AppID and an **Add** button.
- Buttons:
  - **Remove** – removes selected AppIDs,
  - **Clear** – clears the list,
  - **Add from Steam library** – opens a dialog with your Steam library:
    - requires a valid `api_key`,
    - can optionally resolve a vanity URL to `steam_id`,
    - lets you select multiple games to add.

---

## Additional tips

- You can grab game **AppIDs** from the store URL, e.g.  
  `https://store.steampowered.com/app/730` ⇒ `730`.
- Use `config.example.json` as a reference for the expected configuration structure.


