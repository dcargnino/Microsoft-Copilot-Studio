# Microsoft Copilot Studio – Flussi Conversazionali Fissi e AI Generativa

## I due paradigmi di risposta

Copilot Studio gestisce le conversazioni attraverso due paradigmi fondamentali, che possono coesistere nello stesso agente:

| Paradigma | Controllo | Flessibilità | Caso d'uso |
|---|---|---|---|
| **Flusso deterministico** (classic) | Massimo | Minima | Processi aziendali, form, transazioni |
| **AI generativa** (generative) | Minimo | Massima | FAQ dinamiche, knowledge base, supporto |

---

## 1. Flussi conversazionali fissi (Deterministici)

### Struttura di un topic classico

Un topic è la singola unità di conversazione in Copilot Studio. Si compone di:

```
TOPIC: "Richiesta ferie"
│
├─ [TRIGGER PHRASES]
│    "voglio richiedere ferie"
│    "come faccio per le ferie"
│    "giorni di ferie disponibili"
│
├─ [NODO MESSAGGIO] "Certo, ti aiuto con la richiesta ferie."
│
├─ [NODO DOMANDA] "Per quanti giorni vuoi richiedere le ferie?"
│    Tipo risposta: Numero
│    Salva in: Topic.GiorniFerie
│
├─ [NODO DOMANDA] "Qual è la data di inizio?"
│    Tipo risposta: Data
│    Salva in: Topic.DataInizio
│
├─ [NODO CONDIZIONE]
│    Se Topic.GiorniFerie > 5 E Topic.DataInizio < oggi+14:
│    ├─ VERO → [AZIONE: Power Automate "Richiedi approvazione manager"]
│    └─ FALSO → [AZIONE: Power Automate "Approva automaticamente"]
│
├─ [NODO MESSAGGIO] "La tua richiesta è stata inviata. Riceverai conferma via email."
│
└─ [FINE CONVERSAZIONE]
```

### Tipologie di nodi disponibili

#### Nodi di input
- **Trigger phrases**: frasi di esempio per il riconoscimento dell'intento (minimo 5 raccomandate, ottimale 10-15).
- **Trigger entità**: il topic si attiva quando viene riconosciuta un'entità specifica.
- **Trigger evento**: si attiva su eventi di sistema (inizio sessione, errore, ecc.).

#### Nodi di output
- **Testo semplice**: risposta in plain text o Markdown.
- **Adaptive Card**: card visuale con immagini, bottoni, form.
- **Messaggio vocale**: SSML per canali telefonici.
- **Attachment**: file allegati (PDF, immagini).

#### Nodi di logica
- **Condizione**: if/else su variabili, supporta AND/OR multipli.
- **Loop** (tramite redirect): ripetizione di un topic finché una condizione è soddisfatta.
- **Switch**: scelta multipla basata su valore variabile.

#### Nodi di azione
- **Chiama azione Power Automate**: invoca un cloud flow con input/output.
- **Chiama HTTP request**: GET/POST verso API REST esterne.
- **Imposta variabile**: aggiorna il valore di una variabile.
- **Invia attività**: invia un evento al canale (es. indicatore di digitazione).

#### Nodi di navigazione
- **Topic redirect**: reindirizza a un altro topic, opzionalmente con variabili di input.
- **Trasferisci a operatore**: escalation a umano con contesto della conversazione.
- **Fine conversazione**: termina il topic e torna al topic di sistema.

### Riconoscimento dell'intento (NLU)

Il motore NLU di Copilot Studio usa un modello ML proprietario addestrato sulle frasi di trigger. Il riconoscimento include:

- **Score di confidenza**: valore da 0 a 1; sotto la soglia (~0.6) si attiva il fallback.
- **Riconoscimento entità**: estrazione di valori strutturati (date, numeri, luoghi) dalle frasi.
- **Gestione degli slot**: raccolta multi-turno di informazioni mancanti.
- **Memoria del contesto**: il motore tiene traccia dei topic precedenti per risolvere riferimenti pronominali.

### Best practice per i flussi deterministici

1. **Frasi di trigger diversificate**: includere varianti con diversi livelli di formalità, sinonimi, errori tipografici comuni.
2. **Entità per dati strutturati**: usare entità per estrarre date, numeri, prodotti anziché chiedere sempre con una domanda.
3. **Messaggi di conferma**: prima di eseguire azioni irreversibili, mostrare un riepilogo e chiedere conferma.
4. **Gestione errori**: ogni topic che chiama un'API deve avere un branch di gestione errori.
5. **Topic granulari**: un topic per intento specifico, non topic "mega" che coprono decine di scenari.

---

## 2. AI Generativa (Generative Answers)

### Cos'è la modalità generativa

La **modalità generativa** delega la generazione della risposta a un LLM (GPT-4o via Azure OpenAI), fornendogli come contesto il contenuto delle knowledge source configurate.

### Architettura RAG in Copilot Studio

```
Input utente: "Come faccio a richiedere un rimborso spese?"
                            │
                     [NLU: no topic match]
                            │
                     [Generative fallback]
                            │
              ┌─────────────▼──────────────┐
              │    Knowledge Retrieval      │
              │                            │
              │  ┌──────────────────────┐  │
              │  │  SharePoint          │  │
              │  │  "policy rimborsi.pdf"│  │
              │  └──────────┬───────────┘  │
              │             │ top-3 chunks  │
              └─────────────┼──────────────┘
                            │
              ┌─────────────▼──────────────┐
              │    Azure OpenAI GPT-4o     │
              │                            │
              │  System: [istruzioni]      │
              │  Context: [3 chunk docs]   │
              │  User: "Come richiedere...?│
              └─────────────┬──────────────┘
                            │
              "Per richiedere un rimborso spese,
               devi compilare il modulo HR-42
               disponibile su SharePoint entro
               il giorno 5 del mese successivo.
               [Fonte: policy rimborsi.pdf]"
```

### Configurazione della generazione AI

**Settings > AI capabilities:**
- **Generative AI**: On/Off per l'intero copilot.
- **Content moderation**: livello di filtro (Low / Medium / High).
- **Use Azure OpenAI on your data**: collega le knowledge source al modello.

**Comportamento del fallback generativo:**
1. Il motore NLU non trova un topic con confidenza sufficiente.
2. Il sistema cerca nelle knowledge source configurate.
3. Se trova contenuto rilevante, genera una risposta con citazioni.
4. Se non trova nulla, risponde con il messaggio di "no answer" configurabile.
5. In entrambi i casi, può proporre escalation a operatore.

### Formato delle risposte generative

Le risposte generative includono automaticamente:
- Testo in linguaggio naturale generato dal modello.
- **Citazioni in linea**: riferimento alle fonti usate.
- **Card "Basato su"**: card che lista i documenti fonte con link.
- **Disclaimer di confidenza** (opzionale): indicazione che la risposta è generata da AI.

### Controllo della generazione

L'autore del copilot può controllare la generazione tramite:

**Livelli di controllo disponibili:**

| Controllo | Meccanismo |
|---|---|
| Perimetro knowledge | Limitare le fonti a documenti specifici |
| System prompt custom | Istruzioni al modello su tono, lingua, comportamento |
| Topic override | Un topic classico ha sempre priorità sulla generazione |
| No-generate topics | Topic specifici che bloccano la generazione AI |
| Content filter level | Regola la sensibilità dei filtri di sicurezza |

---

## 3. Modello ibrido: deterministico + generativo

Il pattern più potente combina i due approcci nello stesso copilot:

### Pattern 1: Generativo come fallback

```
Topic 1: "Prenotazione sala riunioni" (deterministico)
Topic 2: "Richiesta ferie" (deterministico)
Topic 3: "Gestione password" (deterministico)
...
Topic N: Fallback → Generative AI answers (generativo)
          └─ Se risposta trovata: mostra risposta + fonti
          └─ Se no risposta: "Non ho informazioni. Vuoi parlare con un operatore?"
```

### Pattern 2: Generativo per arricchire il deterministico

Un topic classico può includere un nodo **Generative answers** al suo interno per generare parte della risposta (es. il testo esplicativo) mentre il flusso rimane controllato.

### Pattern 3: Topic generativo dedicato

```
[Topic: "FAQ Prodotti"]
  Trigger: "cosa è", "come funziona", "dimmi di più su", "spiegami"
  │
  └─ [Nodo Generative answers]
       Knowledge source: Catalogo prodotti (SharePoint)
       → Risposta generata + link al documento
```

---

## 4. Gestione del dialogo e del contesto

### Multi-turn conversation

Copilot Studio mantiene il contesto attraverso i turni:
- **Variabili di sessione**: valori raccolti nei turni precedenti rimangono disponibili.
- **Stack di topic**: il sistema ricorda quale topic era attivo e può ripristinarlo.
- **Pronoun resolution**: il motore risolve riferimenti come "quello" o "il primo" basandosi sul contesto.

### Interruptions handling

Copilot Studio gestisce le interruzioni conversazionali (l'utente cambia argomento a metà di un flusso):
- **Allow interruptions**: l'utente può attivare un altro topic; al termine, il sistema può tornare al flusso originale.
- **Disable interruptions**: il topic corrente blocca qualsiasi deviazione fino al completamento.

### Disambiguation

Quando due topic hanno trigger simili e score di confidenza vicini, il copilot può:
1. Mostrare una domanda di disambiguazione all'utente.
2. Scegliere automaticamente il topic con score più alto.
3. Chiedere al sistema generativo di interpretare l'intento.

---

## 5. Topic di sistema

I topic di sistema sono predefiniti e gestiscono gli eventi globali della conversazione:

| Topic di sistema | Trigger | Comportamento predefinito |
|---|---|---|
| **Greeting** | Inizio conversazione | Messaggio di benvenuto |
| **Goodbye** | "arrivederci", "ciao", "uscire" | Messaggio di chiusura |
| **Escalate** | "voglio parlare con un operatore" | Trasferimento a umano |
| **Start over** | "ricominciamo", "reset" | Azzera la sessione |
| **Error** | Errore tecnico | Messaggio di errore generico |
| **Fallback** | Nessun intento riconosciuto | Messaggio "non capisco" + suggerimenti |
| **End of conversation** | Completamento di qualsiasi topic | Rating CSAT opzionale |

Tutti i topic di sistema sono personalizzabili; il topic **Fallback** in particolare è il punto di ingresso più comune per la modalità generativa.
