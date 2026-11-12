# Guida utente

La barra dei menu ha: **File**, **Modifica**, **Cerca**, **Assistente**, **Visualizza**, **Codifica** e **?**. A destra c'è il pulsante **Chiedi all'assistente** (vedi [[Assistente]]).

## Schede
- **Nuova scheda**: `Ctrl+N`, il pulsante **+**, oppure doppio clic sullo spazio vuoto della barra delle schede.
- **Chiudere**: la **×**, il tasto centrale del mouse, oppure `Ctrl+W`. `Ctrl+Maiusc+W` le chiude tutte.
- **Riordinare**: trascina la scheda.
- **Passare da una all'altra**: `Ctrl+Tab` / `Ctrl+Maiusc+Tab`.
- **Riaprire l'ultima chiusa**: `Ctrl+Maiusc+T`.
- Quando le schede non stanno nella barra compare la freccia **▾** con l'elenco completo.
- Tasto destro su una scheda: *Chiudi*, *Chiudi le altre schede*, *Chiudi le schede a destra*, *Copia percorso*, *Apri la cartella del file*.

**Una sola finestra**: i file aperti con doppio clic, *Apri con* o trascinandoli sulla finestra si aggiungono come schede alla finestra già aperta.

## Sessione
Alla chiusura CorbolPad **non chiede nulla**, come il Blocco note di Windows 11. Alla riapertura ritrovi tutte le schede, il cursore dov'era e anche il testo **non salvato**: sia le schede senza titolo sia i file modificati e non ancora salvati.

- Le schede si caricano solo quando le apri, così l'avvio resta immediato.
- Ogni 30 secondi viene salvata una copia di sicurezza, nel caso il PC si spenga all'improvviso. I documenti oltre 64 MB vengono salvati solo alla chiusura.
- Per salvare davvero un file usa `Ctrl+S`; `Ctrl+Alt+S` li salva tutti.

## File grandi
Il file viene letto in background con una barra di avanzamento e il tasto **Annulla**; intanto la finestra resta utilizzabile. Un file da 300 MB (3,3 milioni di righe) si apre in circa un secondo e occupa circa 330 MB di memoria.

## Salvataggio sicuro
Il salvataggio scrive prima un file temporaneo nella stessa cartella e poi sostituisce l'originale: se qualcosa va storto a metà (disco pieno, chiavetta rimossa), il file originale resta intatto.

Se un file aperto viene **modificato da un altro programma**, CorbolPad lo segnala e propone di ricaricarlo. *File → Ricarica dal disco* lo ricarica a mano.

## Codifiche e fine riga
- CorbolPad riconosce **UTF-8** (con e senza BOM), **UTF-16 LE/BE** e **ANSI**. Dal menu **Codifica** o dalla barra di stato scegli con quale codifica salvare, oppure **riapri** il file con un'altra codifica se i caratteri accentati appaiono sbagliati.
- Se un carattere non esiste nella codifica scelta (per esempio un emoji in ANSI), CorbolPad lo dice prima di salvare.
- **Fine riga** Windows (CRLF), Unix (LF) e Mac (CR): riconosciuti all'apertura, si convertono da *Codifica → Fine riga*.

## Cerca e sostituisci
La barra di ricerca compare in basso:

| Tasti | Azione |
|---|---|
| `Ctrl+F` | trova (cerca mentre scrivi) |
| `Ctrl+H` | sostituisci |
| `F3` / `Maiusc+F3` | successivo / precedente |
| `Ctrl+G` | vai a riga |

Opzioni: **Aa** maiuscole/minuscole, **ab|** parola intera, **.\*** espressione regolare (nella sostituzione `\1`, `\2`... riprendono i gruppi). *Sostituisci tutto* si annulla in un colpo solo con `Ctrl+Z`.

## Modifica
| Tasti | Azione |
|---|---|
| `Ctrl` + clic | aggiunge un cursore (multi-cursore) |
| `Alt` + trascina | selezione rettangolare |
| `Ctrl+D` | duplica riga o selezione |
| `Ctrl+Maiusc+L` | elimina riga |
| `Ctrl+Maiusc+U` / `Ctrl+U` | MAIUSCOLE / minuscole |
| `F5` | inserisce data e ora |
| `Ctrl+Z` / `Ctrl+Y` | annulla / ripeti |

## Visualizza
- **A capo automatico**: `Alt+Z`
- **Numeri di riga**, **spazi e tabulazioni**, **fine riga** visibili, **barra di stato**
- **Zoom**: `Ctrl` + rotellina, `Ctrl++`, `Ctrl+-`, `Ctrl+0` per tornare normale
- **Carattere** a scelta
- **Tema**: chiaro, scuro o come Windows

## File recenti
*File → File recenti* elenca gli ultimi file aperti; *Svuota elenco* lo cancella.

## Menu ?
- **Lingua / Language**: vedi [[Lingue e traduzioni|Lingue-e-traduzioni]]
- **Controlla aggiornamenti** e **Aggiorna automaticamente**: vedi [[Installazione]]
- **Informazioni su CorbolPad**: versione, licenza e componenti usati
