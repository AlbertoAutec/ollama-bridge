# Copilot Extension — Ollama Direct API

Questa estensione consente di interrogare direttamente il server Ollama aziendale da GitHub Copilot Chat, senza utilizzare wrapper intermedi.

## 📌 Panoramica

- **Copilot Chat** utilizza il file `manifest.json` per conoscere come inviare richieste a Ollama.
- L'estensione punta direttamente all'endpoint `/api/generate` di Ollama.
- Si basa su un file `openapi.yaml` minimale che descrive l'API.
- Funziona **solo** in Copilot Chat (i completamenti inline restano del modello nativo Copilot).

## 📂 Struttura del progetto

.
├── manifest.json # Manifesto dell'estensione Copilot
├── openapi.yaml # Descrizione OpenAPI dell'endpoint Ollama
├── PLAN.md # Procedura passo-passo di implementazione
└── README.md # Questo documento

## ⚙️ Requisiti

- Server Ollama già esposto su una porta dedicata (HTTP/HTTPS).
- Accesso admin a **GitHub Copilot Extensions** nell'organizzazione.
- (Opzionale) Autenticazione Bearer o Basic se l'API Ollama è protetta.

## 🚀 Deploy

1. **Posizionare i file**  
   Copiare `manifest.json` e `openapi.yaml` in un percorso raggiungibile da GitHub Copilot (server Ollama o altro web server interno/esterno).

2. **Registrare l'estensione**  
   - In GitHub (org admin) → **Settings → Copilot → Extensions → Add extension → From manifest URL**.
   - Inserire l'URL di `manifest.json`.
   - Assegnare agli utenti/gruppi autorizzati.

3. **Usare in Copilot Chat**
   - Aprire Copilot Chat in VS Code.
   - Richiamare l'estensione con:
     ```
     @ollama-direct
     modello: llama3.1:8b
     prompt: "Scrivi una funzione Python che calcola la media"
     ```
   - Ricevere la risposta generata da Ollama.

## 🔒 Sicurezza

- Se l'API Ollama è esposta su Internet o su rete condivisa, utilizzare sempre **HTTPS** e un meccanismo di autenticazione.
- Limitare l'accesso a indirizzi IP autorizzati.

## 🛠 Troubleshooting

- **401 Unauthorized** → controllare il token Bearer o credenziali.
- **Connessione rifiutata** → verificare firewall e porta aperta.
- **Risposta vuota** → controllare che il modello sia installato su Ollama (`ollama pull <modello>`).

📌 Cose da fare nel tuo caso:
Sostituire http://<IP_O_HOSTNAME>:<PORTA>/ con l’indirizzo e porta reali.
Se l’API Ollama è protetta con Bearer token, aggiungere:
security:
  - bearerAuth: []
subito sotto a post: in /api/generate.


📌 Cose da fare nel tuo caso:
Aggiornare l’URL in "url": con l’indirizzo reale dove sarà hostato openapi.yaml (può essere lo stesso server Ollama se serve file statici).
Se Ollama è senza autenticazione, rimuovere il blocco "auth": { ... }.
✅ Come usarli in 5 minuti
Mettere i due file (openapi.yaml e manifest.json) in una directory servita via HTTP/HTTPS dal tuo server (o dallo stesso Ollama se configurato per servire file statici).
Verificare da browser che siano raggiungibili:
http://<IP>:<PORTA>/openapi.yaml
http://<IP>:<PORTA>/manifest.json
In GitHub (come admin org):
Settings → Copilot → Extensions → Add extension → From manifest URL
Inserire l’URL completo del manifest.json.
Assegnare l’estensione agli utenti/gruppi.
In VS Code:
Aprire Copilot Chat.
Esempio:
@ollama-direct
modello: llama3.1:8b
prompt: "Scrivi una query SQL che conta gli ordini per mese"

---