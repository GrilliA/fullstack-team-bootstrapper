# Rischio, modelli e limiti economici

## Scelta del livello

Seleziona il livello dal cambiamento effettivo e registra la motivazione. Il
livello definisce profondità delle evidenze; non concede permessi a installare,
creare test o modificare dati e non obbliga ad aggiungere una suite.

| Livello | Quando usarlo | Evidenze pertinenti |
| --- | --- | --- |
| quick | Intervento locale con impatto circoscritto | Controllo mirato disponibile, verifica del comportamento interessato e lettura del diff |
| standard | Flusso o feature che collega più componenti | Controlli statici pertinenti, stati/interazioni browser e review distinta se disponibile |
| deep | Componenti condivisi, auth/ruoli, contratti o stato delicati | Analisi dei chiamanti e dei contratti, regressioni sui percorsi coinvolti, viewport pertinenti e review indipendente |

La review deve riportare finding con gravità, file/riga, motivo e verifica utile.
Non modificare il diff durante la review. Se manca un reviewer distinto, dichiara
il limite; non equiparare autoreview a review indipendente. Nessun livello
trasforma controlli non eseguiti in Passed. Un'eccezione motivata resta visibile
nel report e non rende verificata la parte esclusa.

Figma/design review si attiva quando esiste un riferimento previsto o richiesto:
prima dell'implementazione mappa frame, varianti, token e componenti reali; dopo
confronta viewport e stati equivalenti, misurando discrepanze. Senza accesso al
riferimento, continua il lavoro indipendente e marca conformità Figma Not Run.

## Modelli per ruolo

Ogni ruolo ha una preferenza indipendente dal provider (profilo e livello di ragionamento) che si traduce in valori reali solo per il provider scelto. La fonte è `assets/model-profiles.json`:

- `agent_defaults`: subagent → profilo (`inherit`, `economy`, `balanced`, `capable`), effort e motivo. Developer su `inherit` con effort medio, perché l'incarico arriva già delimitato; QA, analisi del design e review pre-commit su `economy`; review completa su `balanced` con effort alto; failure analyzer su `capable`.
- `session_advice`: modello consigliato per la sessione dell'orchestratore secondo il livello del task. È un consiglio per l'utente, non viene scritto in nessun file.
- `providers`: per ogni provider, se modello ed effort si possono impostare per subagent, quali identificativi corrispondono ai profili, la fonte e la data dell'ultima verifica.

### Passo obbligatorio: verifica e conferma

I nomi dei modelli invecchiano in fretta e non vanno scritti a memoria.

1. **Verifica.** Prima di proporre, confronta la riga del provider con la sua documentazione ufficiale e con i modelli realmente disponibili nella sessione. Se è cambiata o `verified` è vecchio, aggiorna la riga e la data in una copia di lavoro e dillo all'utente. Un identificativo non verificato resta fuori da `profiles`: il subagent corrispondente cade su `inherit`.
2. **Proponi.** `node scripts/validate_config.mjs models --provider <provider> --stacks fe,be` stampa la tabella subagent, profilo, modello, effort e motivo, più il consiglio per la sessione e i limiti del provider. Mostrala in chat così com'è.
3. **Chiedi conferma.** L'utente approva o corregge riga per riga. Non scegliere modelli da solo e non trattare il silenzio come consenso.
4. **Registra.** Scrivi in team.json `agent_models` (subagent → `{ "model", "effort" }`) e `models_confirmed` (`{ "by", "date" }`). Il validatore rifiuta uno stage con valori diversi da `inherit` senza conferma registrata.

### Cosa viene scritto davvero

| Provider | Modello per subagent | Effort per subagent | File nativi scritti dallo stage |
| --- | --- | --- | --- |
| claude-code | Sì | Sì | `.claude/agents/*.md`, con `model` ed `effort` nel frontmatter |
| codex | Sì | Sì | `.codex/agents/*.toml`, con `model` e `model_reasoning_effort` |
| gemini | Sì | No | `.gemini/agents/*.md`, con `model` nel frontmatter; gli identificativi dei modelli vanno verificati al bootstrap |
| manual | No | No | Nessuno: tutti i ruoli usano il modello della sessione |

I subagent di Codex e Gemini nascono dagli stessi testi di quelli di Claude Code. Due limiti da dire all'utente: in Codex un file di subagent non può renderlo di sola lettura, perché sandbox e permessi vengono dalla sessione principale; in Gemini lo stage non scrive l'elenco `tools`, quindi il subagent eredita gli strumenti della sessione. In entrambi i casi reviewer e analyzer restano di sola lettura per istruzione, non per vincolo. Il validatore rifiuta un effort per subagent dove il provider non lo prevede.

Dove il provider non espone la scelta, mantieni `inherit` e segnala il limite. I profili `models` e `role_models` di team.json restano per compatibilità con i ruoli portabili; ciò che lo stage applica è `agent_models`.

Mantieni incarichi piccoli e contesto pertinente; evita duplicazione di discovery e deleghe che costano più del lavoro. Non ridurre i criteri di accettazione per risparmiare chiamate. Costi e token sono **unknown** senza dati misurati del provider: non derivarli dal numero dei task e non inventare stime. La riga `Misure:` dei file dei task e `task_metrics.mjs` servono a confrontare nel tempo le configurazioni scelte.

## Retry ed escalation

Un retry è un tentativo successivo al primo fallimento. Per un medesimo impedimento
sono consentiti al massimo due retry, conservando il conteggio attraverso cambi
di agente, modello e strategia. Prima di ripetere raccogli evidenze e correggi una
causa plausibile; dopo due fallimenti dello stesso approccio cambialo e aggiorna
il piano, senza azzerare il budget. Non consumare retry per attendere informazioni
che solo l'utente può fornire.

Al limite ferma il task e i dipendenti, salva checkpoint, prove e analisi
(causa osservata/ipotizzata/confermata), poi presenta un'escalation concreta.
L'escalation non autorizza automaticamente un modello più costoso o uno scope più
ampio. Continua solo i task indipendenti già autorizzati. Per i dettagli operativi
usa il protocollo di recovery del pacchetto.
