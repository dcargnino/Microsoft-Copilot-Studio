# Analisi Microsoft Copilot Studio

Documentazione tecnica completa su Microsoft Copilot Studio: architettura, funzionalità, sicurezza e integrazioni enterprise.

## Indice dei documenti

| # | Documento | Argomenti principali |
|---|---|---|
| 1 | [Panoramica e Funzionalità](./01-overview-e-funzionalita.md) | Architettura, topic, entità, variabili, canali di pubblicazione, licenze |
| 2 | [Guardrail e Sicurezza](./02-guardrail-e-sicurezza.md) | Content Safety, DLP, Managed Environments, audit, prompt injection |
| 3 | [Integrazione Teams e Portali Web](./03-integrazione-teams-e-portali-web.md) | Teams app, SharePoint web part, widget JS, iframe, Direct Line API |
| 4 | [Autenticazione Utenti](./04-autenticazione-utenti.md) | SSO Entra ID, Azure AD B2C, OAuth 2.0 generico, token Direct Line |
| 5 | [Integrazione Azure AI Foundry](./05-integrazione-azure-ai-foundry.md) | BYOAI, Azure OpenAI, Azure AI Search, Prompt Flow, AI Agent Service |
| 6 | [Flussi Conversazionali e AI Generativa](./06-flussi-conversazionali-e-ai-generativa.md) | Topic deterministici, RAG, modello ibrido, NLU, context management |
| 7 | [Integrazione SharePoint e Storage](./07-integrazione-sharepoint-e-storage.md) | SharePoint, Blob Storage, Dataverse, SQL, document-level security |

## Quick reference

### Scenari di autenticazione

```
Utente interno (Azure AD)  →  SSO silente in Teams, 1-click sul web
Utente esterno             →  Azure AD B2C (email + password custom)
Sistema legacy             →  OAuth 2.0 generico con IdP aziendale
Accesso anonimo sicuro     →  Token Direct Line firmato server-side
```

### Paradigmi di risposta

```
Risposta deterministica  →  Topic con trigger + nodi + azioni
Risposta generativa      →  RAG su knowledge source + Azure OpenAI
Modello ibrido           →  Topic classici + fallback generativo
```

### Knowledge source supportate

```
SharePoint Online         →  Siti, raccolte documenti, pagine
Azure Blob Storage        →  Via Azure AI Search indexer
Database (SQL, Dataverse) →  Via Power Automate
URL pubblici              →  Siti web, PDF, feed RSS
Upload diretto            →  PDF, Word, TXT, Markdown
```

## Architettura ad alto livello

```
┌─────────────────────────────────────────────────────────┐
│                 Microsoft Copilot Studio                 │
│                                                         │
│  Authoring (topic, entità, variabili, azioni)           │
│  Runtime (NLU + orchestrazione + generazione AI)        │
│  Analytics (sessioni, CSAT, topic performance)          │
└──────────────────────────┬──────────────────────────────┘
                           │
          ┌────────────────┼────────────────┐
          │                │                │
   ┌──────▼──────┐  ┌──────▼──────┐  ┌─────▼───────┐
   │  Microsoft  │  │  Azure AI   │  │  Power      │
   │  Teams      │  │  Foundry    │  │  Platform   │
   │  SharePoint │  │  (OpenAI,   │  │  (Automate, │
   │  Web portal │  │   AI Search)│  │   Dataverse)│
   └─────────────┘  └─────────────┘  └─────────────┘
```

---

*Documentazione aggiornata a maggio 2025*
