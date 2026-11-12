# Building and releasing

No Visual Studio or .NET SDK needed: it uses the 64-bit .NET Framework 4.x C# compiler included in Windows (`csc.exe`). The code is therefore **C# 5** (no `$"..."`, `?.`, `=>` members, `nameof`). No NuGet packages: HTTP and JSON are done by hand with the .NET Framework libraries.

## Files
| File | Content |
|---|---|
| `CorbolPad.cs` | startup, single instance, settings, utilities |
| `MainForm.cs` | window, menu, tabs, session, search |
| `TabStrip.cs` | tab bar |
| `Document.cs` | reading and writing files, encodings, line endings |
| `Scintilla.cs` | link to the editor engine (`Scintilla.dll`, embedded in the exe) |
| `MainForm.Ai.cs` | assistant actions, splitting long texts into parts |
| `MainForm.AiPanel.cs` | *Ask the assistant* panel and reading of the tabs |
| `AiActions.cs` | list of actions and instructions for the model |
| `AiProviders.cs` | Claude and OpenAI-compatible services, assistant settings |
| `ClaudeCode.cs` | assistant through Claude Code (`claude -p`) |
| `LocalAi.cs` | local assistant: starts and manages `llama-server` |
| `AiDownloader.cs` | model catalog and verified download of model and llama.cpp |
| `AiSettingsForm.cs` | assistant settings window |
| `Updater.cs` | automatic update from GitHub |
| `Setup.cs` | the installer, which contains `CorbolPad.exe` as a resource |
| `Version.cs` | version shared by app and installer |
| `OldApp.cs` | move from the former name (AppPad): moves the data and removes the old installation |
| `Lang.cs` | interface language (`L.T`, `L.F`), shared by app and installer |
| `lang\*.txt` | translations, embedded automatically by the build; see [[Languages and translations|Languages-and-translations]] |
| `scintilla\` | `Scintilla.dll` 5.6.9 (64-bit) with its license |
| `lang-check.ps1` | regenerates `lang\_template.txt` and checks the translations |
| `make-icon.ps1` | generates `corbolpad.ico` |
| `build.bat` | builds `CorbolPad.exe` |
| `build-installer.bat` | builds app + installer into `dist\CorbolPad-Setup-X.Y.Z.exe` |
| `bump-version.ps1` | updates the version in `Version.cs` |

## Build
```bat
build.bat
build-installer.bat
```
Close CorbolPad before building, otherwise the exe is locked.

Every visible text must be written with `L.T("italiano", "english")` (or `L.F(...)` with `{0}` placeholders); after adding or changing texts, run `lang-check.ps1`.

## New version
```bat
build-installer.bat patch     :: 1.0.3 -> 1.0.4
build-installer.bat minor     :: 1.0.3 -> 1.1.0
build-installer.bat 2.0.0     :: explicit version
```
At the end it prints the installer's `SHA-256: ...` line and also writes it to `dist\release-notes-X.Y.Z.md`.

## Publishing a release
```bat
git commit -am "CorbolPad 1.0.4: ..."
git push
gh release create v1.0.4 dist\CorbolPad-Setup-1.0.4.exe --title "CorbolPad 1.0.4" --notes-file dist\release-notes-1.0.4.md
```
The release notes **must contain** the `SHA-256: ...` line: the automatic update downloads the installer only if the fingerprint matches, otherwise it just opens the release page. The tag must be `vX.Y.Z` and the attached installer must be called `CorbolPad-Setup-X.Y.Z.exe`.

## Third-party components
- [Scintilla](https://www.scintilla.org) by Neil Hodgson, embedded in the exe (MIT/ISC-style license). To update it see [`scintilla/README.md`](https://github.com/corbolma/CorbolPad/blob/main/scintilla/README.md).
- [llama.cpp](https://github.com/ggml-org/llama.cpp) (MIT) and [Qwen3.5](https://huggingface.co/Qwen) (Apache 2.0): **not** included, downloaded only if the user chooses the local assistant. Versions and SHA-256 fingerprints are pinned in `AiDownloader.cs`.
