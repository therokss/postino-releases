# postino-releases — regole

Regole per chiunque lavori su questo repository (persone, Claude, Codex).

- **È pubblico.** File, commit, PR e commenti li vede chiunque: niente dettagli interni, dati di utenti o clienti,
  indirizzi, chiavi o token.
- **Contiene solo le release di Postino per Windows** (pacchetti e aggiornamenti) e questi documenti. Le release
  e i tag `win-v*` li crea soltanto la CI del repository del codice di Postino, quando l'utente lo decide. Nessuno
  carica, modifica o cancella a mano release, file allegati o tag.
- **Niente codice qui:** niente script, workflow o configurazioni. Il codice sta nel repository del codice.
- **Si cambiano solo i documenti** (`README.md`, `CLAUDE.md`, `AGENTS.md`), con una PR. Le PR le unisce l'utente.
- **Rami:** `claude/<argomento>` per Claude, `codex/<argomento>` per Codex; mai un commit sul ramo dell'altro, mai
  un push su `main`.
- **Commenti su GitHub:** escono con l'account dell'utente. Claude li firma «Claude:» e li chiude col piè di pagina
  di Claude Code.
- Una regola nuova va in questo file; `AGENTS.md` cambia solo se Codex sbaglia una regola.
