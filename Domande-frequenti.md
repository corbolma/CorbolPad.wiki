# Domande frequenti

### Windows dice "Windows ha protetto il PC"
È SmartScreen: compare perché l'installer **non è firmato digitalmente** (un certificato di firma ha un costo). Clicca **Ulteriori informazioni → Esegui comunque**.
Puoi verificare che il file sia quello originale confrontando l'hash SHA-256 riportato nelle note della [release](https://github.com/corbolma/CorbolPad/releases):
```powershell
Get-FileHash .\CorbolPad-Setup-X.Y.Z.exe -Algorithm SHA256
```

### Ho chiuso CorbolPad senza salvare: ho perso il testo?
No. CorbolPad non chiede di salvare alla chiusura perché conserva tutto: alla riapertura ritrovi le schede, anche senza titolo, con il testo non salvato. In più ogni 30 secondi salva una copia di sicurezza, quindi anche dopo uno spegnimento improvviso perdi al massimo gli ultimi secondi (per i documenti oltre 64 MB la copia si fa solo alla chiusura).

### I caratteri accentati appaiono sbagliati
Il file è probabilmente in una codifica diversa da quella riconosciuta (capita con vecchi file ANSI senza accenti nelle prime righe). **Codifica → Riapri con la codifica** e scegli quella giusta.

### Il file è stato cambiato da un altro programma
CorbolPad lo segnala e propone di ricaricarlo. Se nella scheda hai modifiche non salvate, ricaricando le perdi: salvale prima con un altro nome se ti servono.

### Quanto può essere grande un file?
CorbolPad è fatto per file di centinaia di MB: 300 MB si aprono in circa un secondo e occupano circa 330 MB di memoria. Il limite pratico è la memoria del PC.

### Come rendo CorbolPad il programma predefinito per i .txt?
Vedi [[Installazione|Installazione#usarlo-come-programma-predefinito-per-i-txt]]: Windows vuole che la scelta la faccia tu, in *App predefinite* o con *Apri con → Sempre*.

### Come aggiorno CorbolPad?
Non serve fare nulla: l'aggiornamento automatico scarica la nuova versione, la verifica e la installa quando chiudi CorbolPad. Per controllare subito: **? → Controlla aggiornamenti**. Vedi [[Installazione]].

### Avevo AppPad: dov'è finito?
Dalla versione 1.1.0 AppPad si chiama CorbolPad. Con l'aggiornamento si installa CorbolPad, con impostazioni e schede aperte, anche quelle non salvate: vedi [[Passaggio da AppPad a CorbolPad|Installazione#passaggio-da-apppad-a-corbolpad]].

### L'aggiornamento dice che la versione è disponibile ma non la scarica
CorbolPad scarica l'installer solo se nelle note della release c'è la sua impronta SHA-256 e coincide. Se manca, apre la pagina della release: scarica e avvia l'installer a mano.

### L'assistente dice che è spento
Attivalo in **Assistente → Impostazioni dell'assistente…** → *Attiva l'assistente*. Vedi [[Assistente]].

### L'assistente locale è lento
Sul processore il modello 4B scrive qualche decina di caratteri al secondo e la prima risposta richiede qualche secondo per caricare il modello. Prova **Misura la velocità**: se la scheda grafica è più veloce, CorbolPad la sceglie. Con poca RAM usa il modello 2B (più leggero e meno preciso).

### L'assistente locale si è disattivato da solo
Se llama.cpp si chiude all'improvviso più volte di seguito (driver della scheda grafica, poca memoria), CorbolPad lo disattiva per non bloccarsi. Nelle impostazioni dell'assistente scegli di nuovo *Assistente locale* (magari con *Processore (CPU)*) e premi OK: si riattiva.

### Posso usare il mio abbonamento Claude invece di una chiave API?
Sì, se sul PC c'è Claude Code e hai fatto il login: in **Impostazioni dell'assistente** scegli **Claude Code**. È pensato per uso personale; se non lo trova, la finestra dice che non è installato. Vedi [[Assistente|Assistente#claude-code]].

### Ho due abbonamenti Claude con utenze diverse: posso scegliere quale usare?
Sì: in **Impostazioni dell'assistente**, sotto Claude Code, la riga **Account** sceglie il login. *Aggiungi…* crea un secondo account e apre Claude Code per il login; *Accedi di nuovo…* rifà il login dell'account scelto. L'email dell'account in uso si vede nell'elenco. Vedi [[Assistente|Assistente#più-account-claude-code]].

### "Claude Code si è chiuso senza rispondere"
Di solito il login è scaduto: apri un terminale, avvia `claude` e rifai il login, poi premi di nuovo **Prova connessione**. Se usi un account diverso dal predefinito, premi invece **Accedi di nuovo…** sotto Claude Code.

### L'assistente non ha letto tutto il file
Con file molto lunghi il pannello *Chiedi all'assistente* legge i passaggi che contengono le parole della domanda e la parte intorno al cursore. Per farti rispondere su un punto preciso, usa parole che compaiono nel testo, metti una frase "tra virgolette" oppure **seleziona** la parte che ti interessa.

### CorbolPad è in inglese (o in italiano) ma voglio l'altra lingua
Di default segue la lingua di Windows. **? → Lingua / Language** e scegli quella che preferisci. Vuoi un'altra lingua? Vedi [[Lingue e traduzioni|Lingue-e-traduzioni]].

### CorbolPad invia dati da qualche parte?
No. Non c'è telemetria. Le uniche connessioni sono:
- il controllo degli aggiornamenti, una volta al giorno su `api.github.com` (si spegne da *? → Aggiorna automaticamente*), e il download dell'installer da GitHub;
- se attivi l'assistente locale, il download del modello (Hugging Face) e di llama.cpp (GitHub); poi il testo resta sul PC;
- se scegli Claude, Claude Code o un servizio compatibile OpenAI, il testo su cui lavora l'assistente e le tue domande vanno a quel servizio, solo quando usi l'assistente e dopo una conferma la prima volta.
