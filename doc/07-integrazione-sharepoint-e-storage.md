# Microsoft Copilot Studio – Integrazione con SharePoint e Storage per Knowledge Base

## Introduzione

Copilot Studio consente di collegare una o più **knowledge source** come base documentale per le risposte generative. Queste fonti vengono indicizzate e interrogate in tempo reale (o con cache aggiornabile) per fornire risposte accurate, tracciate e contestualizzate.

---

## 1. SharePoint come knowledge source

### Tipi di contenuto SharePoint supportati

| Tipo | Supportato | Note |
|---|---|---|
| Pagine SharePoint (aspx) | Sì | Contenuto HTML estratto |
| Documenti Word (.docx) | Sì | Testo completo + struttura |
| PDF | Sì | OCR integrato per scansioni |
| Excel (.xlsx) | Parziale | Celle di testo; no formule complesse |
| PowerPoint (.pptx) | Sì | Testo delle slide |
| OneNote | Sì (via Graph) | |
| Pagine wiki SharePoint | Sì | |
| Immagini / file binari | No | Solo testo estratto |

### Metodi di integrazione SharePoint

#### Metodo A: Connessione diretta (SharePoint knowledge source)

È il metodo più semplice, configurabile direttamente dalla UI di Copilot Studio:

1. **Knowledge** > **Add knowledge** > **SharePoint**.
2. Inserire l'URL del sito SharePoint o di una raccolta documenti specifica.
3. Copilot Studio autentica tramite l'identità del copilot (service principal o utente delegato).
4. Il sistema esegue la crawl dei documenti e crea un indice interno.
5. L'indice viene aggiornato periodicamente (frequenza configurabile).

**Granularità della selezione:**
```
https://tenant.sharepoint.com/sites/HR/                         → Intero sito
https://tenant.sharepoint.com/sites/HR/Shared Documents/        → Raccolta documenti
https://tenant.sharepoint.com/sites/HR/Shared Documents/Policy/ → Cartella specifica
```

**Permessi SharePoint:** il copilot indicizza solo i contenuti a cui il service principal o l'utente delegato ha accesso. Per sicurezza, è consigliato un service principal con permesso di sola lettura.

#### Metodo B: Azure AI Search su SharePoint (RAG avanzato)

Per organizzazioni con volumi documentali elevati o requisiti di ricerca avanzati:

1. Configurare un **Azure AI Search indexer** che crawla SharePoint tramite il connettore Graph API.
2. Aggiungere l'indice Azure AI Search come knowledge source in Copilot Studio.
3. Beneficiare di ricerca ibrida (keyword + vector), semantic ranking e filtri avanzati.

```
SharePoint
    │
    └─► [Azure AI Search Indexer] → (schedulato, es. ogni ora)
              │
              ▼
        Azure AI Search Index
         (chunks + embeddings)
              │
              └─► Copilot Studio (knowledge source)
                       │
                       └─► GPT-4o (risposta con citazioni)
```

#### Metodo C: Power Automate per accesso in tempo reale

Quando è necessario accedere a dati SharePoint in tempo reale (non indicizzati), un Power Automate flow può:
1. Cercare in una lista SharePoint tramite il connettore SharePoint.
2. Leggere il contenuto di un file specifico.
3. Restituire i dati al copilot come risposta strutturata.

```
[Topic copilot]
  ├─ Domanda: "Di che prodotto hai bisogno?"
  │    → Topic.Prodotto = "Prodotto X"
  │
  └─ [Azione: Power Automate]
       Input: { "prodotto": "{Topic.Prodotto}" }
       Flow: Cerca in lista SharePoint "Catalogo Prodotti" dove Titolo = prodotto
       Output: { "descrizione": "...", "prezzo": "...", "disponibilità": "..." }
       │
       └─ Mostra card con informazioni prodotto
```

---

## 2. OneDrive for Business

L'integrazione con OneDrive for Business segue lo stesso pattern di SharePoint (stessa API Microsoft Graph):

- Aggiungere URL OneDrive come knowledge source.
- Utile per knowledge base personali o condivise di piccole dimensioni.
- Permessi: il copilot accede solo ai file condivisi con il service principal.

---

## 3. Azure Blob Storage

Per documenti archiviati in Azure Blob Storage (es. output di processi batch, export da sistemi legacy):

### Tramite Azure AI Search Indexer

```
Azure Blob Storage (container "kb-documents")
    │
    └─► [Azure AI Search Blob Indexer]
              │ Supporta: PDF, Word, Excel, HTML, JSON, CSV
              │ OCR per immagini (Azure AI Vision)
              ▼
        Azure AI Search Index
              │
              └─► Copilot Studio knowledge source
```

### Tramite connettore Power Automate

Un flow può leggere file da Blob Storage tramite il connettore **Azure Blob Storage** e restituire il contenuto al copilot.

---

## 4. Database aziendali (SQL, Dataverse)

Per risposte basate su dati strutturati (non documenti), la soluzione tipica è un Power Automate flow:

### SQL Server / Azure SQL

```
[Topic: "Stato ordine"]
  ├─ Domanda: "Qual è il numero del tuo ordine?"
  │
  └─ [Azione: Power Automate]
       Flow: Query SQL → SELECT * FROM Ordini WHERE ID = @ordineId
       Output: { "stato": "In spedizione", "data_consegna": "2024-12-20" }
       │
       └─ Risposta: "Il tuo ordine {ID} è in spedizione, arrivo previsto il {data}"
```

### Microsoft Dataverse

Dataverse è il database nativo di Power Platform. Copilot Studio ha un connettore Dataverse nativo che permette operazioni CRUD senza scrivere codice:

- **Cerca righe**: ricerca in tabelle Dataverse.
- **Crea/aggiorna riga**: scrittura di dati.
- **Elimina riga**: cancellazione condizionale.

---

## 5. Knowledge source esterne via URL pubblici

Copilot Studio supporta anche knowledge source esterne accessibili via URL:

| Tipo | Esempio | Note |
|---|---|---|
| Sito web pubblico | `https://support.azienda.com` | Copilot crawla le pagine |
| Feed RSS | `https://blog.azienda.com/feed` | Aggiornamento automatico |
| File pubblici | `https://cdn.azienda.com/manual.pdf` | Singolo documento |
| API REST JSON | Custom via connector | Con connettore personalizzato |

---

## 6. Gestione delle knowledge source

### Aggiornamento dell'indice

| Tipo di fonte | Aggiornamento automatico | Frequenza |
|---|---|---|
| SharePoint (nativo) | Sì | Periodico (non real-time) |
| Azure AI Search | Configurabile | Da minuti a giorni |
| URL pubblico | Sì | Variabile |
| Upload diretto file | No | Manuale (re-upload) |

### Upload diretto di documenti

È possibile caricare file direttamente in Copilot Studio come knowledge source:
- Formati supportati: PDF, Word, TXT, Markdown.
- Limite: file fino a ~50 MB per documento.
- Indicizzazione: avviene automaticamente dopo l'upload.
- Aggiornamento: richiede re-upload del file aggiornato.

### Priorità delle knowledge source

Quando sono configurate più fonti, il sistema recupera contenuto da tutte e lo combina. È possibile assegnare priorità e peso alle diverse fonti per privilegiare, ad esempio, i documenti ufficiali rispetto alle pagine web.

---

## 7. Sicurezza e permessi nelle knowledge source

### Sicurezza a livello di documento (Document-level Security)

Per le knowledge source SharePoint via Azure AI Search, è possibile abilitare la **security trimming**: l'indice ritorna solo documenti a cui l'utente autenticato ha accesso, non tutti quelli indicizzati.

```
Utente A (HR Manager) → può vedere "Policy_Stipendi.pdf" nell'indice
Utente B (dipendente) → "Policy_Stipendi.pdf" filtrato; non appare nelle sue risposte
```

Configurazione: abilitare `search.in` filter con gli ID dei gruppi/utenti autorizzati nel search query.

### Dati sensibili nelle knowledge base

Per documenti classificati, raccomandazioni:
- Non includere documenti con dati personali (PII) nelle knowledge source senza tokenizzazione.
- Usare etichette di sensibilità Microsoft Purview per escludere documenti classificati dall'indicizzazione.
- Separare knowledge source per audience (es. knowledge base HR accessibile solo dopo login HR).

---

## 8. Architettura di riferimento per knowledge base aziendale

```
                    FONTI DATI
┌──────────────────────────────────────────────────────┐
│  SharePoint    │  Azure Blob  │  Siti web  │  SQL DB │
│  (policy, FAQ) │  (manuali)   │  (help)    │  (dati) │
└────────┬───────┴──────┬───────┴─────┬──────┴────┬────┘
         │              │             │            │
         └──────────────▼─────────────┘            │
                        │                          │
              ┌─────────▼──────────┐     ┌─────────▼──────────┐
              │  Azure AI Search   │     │  Power Automate     │
              │  (indice + vector) │     │  (query real-time)  │
              └─────────┬──────────┘     └─────────┬──────────┘
                        │                          │
              ┌─────────▼──────────────────────────▼──────────┐
              │              Copilot Studio                    │
              │                                               │
              │  Topic deterministici + Generative AI         │
              │  ↕ Azure OpenAI GPT-4o                        │
              └─────────────────────────────────────────────┘
                                  │
                    ┌─────────────▼─────────────┐
                    │        Canali              │
                    │  Teams │ Web │ SharePoint  │
                    └───────────────────────────┘
```

---

## 9. Citazioni e trasparenza delle fonti

Un vantaggio chiave delle risposte generate da knowledge source è la tracciabilità:

- **Citazioni in linea**: la risposta include riferimenti al documento fonte (es. "[Fonte: Policy Rimborsi Q4 2024, pag. 3]").
- **Card "Fonti utilizzate"**: lista cliccabile dei documenti usati per generare la risposta.
- **URL diretto**: se il documento è su SharePoint/web, il link porta direttamente al file/pagina.
- **Score di rilevanza**: in modalità debug, è visibile lo score di ogni chunk recuperato.

Questa trasparenza è cruciale per:
- Consentire all'utente di verificare l'informazione.
- Rilevare se la knowledge base è aggiornata.
- Audit e conformità.
