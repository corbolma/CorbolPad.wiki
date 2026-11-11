# Lingue e traduzioni

*English summary at the bottom.*

AppPad è disponibile in **italiano** e **inglese**, e altre lingue si possono aggiungere con un semplice file di testo.

## Cambiare lingua
Menu **? → Lingua / Language**:

| Voce | Effetto |
|---|---|
| *Automatica (lingua di Windows)* | predefinita: usa la lingua di Windows se AppPad la conosce, altrimenti l'inglese |
| *Italiano*, *English*, ... | forza una lingua, indipendentemente da Windows |

La voce *Lingua / Language* ha sempre il nome in entrambe le lingue, così si trova anche se l'interfaccia è in una lingua che non si capisce.

La scelta è salvata in `%APPDATA%\AppPad\settings.txt`. Anche **l'installer e la disinstallazione** usano la lingua scelta nell'app; alla prima installazione usano quella di Windows.

## Aggiungere una lingua
AppPad è open source (licenza MIT): le traduzioni sono benvenute, **non serve saper programmare**.

1. Nel repository, copia [`lang/_template.txt`](https://github.com/corbolma/AppPad/blob/main/lang/_template.txt) in `lang/<codice>.txt`, con il codice di lingua di Windows: `de.txt` (tedesco), `fr.txt` (francese), `es.txt` (spagnolo), `pt-BR.txt` (portoghese brasiliano)...
2. Nella prima riga scrivi il nome della lingua nella lingua stessa: `language = Deutsch`
3. Scrivi ogni traduzione dopo ` = `:
   ```
   &Save = &Speichern
   Downloading {0} = {0} wird heruntergeladen
   ```
4. Controlla con `lang-check.ps1`, compila con `build.bat` e prova dal menu *Lingua / Language*.
5. Apri una **pull request** con il nuovo file.

Regole:
- il testo a sinistra (inglese) è la chiave e **non va modificato**;
- mantieni i segnaposto `{0}`, `{1}` e gli a capo scritti come `\n`;
- `&` indica la lettera sottolineata nei menu (`Alt` + lettera): mettila su una lettera della parola tradotta;
- una riga vuota o mancante viene mostrata in inglese;
- le righe che iniziano con `#` sono commenti; salva il file in **UTF-8**;
- i testi brevi (pulsanti, etichette) devono restare brevi.

Le istruzioni che AppPad manda all'assistente sono in inglese e non si traducono: l'assistente risponde nella lingua del testo.

## Mantenere aggiornate le traduzioni
Quando nel codice si aggiungono o cambiano testi, `lang-check.ps1`:
- rigenera `lang/_template.txt` con tutte le frasi da tradurre;
- per ogni lingua elenca le frasi **mancanti**, quelle **obsolete** non più usate e i **segnaposto** sbagliati (in questo caso esce con errore).

```bat
powershell -ExecutionPolicy Bypass -File lang-check.ps1
```

Per chi modifica il codice: ogni nuovo testo visibile va scritto con `L.T("italiano", "english")`, oppure `L.F("Scarico {0}", "Downloading {0}", nome)` se contiene parti variabili. Mai costruire frasi a pezzi (`"Scarico " + nome`): non sarebbero traducibili.

---

## English
AppPad speaks **English and Italian**: it follows the Windows display language, and you can switch from **? → Lingua / Language**.
**Want AppPad in your language?** Copy `lang/_template.txt` to `lang/<code>.txt` (e.g. `de.txt`), fill in the translations after ` = `, and open a pull request — no coding required.
Full instructions: [lang/README.md](https://github.com/corbolma/AppPad/blob/main/lang/README.md).
