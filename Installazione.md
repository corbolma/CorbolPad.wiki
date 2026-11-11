# Installazione

## Requisiti
- Windows 10 o Windows 11 a 64 bit
- .NET Framework 4.6.2 o successivo (già incluso in Windows)
- **Non servono permessi di amministratore**

## Installare
1. Scarica `AppPad-Setup-X.Y.Z.exe` dalla pagina [Releases](https://github.com/corbolma/AppPad/releases/latest).
2. Avvialo. Se Windows mostra *"Windows ha protetto il PC"*, clicca **Ulteriori informazioni → Esegui comunque** (vedi [[Domande frequenti|Domande-frequenti]]).
3. Scegli le opzioni:
   - **Aggiungi "Apri con AppPad" al tasto destro dei file**
   - **Proponi AppPad per aprire i file di testo** ("Apri con" e App predefinite)
   - **Crea un collegamento sul desktop**
   - **Avvia AppPad al termine**
4. Clicca **Installa**.

AppPad viene installato solo per il tuo utente in `%LOCALAPPDATA%\Programs\AppPad` e compare nel menu Start.

## Usarlo come programma predefinito per i .txt
L'installer non cambia mai da solo il programma predefinito (Windows non lo permette, e non sarebbe corretto). Con l'opzione *Proponi AppPad per aprire i file di testo* AppPad compare nell'elenco: **Impostazioni → App → App predefinite → AppPad**, oppure tasto destro su un file `.txt` → **Apri con → Scegli un'altra app → AppPad → Sempre**.

## Aggiornare
Di solito non serve fare nulla: l'**aggiornamento automatico** (attivo di default) controlla una volta al giorno se c'è una versione nuova, scarica l'installer, lo verifica con l'impronta SHA-256 pubblicata nella release e lo installa **quando chiudi AppPad**. Sulla barra dei menu compare **Aggiornamento pronto** se vuoi installarlo subito. Alla riapertura ritrovi le stesse schede, anche quelle non salvate.

- *? → Controlla aggiornamenti* controlla subito.
- *? → Aggiorna automaticamente* attiva o spegne il controllo giornaliero.
- Una copia non installata (avviata da un'altra cartella) avvisa soltanto.

Puoi anche scaricare e avviare a mano il nuovo installer. Il pulsante indica cosa succederà:

| Pulsante | Significato |
|---|---|
| **Installa** | AppPad non è installato |
| **Aggiorna** | è installata una versione più vecchia |
| **Reinstalla** | è già installata la stessa versione |
| **Installa comunque** | è installata una versione **più recente**: attenzione, tornerai indietro |

L'installer chiude AppPad se è aperto, sostituisce i file e **mantiene impostazioni e sessione**.

## Disinstallare
**Impostazioni → App → App installate → AppPad → Disinstalla**.

Vengono rimossi programma, collegamenti, "Apri con AppPad" e le associazioni ai file. La disinstallazione chiede se eliminare anche i **dati** (impostazioni, schede non salvate, file dell'assistente locale): di default li tiene.

## Installazione silenziosa
Per installare su più PC o da uno script:

| Comando | Effetto |
|---|---|
| `AppPad-Setup-X.Y.Z.exe /silent` | installa o aggiorna senza finestre, mantenendo le opzioni già scelte |
| `AppPad-Setup-X.Y.Z.exe /silent /force` | come sopra, anche se è installata una versione più recente |
| `"%LOCALAPPDATA%\Programs\AppPad\Uninstall.exe" /uninstall /silent` | disinstalla senza finestre, **mantenendo** i dati |
| `... /uninstall /silent /purge` | disinstalla ed elimina anche i dati |

Codici di uscita: `0` riuscito, `2` errore, `3` non installato perché c'è già una versione più recente (senza `/force`).

## Dove salva i dati
| Cosa | Dove |
|---|---|
| Impostazioni | `%APPDATA%\AppPad\settings.txt` |
| Sessione (schede aperte) | `%LOCALAPPDATA%\AppPad\session.txt` |
| Testo non salvato | `%LOCALAPPDATA%\AppPad\backup\` |
| Motore dell'editor | `%LOCALAPPDATA%\AppPad\bin\<impronta>\Scintilla.dll` (estratto dall'exe al primo avvio) |
| Assistente locale | `%LOCALAPPDATA%\AppPad\ai\` (modello e llama.cpp) |
| Aggiornamenti scaricati | `%LOCALAPPDATA%\AppPad\update\` |
