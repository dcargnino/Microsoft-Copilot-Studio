# Microsoft Copilot Studio – Integrazione con Microsoft Teams e Portali Web

## Microsoft Teams

### Panoramica dell'integrazione

L'integrazione con Microsoft Teams è la modalità di deployment più comune per i copilot aziendali. Copilot Studio genera automaticamente il **manifest dell'app Teams** e gestisce l'intero ciclo di pubblicazione senza richiedere lo sviluppo di un'app Teams custom.

### Flusso di pubblicazione su Teams

```
Copilot Studio
     │
     ├─► [Publish] → genera app Teams manifest (JSON)
     │
     ├─► Opzione A: Teams App Store del tenant (approvazione IT)
     │       └─ Admin Teams Admin Center → approvazione → distribuzione
     │
     └─► Opzione B: Sideloading diretto
             └─ File .zip del manifest caricato manualmente in Teams
```

### Configurazione nel Teams Admin Center

1. Accedere a **Teams Admin Center** > **Teams apps** > **Manage apps**.
2. Cercare l'app corrispondente al copilot (viene creata automaticamente dopo la prima pubblicazione).
3. Impostare lo stato su **Allowed** e configurare i criteri di distribuzione (policy di setup app).
4. Per distribuzione silente (pre-installazione senza azione utente): configurare una **App setup policy** che includa il copilot e assegnarla ai gruppi target.

### Canali e scope supportati

| Scope | Supportato | Note |
|---|---|---|
| Chat 1:1 con l'utente | Sì | Modalità principale |
| Canale Teams | Sì | L'utente deve menzionare @NomeCopilot |
| Tab in canale | Sì | Embedding come tab web |
| Messaggi di riunione | Sì (limitato) | Tramite app di riunione |
| Mobile Teams | Sì | App mobile nativa |

### Autenticazione in Teams

Quando il copilot richiede autenticazione e l'utente è già loggato in Teams (SSO con account Microsoft/Azure AD), il login avviene in modo trasparente senza richiedere credenziali aggiuntive. Vedi il documento dedicato all'autenticazione per i dettagli sul flusso SSO.

### Comportamento adattivo in Teams

Le **Adaptive Card** sono il formato visuale nativo di Teams e Copilot Studio le genera automaticamente per:
- Scelte multiple (opzioni con bottoni).
- Form di raccolta dati.
- Risultati di ricerca (card con immagini, titoli, link).
- Notifiche proattive (con Power Automate).

### Notifiche proattive

Un copilot Teams può inviare messaggi proattivi all'utente (senza che l'utente inizi la conversazione) tramite un flusso Power Automate che usa il connettore **Microsoft Teams** con l'azione **Post message in a chat or channel**. Questo è utile per:
- Alert da sistemi backend.
- Reminder automatici.
- Notifiche di completamento task.

---

## Portali Web

### Opzione 1: Widget JavaScript (embed snippet)

Copilot Studio fornisce uno snippet di codice HTML/JavaScript che può essere incollato in qualsiasi pagina web:

```html
<!-- Snippet generato da Copilot Studio -->
<script
  src="https://web.powerva.microsoft.com/environments/{env-id}/bots/{bot-id}/webchat"
  id="Microsoft_PowerVirtualAgents_webchat_script"
  data-bot-id="{bot-id}"
  data-environment-id="{env-id}"
  data-tenant-id="{tenant-id}"
></script>
```

Questo snippet:
- Carica il bundle WebChat di Microsoft Bot Framework.
- Inizializza la connessione Direct Line al backend del copilot.
- Renderizza il widget nella pagina con stile predefinito personalizzabile via CSS.

### Opzione 2: Iframe embed

In alternativa, il copilot può essere incorporato tramite iframe:

```html
<iframe
  src="https://web.powerva.microsoft.com/environments/{env-id}/bots/{bot-id}/webchat?embedded=true"
  frameborder="0"
  style="width: 100%; height: 600px;"
  allow="microphone">
</iframe>
```

Adatto per portali semplici o CMS che non permettono l'esecuzione di JavaScript esterno.

### Opzione 3: Integrazione SharePoint (Web Part)

Microsoft fornisce una **web part SharePoint** dedicata per Copilot Studio, disponibile in SharePoint Online moderno. La web part si configura direttamente dall'interfaccia di SharePoint senza codice.

### Opzione 4: Integrazione custom con Direct Line API

Per portali con requisiti di personalizzazione avanzata (UX completamente custom, mobile app, kiosks), è possibile usare direttamente le **Direct Line API** (REST o WebSocket):

```
Portale custom
    │
    ├─► POST /v3/directline/conversations         → genera token conversazione
    ├─► POST /v3/directline/conversations/{id}/activities  → invia messaggio
    └─► GET  /v3/directline/conversations/{id}/activities  → riceve risposte
```

Il token Direct Line ha scadenza configurabile e può essere generato server-side per evitare di esporre la chiave segreta nel frontend.

### Personalizzazione del widget web

Tutti i parametri visivi del widget sono configurabili:

| Parametro | Descrizione |
|---|---|
| `styleOptions` | Colori, font, dimensioni (oggetto JSON) |
| `locale` | Lingua dell'interfaccia (es. `it-IT`) |
| `avatar` | Immagine/icona dell'agente e dell'utente |
| `sendBox` | Placeholder e comportamento della casella di input |
| `customRenderMarkdown` | Renderer Markdown personalizzato |
| `storeMiddleware` | Middleware Redux per intercettare eventi |

### Sicurezza del widget web

**Token Direct Line con scadenza**: il segreto Direct Line non deve mai essere esposto nel codice frontend. Il pattern sicuro prevede:

```
Browser                  Backend server             Copilot Studio
   │                          │                          │
   ├── GET /get-token ────────►│                          │
   │                          ├── POST /token ───────────►│
   │                          │◄─── token (scadenza 1h) ──┤
   │◄───── token ─────────────┤                          │
   │                          │                          │
   ├── WebChat(token) ────────────────────────────────────►│
```

**CORS**: l'endpoint Direct Line accetta richieste da origini configurabili nell'impostazione del canale web.

**Content-Security-Policy**: aggiungere il dominio `*.powerva.microsoft.com` e `*.botframework.com` alla CSP della pagina host.

---

## Confronto dei canali di pubblicazione

| Caratteristica | Teams | Web Widget | SharePoint WP | Direct Line custom |
|---|---|---|---|---|
| Setup iniziale | Basso | Basso | Minimo | Alto |
| Personalizzazione UI | Media | Alta | Bassa | Massima |
| SSO trasparente | Sì (Azure AD) | Con config | Con config | Custom |
| Notifiche proattive | Sì | No | No | Custom |
| Mobile nativo | Sì (app Teams) | No (responsive) | No | Sì (con SDK) |
| Offline support | No | No | No | Parziale |
| Analytics Copilot Studio | Sì | Sì | Sì | Sì |

---

## Integrazione con SharePoint come canale

La **SharePoint web part** di Copilot Studio permette di incorporare il copilot in una pagina SharePoint moderna con pochi click:

1. Modificare la pagina SharePoint.
2. Aggiungere la web part **Power Virtual Agents** (o **Copilot Studio**).
3. Selezionare il copilot dall'elenco (solo copilot dello stesso tenant).
4. Pubblicare la pagina.

L'autenticazione SharePoint è automaticamente propagata al copilot se configurata con SSO Azure AD, consentendo al copilot di rispondere in base all'identità dell'utente SharePoint.
