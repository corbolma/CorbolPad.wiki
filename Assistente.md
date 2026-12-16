# Assistente

L'assistente è **facoltativo** ed è **spento** finché non lo attivi in **Assistente → Impostazioni dell'assistente…**: spunta *Attiva l'assistente*, scegli il servizio e premi **Prova connessione** per verificare che funzioni.

## Servizi
| Servizio | Cosa serve | Dove va il testo |
|---|---|---|
| **Assistente locale** | niente: CorbolPad scarica il modello una volta sola | resta sul PC |
| **Claude** (Anthropic) | una chiave API, uso a consumo | Anthropic |
| **Claude Code** | Claude Code installato sul PC, con il login fatto; il tuo abbonamento Claude | Anthropic |
| **Compatibile OpenAI** | indirizzo, modello e (se serve) chiave API | il servizio scelto; resta sul PC con Ollama o LM Studio |

### Assistente locale
- CorbolPad scarica su richiesta il modello [Qwen3.5](https://huggingface.co/Qwen) di Alibaba (licenza Apache 2.0): **4B** (circa 2,6 GB) o **2B** (circa 1,2 GB, consigliato per i PC con meno di 16 GB di RAM), e [llama.cpp](https://github.com/ggml-org/llama.cpp) (licenza MIT). Ogni file è verificato con la sua impronta SHA-256; il download si può fermare e riprendere.
- Puoi anche usare un tuo modello di chat in formato `.gguf` (*Scegli un file .gguf…*).
- **Esecuzione**: sul processore (CPU) o sulla scheda grafica (GPU, Vulkan). *Misura la velocità* prova entrambi e sceglie la GPU solo se è almeno del 30% più veloce.
- Si avvia quando serve e si chiude da solo dopo 5 minuti di inattività.
- *Cancella i file…* libera lo spazio occupato.

### Claude
Crea una chiave nella [console di Anthropic](https://console.anthropic.com/settings/keys) e incollala. Modello predefinito: `claude-opus-5-5`; puoi scegliere anche Sonnet o Haiku, e l'**impegno** (basso è più veloce ed economico, alto più accurato).

### Claude Code
Se sul PC c'è [Claude Code](https://docs.claude.com/en/docs/claude-code/setup) e hai fatto il login con il tuo account Claude, CorbolPad può usare il tuo **abbonamento** al posto di una chiave API. È pensato per **uso personale**.

CorbolPad avvia `claude -p` **senza strumenti** (non può leggere file né eseguire comandi), senza server MCP e senza salvare la sessione, in una cartella vuota: riceve solo il testo su cui lavora l'assistente. Modello: predefinito di Claude Code, `opus`, `sonnet` o `haiku`. L'uso rientra nei limiti del tuo abbonamento.

#### Più account Claude Code
Se hai due abbonamenti con due utenze diverse, la riga **Account** sotto il modello sceglie con quale login gira Claude Code in CorbolPad (dalla versione 1.3.0):
- **Predefinito**: l'account con cui hai fatto il login in Claude Code, lo stesso del terminale;
- **Aggiungi…**: scrivi un nome (es. `lavoro`); CorbolPad crea la cartella `%USERPROFILE%\.claude-lavoro` e apre Claude Code in una finestra: fai il login con l'altra utenza e chiudi la finestra. Riaprendo l'elenco compare l'email;
- **Accedi di nuovo…**: riapre Claude Code sull'account scelto per rifare il login o cambiare utenza (scrivi `/login`). Se il browser entra con l'account sbagliato, esci da claude.ai o apri il link in una finestra in incognito.

Ogni account è una cartella di configurazione di Claude Code (variabile `CLAUDE_CONFIG_DIR`, impostata solo per il `claude -p` di CorbolPad): le cartelle sono condivise con le altre app Corbol e ogni app ricorda la sua scelta. L'email dell'account in uso si vede nel menu *Account*, nell'intestazione del pannello dell'assistente ("Assistente · Claude Code · email") e nella riga "sta scrivendo…"; se il login non è fatto c'è scritto "login non fatto". L'email non viene mandata all'assistente.

### Servizio compatibile OpenAI
Nell'elenco degli indirizzi trovi OpenAI, Qwen (Alibaba Cloud), OpenRouter, Ollama e LM Studio sul PC. Con **Elenca** vedi i modelli disponibili. Per Ollama e LM Studio la chiave non serve.

Le chiavi API restano sul PC, cifrate con la protezione dati di Windows (DPAPI): le legge solo il tuo utente Windows.

## Azioni sul testo
Dal menu **Assistente** o dal tasto destro nell'editor:

| Azione | Risultato |
|---|---|
| **Correggi ortografia e grammatica** (`F7`) | al posto del testo |
| **Riformula in modo più chiaro** | al posto del testo |
| **Più formale**, **Più breve** | al posto del testo |
| **Traduci in italiano**, **Traduci in inglese** | al posto del testo |
| **Riassumi**, **Spiega** | in una nuova scheda |

- Lavorano sulla **selezione**, oppure su tutto il documento se non hai selezionato nulla.
- Il risultato compare mentre viene scritto e si annulla con un solo `Ctrl+Z`.
- `Esc` (o *Assistente → Ferma*) interrompe e rimette il testo com'era.

### Testi lunghi
L'assistente divide da solo i testi lunghi in parti, tagliando di preferenza a fine paragrafo, e le elabora una dopo l'altra; prima di cominciare dice quante parti saranno.
- Per correggere, riformulare e tradurre, ogni parte prende il posto di quella originale appena è pronta. Con `Esc` le parti finite restano e il resto rimane com'era; `Ctrl+Z` riporta tutto il testo originale.
- *Riassumi* e *Spiega* prendono appunti su ogni parte e poi scrivono il risultato dagli appunti.
- Limite: 2 milioni di caratteri. Con l'assistente locale ogni parte può richiedere qualche minuto.

## Chiedi all'assistente
`F1` (oppure `Ctrl+K`, o il pulsante **Chiedi all'assistente** a destra della barra dei menu) apre un pannello di conversazione **a lato o sotto** l'editor.

- L'assistente **legge le schede aperte**, non serve incollare nulla. Con **Legge:** scegli:
  - la scheda attiva o il testo selezionato (predefinito), più le schede che **nomini nella domanda** ("confronta con note.txt");
  - tutte le schede aperte;
  - solo i nomi delle schede.
- Se la scheda è troppo lunga, l'assistente cerca i passaggi che contengono le parole della domanda (le frasi "tra virgolette" sono cercate così come sono) e li legge insieme alla parte intorno al cursore. Per domande generiche ("riassumi in breve") legge il documento a parti.
- La conversazione continua: puoi fare domande successive.
- La risposta si **inserisce** al cursore, **sostituisce** la selezione, va in una **nuova scheda** o si **copia**.

### Pagine web
Incolla nel pannello l'indirizzo di una pagina (`https://…` oppure `www.…`):

| Scrivi | Cosa succede |
|---|---|
| l'indirizzo da solo, oppure "trascrivi https://…", "apri…", "copia il testo di…" | il testo della pagina si apre in una **nuova scheda**, chiamata col titolo della pagina, con l'indirizzo in prima riga. Non serve l'assistente (funziona anche se è spento). |
| "riassumi https://…", "traduci in inglese…", "elenca i punti di…", "cosa dice…" | l'assistente **legge la pagina** e risponde. Se è troppo lunga la legge a parti prendendo appunti, poi risponde dagli appunti. |

- Dopo la risposta compare il pulsante **Pagina in scheda**, che apre la pagina letta in una nuova scheda.
- CorbolPad tiene il **testo principale** della pagina e toglie menu, avvisi dei cookie, elementi nascosti e piè di pagina.
- Con un indirizzo nella domanda, delle schede aperte l'assistente riceve solo i nomi (lo spazio serve alla pagina), più quelle che nomini ("confronta con note.txt").
- Per una domanda successiva sulla stessa pagina incolla di nuovo l'indirizzo, oppure apri la pagina in una scheda e fai le domande su quella.
- Non si possono leggere le pagine che creano il testo con JavaScript (il pannello lo dice) né quelle che richiedono l'accesso o un abbonamento.

## Privacy
La prima volta che usi un servizio in rete (Claude, Claude Code o un servizio compatibile OpenAI) CorbolPad chiede conferma prima di inviare il testo. Viene inviato solo il testo su cui lavora l'assistente e le domande che scrivi, e valgono le condizioni di quel servizio. Con l'assistente locale il testo non esce dal PC: Internet serve solo per scaricare il modello e llama.cpp.

Le pagine web le scarica CorbolPad dal tuo PC, solo quando incolli un indirizzo nel pannello; al sito non viene inviato nulla di tuo. Con un servizio in rete, il testo della pagina viene poi inviato a quel servizio come il resto della domanda.

## Memoria (tutte le app Corbol)
*Dalla 1.10.1.* Nelle impostazioni dell'assistente la casella **Ricorda le risposte e riusale senza richiederle all'IA** accende o spegne la memoria. È una sola per tutte le app e tutti i servizi, ed è accesa all'inizio.

Per ora la usa soltanto la scheda Lisp di **CorbolPrompt**, con `(know "domanda")`: CorbolPad non salva e non riusa risposte. Le risposte restano su questo PC, in file leggibili (`%LOCALAPPDATA%\Corbol\brain`); password e chiavi riconosciute non si salvano. Spegnerla non cancella niente. Vedi [la memoria](https://github.com/corbolma/CorbolPrompt/wiki/Lisp#la-memoria) nella wiki di CorbolPrompt.
