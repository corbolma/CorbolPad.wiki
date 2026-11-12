# Languages and translations

CorbolPad is available in **English** and **Italian**, and more languages can be added with a simple text file.

## Switching language
Menu **? → Lingua / Language**:

| Item | Effect |
|---|---|
| *Automatic (Windows language)* | default: uses the Windows language if CorbolPad knows it, otherwise English |
| *Italiano*, *English*, ... | forces a language, regardless of Windows |

The *Lingua / Language* item always shows its name in both languages, so you can find it even if the interface is in a language you don't understand.

The choice is saved in `%APPDATA%\CorbolPad\settings.txt`. **The installer and the uninstaller** also use the language chosen in the app; on first install they use the Windows one.

## Adding a language
CorbolPad is open source (MIT license): translations are welcome, **no programming needed**.

1. In the repository, copy [`lang/_template.txt`](https://github.com/corbolma/CorbolPad/blob/main/lang/_template.txt) to `lang/<code>.txt`, with the Windows language code: `de.txt` (German), `fr.txt` (French), `es.txt` (Spanish), `pt-BR.txt` (Brazilian Portuguese)...
2. On the first line write the name of the language in the language itself: `language = Deutsch`
3. Write each translation after ` = `:
   ```
   &Save = &Speichern
   Downloading {0} = {0} wird heruntergeladen
   ```
4. Check with `lang-check.ps1`, build with `build.bat` and try it from the *Lingua / Language* menu.
5. Open a **pull request** with the new file.

Rules:
- the text on the left (English) is the key and **must not be changed**;
- keep the placeholders `{0}`, `{1}` and line breaks written as `\n`;
- `&` marks the underlined letter in menus (`Alt` + letter): put it on a letter of the translated word;
- an empty or missing line is shown in English;
- lines starting with `#` are comments; save the file as **UTF-8**;
- short texts (buttons, labels) must stay short.

The instructions CorbolPad sends to the assistant are in English and are not translated: the assistant answers in the language of the text.

## Keeping translations up to date
When texts are added or changed in the code, `lang-check.ps1`:
- regenerates `lang/_template.txt` with all phrases to translate;
- for each language lists the **missing** phrases, the **obsolete** ones no longer used and wrong **placeholders** (in which case it exits with an error).

```bat
powershell -ExecutionPolicy Bypass -File lang-check.ps1
```

For those changing the code: every new visible text must be written with `L.T("italiano", "english")`, or `L.F("Scarico {0}", "Downloading {0}", nome)` if it has variable parts. Never build sentences from pieces (`"Scarico " + nome`): they could not be translated.
