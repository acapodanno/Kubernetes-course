# Simulazione Pratica CKA: Kubernetes Storage & Volumes

> **Regole della simulazione:** Nessun file YAML precompilato. Usa solo `kubectl`, `kubectl explain` e la documentazione ufficiale di Kubernetes (`kubernetes.io/docs`), esattamente come il giorno dell'esame.

---

## Traccia 1: Condivisione Volumi Effimeri (`emptyDir`)
**Tempo stimato:** 5 minuti  
**Contesto:** Devi far comunicare due container all'interno dello stesso Pod tramite un file condiviso.

### Requisiti
1. Crea un Pod chiamato `log-processor` nel namespace `default`.
2. Definisci un volume di tipo `emptyDir` chiamato `shared-logs`.
3. Configura due container all'interno del Pod:
   * **Container 1 (`writer`):** immagine `busybox:1.36`, monta il volume su `/var/log/app` ed esegue il comando:
     `while true; do echo "$(date) - log entry" >> /var/log/app/app.log; sleep 3; done`
   * **Container 2 (`reader`):** immagine `busybox:1.36`, monta lo stesso volume su `/data` ed esegue il comando:
     `tail -f /data/app.log`
4. Verifica tramite `kubectl logs` che il container `reader` stia leggendo i log generati dal container `writer`.

---

## Traccia 2: Provisioning Statico (`PV`, `PVC` e `Pod`)
**Tempo stimato:** 8 minuti  
**Contesto:** Devi configurare uno storage persistente locale per un'applicazione di analisi dati.

### Requisiti
1. Crea un **PersistentVolume** chiamato `pv-analytics`:
   * **Capacità:** `2Gi`
   * **Access Mode:** `ReadWriteOnce`
   * **Reclaim Policy:** `Retain`
   * **StorageClassName:** `manual`
   * **Tipo di storage:** `hostPath` sul percorso `/var/data/analytics`
2. Crea un **PersistentVolumeClaim** chiamato `pvc-analytics` nel namespace `default`:
   * **StorageClassName:** `manual`
   * **Access Mode:** `ReadWriteOnce`
   * **Richiesta di spazio:** `1Gi`
3. Verifica che sia il PV sia il PVC passino immediatamente allo stato **`Bound`**.
4. Crea un **Pod** chiamato `analytics-app`:
   * **Immagine:** `redis:alpine`
   * Monta il claim `pvc-analytics` al percorso `/data` del container.
5. Entra nel container (`kubectl exec`), crea un file `/data/test.txt`, elimina il Pod, ricrealo e verifica che il file sia ancora presente.

---

## Traccia 3: Recupero di un Volume in stato `Released`
**Tempo stimato:** 7 minuti  
**Contesto:** Un collega ha eliminato per errore il PVC `pvc-analytics` creato nella Traccia 2. I dati sul disco non devono essere persi e devi ricollegare il volume a un nuovo claim.

### Requisiti
1. Elimina il Pod `analytics-app` e il PVC `pvc-analytics`.
2. Controlla lo stato di `pv-analytics` (dovrà risultare **`Released`**).
3. Crea un nuovo PVC chiamato `pvc-analytics-recovered` con le stesse caratteristiche del precedente (`storageClassName: manual`, `ReadWriteOnce`, `1Gi`).
4. Osserva perché il nuovo PVC rimane in **`Pending`** e intervieni su `pv-analytics` per renderlo nuovamente **`Available`** senza perdere i dati, portando `pvc-analytics-recovered` in **`Bound`**.

---

## Traccia 4: Dynamic Provisioning ed Espansione Volume (`StorageClass`)
**Tempo stimato:** 10 minuti  
**Contesto:** Devi predisporre una classe di storage dinamica che crei i volumi solo al momento dello scheduling del Pod e che permetta di aumentare lo spazio su disco in futuro.

### Requisiti
1. Crea una **StorageClass** chiamata `fast-storage`:
   * **Provisioner:** `rancher.io/local-path` *(usa `k8s.io/minikube-hostpath` se lavori su Minikube)*
   * **VolumeBindingMode:** `WaitForFirstConsumer`
   * **ReclaimPolicy:** `Delete`
   * Abilita l'espansione dei volumi (`allowVolumeExpansion`).
2. Crea un **PVC** chiamato `db-claim` che utilizza `fast-storage`, richiede `500Mi` e ha accesso `ReadWriteOnce`.
3. Verifica che il PVC resti in **`Pending`** finché non esiste un Pod consumatore (controlla gli eventi con `kubectl describe`).
4. Crea un **Deployment** chiamato `db-deploy` (1 replica, immagine `nginx:alpine`) che monta `db-claim` su `/var/lib/mysql`.
5. Verifica che il PV venga creato dinamicamente e il PVC passi in **`Bound`**.
6. **Espansione:** Modifica `db-claim` per aumentare lo spazio richiesto da `500Mi` a **`1Gi`** e verifica lo stato con `kubectl get pvc`.

---

## Traccia 5: ConfigMap e Secret montati come Volumi
**Tempo stimato:** 8 minuti  
**Contesto:** Un'applicazione web richiede un file di configurazione e un certificato/chiave letti direttamente dal filesystem.

### Requisiti
1. Crea una **ConfigMap** chiamata `nginx-cfg` contenente una chiave `default.conf` con un blocco server base (es. ascolto sulla porta `8080`).
2. Crea un **Secret** generic chiamato `app-secret` contenente le chiavi `username=admin` e `password=S3cr3t!`.
3. Crea un **Pod** chiamato `secure-web` (immagine `nginx:alpine`) che monta:
   * La ConfigMap `nginx-cfg` in `/etc/nginx/conf.d` (solo la chiave `default.conf` come file `default.conf`).
   * Il Secret `app-secret` in `/etc/app-creds` in modalità **sola lettura** (`readOnly: true`).
4. Verifica tramite `kubectl exec` che i file siano presenti nei percorsi indicati e che non sia possibile scrivere dentro `/etc/app-creds`.

---

## Comandi Rapidi Utili (Stile CKA)

* **Ispezionare la struttura dei manifest senza browser:**
  ```bash
  kubectl explain pv.spec
  kubectl explain pvc.spec
  kubectl explain sc
  kubectl explain pod.spec.volumes
  kubectl explain pod.spec.containers.volumeMounts
  ```
* **Generare scheletri YAML velocemente:**
  ```bash
  kubectl run test-pod --image=nginx:alpine --dry-run=client -o yaml > pod.yaml
  kubectl create deploy test-dep --image=nginx:alpine --dry-run=client -o yaml > deploy.yaml
  kubectl create cm my-cm --from-literal=key=val --dry-run=client -o yaml > cm.yaml
  kubectl create secret generic my-sec --from-literal=user=admin --dry-run=client -o yaml > sec.yaml
  ```
* **Pulizia rapida a fine esercitazione:**
  ```bash
  kubectl delete pod log-processor analytics-app secure-web --ignore-not-found
  kubectl delete deploy db-deploy --ignore-not-found
  kubectl delete pvc pvc-analytics pvc-analytics-recovered db-claim --ignore-not-found
  kubectl delete pv pv-analytics --ignore-not-found
  kubectl delete sc fast-storage --ignore-not-found
  kubectl delete cm nginx-cfg --ignore-not-found
  kubectl delete secret app-secret --ignore-not-found
  ```