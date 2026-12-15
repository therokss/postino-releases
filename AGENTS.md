# postino-releases — istruzioni per Codex

**Prima di tutto leggi [`CLAUDE.md`](CLAUDE.md) per intero:** sono le regole di questo repository e valgono anche
per te. Qui ripeto solo le regole di lavoro fra te e Claude.

## Git

- Rami `codex/<argomento>` nati da `main`, pubblicati subito, con la PR aperta presto (anche in bozza).
- Mai un commit su un ramo `claude/*` o di altri, mai un push su `main`, mai unire o chiudere una PR (le unisce
  l'utente).
- L'ultima riga di ogni commit è `Agente: Codex`. Mai `--no-verify`.
- Il repository è pubblico: niente dettagli interni, dati o indirizzi, né nei file né nei commenti.

## Revisione e consegna (Review guidelines)

- A lavoro finito togli la bozza e scrivi «Consegna» nella descrizione: cosa è fatto, cosa non hai verificato.
- Ogni ora Claude rilegge le tue PR pronte. Se il suo commento finisce con «@codex fix it: …», correggi solo i
  punti numerati, una volta, sullo stesso ramo. Un punto che misurando risulta sbagliato non lo esegui: lo scrivi
  nella PR.
- Quando su una PR `claude/*` qualcuno scrive «@codex review», fai una revisione leggera senza scrivere sul ramo
  di Claude. Guarda duplicazione, sensatezza, tecnologia (senza riscritture per gusto), falle (accessi, dati,
  segreti, dettagli interni esposti in un repository pubblico) e prove. Segnala solo difetti veri, con file e riga.

## Piano prima di un lavoro grande

- Qui è grande tutto quello che tocca release, tag, file allegati, permessi o impostazioni del repository, o che
  va fatto insieme al repository del codice.
- Prima di cominciare apri la PR in bozza e scrivi il piano nella descrizione (qui non si aggiungono file di
  lavoro), con «## Piano» e «## Domande» (numerate, ognuna con l'opzione consigliata, oppure «Nessuna»).
- Se non hai domande, continui. Se ne hai, ti fermi finché Claude non scrive «@codex procedi». Se l'utente non
  risponde in 3 ore, Claude ti fa procedere con l'opzione consigliata solo per le scelte che si possono disfare;
  permessi, soldi e dati aspettano l'utente.
- Se l'utente ti dice «senza piano», parti subito.
