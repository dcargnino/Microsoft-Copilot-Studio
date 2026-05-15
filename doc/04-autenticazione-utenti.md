# Microsoft Copilot Studio – Autenticazione Utenti

## Panoramica dei modelli di autenticazione

Copilot Studio supporta tre configurazioni di autenticazione, selezionabili a livello di copilot:

| Configurazione | Descrizione | Scenari tipici |
|---|---|---|
| **No authentication** | Chiunque acceda al canale può usare il copilot | Chatbot pubblici, FAQ generiche |
| **Only for Teams** | Autenticazione automatica solo per il canale Teams (SSO) | Copilot interni a uso esclusivo Teams |
| **Authenticate with any provider** | OAuth 2.0 con provider configurabile | Portali web, app mobile, scenari misti |

---

## 1. Autenticazione per utenti di dominio (Azure AD / Entra ID)

### SSO con Microsoft Entra ID (ex Azure Active Directory)

Per utenti interni all'organizzazione (account `@azienda.com` nel tenant Microsoft), l'autenticazione avviene tramite **OAuth 2.0 Authorization Code Flow** con **Microsoft Entra ID**.

#### Flusso di autenticazione SSO

```
Utente (browser/Teams)          Copilot Studio          Entra ID (tenant)
        │                            │                        │
        ├── Avvia conversazione ─────►│                        │
        │                            ├── Richiesta token ─────►│
        │◄────── Redirect login ──────┤                        │
        ├── Login (se non in sessione)────────────────────────►│
        │◄───────────────────────── ID token + Access token ───┤
        ├── Token restituito al copilot──────────────────────►│
        │                            │ Variabili popolate:    │
        │                            │ User.DisplayName       │
        │                            │ User.Email             │
        │                            │ User.Id                │
        │◄── Conversazione autenticata┤                        │
```

In Teams, se l'utente è già autenticato nel client Teams con lo stesso account, il token viene acquisito in background (**Silent SSO**) senza mostrare alcun dialog di login.

#### Configurazione in Copilot Studio

1. Nel copilot, aprire **Settings** > **Security** > **Authentication**.
2. Scegliere **Authenticate with Microsoft** oppure **Authenticate with any provider** e selezionare Azure AD.
3. Compilare:
   - **Tenant ID**: ID del tenant Azure AD.
   - **Client ID**: Application ID della registrazione app in Azure.
   - **Client Secret**: segreto della registrazione app (archiviato come Azure Key Vault reference nelle best practice).
   - **Scopes**: permessi OAuth richiesti (es. `User.Read`, `Files.Read.All`, `Sites.Read.All`).
4. In **Azure Portal** > **App registrations**, configurare:
   - **Redirect URI**: `https://token.botframework.com/.auth/web/redirect`
   - **API permissions**: aggiungere i permessi Microsoft Graph necessari.

#### Accesso ai dati dell'utente autenticato

Dopo il login, le variabili di sistema sono automaticamente disponibili:

```
System.User.DisplayName   → "Mario Rossi"
System.User.Email         → "mario.rossi@azienda.com"
System.User.Id            → "00000000-0000-0000-0000-000000000000"
System.User.AccessToken   → "<JWT token>" (usabile per chiamate API)
```

Il token di accesso può essere passato a connettori o Power Automate flow per effettuare chiamate Graph API o API aziendali a nome dell'utente.

---

## 2. Autenticazione per utenti fuori dominio (account esterni)

### Scenari con utenti non appartenenti al tenant

Per utenti che non hanno un account nel tenant Microsoft dell'organizzazione (clienti B2C, partner, fornitori), esistono diverse opzioni:

### 2a. Azure AD B2C (Business-to-Consumer)

**Azure AD B2C** è il servizio Microsoft per gestire identità di utenti esterni con username e password propri. Supporta:
- Registrazione self-service con email + password.
- Login con identity provider federati (Google, Facebook, Apple, SAML 2.0, OIDC).
- MFA configurabile.
- Personalizzazione completa del flusso di registrazione/login.

**Integrazione con Copilot Studio:**

```
Copilot Studio → Authentication: "Authenticate with any provider"
Provider: Azure AD B2C
Authority URL: https://{tenant}.b2clogin.com/{tenant}.onmicrosoft.com/{policy}/v2.0
Client ID: <B2C app registration>
Scopes: openid profile email
```

Il flusso è identico al SSO aziendale ma le credenziali sono gestite da B2C (email + password custom, non account Microsoft).

### 2b. OAuth 2.0 generico con username e password

Per scenari dove gli utenti hanno credenziali su un sistema di identità non-Microsoft (LDAP, database proprietario, IdP aziendale custom), Copilot Studio supporta qualsiasi provider **OAuth 2.0 / OpenID Connect** compatibile.

**Requisiti del provider esterno:**
- Endpoint di autorizzazione (`/authorize`).
- Endpoint di token (`/token`).
- Endpoint di discovery OIDC (`/.well-known/openid-configuration`).
- Supporto per Authorization Code Flow con PKCE.

**Configurazione:**

```
Generic OAuth2 provider
─────────────────────────────────────────────────────────
Service provider: Custom
Authorization endpoint:  https://idp.azienda.com/oauth2/authorize
Token endpoint:          https://idp.azienda.com/oauth2/token
Refresh token endpoint:  https://idp.azienda.com/oauth2/token
Client ID:               <registrato nell'IdP>
Client Secret:           <segreto dell'app>
Scope:                   openid profile email
Token Exchange URL:      (opzionale, per token exchange)
```

### 2c. Autenticazione su canale web con form username/password custom

Se l'organizzazione non può esporre un endpoint OAuth, è possibile implementare un flusso ibrido:

1. Il copilot chiede username e password tramite nodi **Domanda** nel topic.
2. Un'azione Power Automate o un webhook custom chiama l'API di autenticazione aziendale.
3. In caso di successo, l'API ritorna un token/sessione che viene salvato in una variabile globale del copilot.
4. Le successive chiamate API usano questo token.

> **Attenzione**: questo approccio è funzionalmente valido ma sconsigliato per dati sensibili poiché le credenziali transitano nel flusso conversazionale. Preferire sempre OAuth 2.0 quando possibile.

---

## 3. Autenticazione per canale specifico

### Teams: autenticazione silente vs. esplicita

| Scenario | Comportamento |
|---|---|
| Utente Teams con account stesso tenant | Token acquisito in silenzio (SSO), nessun prompt |
| Utente Teams con account diverso | Card di login mostrata nella chat |
| Guest Teams | Login richiesto, dipende dalla configurazione B2B |

### Web Widget: autenticazione con token pre-generato

Per portali web dove l'utente è già autenticato nel portale, il token del portale può essere scambiato con un token Copilot Studio tramite il **Token Exchange** (OAuth 2.0 Token Exchange, RFC 8693):

```javascript
// Il backend del portale genera un token Direct Line con identità
const response = await fetch('https://directline.botframework.com/v3/directline/tokens/generate', {
  method: 'POST',
  headers: {
    'Authorization': `Bearer ${directLineSecret}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    user: { id: userId, name: displayName }  // identità passata al copilot
  })
});
const { token } = await response.json();
// Il token viene passato al WebChat component nel browser
```

---

## 4. Autorizzazione basata sui ruoli

Dopo l'autenticazione, il copilot può implementare logica di autorizzazione basata sui ruoli (RBAC):

```
[Topic: Verifica ruolo]
  │
  ├─ Condizione: System.User.AccessToken contiene ruolo "HR_Manager"?
  │     ├─ Sì → Mostra topic riservato HR
  │     └─ No → "Non hai i permessi per questa funzione"
```

I ruoli possono essere ottenuti tramite:
- Claims nel JWT token (es. `groups`, `roles` di Entra ID).
- Chiamata Graph API (`/me/memberOf`) nella fase di autenticazione.
- Attributi dell'utente da B2C custom policies.

---

## 5. Sicurezza delle credenziali e best practice

| Pratica | Descrizione |
|---|---|
| **Client secret in Key Vault** | Non inserire mai segreti direttamente in Copilot Studio; usare Azure Key Vault con riferimento |
| **Scopes minimi** | Richiedere solo i permessi OAuth strettamente necessari |
| **Token lifetime** | Configurare scadenza breve (1 ora) con refresh token per sessioni lunghe |
| **Conditional Access** | Applicare policy Entra ID (MFA, device compliance) anche alle autenticazioni copilot |
| **Revoca token** | In caso di incidente, revocare immediatamente i refresh token dalla registrazione app |
| **Audit login** | I login al copilot sono registrabili in Entra ID Sign-in logs |

---

## 6. Tabella riepilogativa

| Tipo utente | Metodo consigliato | Provider | Esperienza |
|---|---|---|---|
| Dipendente (stesso tenant) | SSO Entra ID | Microsoft Entra ID | Trasparente in Teams, 1 click sul web |
| Dipendente (tenant diverso) | Azure AD B2B | Microsoft Entra ID | Login una tantum |
| Cliente esterno | Azure AD B2C | Azure AD B2C | Registrazione + login email/password |
| Utente con IdP aziendale | OAuth 2.0 generico | IdP custom (SAML→OIDC bridge) | Login via IdP aziendale |
| Accesso anonimo controllato | Token Direct Line | N/A | Token firmato server-side |
