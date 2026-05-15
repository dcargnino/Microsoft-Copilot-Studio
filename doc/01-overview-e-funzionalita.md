# Microsoft Copilot Studio – Panoramica e Funzionalità

## Cos'è Microsoft Copilot Studio

Microsoft Copilot Studio è la piattaforma low-code/no-code di Microsoft per la creazione, configurazione e pubblicazione di agenti conversazionali (copilot). È l'evoluzione diretta di Power Virtual Agents, arricchita con capacità di intelligenza artificiale generativa basate sui modelli linguistici di grandi dimensioni (LLM) di Azure OpenAI.

Copilot Studio consente a team IT, sviluppatori e utenti business di costruire chatbot e assistenti virtuali senza richiedere competenze avanzate di programmazione, pur offrendo estensioni avanzate per chi necessita di personalizzazioni profonde.

---

## Architettura della piattaforma

```
┌──────────────────────────────────────────────────────┐
│                Microsoft Copilot Studio               │
│                                                      │
│  ┌──────────────┐   ┌────────────────────────────┐  │
│  │   Designer   │   │    Runtime Engine          │  │
│  │  (Low-code   │   │  (NLU + Generative AI)     │  │
│  │   canvas)    │   │                            │  │
│  └──────────────┘   └────────────────────────────┘  │
│          │                     │                     │
│  ┌───────▼─────────────────────▼──────────────────┐  │
│  │         Connectors & Integrations              │  │
│  │  Teams │ SharePoint │ Power Platform │ Azure   │  │
│  └────────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────────┘
```

La piattaforma è ospitata su Azure e rispetta il modello di sicurezza e conformità di Microsoft 365.

---

## Funzionalità principali

### 1. Authoring visuale dei topic

Il cuore del designer è il **canvas a nodi**: ogni conversazione è modellata come un grafo di nodi collegati che rappresentano:

| Tipo di nodo | Scopo |
|---|---|
| **Trigger** | Riconosce l'intento dell'utente (frasi di esempio, entità) |
| **Messaggio** | Invia testo, immagini, card adattive all'utente |
| **Domanda** | Pone una domanda e attende una risposta tipizzata |
| **Condizione** | Biforcazione logica del flusso |
| **Azione** | Chiama un connettore, un flusso Power Automate o un'API |
| **Topic redirect** | Richiama un altro topic |
| **Fine conversazione** | Chiude il flusso o richiede valutazione |

Ogni topic è composto da frasi di addestramento che il motore NLU (Natural Language Understanding) usa per riconoscere l'intenzione dell'utente. Il riconoscimento avviene sia tramite modelli ML proprietari sia tramite Azure OpenAI quando si abilita la modalità generativa.

### 2. Modalità Classic vs Generativa

Copilot Studio supporta due paradigmi di risposta che possono coesistere all'interno dello stesso agente:

**Modalità Classic (flussi deterministici)**
- L'agente risponde seguendo topic predefiniti con percorsi rigidamente controllati.
- Massimo controllo editoriale: ogni risposta è scritta esplicitamente.
- Adatta a scenari normativi o dove la precisione testuale è critica.

**Modalità Generativa (AI generativa)**
- L'agente genera risposte in linguaggio naturale attingendo a una o più knowledge source.
- Basata su Azure OpenAI (GPT-4o per impostazione predefinita nei tenant con licenza appropriata).
- Adatta per FAQ dinamiche, documentazione tecnica, basi di conoscenza estese.

Il comportamento ibrido è possibile: un topic classico può "passare il controllo" alla generazione AI per domande fuori scope, e viceversa un topic generativo può escalare a un flusso deterministico per operazioni transazionali.

### 3. Gestione delle entità

Copilot Studio include entità predefinite (data, ora, numero, valuta, paese, ecc.) e supporta entità personalizzate di tipo:
- **Lista chiusa**: valori enumerati con sinonimi.
- **Espressione regolare**: per pattern strutturati (codici, numeri di ordine).
- **Machine Learning**: per entità contestuali apprese da esempi.

### 4. Variabili e gestione dello stato

Le variabili permettono di mantenere contesto lungo la conversazione:
- **Variabili di topic**: scope locale al topic corrente.
- **Variabili globali**: condivise tra tutti i topic della sessione.
- **Variabili di sistema**: fornite automaticamente (canale, ID utente, timestamp, ecc.).
- **Variabili di autenticazione**: popolate dopo il login (nome, email, token, ruoli).

### 5. Orchestrazione multi-topic

- **Topic di sistema**: gestiscono eventi speciali (saluto, fallback, escalation, errore) e sono personalizzabili.
- **Topic di fallback**: attivati quando nessun intento viene riconosciuto; possono reindirizzare alla generazione AI.
- **Escalation ad agente umano**: integrazione nativa con Dynamics 365 Customer Service, Omnichannel for Customer Service e soluzioni di terze parti tramite API.

### 6. Test e analytics

- **Pannello di test integrato**: simula conversazioni nel browser durante lo sviluppo.
- **Analytics del copilot**: dashboard con sessioni, tasso di risoluzione, topic più frequenti, punti di abbandono.
- **CSAT (Customer Satisfaction)**: raccolta automatica del feedback utente a fine sessione.
- **Diagnostica dei topic**: evidenzia i topic con bassa affidabilità di riconoscimento.

### 7. Canali di pubblicazione

Un copilot può essere pubblicato simultaneamente su più canali:

| Canale | Note |
|---|---|
| Microsoft Teams | Integrazione nativa, app manifest automatico |
| Sito web / portale | Snippet HTML/JavaScript o widget iframe |
| SharePoint | Web part dedicata |
| Mobile app | Via Direct Line API |
| Facebook Messenger | Connettore predefinito |
| Slack | Connettore predefinito |
| Telephony / IVR | Tramite Azure Communication Services |
| Email | Tramite Power Automate |
| API custom | Direct Line REST/WebSocket |

---

## Licenze e prerequisiti

| Componente | Requisito minimo |
|---|---|
| Copilot Studio authoring | Licenza Copilot Studio (precedentemente PVA) o Microsoft 365 E3/E5 + add-on |
| Generative AI (Azure OpenAI) | Tenant Azure con Azure OpenAI Service abilitato |
| Integrazione Teams | Microsoft 365 con Teams |
| Power Automate flows | Licenza Power Platform inclusa o standalone |
| Dataverse | Incluso con Power Platform |

---

## Aggiornamenti recenti rilevanti (2024–2025)

- **Agenti autonomi**: oltre al modello Q&A, Copilot Studio supporta agenti che pianificano ed eseguono task multi-step (agenticità).
- **Multi-agente**: un copilot può orchestrare altri copilot specializzati.
- **Prompt personalizzati**: possibilità di definire system prompt custom per i modelli generativi.
- **Sicurezza del prompt (prompt hardening)**: meccanismi per prevenire prompt injection e jailbreak.
- **Connettori certificati**: oltre 1.000 connettori Power Platform disponibili come azioni.
