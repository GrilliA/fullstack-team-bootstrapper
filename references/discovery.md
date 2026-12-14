# Discovery

## Fonti

- Leggi AGENTS.md applicabili e riferimenti pertinenti a frontend, design system, API, traduzioni e sviluppo locale.
- Leggi stato Git e file non versionati per preservare il lavoro esistente. Non stampare segreti né leggere indiscriminatamente .env e sessioni auth.
- Esamina manifest, lockfile, configurazioni build/lint/TypeScript e documentazione di avvio.
- Segui un campione rappresentativo: pagina, routing, chiamata API, componente condiviso, stato e stylesheet. Leggi chiamanti e implementazioni prima di proporre pattern nuovi.
- Individua skill, workflow e configurazioni agenti già presenti e il loro ambito. Non modificare config globali per adattarle a un progetto.
- Verifica tool Figma, browser, terminale e delega realmente disponibili. Un tool disponibile non dimostra accesso al design o autenticazione all'app.

Usa ricerche mirate. Non assumere React, TypeScript, npm, localhost:3000, server avviato o mancanza di test.

## Istruzioni mancanti

Il team generato si appoggia ad AGENTS.md: senza, developer e reviewer non hanno regole di progetto da rispettare. Se la scansione non trova AGENTS.md alla root:

1. **Prepara la bozza** fuori dal repository: `node scripts/validate_config.mjs instructions REPO --provider <provider> --output <directory nuova esterna>`. Il comando riempie le sezioni standard (confini del progetto, sviluppo locale, riferimenti, validazione, modifiche e segreti, lessons) solo con fatti della scansione: stack con il file che lo prova, comandi letti dai manifest e non eseguiti, documenti trovati. Ciò che non si ricava dal codice resta come riga `TODO:`.
2. **Mostrala in chat** insieme alle domande aperte che il comando elenca. Fai al massimo tre domande per volta e sostituisci i `TODO:` con le risposte; quelli senza risposta restano visibili, non si inventano.
3. **Chiedi conferma prima di scrivere.** Copia i file nel repository solo dopo il sì dell'utente e mai sopra un file esistente. Non fare commit: decide l'utente se e come versionarlo.
4. **File del provider.** Codex legge AGENTS.md direttamente. Per Claude Code la bozza include un `CLAUDE.md` con la sola riga `@AGENTS.md`; se un CLAUDE.md esiste già, proponi di aggiungere l'import senza riscriverlo. Per Gemini CLI proponi di impostare `context.fileName` nel suo settings.json, dopo aver verificato chiave e posizione sulla documentazione.

Se AGENTS.md esiste ma è scarno, non riscriverlo: elenca in chat le sezioni standard che mancano e lascia decidere l'utente.

## Output: project-context.md

Documenta fonti e fatti, distinguendo dichiarazioni nella documentazione da verifiche eseguite:

| Area | Informazioni |
| --- | --- |
| Istruzioni | Percorsi e vincoli su scope, test, approvazioni, dati e worktree |
| Frontend | Framework/versioni, linguaggi, entrypoint e struttura feature |
| UI | Componenti, token, stili, responsive, accessibilità e Storybook |
| Contratti | API client, auth/ruoli, routing, stato, loading/error/empty |
| Comandi | Avvio, lint, typecheck, i18n, build; cwd ed effetti collaterali |
| QA | Suite reali, harness, target e baseline esistenti |
| Dove vanno i test | Destinazione delle prove prima del codice (repository o progetto QA esterno), runner e comando, permesso a scriverle prima del fix; sezione `## Dove vanno i test` del contesto |
| Tool | Accesso Figma/browser/subagent verificato o mancante |
| Riusi | Skill e workflow con percorso e responsabilità |

Non conservare credenziali, cookie, token o dati personali delle API.

## Intervista

Ricava prima le risposte dalle fonti. Raggruppa al massimo tre decisioni correlate per volta; domande possibili solo se necessarie:

- Dove vanno i test che provano il comportamento prima del codice (prova rossa, baseline)? Nel repository, se ha un runner adatto, o in un progetto QA esterno (per esempio Panel → `QbpanelQA`)? Con quale runner e comando, e si possono scrivere prima del fix senza chiedere ogni volta? Senza runner né harness la prova è una riproduzione browser registrata.
- Dove tenere il QA esterno e quale ambiente raggiungere? Se non deciso, genera istruzioni e marca QA non configurato.
- Quali account/ruoli e flussi sono sicuri? Quali operazioni modificano dati?
- Quale file/frame Figma usare? Se manca, consenti workflow funzionali senza attestare conformità visiva.
- Sono autorizzati anche creazione/esecuzione test o solo bootstrap?

Non chiedere conferma di convenzioni già dimostrate. Registra le risposte nel contesto del progetto, non come nuove regole globali.
