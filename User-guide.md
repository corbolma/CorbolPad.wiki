# User guide

The menu bar has: **File**, **Edit**, **Search**, **Assistant**, **View**, **Encoding** and **?**. On the right there is the **Ask the assistant** button (see [[Assistant]]).

## Tabs
- **New tab**: `Ctrl+N`, the **+** button, or double-click the empty space of the tab bar.
- **Close**: the **×**, the middle mouse button, or `Ctrl+W`. `Ctrl+Shift+W` closes them all.
- **Reorder**: drag the tab.
- **Switch between tabs**: `Ctrl+Tab` / `Ctrl+Shift+Tab`.
- **Reopen the last closed tab**: `Ctrl+Shift+T`.
- When the tabs don't fit in the bar, the **▾** arrow appears with the full list.
- Right-click a tab: *Close*, *Close other tabs*, *Close tabs to the right*, *Copy path*, *Open containing folder*.

**A single window**: files opened by double-click, *Open with* or dragged onto the window are added as tabs to the window already open.

## Session
When closing, CorbolPad **asks nothing**, like the Windows 11 Notepad. When it reopens you find all the tabs, the cursor where it was and also the **unsaved** text: both untitled tabs and files modified and not yet saved.

- Tabs are loaded only when you open them, so startup stays instant.
- Every 30 seconds a safety copy is saved, in case the PC turns off suddenly. Documents over 64 MB are saved only on closing.
- To really save a file use `Ctrl+S`; `Ctrl+Alt+S` saves them all.

## Large files
The file is read in the background with a progress bar and a **Cancel** button; meanwhile the window stays usable. A 300 MB file (3.3 million lines) opens in about a second and takes about 330 MB of memory.

## Safe saving
Saving first writes a temporary file in the same folder and then replaces the original: if something goes wrong halfway (disk full, USB stick removed), the original file stays intact.

If an open file is **changed by another program**, CorbolPad tells you and offers to reload it. *File → Reload from disk* reloads it by hand.

## Encodings and line endings
- CorbolPad recognizes **UTF-8** (with and without BOM), **UTF-16 LE/BE** and **ANSI**. From the **Encoding** menu or the status bar choose which encoding to save with, or **reopen** the file with another encoding if accented characters look wrong.
- If a character does not exist in the chosen encoding (for example an emoji in ANSI), CorbolPad says so before saving.
- Windows (CRLF), Unix (LF) and Mac (CR) **line endings**: recognized on opening, converted from *Encoding → Line endings*.

## Find and replace
The search bar appears at the bottom:

| Keys | Action |
|---|---|
| `Ctrl+F` | find (searches as you type) |
| `Ctrl+H` | replace |
| `F3` / `Shift+F3` | next / previous |
| `Ctrl+G` | go to line |

Options: **Aa** match case, **ab|** whole word, **.\*** regular expression (in the replacement `\1`, `\2`... reuse the groups). *Replace all* is undone in one go with `Ctrl+Z`.

## Editing
| Keys | Action |
|---|---|
| `Ctrl` + click | adds a cursor (multiple cursors) |
| `Alt` + drag | rectangular selection |
| `Ctrl+D` | duplicates line or selection |
| `Ctrl+Shift+L` | deletes line |
| `Ctrl+Shift+U` / `Ctrl+U` | UPPERCASE / lowercase |
| `F5` | inserts time and date |
| `Ctrl+Z` / `Ctrl+Y` | undo / redo |

## View
- **Word wrap**: `Alt+Z`
- Visible **line numbers**, **spaces and tabs**, **line endings**, **status bar**
- **Zoom**: `Ctrl` + mouse wheel, `Ctrl++`, `Ctrl+-`, `Ctrl+0` to go back to normal
- **Font** of your choice
- **Theme**: light, dark or same as Windows

## Recent files
*File → Recent files* lists the last files opened; *Clear list* empties it.

## ? menu
- **Lingua / Language**: see [[Languages and translations|Languages-and-translations]]
- **Check for updates** and **Update automatically**: see [[Installation]]
- **About CorbolPad**: version, license and components used
