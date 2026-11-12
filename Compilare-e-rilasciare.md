# Compilare e rilasciare

Non serve Visual Studio né l'SDK .NET: si usa il compilatore C# di .NET Framework 4.x a 64 bit incluso in Windows (`csc.exe`). Il codice è quindi in **C# 5** (niente `$"..."`, `?.`, `=>` nei membri, `nameof`). Niente pacchetti NuGet: HTTP e JSON sono fatti a mano con le librerie di .NET Framework.

## File
| File | Contenuto |
|---|---|
| `CorbolPad.cs` | avvio, istanza unica, impostazioni, utilità |
| `MainForm.cs` | finestra, menu, schede, sessione, ricerca |
| `TabStrip.cs` | barra delle schede |
| `Document.cs` | lettura e scrittura dei file, codifiche, fine riga |
| `Scintilla.cs` | collegamento al motore dell'editor (`Scintilla.dll`, incorporata nell'exe) |
| `MainForm.Ai.cs` | azioni dell'assistente, divisione dei testi lunghi in parti |
| `MainForm.AiPanel.cs` | pannello *Chiedi all'assistente* e lettura delle schede |
| `AiActions.cs` | elenco delle azioni e istruzioni per il modello |
| `AiProviders.cs` | Claude e servizi compatibili OpenAI, impostazioni dell'assistente |
| `ClaudeCode.cs` | assistente tramite Claude Code (`claude -p`) |
| `LocalAi.cs` | assistente locale: avvia e gestisce `llama-server` |
| `AiDownloader.cs` | catalogo dei modelli e download verificato di modello e llama.cpp |
| `AiSettingsForm.cs` | finestra delle impostazioni dell'assistente |
| `Updater.cs` | aggiornamento automatico da GitHub |
| `Setup.cs` | l'installer, che contiene `CorbolPad.exe` come risorsa |
| `Version.cs` | versione condivisa da app e installer |
| `OldApp.cs` | passaggio dal nome precedente (AppPad): sposta i dati e toglie la vecchia installazione |
| `Lang.cs` | lingua dell'interfaccia (`L.T`, `L.F`), condiviso da app e installer |
| `lang\*.txt` | traduzioni, incorporate automaticamente dalla build; vedi [[Lingue e traduzioni|Lingue-e-traduzioni]] |
| `scintilla\` | `Scintilla.dll` 5.6.9 (64 bit) con la sua licenza |
| `lang-check.ps1` | rigenera `lang\_template.txt` e controlla le traduzioni |
| `make-icon.ps1` | genera `corbolpad.ico` |
| `build.bat` | compila `CorbolPad.exe` |
| `build-installer.bat` | compila app + installer in `dist\CorbolPad-Setup-X.Y.Z.exe` |
| `bump-version.ps1` | aggiorna la versione in `Version.cs` |

## Compilare
```bat
build.bat
build-installer.bat
```
Chiudi CorbolPad prima di compilare, altrimenti l'exe è bloccato.

Ogni testo visibile va scritto con `L.T("italiano", "english")` (o `L.F(...)` con segnaposto `{0}`); dopo aver aggiunto o cambiato testi, lancia `lang-check.ps1`.

## Nuova versione
```bat
build-installer.bat patch     :: 1.0.3 -> 1.0.4
build-installer.bat minor     :: 1.0.3 -> 1.1.0
build-installer.bat 2.0.0     :: versione esplicita
```
Alla fine stampa la riga `SHA-256: ...` dell'installer e la scrive anche in `dist\release-notes-X.Y.Z.md`.

## Pubblicare una release
```bat
git commit -am "CorbolPad 1.0.4: ..."
git push
gh release create v1.0.4 dist\CorbolPad-Setup-1.0.4.exe --title "CorbolPad 1.0.4" --notes-file dist\release-notes-1.0.4.md
```
Le note della release **devono contenere** la riga `SHA-256: ...`: l'aggiornamento automatico scarica l'installer solo se l'impronta coincide, altrimenti si limita ad aprire la pagina della release. Il tag deve essere `vX.Y.Z` e l'installer allegato deve chiamarsi `CorbolPad-Setup-X.Y.Z.exe`.

## Componenti di terze parti
- [Scintilla](https://www.scintilla.org) di Neil Hodgson, incorporato nell'exe (licenza in stile MIT/ISC). Per aggiornarlo vedi [`scintilla/README.md`](https://github.com/corbolma/CorbolPad/blob/main/scintilla/README.md).
- [llama.cpp](https://github.com/ggml-org/llama.cpp) (MIT) e [Qwen3.5](https://huggingface.co/Qwen) (Apache 2.0): **non** sono inclusi, vengono scaricati solo se l'utente sceglie l'assistente locale. Versioni e impronte SHA-256 sono fissate in `AiDownloader.cs`.
