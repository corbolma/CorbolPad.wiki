# Assistant

The assistant is **optional** and stays **off** until you turn it on in **Assistant → Assistant settings…**: check *Turn on the assistant*, choose the service and press **Test connection** to verify that it works.

## Services
| Service | What you need | Where the text goes |
|---|---|---|
| **Local assistant** | nothing: CorbolPad downloads the model once | stays on the PC |
| **Claude** (Anthropic) | an API key, pay-as-you-go | Anthropic |
| **Claude Code** | Claude Code installed on the PC, signed in; your Claude subscription | Anthropic |
| **OpenAI compatible** | address, model and (if needed) API key | the chosen service; stays on the PC with Ollama or LM Studio |

### Local assistant
- On request CorbolPad downloads Alibaba's [Qwen3.5](https://huggingface.co/Qwen) model (Apache 2.0 license): **4B** (about 2.6 GB) or **2B** (about 1.2 GB, recommended for PCs with less than 16 GB of RAM), and [llama.cpp](https://github.com/ggml-org/llama.cpp) (MIT license). Every file is verified with its SHA-256 fingerprint; the download can be stopped and resumed.
- You can also use your own chat model in `.gguf` format (*Choose a .gguf file…*).
- **Runs on**: the processor (CPU) or the graphics card (GPU, Vulkan). *Measure speed* tries both and picks the GPU only if it is at least 30% faster.
- It starts when needed and closes by itself after 5 minutes of inactivity.
- *Delete the files…* frees the space used.

### Claude
Create a key in the [Anthropic console](https://console.anthropic.com/settings/keys) and paste it. Default model: `claude-opus-5-5`; you can also choose Sonnet or Haiku, and the **effort** (low is faster and cheaper, high more accurate).

### Claude Code
If [Claude Code](https://docs.claude.com/en/docs/claude-code/setup) is on the PC and you are signed in with your Claude account, CorbolPad can use your **subscription** instead of an API key. It is meant for **personal use**.

CorbolPad runs `claude -p` **without tools** (it cannot read files or run commands), without MCP servers and without saving the session, in an empty folder: it only receives the text the assistant works on. Model: Claude Code's default, `opus`, `sonnet` or `haiku`. Usage counts toward your subscription limits.

#### Several Claude Code accounts
If you have two subscriptions on two different accounts, the **Account** row below the model chooses which login Claude Code runs with in CorbolPad (since version 1.3.0):
- **Default**: the account you logged in with in Claude Code, the same as in the terminal;
- **Add…**: type a name (e.g. `work`); CorbolPad creates the folder `%USERPROFILE%\.claude-work` and opens Claude Code in a window: log in with the other account and close the window. When you reopen the list the email appears;
- **Log in again…**: reopens Claude Code on the chosen account to log in again or switch user (type `/login`). If the browser signs in with the wrong account, sign out of claude.ai or open the link in a private window.

Each account is a Claude Code configuration folder (`CLAUDE_CONFIG_DIR` variable, set only for CorbolPad's `claude -p`): the folders are shared with the other Corbol apps and each app remembers its own choice. The email of the account in use is shown in the *Account* menu, in the assistant panel header ("Assistant · Claude Code · email") and in the "is writing…" line; if you are not logged in it says "not logged in". The email is not sent to the assistant.

### OpenAI-compatible service
The address list includes OpenAI, Qwen (Alibaba Cloud), OpenRouter, Ollama and LM Studio on the PC. **List** shows the available models. Ollama and LM Studio need no key.

API keys stay on the PC, encrypted with Windows data protection (DPAPI): only your Windows user can read them.

## Text actions
From the **Assistant** menu or by right-clicking in the editor:

| Action | Result |
|---|---|
| **Fix spelling and grammar** (`F7`) | replaces the text |
| **Rewrite more clearly** | replaces the text |
| **More formal**, **Shorter** | replaces the text |
| **Translate to Italian**, **Translate to English** | replaces the text |
| **Summarize**, **Explain** | in a new tab |

- They work on the **selection**, or on the whole document if nothing is selected.
- The result appears as it is written and is undone with a single `Ctrl+Z`.
- `Esc` (or *Assistant → Stop*) interrupts and puts the text back as it was.

### Long texts
The assistant splits long texts into parts by itself, preferably at the end of a paragraph, and processes them one after the other; before starting it says how many parts there will be.
- To fix, rewrite and translate, each part replaces the original as soon as it is ready. With `Esc` the finished parts stay and the rest remains as it was; `Ctrl+Z` brings back the whole original text.
- *Summarize* and *Explain* take notes on each part and then write the result from the notes.
- Limit: 2 million characters. With the local assistant each part can take a few minutes.

## Ask the assistant
`F1` (or `Ctrl+K`, or the **Ask the assistant** button on the right of the menu bar) opens a conversation panel **beside or below** the editor.

- The assistant **reads the open tabs**, no need to paste anything. With **Reads:** choose:
  - the active tab or the selected text (default), plus the tabs you **name in the question** ("compare with notes.txt");
  - all open tabs;
  - only the tab names.
- If the tab is too long, the assistant looks for the passages containing the words of the question (phrases "in quotes" are searched as they are) and reads them together with the part around the cursor. For general questions ("summarize briefly") it reads the document in parts.
- The conversation continues: you can ask follow-up questions.
- The answer can be **inserted** at the cursor, **replace** the selection, go to a **new tab** or be **copied**.

### Web pages
Paste the address of a page in the panel (`https://…` or `www.…`):

| You write | What happens |
|---|---|
| the address alone, or "transcribe https://…", "open…", "copy the text of…" | the text of the page opens in a **new tab** named after the page title, with the address on the first line. No assistant needed (it works even when it is off). |
| "summarize https://…", "translate into Italian…", "list the points of…", "what does … say" | the assistant **reads the page** and answers. A page that is too long is read in parts, taking notes, and the answer comes from the notes. |

- After the answer, the **Page in tab** button opens the page in a new tab.
- CorbolPad keeps the **main text** of the page and removes menus, cookie notices, hidden elements and footers.
- With an address in the question, the assistant gets only the names of the open tabs (the room goes to the page), plus any tab you name ("compare with notes.txt").
- For a follow-up question on the same page, paste the address again, or open the page in a tab and ask about that tab.
- Pages that build their text with JavaScript (the panel says so) and pages that need a login or a subscription cannot be read.

## Privacy
The first time you use an online service (Claude, Claude Code or an OpenAI-compatible service) CorbolPad asks for confirmation before sending the text. Only the text the assistant works on and the questions you write are sent, and that service's terms apply. With the local assistant the text does not leave the PC: the Internet is needed only to download the model and llama.cpp.

Web pages are downloaded by CorbolPad from your PC, only when you paste an address in the panel; nothing of yours is sent to the site. With an online service, the text of the page is then sent to that service like the rest of the question.

## Memory (all Corbol apps)
*Since 1.10.1.* In the assistant settings the box **Remember the answers and reuse them without asking the AI again** turns the memory on or off. There is one switch for all the apps and services, and it is on at first.

For now only **CorbolPrompt**'s Lisp tab uses it, with `(know "question")`: CorbolPad neither saves nor reuses answers. The answers stay on this PC, in readable files (`%LOCALAPPDATA%\Corbol\brain`); recognized passwords and keys are not saved. Turning it off deletes nothing. See [the memory](https://github.com/corbolma/CorbolPrompt/wiki/Lisp-guide#the-memory) in CorbolPrompt's wiki.
