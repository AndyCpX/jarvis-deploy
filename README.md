# jarvis-deploy

Manifest Kubernetes per Jarvis e per il gateway email, distribuiti con Argo CD sul cluster di casa.
Il codice e i Dockerfile stanno nel repository `Jarvis`. Questo repository contiene solo la configurazione di deploy.

## Struttura

- `base/`: risorse comuni. Namespace `jarvis`, StatefulSet di Jarvis, Deployment, Service, PVC e NetworkPolicy del gateway email.
- `overlays/home/`: configurazione per il cluster di casa. Qui si imposta il tag dell'immagine.
- `argocd/application.yaml`: Application Argo CD che sincronizza `overlays/home`.

## Immagine

Una sola immagine, `ghcr.io/OWNER/jarvis`, costruita dal workflow `immagine-jarvis` del repository Jarvis.
Jarvis e il gateway email usano la stessa immagine, con comandi diversi:

- Jarvis: `uvicorn main_api:app` (comando predefinito dell'immagine).
- Gateway email: `python -m gateway_email.app serve`.

Il tag è il commit completo (`sha`). Non si usa mai `latest`.

## Primo avvio

1. Sostituire `OWNER` in `overlays/home/kustomization.yaml` e in `argocd/application.yaml`.
2. Creare il namespace e i Secret, prima di applicare l'Application. Vedi la sezione Segreti.
3. Applicare l'Application Argo CD:

   ```powershell
   kubectl apply -f argocd/application.yaml
   ```

4. Il primo sync fallisce finché `newTag` in `overlays/home/kustomization.yaml` non è un tag reale dell'immagine. Impostarlo al commit costruito dal workflow e fare commit nel repository di deploy.
5. Il login del profilo email si fa una volta, dentro il pod del gateway:

   ```powershell
   kubectl -n jarvis exec -it deploy/gateway-email -- python -m gateway_email.app login outlook-personale
   ```

## Aggiornare un'immagine

1. Il workflow del repository Jarvis produce il tag (`sha`) dopo ogni push su `main`.
2. Cambiare `newTag` in `overlays/home/kustomization.yaml`.
3. Commit e push: Argo CD applica il cambiamento.

## Segreti

I Secret si creano a mano nel cluster con un file `.env` locale per ciascuno. Il `.gitignore` esclude i file `.env`, quindi i valori non finiscono nel repository.

Secret `jarvis-secrets` (file locale `jarvis-secrets.env`):

```
OLLAMA_API_KEY=...
EMAIL_GATEWAY_TOKEN=...      # uguale a GATEWAY_TOKEN del gateway
EMAIL_CONFERMA_SECRET=...    # uguale a GATEWAY_CONFERMA_SECRET del gateway
CASA_MCP_URL=...             # URL MCP di Home Assistant, con il suo segreto nel percorso
```

Secret `gateway-email-secrets` (file locale `gateway-email-secrets.env`):

```
GATEWAY_TOKEN=...
GATEWAY_CONFERMA_SECRET=...
AZURE_CLIENT_ID_OUTLOOK_PERSONALE=...
AZURE_CLIENT_ID_OUTLOOK_AZIENDALE=...   # facoltativo, con i due seguenti
AZURE_TENANT_OUTLOOK_AZIENDALE=...
```

Creazione (in PowerShell, dalla cartella con i file `.env`):

```powershell
kubectl create namespace jarvis
kubectl -n jarvis create secret generic jarvis-secrets --from-env-file=jarvis-secrets.env
kubectl -n jarvis create secret generic gateway-email-secrets --from-env-file=gateway-email-secrets.env
```

`GATEWAY_TOKEN` e `EMAIL_GATEWAY_TOKEN` devono avere lo stesso valore. Lo stesso vale per `GATEWAY_CONFERMA_SECRET` e `EMAIL_CONFERMA_SECRET`. Il gateway non parte senza `GATEWAY_TOKEN`. Le rotte di conferma rispondono 503 senza `GATEWAY_CONFERMA_SECRET`.

Per cambiare un valore: ricrea il Secret con `kubectl -n jarvis create secret generic ... --from-env-file=... --dry-run=client -o yaml | kubectl apply -f -`, poi riavvia il pod interessato.

## Scelte e limiti

- Jarvis è una sola replica, con stato su un volume da 5 Gi. Il gateway email è una sola replica con strategia `Recreate`.
- Nessun ingress. Jarvis è raggiungibile solo dentro il cluster, perché l'endpoint AG-UI non ha ancora autenticazione. Il callback OAuth pubblico è rinviato alla fase 4 del gateway.
- L'esecuzione di codice (`esegui_codice`) non funziona nel pod: richiede Docker sul host, che qui non c'è. Resta disattivata finché non si decide un'alternativa (vedi `docs/kubernetes.md` nel repository Jarvis).
- Il gateway accetta traffico solo da Jarvis (NetworkPolicy). Serve un CNI che applichi le NetworkPolicy.
- Il workspace del seme viene copiato nel volume al primo avvio. Le modifiche successive all'immagine non sovrascrivono i file già presenti nel volume.
- `prune: false`: Argo CD non cancella risorse da solo.

## Stato

Manifest scritti e validati con `kubectl kustomize`. Non applicati al cluster. Il Dockerfile e il workflow sono nel repository Jarvis.

Branch `feature/kubernetes-hosting`. I segreti si creano a mano con `kubectl`, per scelta dell'utente.
