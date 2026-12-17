# Tekton Pod Resource Monitoring: guida ai pannelli

> Versione italiana di [pipeline-pod-resources.md](pipeline-pod-resources.md), che resta il riferimento: in caso di differenze vale la versione inglese. I titoli dei pannelli, i codici, le legende e i nomi delle metriche restano in inglese, come nella console.

Guida a ogni pannello della dashboard della console `Tekton Pod Resource Monitoring` (`dashboards/pipeline-pod-resources.yaml`, ConfigMap `tekton-pod-resources-monitoring` in `openshift-config-managed`). La console OpenShift mostra solo il titolo del pannello, mai il campo `description`: per questo ogni titolo inizia con un breve **codice pannello** tra parentesi quadre (`[C3] CPU Throttling`) e questo file ha una sezione per ogni codice, con il codice nel titolo della sezione così da poterlo cercare. La `description` di ogni pannello (mantenuta per un eventuale import in Grafana) inizia con lo stesso codice e rimanda alla sezione della versione inglese.

Codici: una lettera per ogni riga della dashboard più la posizione del pannello nella riga.

| Lettera | Riga | Codici |
|---------|------|--------|
| L | Pod lifecycle | L1 |
| C | CPU | da C1 a C7 |
| M | Memory | da M1 a M5 |

Tutte le righe sono aperte; tutti i pannelli sono grafici nel tempo.

## Introduzione

Scopo: dimensionare correttamente request e limit di CPU e memoria dei pod delle PipelineRun Tekton, e trovare i pod che subiscono throttling o rischiano un OOM kill. Per il tempo che i pod passano prima che il lavoro inizi (scheduling, pull delle immagini, init container) vedi la dashboard compagna [Tekton Pipeline Pod Latency](pipeline-pod-latency.it.md).

Come usarla:

- Scegli in alto il **Namespace**, poi una o più **PipelineRun** (selezione multipla, `All` ammesso) e, se vuoi, uno o più **Pod** (selezione multipla, `All` ammesso). Ogni pannello è filtrato da tutte e tre le variabili.
- L'elenco dei Namespace contiene i namespace con pod di PipelineRun Tekton. L'elenco delle PipelineRun viene dall'etichetta `tekton.dev/pipelineRun` dei pod (`kube_pod_labels`), quello dei Pod dai pod delle run selezionate. Entrambi gli elenchi includono anche i pod visti di recente e già cancellati (`max_over_time` sull'intervallo della variabile); una run i cui pod sono stati cancellati molto prima della fine dell'intervallo si può comunque vedere con `All` (che diventa l'espressione regolare `.+`).
- Tutti i pannelli seguono l'intervallo di tempo della console: scegline uno che contenga la run. I dati più vecchi di 15 giorni (conservazione del Prometheus di piattaforma) non ci sono più.

Identità dei pod: ogni query tiene solo i pod che hanno l'etichetta `tekton.dev/pipelineRun` delle run selezionate, con un join su `kube_pod_labels` per namespace e pod. Il join è valutato a ogni punto del grafico, quindi un pod compare solo finché kube-state-metrics lo riporta (dalla creazione alla cancellazione).

### Unità di misura

- **Le percentuali** (C1, C2, C3, M1, M2) sono mostrate con il simbolo `%`. Valori sopra il 100 % sono possibili e hanno un significato nei pannelli "vs Request".
- **La CPU** è in **core** (1 = una CPU, 0,25 = 250 millicore). Il tempo di throttling (C4) è in secondi-CPU al secondo, che equivale a un numero di core.
- **La memoria** (M4, M5) usa prefissi binari: KiB, MiB, GiB.
- **I conteggi** (pod, container) sono numeri semplici; quelli grandi hanno un suffisso: `k` = mille, `m` = **milioni** (non milli).

### Fonti dei dati e precisione

- **Request, limit, fasi, OOM kill**: kube-state-metrics (`kube_pod_container_resource_requests`, `kube_pod_container_resource_limits`, `kube_pod_status_phase`, `kube_pod_container_status_terminated_reason`, `kube_pod_container_status_last_terminated_reason`, `kube_pod_labels`), dall'API di Kubernetes. Campionate ogni 60 s: i pod che vivono meno di circa un minuto possono mancare.
- **Uso e throttling**: metriche cAdvisor del kubelet (`container_cpu_usage_seconds_total`, `container_memory_working_set_bytes`, `container_cpu_cfs_*`), limitate ai container veri (`container!=""`, quindi il cgroup a livello di pod non viene mai sommato ai container). Uso CPU e throttling sono tassi su una **finestra di 5 minuti**: sono smussati, raggiungono il livello reale solo dopo che il pod ha girato per qualche minuto e si spengono gradualmente fino a 5 minuti dopo la fine del pod. I pod più brevi di uno o due intervalli di raccolta non hanno alcun tasso.
- **Container sommati per pod**: la maggior parte dei pannelli somma i container di un pod (`sum by (pod)`). Tekton esegue gli step di un task uno dopo l'altro, ma ogni container di step esiste per tutta la vita del pod e la sua request resta riservata per tutto il tempo. Quindi in un dato istante l'uso viene soprattutto dallo step in esecuzione, mentre request e limit sono la somma su tutti gli step. Gli init container non sono inclusi in request e limit (kube-state-metrics li esporta in metriche separate). C2 e M2 lavorano invece per container, perché i limit si applicano per container.
- **Legenda per pod**: le serie sono etichettate solo con il pod; non è ambiguo perché è selezionato un solo namespace.

Regola pratica per il dimensionamento: porta la request vicino all'uso tipico (C1 intorno al 100 % mentre gira lo step pesante), tieni l'uso di memoria sotto circa l'80 % del limit (M2) e considera un throttling prolungato (C3, C4) come segno che il limit di CPU è troppo basso per il lavoro.

## L Pod lifecycle

**Cosa mostra**: la cronologia dei pod delle run selezionate. Riga aperta di default.

**Come si calcola**: vedi L1.

**Come leggerla**: usala per trovare la finestra temporale del task da esaminare nelle righe C e M.

**Avvertenze**: il titolo della riga riporta `60 s samples`.

### L1 Pod Lifecycle

**Cosa mostra**: numero di pod delle run selezionate in ogni fase (Pending, Running, Succeeded, Failed) in ogni istante, una linea per fase e task.

**Come si calcola**: conteggio dei pod con `kube_pod_status_phase` = 1 per ogni fase, raggruppati per nome del task. Il nome del task è l'etichetta `tekton.dev/task` (nome della risorsa Task) se presente, altrimenti `tekton.dev/pipelineTask` (nome del task nella pipeline). Quattro query, legenda `<Fase> - <task>`.

**Unità**: numero di pod.

**Come leggerlo**: è la cronologia della run: quali task sono rimasti in Pending, quando hanno girato e come sono finiti. Una linea Failed insieme a un M3 (OOM Kill) diverso da zero indica un problema di memoria.

**Avvertenze**: i pod Succeeded e Failed continuano a essere contati finché non vengono cancellati (pruning), quindi quelle linee restano piatte dopo la fine della run. kube-state-metrics è campionato ogni 60 s, quindi i pod che vivono meno di circa un minuto possono mancare. La fase è per pod, non per step. I pod senza nessuna delle due etichette di task compaiono con nome del task vuoto (`Running - `).

## C CPU

**Cosa mostra**: uso di CPU rispetto a request e limit, throttling e valori configurati. Riga aperta di default.

**Come si calcola**: contatori CPU di cAdvisor come tassi su 5 minuti, confrontati con request e limit di kube-state-metrics.

**Come leggerla**: C1 per la request, da C2 a C5 per il limit e il throttling, C6 e C7 come valori di riferimento.

**Avvertenze**: il titolo della riga riporta `5 min rates`.

### C1 CPU Usage vs Request

**Cosa mostra**: uso di CPU di ogni pod in percentuale della sua request di CPU.

**Come si calcola**: `rate(container_cpu_usage_seconds_total[5m])` sommato sui container del pod, diviso per la somma delle request di CPU maggiori di 0 (`kube_pod_container_resource_requests{resource="cpu"}`).

**Unità**: percentuale della request.

**Come leggerlo**: è il pannello principale per dimensionare la CPU. Valori stabilmente molto sotto il 100 % (per esempio sotto il 50 %) significano una request più grande del necessario, che spreca capacità schedulabile; valori sopra il 100 % significano che il pod usa più di quanto ha richiesto, prendendo in prestito CPU libera del nodo, cosa che funziona solo finché il nodo ne ha. Guarda il picco dello step più pesante, non la media sul pod.

**Avvertenze**: la request è la somma su tutti i container di step mentre l'uso viene soprattutto dallo step in esecuzione in quel momento, quindi i pod con molti step sembrano sottoutilizzati anche quando lo step pesante è dimensionato bene. I pod senza alcuna request di CPU non hanno linea. Tasso su 5 minuti: i pod brevi sono sottorappresentati.

### C2 CPU Usage vs Limit (worst container)

**Cosa mostra**: per ogni pod, il rapporto più alto tra uso di CPU e limit di CPU fra i suoi container che hanno un limit.

**Come si calcola**: per container, `rate(container_cpu_usage_seconds_total[5m])` diviso per il limit di CPU di quel container (solo limit maggiori di 0); poi il massimo sui container del pod.

**Unità**: percentuale del limit.

**Come leggerlo**: vicino al 100 % significa che un container è al suo tetto e subisce throttling: conferma con C3 e C4. L'uso mediato su 5 minuti può restare sotto il 100 % anche quando il container subisce throttling a raffiche brevi.

**Avvertenze**: i container senza limit di CPU sono ignorati; i pod senza alcun limit di CPU non hanno linea. Il valore appartiene a un solo container, che può cambiare nel tempo (lo step più pesante in quel momento).

### C3 CPU Throttling

**Cosa mostra**: quanto spesso i container di ogni pod subiscono throttling: quota dei periodi di scheduling CFS (circa 100 ms ciascuno) in cui un container ha raggiunto la sua quota di CPU ed è stato messo in pausa.

**Come si calcola**: `increase(container_cpu_cfs_throttled_periods_total[5m])` diviso per `increase(container_cpu_cfs_periods_total[5m])`, entrambi sommati sui container del pod.

**Unità**: percentuale dei periodi CFS.

**Come leggerlo**: 0 è l'ideale. Come regola pratica, valori stabilmente sopra circa il 25 % rallentano in modo evidente gli step che usano molta CPU. Dice quanto spesso il pod viene frenato, non quanto tempo perde: per questo usa C4.

**Avvertenze**: solo i container con un limit di CPU hanno periodi CFS; i pod senza limit non hanno linea. Uno step multi-thread può subire throttling anche quando il suo uso medio è sotto il limit, perché la quota viene consumata a raffiche.

### C4 CPU Throttled Time (cores)

**Cosa mostra**: tempo di CPU perso ogni secondo a causa del throttling, accumulato su tutte le CPU.

**Come si calcola**: `rate(container_cpu_cfs_throttled_seconds_total[5m])` sommato sui container del pod.

**Unità**: secondi-CPU al secondo, cioè un numero di core.

**Come leggerlo**: confrontalo con C6 (CPU Limit): limit più tempo di throttling è una stima della CPU che il pod userebbe senza il tetto (vedi C5). Esempio: limit 2,65 e throttling 4,25 significano che il pod chiede circa 6,9 core ma ne ottiene 2,65.

**Avvertenze**: il tempo di throttling è accumulato sui thread in attesa su ogni CPU, quindi è un limite superiore della CPU in più che verrebbe usata senza il limit, non una misura esatta. I pod senza limit di CPU non hanno linea.

### C5 CPU Estimated Demand (cores)

**Cosa mostra**: domanda reale di CPU stimata per ogni pod: il limit di CPU che servirebbe per eliminare il throttling.

**Come si calcola**: somma dei limit di CPU maggiori di 0 dei container del pod più C4.

**Unità**: core.

**Come leggerlo**: un punto di partenza per un nuovo limit di CPU. Preferisci il valore durante lo step pesante e arrotonda con un po' di margine; dopo la modifica ricontrolla C3.

**Avvertenze**: è un'euristica e un limite superiore, per i motivi spiegati in C4. I pod senza limit di CPU non hanno linea. È un totale per pod: per dimensionare un singolo step guarda il suo limit e C2.

### C6 CPU Limit (cores)

**Cosa mostra**: limit di CPU configurato per ogni pod, sommato sui suoi container.

**Come si calcola**: somma di `kube_pod_container_resource_limits{resource="cpu"}` per pod.

**Unità**: core.

**Come leggerlo**: è la linea di riferimento per C4 e C5. Linee piatte sono normali: i limit non cambiano durante la vita di un pod.

**Avvertenze**: i container senza limit non sono contati; i pod senza alcun limit non hanno linea. Il valore è la somma su tutti i container di step, ma ogni container è limitato dal proprio limit, non da questa somma.

### C7 CPU Request (cores)

**Cosa mostra**: request di CPU configurata per ogni pod, sommata sui suoi container.

**Come si calcola**: somma di `kube_pod_container_resource_requests{resource="cpu"}` per pod.

**Unità**: core.

**Come leggerlo**: è ciò che lo scheduler riserva sul nodo per tutta la vita del pod e la quota di CPU garantita al pod in caso di contesa. Request grandi rendono i pod più difficili da schedulare (vedi il tempo Unschedulable nella dashboard di latenza).

**Avvertenze**: sommata su tutti i container di step, anche se gli step girano uno alla volta; gli init container non sono inclusi.

## M Memory

**Cosa mostra**: uso di memoria rispetto a request e limit, OOM kill e valori configurati. Riga aperta di default.

**Come si calcola**: memoria working set di cAdvisor (valori istantanei, nessun tasso) confrontata con request e limit di kube-state-metrics.

**Come leggerla**: M1 per la request, M2 e M3 per il limit e gli OOM kill, M4 e M5 come valori di riferimento.

**Avvertenze**: l'uso di memoria è campionato a ogni raccolta: un picco più breve dell'intervallo di raccolta può sfuggire.

### M1 Memory Usage vs Request

**Cosa mostra**: memoria working set di ogni pod in percentuale della sua request di memoria.

**Come si calcola**: `container_memory_working_set_bytes` sommato sui container del pod, diviso per la somma delle request di memoria maggiori di 0 (`kube_pod_container_resource_requests{resource="memory"}`).

**Unità**: percentuale della request.

**Come leggerlo**: valori stabilmente sotto circa il 50 % suggeriscono una request troppo grande; valori sopra il 100 % significano che il pod usa più di quanto ha riservato, e questo lo rende candidato all'eviction quando il nodo resta a corto di memoria.

**Avvertenze**: valore istantaneo a ogni raccolta, quindi i picchi brevi tra due raccolte non si vedono. Vale la stessa osservazione sulle request sommate degli step di C1. I pod senza alcuna request di memoria non hanno linea.

### M2 Memory Usage vs Limit (worst container)

**Cosa mostra**: per ogni pod, il rapporto più alto tra memoria working set e limit di memoria fra i suoi container che hanno un limit.

**Come si calcola**: per container, `container_memory_working_set_bytes` diviso per il limit di memoria di quel container (solo limit maggiori di 0); poi il massimo sui container del pod.

**Unità**: percentuale del limit.

**Come leggerlo**: avvicinarsi al 100 % significa che un container rischia un OOM kill; tieni un po' di margine (per esempio picchi sotto l'80-90 %). Controlla M3 quando un pod è fallito.

**Avvertenze**: i container senza limit di memoria sono ignorati; i pod senza alcun limit di memoria non hanno linea. Un picco di memoria più breve dell'intervallo di raccolta può terminare un container senza mai comparire qui.

### M3 OOM Kill

**Cosa mostra**: numero di container di ogni pod terminati dal kernel perché hanno superato il loro limit di memoria.

**Come si calcola**: per pod, conteggio dei container il cui motivo di terminazione attuale (`kube_pod_container_status_terminated_reason`) o ultimo (`kube_pod_container_status_last_terminated_reason`) è `OOMKilled`.

**Unità**: numero di container.

**Come leggerlo**: qualsiasi valore sopra 0 significa che uno step è stato terminato per OOM, il che di norma fa fallire la TaskRun. Alza il limit di memoria di quello step (vedi M2 e M4).

**Avvertenze**: il valore resta finché il pod non viene cancellato. Vuoto significa nessun OOM kill.

### M4 Memory Limit

**Cosa mostra**: limit di memoria configurato per ogni pod, sommato sui suoi container.

**Come si calcola**: somma di `kube_pod_container_resource_limits{resource="memory"}` per pod.

**Unità**: byte, mostrati con prefissi binari (MiB, GiB).

**Come leggerlo**: è il riferimento per M2: a rischio è lo step che si avvicina al proprio limit.

**Avvertenze**: i container senza limit non sono contati; i pod senza alcun limit non hanno linea. Il kernel applica il limit per container, non a questa somma.

### M5 Memory Request

**Cosa mostra**: request di memoria configurata per ogni pod, sommata sui suoi container.

**Come si calcola**: somma di `kube_pod_container_resource_requests{resource="memory"}` per pod.

**Unità**: byte, mostrati con prefissi binari (MiB, GiB).

**Come leggerlo**: è ciò che lo scheduler riserva sul nodo; confrontala con l'uso reale in M1 per decidere se abbassarla o alzarla.

**Avvertenze**: sommata su tutti i container di step, anche se gli step girano uno alla volta; gli init container non sono inclusi.
