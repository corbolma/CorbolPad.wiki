# FAQ

### Windows says "Windows protected your PC"
That is SmartScreen: it appears because the installer is **not digitally signed** (a code-signing certificate costs money). Click **More info → Run anyway**.
You can check that the file is the original one by comparing its SHA-256 hash with the one in the [release](https://github.com/corbolma/CorbolPad/releases) notes:
```powershell
Get-FileHash .\CorbolPad-Setup-X.Y.Z.exe -Algorithm SHA256
```

### I closed CorbolPad without saving: did I lose the text?
No. CorbolPad does not ask you to save on closing because it keeps everything: when it reopens you find the tabs, untitled ones too, with the unsaved text. In addition it saves a safety copy every 30 seconds, so even after a sudden shutdown you lose at most the last few seconds (for documents over 64 MB the copy is made only on closing).

### Accented characters look wrong
The file is probably in a different encoding from the one detected (it happens with old ANSI files with no accents in the first lines). **Encoding → Reopen with encoding** and choose the right one.

### The file was changed by another program
CorbolPad tells you and offers to reload it. If the tab has unsaved changes, reloading loses them: save them first under another name if you need them.

### How large can a file be?
CorbolPad is made for files of hundreds of MB: 300 MB open in about a second and take about 330 MB of memory. The practical limit is the PC's memory.

### How do I make CorbolPad the default program for .txt files?
See [[Installation|Installation#using-it-as-the-default-program-for-txt-files]]: Windows wants you to make the choice, in *Default apps* or with *Open with → Always*.

### How do I update CorbolPad?
You don't need to do anything: the automatic update downloads the new version, verifies it and installs it when you close CorbolPad. To check right away: **? → Check for updates**. See [[Installation]].

### I used to have AppPad: where did it go?
AppPad was renamed CorbolPad in version 1.1.0. The update installs CorbolPad, keeping settings and open tabs, unsaved ones too: see [[Moving from AppPad to CorbolPad|Installation#moving-from-apppad-to-corbolpad]].

### The update says a version is available but does not download it
CorbolPad downloads the installer only if the release notes contain its SHA-256 fingerprint and it matches. If it is missing, it opens the release page: download and run the installer by hand.

### The assistant says it is off
Turn it on in **Assistant → Assistant settings…** → *Turn on the assistant*. See [[Assistant]].

### The local assistant is slow
On the processor the 4B model writes a few tens of characters per second, and the first answer takes a few seconds to load the model. Try **Measure speed**: if the graphics card is faster, CorbolPad picks it. With little RAM use the 2B model (lighter and less accurate).

### The local assistant turned itself off
If llama.cpp closes suddenly several times in a row (graphics card driver, low memory), CorbolPad turns it off so as not to hang. In the assistant settings choose *Local assistant* again (perhaps with *Processor (CPU)*) and press OK: it turns back on.

### Can I use my Claude subscription instead of an API key?
Yes, if Claude Code is on the PC and you are signed in: in **Assistant settings** choose **Claude Code**. It is meant for personal use; if it is not found, the window says it is not installed. See [[Assistant|Assistant#claude-code]].

### I have two Claude subscriptions on different accounts: can I choose which one to use?
Yes: in **Assistant settings**, under Claude Code, the **Account** row chooses the login. *Add…* creates a second account and opens Claude Code to log in; *Log in again…* redoes the login of the chosen account. The email of the account in use is shown in the list. See [[Assistant|Assistant#several-claude-code-accounts]].

### "Claude Code closed without answering"
Usually the sign-in has expired: open a terminal, run `claude` and sign in again, then press **Test connection** again. If you use an account other than the default one, press **Log in again…** under Claude Code instead.

### The assistant did not read the whole file
With very long files the *Ask the assistant* panel reads the passages containing the words of the question and the part around the cursor. To get an answer about a specific point, use words that appear in the text, put a phrase "in quotes" or **select** the part you care about.

### CorbolPad is in English (or Italian) but I want the other language
By default it follows the Windows language. **? → Lingua / Language** and choose the one you prefer. Want another language? See [[Languages and translations|Languages-and-translations]].

### Does CorbolPad send data anywhere?
No. There is no telemetry. The only connections are:
- the update check, once a day to `api.github.com` (turned off from *? → Update automatically*), and the installer download from GitHub;
- if you turn on the local assistant, the download of the model (Hugging Face) and of llama.cpp (GitHub); after that the text stays on the PC;
- if you choose Claude, Claude Code or an OpenAI-compatible service, the text the assistant works on and your questions go to that service, only when you use the assistant and after a confirmation the first time.
