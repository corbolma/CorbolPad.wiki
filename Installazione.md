# Installazione

## Requisiti
- Windows 10 o Windows 11 a 64 bit
- .NET Framework 4.6.2 o successivo (già incluso in Windows)
- **Non servono permessi di amministratore**

## Installare
1. Scarica `CorbolPad-Setup-X.Y.Z.exe` dalla pagina [Releases](https://github.com/corbolma/CorbolPad/releases/latest).
2. Avvialo. Se Windows mostra *"Windows ha protetto il PC"*, clicca **Ulteriori informazioni → Esegui comunque** (vedi [[Domande frequenti|Domande-frequenti]]).
3. Scegli le opzioni:
   - **Aggiungi "Apri con CorbolPad" al tasto destro dei file**
   - **Proponi CorbolPad per aprire i file di testo** ("Apri con" e App predefinite)
   - **Crea un collegamento sul desktop**
   - **Avvia CorbolPad al termine**
4. Clicca **Installa**.

CorbolPad viene installato solo per il tuo utente in `%LOCALAPPDATA%\Programs\CorbolPad` e compare nel menu Start.

## Usarlo come programma predefinito per i .txt
L'installer non cambia mai da solo il programma predefinito (Windows non lo permette, e non sarebbe corretto). Con l'opzione *Proponi CorbolPad per aprire i file di testo* CorbolPad compare nell'elenco: **Impostazioni → App → App predefinite → CorbolPad**, oppure tasto destro su un file `.txt` → **Apri con → Scegli un'altra app → CorbolPad → Sempre**.

## Aggiornare
Di solito non serve fare nulla: l'**aggiornamento automatico** (attivo di default) controlla una volta al giorno se c'è una versione nuova, scarica l'installer, lo verifica con l'impronta SHA-256 pubblicata nella release e lo installa **quando chiudi CorbolPad**. Sulla barra dei menu compare **Aggiornamento pronto** se vuoi installarlo subito. Alla riapertura ritrovi le stesse schede, anche quelle non salvate.

- *? → Controlla aggiornamenti* controlla subito.
- *? → Aggiorna automaticamente* attiva o spegne il controllo giornaliero.
- Una copia non installata (avviata da un'altra cartella) avvisa soltanto.

Puoi anche scaricare e avviare a mano il nuovo installer. Il pulsante indica cosa succederà:

| Pulsante | Significato |
|---|---|
| **Installa** | CorbolPad non è installato |
| **Aggiorna** | è installata una versione più vecchia |
| **Reinstalla** | è già installata la stessa versione |
| **Installa comunque** | è installata una versione **più recente**: attenzione, tornerai indietro |

L'installer chiude CorbolPad se è aperto, sostituisce i file e **mantiene impostazioni e sessione**.

## Passaggio da AppPad a CorbolPad
Fino alla versione 1.0.4 l'app si chiamava **AppPad**. Per passare al nome nuovo basta l'aggiornamento automatico (o *? → Controlla aggiornamenti* in AppPad), oppure avviare l'installer di CorbolPad. L'installer:
- chiude AppPad, che salva la sessione, e sposta impostazioni, schede aperte, testo non salvato e file dell'assistente locale nelle cartelle nuove (`%APPDATA%\CorbolPad`, `%LOCALAPPDATA%\CorbolPad`);
- toglie la vecchia installazione: cartella del programma, collegamenti, "Apri con AppPad", voce in *App installate*;
- mantiene le scelte fatte: menu "Apri con" del tasto destro, associazioni ai file di testo, collegamento sul desktop;
- se avevi scelto AppPad come programma predefinito per qualche tipo di file, la scelta resta e apre CorbolPad;
- fa aprire CorbolPad all'icona fissata sulla barra delle applicazioni.

Alla riapertura ritrovi le stesse schede. Le chiavi API dell'assistente restano valide. Se l'icona fissata mostra ancora il nome AppPad, toglila e fissa di nuovo CorbolPad dal menu Start.

## Disinstallare
**Impostazioni → App → App installate → CorbolPad → Disinstalla**.

Vengono rimossi programma, collegamenti, "Apri con CorbolPad" e le associazioni ai file. La disinstallazione chiede se eliminare anche i **dati** (impostazioni, schede non salvate, file dell'assistente locale): di default li tiene.

## Installazione silenziosa
Per installare su più PC o da uno script:

| Comando | Effetto |
|---|---|
| `CorbolPad-Setup-X.Y.Z.exe /silent` | installa o aggiorna senza finestre, mantenendo le opzioni già scelte |
| `CorbolPad-Setup-X.Y.Z.exe /silent /force` | come sopra, anche se è installata una versione più recente |
| `"%LOCALAPPDATA%\Programs\CorbolPad\Uninstall.exe" /uninstall /silent` | disinstalla senza finestre, **mantenendo** i dati |
| `... /uninstall /silent /purge` | disinstalla ed elimina anche i dati |

Codici di uscita: `0` riuscito, `2` errore, `3` non installato perché c'è già una versione più recente (senza `/force`).

Se è installato **AppPad** (il nome precedente, fino alla 1.0.4), l'installazione silenziosa lo sostituisce con CorbolPad mantenendo dati e scelte (vedi sopra).

## Dove salva i dati
| Cosa | Dove |
|---|---|
| Impostazioni | `%APPDATA%\CorbolPad\settings.txt` |
| Sessione (schede aperte) | `%LOCALAPPDATA%\CorbolPad\session.txt` |
| Testo non salvato | `%LOCALAPPDATA%\CorbolPad\backup\` |
| Motore dell'editor | `%LOCALAPPDATA%\CorbolPad\bin\<impronta>\Scintilla.dll` (estratto dall'exe al primo avvio) |
| Assistente locale | `%LOCALAPPDATA%\CorbolPad\ai\` (modello e llama.cpp) |
| Aggiornamenti scaricati | `%LOCALAPPDATA%\CorbolPad\update\` |
