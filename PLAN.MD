# 📋 Piano di Implementazione — Copilot Extension con Ollama

## 1️⃣ Obiettivo
Integrare il server Ollama aziendale in GitHub Copilot Chat come estensione dedicata, permettendo di inviare prompt a modelli interni senza usare servizi cloud esterni.

---

## 2️⃣ Prerequisiti

- **Server Ollama** attivo e raggiungibile via HTTP/HTTPS su una porta dedicata.
- Accesso amministrativo alla console **GitHub Copilot Extensions**.
- (Opzionale) Sistema di autenticazione (Bearer, Basic) se necessario.
- Permessi di lettura per GitHub verso il file `manifest.json` e `openapi.yaml`.

---

## 3️⃣ File da creare

1. **openapi.yaml**  
   - Descrive l'endpoint `/api/generate` di Ollama.
   - Deve includere server URL, parametri richiesti (`model`, `prompt`, `options`).

2. **manifest.json**  
   - File manifesto dell'estensione Copilot.
   - Specifica l'URL di `openapi.yaml` e il tipo di autenticazione.
   - Contiene istruzioni per l'utilizzo in chat.

---

## 4️⃣ Procedura passo-passo

1. **Creazione file**  
   - Scrivere `openapi.yaml` e `manifest.json` secondo lo schema fornito nella documentazione.
   - Inserire l'URL del server Ollama in `servers:` (openapi.yaml) e in `url` (manifest.json).

2. **Posizionamento file**
   - Mettere `manifest.json` e `openapi.yaml` su un server HTTP/HTTPS accessibile da GitHub Copilot.
   - Possibili opzioni:
     - Directory pubblica del server Ollama.
     - Web server interno dedicato.
     - Repo GitHub con link raw (se permesso).

3. **Registrazione estensione in GitHub**
   - Accedere a GitHub come admin dell'organizzazione.
   - Andare in **Settings → Copilot → Extensions**.
   - Selezionare “Add extension → From manifest URL”.
   - Inserire l’URL di `manifest.json`.
   - Assegnare l'estensione agli utenti/gruppi autorizzati.

4. **Test funzionale**
   - Aprire VS Code → Copilot Chat.
   - Usare:
     ```
     @ollama-direct
     modello: llama3.1:8b
     prompt: "Genera un esempio di query SQL per raggruppare vendite per mese"
     ```
   - Verificare che Ollama risponda correttamente.

---

## 5️⃣ Sicurezza

- Se possibile, limitare l’accesso all’API Ollama tramite:
  - Firewall IP whitelist.
  - Autenticazione Bearer o Basic.
  - HTTPS con certificato valido.
- Evitare di esporre Ollama pubblicamente senza protezione.

---

## 6️⃣ Manutenzione

- Aggiornare `openapi.yaml` se vengono aggiunti nuovi parametri o endpoint.
- Aggiornare `manifest.json` se cambia l'URL o l’autenticazione.
- Tenere aggiornati i modelli Ollama (`ollama pull <modello>`).

---

## 7️⃣ Benefici

- Integrazione diretta con l'infrastruttura aziendale.
- Dati sensibili restano all'interno della rete.
- Possibilità di usare modelli personalizzati senza limiti di token/contesto imposti da provider esterni.

---