# Installation

## Requirements
- 64-bit Windows 10 or Windows 11
- .NET Framework 4.6.2 or later (already included in Windows)
- **No administrator rights needed**

## Install
1. Download `CorbolPad-Setup-X.Y.Z.exe` from the [Releases](https://github.com/corbolma/CorbolPad/releases/latest) page.
2. Run it. If Windows shows *"Windows protected your PC"*, click **More info → Run anyway** (see [[FAQ]]).
3. Choose the options:
   - **Add "Open with CorbolPad" to the right-click menu of files**
   - **Offer CorbolPad to open text files** ("Open with" and Default apps)
   - **Create a desktop shortcut**
   - **Launch CorbolPad when finished**
4. Click **Install**.

CorbolPad is installed for your user only in `%LOCALAPPDATA%\Programs\CorbolPad` and appears in the Start menu.

## Using it as the default program for .txt files
The installer never changes the default program by itself (Windows does not allow it, and it would not be right). With the *Offer CorbolPad to open text files* option CorbolPad appears in the list: **Settings → Apps → Default apps → CorbolPad**, or right-click a `.txt` file → **Open with → Choose another app → CorbolPad → Always**.

## Update
Usually you don't need to do anything: the **automatic update** (on by default) checks once a day for a new version, downloads the installer, verifies it with the SHA-256 fingerprint published in the release and installs it **when you close CorbolPad**. **Update ready** appears in the menu bar if you want to install it right away. When it reopens you find the same tabs, unsaved ones too.

- *? → Check for updates* checks right away.
- *? → Update automatically* turns the daily check on or off.
- A copy that is not installed (started from another folder) only notifies you.

You can also download and run the new installer by hand. The button tells you what will happen:

| Button | Meaning |
|---|---|
| **Install** | CorbolPad is not installed |
| **Update** | an older version is installed |
| **Reinstall** | the same version is already installed |
| **Install anyway** | a **newer** version is installed: careful, you will go back |

The installer closes CorbolPad if it is running, replaces the files and **keeps settings and session**.

## Moving from AppPad to CorbolPad
Up to version 1.0.4 the app was called **AppPad**. To move to the new name the automatic update is enough (or *? → Check for updates* in AppPad), or you can run the CorbolPad installer. The installer:
- closes AppPad, which saves the session, and moves settings, open tabs, unsaved text and local assistant files to the new folders (`%APPDATA%\CorbolPad`, `%LOCALAPPDATA%\CorbolPad`);
- removes the old installation: program folder, shortcuts, "Open with AppPad", entry in *Installed apps*;
- keeps your choices: "Open with" in the right-click menu, text file associations, desktop shortcut;
- if you had chosen AppPad as the default program for some file types, that choice stays and opens CorbolPad;
- makes the icon pinned to the taskbar open CorbolPad.

When it reopens you find the same tabs. The assistant's API keys stay valid. If the pinned icon still shows the name AppPad, unpin it and pin CorbolPad again from the Start menu.

## Uninstall
**Settings → Apps → Installed apps → CorbolPad → Uninstall**.

This removes the program, shortcuts, "Open with CorbolPad" and the file associations. The uninstaller asks whether to delete the **data** too (settings, unsaved tabs, local assistant files): by default it keeps them.

## Silent install
To install on several PCs or from a script:

| Command | Effect |
|---|---|
| `CorbolPad-Setup-X.Y.Z.exe /silent` | installs or updates without windows, keeping the options already chosen |
| `CorbolPad-Setup-X.Y.Z.exe /silent /force` | as above, even if a newer version is installed |
| `"%LOCALAPPDATA%\Programs\CorbolPad\Uninstall.exe" /uninstall /silent` | uninstalls without windows, **keeping** the data |
| `... /uninstall /silent /purge` | uninstalls and also deletes the data |

Exit codes: `0` success, `2` error, `3` not installed because a newer version is already there (without `/force`).

If **AppPad** (the former name, up to 1.0.4) is installed, the silent install replaces it with CorbolPad, keeping data and choices (see above).

## Where the data is stored
| What | Where |
|---|---|
| Settings | `%APPDATA%\CorbolPad\settings.txt` |
| Session (open tabs) | `%LOCALAPPDATA%\CorbolPad\session.txt` |
| Unsaved text | `%LOCALAPPDATA%\CorbolPad\backup\` |
| Editor engine | `%LOCALAPPDATA%\CorbolPad\bin\<fingerprint>\Scintilla.dll` (extracted from the exe on first start) |
| Local assistant | `%LOCALAPPDATA%\CorbolPad\ai\` (model and llama.cpp) |
| Downloaded updates | `%LOCALAPPDATA%\CorbolPad\update\` |
