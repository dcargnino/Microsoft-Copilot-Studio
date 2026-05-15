# Microsoft Copilot Studio – Integrazione con Azure AI Foundry

## Cos'è Azure AI Foundry

**Azure AI Foundry** (precedentemente noto come Azure AI Studio e parzialmente come Azure Machine Learning Studio) è la piattaforma unificata Microsoft per la costruzione, valutazione e deployment di soluzioni AI enterprise. A partire dal 2024, Microsoft ha consolidato sotto Azure AI Foundry:

- **Azure OpenAI Service**: accesso ai modelli GPT-4o, GPT-4, GPT-3.5, DALL-E, Whisper, ecc.
- **Azure AI Search** (ex Cognitive Search): indice vettoriale e full-text per RAG.
- **Prompt Flow**: orchestrazione visuale di flussi LLM.
- **Model Catalog**: libreria di modelli open-source (Llama, Mistral, Phi, ecc.) e Microsoft.
- **AI Safety & Evaluation**: strumenti di valutazione e content safety.
- **Azure AI Agent Service**: agenti autonomi gestiti.

---

## Architettura dell'integrazione

```
┌─────────────────────────────────────────────────────────────┐
│                    Microsoft Copilot Studio                  │
│                                                             │
│  ┌──────────────┐    ┌──────────────────────────────────┐  │
│  │   Topics     │    │     Generative AI Orchestration  │  │
│  │  (classic)   │    │     (knowledge + LLM)            │  │
│  └──────┬───────┘    └──────────────┬───────────────────┘  │
│         │                           │                       │
│  ┌──────▼───────────────────────────▼───────────────────┐  │
│  │              Actions / Connectors Layer               │  │
│  └──────────────────────────────┬────────────────────────┘  │
└─────────────────────────────────┼────────────────────────────┘
                                  │
            ┌─────────────────────▼──────────────────────┐
            │              Azure AI Foundry               │
            │                                            │
            │  ┌───────────────┐  ┌──────────────────┐  │
            │  │ Azure OpenAI  │  │  Azure AI Search  │  │
            │  │ (GPT-4o, ecc) │  │  (RAG index)      │  │
            │  └───────────────┘  └──────────────────┘  │
            │                                            │
            │  ┌───────────────┐  ┌──────────────────┐  │
            │  │  Prompt Flow  │  │  AI Agent Service │  │
            │  │  (orchestraz) │  │  (agenti autonomi)│  │
            │  └───────────────┘  └──────────────────┘  │
            └────────────────────────────────────────────┘
```

---

## 1. Integrazione con Azure OpenAI Service

### Modello AI sottostante

Copilot Studio usa Azure OpenAI come provider LLM per le funzionalità generative. A partire dal 2024, il modello predefinito per i tenant con licenza adeguata è **GPT-4o**.

### Bring Your Own Azure OpenAI (BYOAI)

Le organizzazioni con contratti Azure OpenAI propri possono collegare la propria istanza di Azure OpenAI a Copilot Studio:

1. Nel tenant Azure, creare una risorsa **Azure OpenAI Service** nella sottoscrizione desiderata.
2. Distribuire un modello (es. `gpt-4o`, `gpt-4-turbo`).
3. In Copilot Studio > **Settings** > **AI capabilities** > collegare la risorsa Azure OpenAI.

**Vantaggi del BYOAI:**
- Controllo sulla versione del modello e sul deployment.
- Utilizzo di modelli specifici (es. GPT-4o con context window estesa).
- Separazione della fatturazione Azure OpenAI dal costo Copilot Studio.
- Applicazione di policy di rete (VNet, Private Endpoint).
- Conformità con requisiti di residenza dei dati.

### Prompt personalizzato (Custom System Prompt)

Con BYOAI, è possibile definire un **system prompt personalizzato** che guida il comportamento del modello:

```
Sei un assistente virtuale di [NomeAzienda]. 
Rispondi sempre in italiano formale.
Basa le tue risposte esclusivamente sui documenti forniti.
Non speculare su informazioni non presenti nei documenti.
Se non trovi risposta, di' "Non ho informazioni sufficienti su questo argomento".
Mantieni sempre un tono professionale e cortese.
```

---

## 2. Integrazione con Azure AI Search (RAG)

**Retrieval-Augmented Generation (RAG)** è il pattern architetturale con cui Copilot Studio recupera informazioni rilevanti da una knowledge base prima di generare la risposta.

### Flusso RAG

```
Domanda utente
      │
      ▼
 [Embedding] → Vettore della domanda
      │
      ▼
 Azure AI Search → Top-K documenti rilevanti (similarity search)
      │
      ▼
 [Contesto] → Documenti + domanda → Azure OpenAI GPT-4o
      │
      ▼
 Risposta generata + citazioni delle fonti
```

### Configurazione di Azure AI Search come knowledge source

In Copilot Studio, aggiungere una knowledge source di tipo **Azure AI Search**:

1. **Generative answers** > **Add knowledge** > **Azure AI Search**.
2. Inserire:
   - **Search service URL**: `https://{nome-servizio}.search.windows.net`
   - **Index name**: nome dell'indice Azure AI Search.
   - **API Key** (o Managed Identity): credenziali di accesso.
   - **Semantic configuration** (opzionale): per semantic ranking.
   - **Fields mapping**: quali campi dell'indice contengono titolo, contenuto, URL.

### Tipi di ricerca supportati

| Tipo | Descrizione | Quando usare |
|---|---|---|
| **Keyword** | Full-text search classica | Documenti con terminologia specifica |
| **Semantic** | Re-ranking semantico con AI | Domande in linguaggio naturale |
| **Vector** | Similarity search su embedding | Alta precisione semantica |
| **Hybrid** | Keyword + Vector combined | Raccomandato per uso generale |

---

## 3. Integrazione con Azure AI Foundry Prompt Flow

**Prompt Flow** permette di costruire pipeline di orchestrazione LLM visivamente, con testing e versioning integrati. Copilot Studio può invocare un Prompt Flow come azione:

### Scenario tipico

Un Prompt Flow complesso (es. classificazione intent + retrieval + risposta + logging) viene sviluppato in Azure AI Foundry e esposto come **endpoint REST**. Copilot Studio lo chiama tramite un'azione HTTP o un connettore Power Platform.

```
Copilot Studio Topic
      │
      ├─ Azione: Chiama endpoint Prompt Flow
      │    Input: { "question": "{System.Activity.Text}" }
      │    Output: { "answer": "...", "sources": [...] }
      │
      └─ Mostra risposta all'utente
```

### Vantaggi dell'approccio Prompt Flow

- Separazione delle responsabilità: i data scientist gestiscono il Prompt Flow, i bot developer gestiscono Copilot Studio.
- Versioning indipendente del flusso AI.
- Testing e evaluation integrati in Azure AI Foundry.
- Possibilità di A/B testing tra versioni del flusso.

---

## 4. Integrazione con Azure AI Agent Service

**Azure AI Agent Service** (lanciato in preview nel 2024) consente di creare agenti AI autonomi che pianificano ed eseguono task multi-step usando strumenti (function calling, code interpreter, file search).

### Copilot Studio come orchestratore di agenti

Copilot Studio può fungere da **orchestratore di primo livello** che delega task specifici ad agenti Azure AI:

```
Utente: "Analizza le vendite del Q3 e dimmi i 3 prodotti migliori"
                         │
              Copilot Studio (orchestratore)
                         │
                         ├─ Agente AI: recupera dati da SQL/SharePoint
                         ├─ Agente AI: esegue analisi statistica
                         └─ Agente AI: genera report in linguaggio naturale
                                      └─ Risposta all'utente
```

### Configurazione

Gli agenti Azure AI vengono esposti come endpoint e chiamati da Copilot Studio tramite:
- **Connettore HTTP** nativo.
- **Power Automate flow** con azione HTTP.
- **Plugin personalizzato** registrato nel copilot.

---

## 5. Model Catalog e modelli alternativi

Azure AI Foundry offre un catalogo di centinaia di modelli. Attraverso BYOAI, è possibile usare modelli alternativi a GPT-4o:

| Famiglia | Esempi | Casi d'uso |
|---|---|---|
| OpenAI | GPT-4o, GPT-4o mini, o1 | Uso generale, reasoning |
| Microsoft Phi | Phi-3 mini/medium/large | Edge, basso costo, embedding |
| Meta Llama | Llama 3.1, Llama 3.2 | Open source, personalizzazione |
| Mistral | Mistral Large, Mistral Nemo | Multilingual, europea |
| Cohere | Command R+ | RAG ottimizzato |

> **Nota**: non tutti i modelli del catalogo sono direttamente selezionabili come provider in Copilot Studio via UI. Per modelli non-OpenAI, l'integrazione avviene tipicamente tramite Prompt Flow o endpoint custom.

---

## 6. Sicurezza e governance nell'integrazione

| Aspetto | Configurazione consigliata |
|---|---|
| **Autenticazione Azure OpenAI** | Managed Identity (nessuna chiave API in chiaro) |
| **Rete** | Private Endpoint per Azure OpenAI e Azure AI Search |
| **Filtri contenuto** | Policy Azure AI Content Safety applicata all'istanza BYOAI |
| **Logging** | Diagnostics settings su Azure OpenAI per audit delle chiamate |
| **Quota** | Token Per Minute (TPM) configurabili per copilot per evitare abusi |
| **Costi** | Cost Management budget alert sulla risorsa Azure OpenAI |

---

## 7. Riepilogo delle integrazioni AI Foundry

```
Azure AI Foundry
│
├─ Azure OpenAI Service ──────► LLM per generazione risposte (BYOAI)
├─ Azure AI Search ────────────► Retrieval documentale (RAG)
├─ Prompt Flow ────────────────► Pipeline AI complesse via endpoint REST
├─ AI Agent Service ───────────► Agenti autonomi multi-tool
├─ Content Safety ─────────────► Filtri contenuto automatici
└─ Model Catalog ──────────────► Modelli alternativi (via endpoint custom)
```

Copilot Studio agisce come **experience layer** (UI conversazionale, canali di pubblicazione, gestione topic) mentre Azure AI Foundry fornisce il **foundation AI layer** (modelli, indici, sicurezza AI).
