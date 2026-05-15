# Microsoft Copilot Studio – Guardrail e Sicurezza

## Introduzione ai guardrail

I **guardrail** in Copilot Studio sono l'insieme dei meccanismi tecnici e di governance che limitano, controllano e proteggono il comportamento dell'agente conversazionale. Operano a più livelli: dall'infrastruttura AI sottostante fino alle politiche di accesso e ai controlli editoriali dei topic.

---

## 1. Guardrail a livello di modello AI (Content Safety)

Quando Copilot Studio utilizza Azure OpenAI come motore generativo, il traffico passa automaticamente attraverso **Azure AI Content Safety**, un servizio che analizza input e output in tempo reale.

### Filtri di contenuto predefiniti

| Categoria | Livello predefinito | Configurabile |
|---|---|---|
| Violenza | Medio | Sì (con approvazione Microsoft) |
| Odio / Discriminazione | Medio | Sì |
| Contenuto sessuale | Basso | Sì |
| Autolesionismo | Basso | No (sempre attivo) |
| Jailbreak / Prompt injection | Attivo | Parzialmente |
| Contenuto protetto da copyright | Attivo | No |

I filtri restituiscono un punteggio di gravità (Safe / Low / Medium / High) e bloccano o riscrivono la risposta se supera la soglia configurata.

### Groundedness detection

Il modello viene istruito a rispondere **solo** sulla base delle knowledge source configurate. Copilot Studio include un controllo di "grounding" che verifica che la risposta generata sia supportata dai documenti indicizzati. Risposte non supportate ("hallucination") vengono soppresse o accompagnate da un disclaimer.

---

## 2. Guardrail a livello di topic

### Topic fallback e "No match"

Quando il motore NLU non riconosce l'intento con sufficiente confidenza (threshold configurabile, default ~0.6), viene attivato il topic di sistema **Escalate** o **No match**. Il behavior predefinito è:
1. Chiedere chiarimento all'utente (re-prompt).
2. Dopo N tentativi falliti, proporre escalation a un operatore umano.
3. In modalità generativa: tentare una risposta AI prima di escalare.

### Topic off-topic e blocco esplicito

È possibile creare topic con trigger specifici che intercettano domande inappropriate e restituiscono un messaggio di rifiuto controllato, senza coinvolgere il modello AI:

```
Trigger: "come faccio a hackare", "password admin", "bypass sicurezza"
→ Risposta fissa: "Non posso aiutarti con questa richiesta."
→ Fine conversazione
```

### Controllo del system prompt

Per gli agenti generativi, il system prompt (istruzioni di sistema al modello) è configurabile dall'autore e include sezioni fisse protette da Microsoft che non possono essere sovrascritte:
- Divieto di impersonare persone reali.
- Divieto di generare contenuti illegali.
- Obbligo di trasparenza sull'identità AI.

---

## 3. Guardrail a livello di ambiente e governance

### Data Loss Prevention (DLP)

Le policy DLP di Power Platform si applicano anche a Copilot Studio. Gli amministratori possono:
- Classificare i connettori in gruppi **Business**, **Non-business** o **Blocked**.
- Impedire che un copilot mescoli dati aziendali sensibili con connettori consumer.
- Bloccare l'uso di connettori specifici per categoria di ambiente.

### Ambienti separati

Microsoft raccomanda la separazione tra:
- **Ambiente di sviluppo**: authoring e test, dati fittizi.
- **Ambiente di test/UAT**: dati reali anonimi, test di accettazione.
- **Ambiente di produzione**: policy DLP restrittive, auditing completo.

### Managed Environments

Con Managed Environments (Power Platform Premium), gli amministratori ottengono:
- **Copilot usage insights**: visibilità centralizzata su tutti i copilot del tenant.
- **Sharing restrictions**: limiti su chi può condividere o pubblicare copilot.
- **IP firewall**: restrizione degli accessi a Copilot Studio per intervallo IP aziendale.
- **Customer Managed Keys (CMK)**: cifratura dei dati con chiavi proprie anziché Microsoft.

---

## 4. Guardrail a livello di pubblicazione

### Revisione prima della pubblicazione

Copilot Studio non pubblica automaticamente le modifiche all'utente finale. Ogni rilascio richiede un'azione esplicita di **Publish** da parte dell'autore. È possibile configurare approvazioni nel processo di CI/CD tramite Power Platform CLI.

### Canali controllati

Ogni canale di pubblicazione può essere abilitato o disabilitato indipendentemente. Ad esempio, un copilot interno può essere pubblicato solo su Teams (accesso limitato al tenant) senza esporre l'endpoint web pubblico.

### Autenticazione obbligatoria per canale

È possibile richiedere autenticazione prima che l'utente possa interagire con il copilot, indipendentemente dal canale. Vedi il documento dedicato all'autenticazione per i dettagli.

---

## 5. Audit, logging e conformità

| Funzionalità | Dettaglio |
|---|---|
| **Audit log** | Attività degli autori (creazione, modifica, pubblicazione) registrate in Microsoft Purview Audit |
| **Conversation transcripts** | Disponibili in Dataverse, retention configurabile |
| **Compliance** | SOC 1/2, ISO 27001, GDPR, HIPAA BAA (con configurazione appropriata) |
| **Residenza dei dati** | Configurabile per area geografica (EU, US, ecc.) tramite selezione dell'ambiente |
| **Microsoft Purview** | Integrazione per classificazione e protezione dei dati nelle conversazioni |

---

## 6. Protezione da prompt injection

Copilot Studio implementa diversi strati di difesa contro gli attacchi di prompt injection (tentativi dell'utente di manipolare il comportamento del modello tramite input malevoli):

1. **Input sanitization**: caratteri e sequenze sospette vengono normalizzati prima di essere inviati al modello.
2. **Instruction hierarchy**: le istruzioni di sistema hanno priorità su qualsiasi contenuto dell'utente.
3. **Grounding context isolation**: il contesto dei documenti è separato logicamente dall'input utente.
4. **Jailbreak classifier**: un classificatore binario analizza ogni turno e può bloccare la risposta.
5. **Topic-level override**: se un topic classico intercetta la richiesta prima del modello AI, il rischio di injection si riduce drasticamente.

---

## 7. Raccomandazioni operative

- Abilitare sempre l'autenticazione per copilot che accedono a dati aziendali.
- Usare variabili di autenticazione per personalizzare l'accesso ai dati (non passare mai credenziali in testo libero).
- Configurare DLP policy restrittive in produzione.
- Revisionare periodicamente i transcript delle conversazioni per rilevare pattern anomali.
- Usare topic di blocco esplicito per le categorie di domande fuori perimetro.
- Non esporre endpoint Direct Line senza autenticazione in ambienti con dati sensibili.
