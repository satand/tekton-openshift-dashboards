# Tekton Pipeline Pod Latency: guida ai pannelli

> Versione italiana di [pipeline-pod-latency.md](pipeline-pod-latency.md), che resta il riferimento: in caso di differenze vale la versione inglese. I titoli dei pannelli, i codici, le colonne e i nomi delle metriche restano in inglese, come nella console.

Guida a ogni pannello della dashboard della console `Tekton Pipeline Pod Latency` (`pipeline-pod-latency.yaml`, ConfigMap `tekton-pod-latency-monitoring`). La console OpenShift mostra solo il titolo del pannello, mai il campo `description`: per questo ogni titolo inizia con un breve **codice pannello** tra parentesi quadre (`[S3] Overhead pod time`) e questo file ha una sezione per ogni codice, con il codice nel titolo della sezione così da poterlo cercare. La `description` di ogni pannello (mantenuta per un eventuale import in Grafana) inizia con lo stesso codice e rimanda alla sezione della versione inglese.

Codici: una lettera per ogni riga della dashboard più la posizione del pannello nella riga.

| Lettera | Riga | Codici |
|---------|------|--------|
| S | PipelineRun summary | da S1 a S11 |
| P | Pods of the PipelineRun | P1 |
| C | Cluster context during the run | da C1 a C8 |
| D | Pod detail (chiusa) | D1, D2 |
| V | Pipeline view (chiusa) | V1 |
| N | Namespace view (chiusa) | N1 |
| T | Tekton health (chiusa) | da T1 a T10 |
| K | Kueue, se installato (chiusa) | da K1 a K3 |

## Introduzione

Scopo: capire se una PipelineRun lenta è lenta per il suo lavoro o per il tempo che i pod passano prima che il lavoro inizi (attesa di un nodo, pull delle immagini, init container, avvio degli step), mostrando insieme il contesto del cluster e di Tekton.

Come usarla:

- Scegli in alto **Namespace**, **Pipeline** e **PipelineRun** (dipendono l'una dall'altra). **Pod** è facoltativo e filtra la tabella dei pod (P1) e la riga di dettaglio pod (D); le statistiche di sintesi (S) e le altre righe non ne dipendono. **Over-threshold limit** (30, 60, 120 o 300 s, predefinito 60) è il tempo in Pending oltre il quale un pod conta come "oltre soglia" (S7, V1, N1).
- **L'intervallo di tempo deve contenere l'intera run** (per esempio gli ultimi 2 giorni). Tabelle e statistiche sono calcolate all'istante attuale sulla durata dell'intervallo scelto, non su un istante finale personalizzato: leggile come "le ultime N ore". I grafici seguono l'intervallo come al solito. I dati più vecchi di 15 giorni (conservazione del Prometheus di piattaforma) non ci sono più.
- Le righe S, P e C sono aperte; D, V, N, T e K sono chiuse (una riga chiusa non invia query finché non la apri).

Precisione: la dashboard si basa su metriche campionate da Prometheus, non sugli eventi di Kubernetes. kube-state-metrics viene interrogato ogni 60 s, quindi le durate ottenute contando i campioni hanno una risoluzione di un intervallo di raccolta a ciascun estremo (errore misurato circa +/- 2 min per pod); i pod che vivono meno di circa un minuto possono mancare. Le righe S, P, D, V e N riportano la nota `(60 s samples, ±2 min)` nel titolo; le righe C e K non ce l'hanno (i loro pannelli C4, C5, C8 e K3 usano serie campionate solo per gli elenchi dei nodi o delle etichette di coda) e lo indicano nella descrizione del pannello e in questo file.

### Unità di misura

Ogni sezione dei pannelli qui sotto ha una riga **Unità**. Come la console mostra i valori:

- **Le durate** sono in **secondi**. La console non le converte mai in minuti o ore: un valore di `59,819 s` corrisponde a circa 16,6 ore (dividi per 60 per i minuti, per 3600 per le ore). Le colonne delle tabelle mostrano secondi interi con il suffisso `s` (per esempio `420 s`) e si ordinano numericamente.
- **Secondi-pod**: i totali su molti pod (per esempio S3, S5 e le colonne Overhead, Unschedulable e Run di V1 e N1) sommano i secondi di ogni pod, quindi 10 pod che aspettano 60 s ciascuno fanno 600 s. Non sono durata reale e possono superare la durata della run.
- **Le percentuali** (Overhead %, C8) sono mostrate con il simbolo `%`; Overhead % ha un decimale.
- **I conteggi** (pod, run, container, workload) sono numeri semplici; quelli grandi hanno un suffisso: `k` = mille, `m` = **milioni** (non milli), `b` = miliardi.
- **I byte** (C7, T10) usano prefissi binari: KiB, MiB, GiB, TiB.
- **La CPU** (C6, T9) è in core (1 = una CPU, 0,25 = 250 millicore).
- **S10** è in **minuti** di tempo dei pod, e la console mostra il numero senza indicare l'unità.

### Modello delle fasi

Tutte le fasi qui sotto sono calcolate per pod e poi sommate, mediate o contate dai pannelli.

- **Pending** (overhead): 60 s moltiplicato per il numero di campioni in cui il pod era nella fase Pending (`kube_pod_status_phase`). È tutto ciò che precede l'esecuzione dei container degli step.
- **Run**: 60 s moltiplicato per il numero di campioni nella fase Running.
- **Scheduling**: Pending meno il tempo tra lo scheduling del pod e l'avvio del suo primo container (`kube_pod_status_scheduled_time`, `kube_pod_container_state_started`), mai sotto 0. È l'attesa prima che lo scheduler assegnasse il pod a un nodo. Per i pod mai partiti è tutto il tempo in Pending.
- **Unschedulable**: 60 s moltiplicato per il numero di campioni con `kube_pod_status_unschedulable` = 1, cioè il tempo in cui lo scheduler non ha trovato nessun nodo adatto. Fa parte dello Scheduling.
- **Other wait (gating/queue)**: Scheduling meno Unschedulable, mai sotto 0: scheduling gate, ammissione Kueue, ritardi del controller e altre attese che non dipendono dalla mancanza di capacità dei nodi.
- **Init**: tempo dallo scheduling alla fine degli init container (`kube_pod_status_initialized_time` meno `kube_pod_status_scheduled_time`): pull delle immagini degli init container, copia dell'entrypoint, preparazione dei workspace. Istanti esatti (precisione al secondo).
- **Step start**: tempo dalla fine degli init container all'avvio del primo container di step (`kube_pod_container_state_started`): pull delle immagini degli step e creazione del container. Istanti esatti.

Regola pratica per leggere le fasi: Unschedulable alto significa capacità dei nodi; Init o Step start alti significano pull delle immagini o attach dei volumi; Other wait alto significa gating, code o controller (vedi Kueue K e Tekton health T).

Osservato sulla run di riferimento `rmsd-run-002-hfw42` (16/12/2026): Init mediano 4 s e Step start mediano 2 s sui pod con istanti completi, mentre alcuni pod sono rimasti unschedulable fino a 16,6 ore.

## S PipelineRun summary

**Cosa mostra**: i totali e le mediane della PipelineRun selezionata, tutti i pod insieme. Singlestat, riga aperta di default.

**Come si calcola**: ogni statistica è limitata ai pod che hanno l'etichetta `tekton.dev/pipelineRun` della run selezionata (`kube_pod_labels`) ed è costruita con il modello delle fasi qui sopra.

**Come leggerla**: parti da qui. Se Overhead % è basso, la run è lenta per il suo lavoro; se è alto, guarda la suddivisione per fase (S10) e la tabella dei pod (P1).

**Avvertenze**: il titolo della riga riporta `60 s samples, ±2 min`. I totali sommano il tempo dei pod che girano in parallelo, quindi possono superare la durata reale della run.

### S1 Pods

**Cosa mostra**: numero di pod della PipelineRun selezionata visti nell'intervallo scelto, compresi i pod cancellati e quelli mai partiti.

**Come si calcola**: conteggio dei pod distinti con l'etichetta della run in `kube_pod_labels` nell'intervallo.

**Unità**: numero di pod (conteggio).

**Come leggerlo**: è il denominatore di tutto il resto. Confrontalo con il numero di TaskRun che ti aspetti.

**Avvertenze**: i pod vissuti meno di circa un minuto possono mancare; se l'intervallo non contiene l'intera run, il conteggio è parziale.

### S2 Pod span

**Cosa mostra**: durata reale stimata coperta dai pod della run, dalla creazione del primo pod alla fine dell'ultimo.

**Come si calcola**: fine dell'ultimo pod meno creazione del primo, sui pod partiti. La fine di un pod è stimata come avvio del primo container più il tempo di Run; la creazione come avvio del primo container meno il tempo in Pending.

**Unità**: secondi di durata reale.

**Come leggerlo**: approssima la durata della PipelineRun. La differenza con la durata mostrata da Tekton è il tempo che il controller passa prima della creazione del primo pod e dopo la fine dell'ultimo.

**Avvertenze**: precisione circa +/- 2 min; i pod mai partiti sono esclusi; nessun valore se nessun pod è partito.

### S3 Overhead pod time

**Cosa mostra**: tempo totale passato dai pod della run nella fase Pending (scheduling, pull delle immagini, init container, creazione dei container), prima che i container degli step girino.

**Come si calcola**: somma, sui pod della run, del tempo in Pending.

**Unità**: secondi-pod (secondi sommati su tutti i pod, quindi può superare la durata reale).

**Come leggerlo**: è una somma sui pod, quindi molti pod in parallelo si sommano. Valori alti con S2 piccolo significano molti pod in attesa contemporaneamente; con S2 grande il valore da solo non dice se un pod ha atteso a lungo o se molti pod hanno atteso poco (una run lunga con molti pod appare uguale): usa S6 per il pod peggiore, S11 per l'andamento nel tempo, e scomponi con S10 e P1.

**Avvertenze**: campionato ogni 60 s (+/- 2 min per pod); i pod sotto il minuto possono mancare.

### S4 Overhead percent

**Cosa mostra**: quota del tempo dei pod passata prima che il lavoro inizi.

**Come si calcola**: somma del Pending divisa per la somma di Pending più Running, sui pod della run.

**Unità**: percentuale del tempo dei pod (un decimale).

**Come leggerlo**: una percentuale alta significa che la run è dominata dalla latenza, non dal suo lavoro. A parità di overhead fisso, i task brevi hanno naturalmente una percentuale più alta dei task lunghi.

**Avvertenze**: a livello di pod, non di step; il tempo dopo la fase Running non è contato; i +/- 2 min per pod contano per i pod brevi.

### S5 Unschedulable pod time

**Cosa mostra**: tempo totale in cui lo scheduler ha segnalato i pod della run come unschedulable (nessun nodo con risorse sufficienti).

**Come si calcola**: somma, sui pod della run, di 60 s moltiplicato per i campioni con `kube_pod_status_unschedulable` = 1.

**Unità**: secondi-pod (secondi sommati sui pod della run).

**Come leggerlo**: qualunque valore alto è un problema di capacità, non di Tekton. Controlla C1, C2 (code e tentativi dello scheduler) e da C6 a C8 (risorse richieste rispetto a quelle allocabili).

**Avvertenze**: fa parte del tempo in Pending (S3), non si aggiunge a esso. I pod bloccati come unschedulable per ore (mai partiti) vengono contati per tutto il tempo in cui sono esistiti nell'intervallo (i pod cancellati smettono di contare). **Vuoto significa 0**: quando nessun pod della run è stato unschedulable la query non restituisce dati e la console non mostra alcun valore; è il caso più comune ed è un buon risultato. Esempio: nella run simulata `sim-fast-l4dks` (namespace `latency-sim-test`) è vuoto, in `sim-scheduling-787x5` vale da 4 a 7 minuti per ogni pod bloccato.

### S6 Worst pod overhead

**Cosa mostra**: il tempo in Pending più lungo di un singolo pod della run.

**Come si calcola**: massimo, sui pod della run, del tempo in Pending.

**Unità**: secondi (un singolo pod).

**Come leggerlo**: indica il pod da cercare nella tabella P1 (ordinata per Overhead). Un singolo valore alto con una mediana normale significa un pod bloccato (per esempio un task unschedulable), non un problema generale.

**Avvertenze**: +/- 2 min; comprende i pod mai partiti (il loro tempo in Pending cresce finché il pod non viene cancellato).

### S7 Pods over threshold

**Cosa mostra**: numero di pod della run il cui tempo in Pending supera l'**Over-threshold limit** selezionato.

**Come si calcola**: conteggio dei pod della run con tempo in Pending maggiore della variabile; 0 se nessuno.

**Unità**: numero di pod (conteggio).

**Come leggerlo**: con il valore predefinito di 60 s conta i pod che hanno atteso più di un minuto prima che il loro lavoro iniziasse. Cambia la soglia in alto per vedere come varia il conteggio.

**Avvertenze**: per via della precisione di +/- 2 min, le soglie di 30, 60 e 120 s sono indicative (l'errore è dello stesso ordine della soglia); solo 300 s è chiaramente al di sopra, e anche così i pod vicini alla soglia possono cadere da una parte o dall'altra.

### S8 Median init

**Cosa mostra**: tempo mediano tra lo scheduling del pod e la fine degli init container.

**Come si calcola**: mediana, sui pod della run, di `kube_pod_status_initialized_time` meno `kube_pod_status_scheduled_time` (istanti esatti).

**Unità**: secondi.

**Come leggerlo**: pochi secondi sono normali quando le immagini degli init container sono in cache sul nodo. Decine di secondi o più indicano pull lenti delle immagini degli init container o una preparazione lenta di volumi e workspace (vedi C4).

**Avvertenze**: solo per i pod campionati almeno una volta; i pod mai partiti non hanno valore; i pod sono selezionati tramite serie campionate. Vuoto significa che nessun pod della run è partito (o è già stato campionato), non 0 s.

### S9 Median step start

**Cosa mostra**: tempo mediano tra la fine degli init container e l'avvio del primo container di step.

**Come si calcola**: mediana, sui pod della run, di `kube_pod_container_state_started` (primo container) meno `kube_pod_status_initialized_time` (istanti esatti).

**Unità**: secondi.

**Come leggerlo**: è soprattutto il pull delle immagini degli step e la creazione del container. Valori alti significano immagini di step grandi o non in cache, oppure un registry lento (vedi C4, C5).

**Avvertenze**: solo per i pod campionati almeno una volta; i pod mai partiti non hanno valore. Vuoto significa che nessun pod della run è partito (o è già stato campionato), non 0 s.

### S10 Pod time by phase (minutes)

**Cosa mostra**: un grafico a barre orizzontali con il tempo totale dei pod della run in ciascuna fase, in minuti: Other wait (gating/queue), Unschedulable, Init, Step start e Run.

**Come si calcola**: il modello delle fasi qui sopra, sommato sui pod della run. Le prime quattro barre danno il tempo in Pending (S3), Run è il tempo in Running.

**Unità**: minuti di tempo dei pod (secondi sommati sui pod della run e divisi per 60); la console mostra il numero senza indicare l'unità.

**Come leggerlo**: la barra più lunga prima di Run è l'origine dell'overhead: Unschedulable significa capacità dei nodi; Init e Step start significano pull delle immagini o volumi; Other wait significa gating, code (Kueue, K) o il controller (T).

**Avvertenze**: Init e Step start usano istanti esatti mentre le altre fasi sono contate dai campioni, quindi le barre non tornano esattamente (+/- 2 min per pod). Le barre dei pod senza istanti (mai partiti) finiscono in Other wait o Unschedulable. Le barre sono **ordinate per lunghezza**, dalla più lunga, perché la console scala tutte le barre sulla prima (con un ordine fisso una prima barra corta farebbe uscire le altre dal riquadro o le nasconderebbe tutte). Una fase senza tempo **non ha barra**: l'assenza della barra Unschedulable significa che nessun pod è stato unschedulable (leggila come 0), l'assenza delle barre Init e Step start significa che nessun pod è partito. Viene disegnato da una sola query puntuale calcolata all'istante attuale.

### S11 Run pods by state

**Cosa mostra**: numero di pod della run in ciascuno stato nel tempo: Pending, Running, Unschedulable.

**Come si calcola**: conteggio dei pod della run con `kube_pod_status_phase` Pending o Running, e con `kube_pod_status_unschedulable` = 1, a ogni punto del grafico (0 se nessuno). Segue l'intervallo di tempo della console.

**Unità**: numero di pod in ogni istante.

**Come leggerlo**: mostra l'andamento della run: pod in Pending che si accumulano mentre niente gira indicano un problema di scheduling o di gating; Unschedulable sopra 0 per molto tempo indica un problema di capacità. Confrontalo con i grafici del cluster della riga C.

**Avvertenze**: campioni ogni 60 s; i pod sotto il minuto possono mancare; la risoluzione del grafico è circa l'intervallo diviso 60.

## P Pods of the PipelineRun

**Cosa mostra**: la tabella per pod della run selezionata, riga aperta di default.

**Come si calcola**: vedi P1.

**Come leggerla**: ordina per la fase che sospetti e scegli i pod da esaminare nella riga D.

**Avvertenze**: il titolo della riga riporta `60 s samples, ±2 min`.

### P1 Pods of the PipelineRun

**Cosa mostra**: una riga per ogni pod della PipelineRun selezionata, compresi i pod mai partiti. Colonne: Pod, Task, Node, Overhead (Pending), Scheduling, Unschedulable, Init, Step start, Run, Overhead %, Other wait (gating/queue).

**Come si calcola**: il modello delle fasi qui sopra, per pod, unito all'etichetta del task Tekton e al nodo del pod (`kube_pod_labels`, `kube_pod_info`). Tempi in secondi, Overhead % come percentuale.

**Unità**: Overhead, Scheduling, Unschedulable, Init, Step start, Run e Other wait in secondi di quel pod (senza decimali); Overhead % in percentuale (un decimale); Pod, Task e Node sono testo.

**Come leggerla**: ordina per Overhead per trovare il pod responsabile, poi leggi la sua suddivisione: Unschedulable (capacità), Other wait (gating o code), Init e Step start (pull delle immagini, volumi). Init e Step start vuoti su un pod significano che non è mai partito. La colonna Node mostra se i pod lenti condividono un nodo (vedi C4, C5, C8); `-` significa che il pod non è mai stato schedulato (ancora nessun nodo), cosa che va insieme a un Unschedulable o un Other wait alti.

**Avvertenze**: calcolata all'istante attuale sull'intervallo scelto, che deve contenere l'intera run; precisione +/- 2 min per le colonne campionate (Overhead, Scheduling, Unschedulable, Run, Other wait), esatta per Init e Step start; i pod cancellati compaiono finché sono stati campionati; i pod vissuti meno di circa un minuto possono mancare.

## C Cluster context during the run

**Cosa mostra**: grafici di scheduler, kubelet e capacità che spiegano le attese dei pod. Riga aperta di default.

**Come si calcola**: metriche di piattaforma (kube-scheduler, kubelet, kube-state-metrics); i grafici C4, C5 e C8 sono limitati ai nodi su cui hanno girato i pod della run.

**Come leggerla**: guarda questa riga quando la run ha pod unschedulable o lenti a partire (S5, S9, P1).

**Avvertenze**: i grafici dello scheduler riguardano tutto il cluster, non la singola run. I grafici seguono l'intervallo di tempo della console.

### C1 Scheduler pending pods by queue

**Cosa mostra**: pod in attesa nelle code del kube-scheduler (active, backoff, unschedulable, gated), su tutto il cluster.

**Come si calcola**: `scheduler_pending_pods` sommato per coda.

**Unità**: numero di pod in ciascuna coda.

**Come leggerlo**: una coda `unschedulable` in crescita significa pod che nessun nodo può ospitare (capacità); i pod `gated` aspettano la rimozione di uno scheduling gate (per esempio l'ammissione Kueue); `backoff` e `active` dovrebbero restare vicini a zero.

**Avvertenze**: riguarda tutto il cluster, quindi include i pod di altri carichi.

### C2 Schedule attempts per minute by result

**Cosa mostra**: tentativi di scheduling al minuto del kube-scheduler per esito (scheduled, unschedulable, error), su tutto il cluster.

**Come si calcola**: `rate(scheduler_schedule_attempts_total[5m])` moltiplicato per 60, sommato per esito.

**Unità**: tentativi di scheduling al minuto.

**Come leggerlo**: molti esiti `unschedulable` significano pod in attesa di risorse sui nodi. `error` dovrebbe essere zero.

**Avvertenze**: riguarda tutto il cluster; un pod unschedulable ritentato produce molti tentativi, quindi il tasso non corrisponde al numero di pod.

### C3 Scheduler pod scheduling SLI p95 (s)

**Cosa mostra**: 95° percentile del tempo dal primo tentativo di scheduling di un pod alla sua assegnazione a un nodo, compresi i tentativi ripetuti mentre il pod è unschedulable. Il tempo che un pod passa dietro uno scheduling gate (per esempio l'ammissione Kueue) non è incluso: il conteggio parte quando i gate vengono rimossi e il pod entra nella coda dello scheduler.

**Come si calcola**: `histogram_quantile(0.95, rate(scheduler_pod_scheduling_sli_duration_seconds_bucket[interval]))`, su tutto il cluster.

**Unità**: secondi.

**Come leggerlo**: da pochi millisecondi a pochi secondi è normale per i pod che trovano posto al primo tentativo. Un valore alto indica di solito una mancanza di capacità, non uno scheduler lento: i pod che non trovano posto vengono ritentati e ogni tentativo aggiunge tempo (dati del cluster su 7 giorni: mediana 0,005 s per i pod assegnati al primo tentativo, 6,6 s con 5 tentativi, 137 s con 15 o più tentativi; il p95 dei pod con 15 o più tentativi superava i 5000 s). Conferma con C1 (coda unschedulable) e C2 (tentativi unschedulable), e con S5 e S10 per la run. Uno scheduler lento o sovraccarico è raro: mostrerebbe valori alti insieme a conteggi unschedulable bassi in C1 e C2.

**Avvertenze**: riguarda tutto il cluster, quindi mescola tutti i carichi e da solo non dice nulla sulla run selezionata; l'istogramma non ha l'etichetta del pod. Nessun dato negli intervalli senza pod schedulati. È l'attesa dal primo tentativo, quindi non è tutto il tempo in Pending di un pod (gating, pull delle immagini e init container vengono prima o dopo).

### C4 Image pull p95 on run nodes (s)

**Cosa mostra**: 95° percentile della durata del pull delle immagini su ciascun nodo su cui hanno girato i pod della run.

**Come si calcola**: `kubelet_image_pull_duration_seconds_bucket` per nodo, limitato ai nodi dei pod della run (da `kube_pod_info`) ancora esistenti in ciascun istante.

**Unità**: secondi.

**Come leggerlo**: valori alti spiegano Init o Step start alti (S8, S9, P1) e indicano immagini grandi o un registry lento. Confronta i nodi: un solo nodo lento fa pensare a un problema del nodo o della rete.

**Avvertenze**: il tempo di pull per singolo pod non è disponibile: si ricava da Init e Step start. L'elenco dei nodi viene dai pod campionati (campioni ogni 60 s, +/- 2 min); l'istogramma dei pull copre tutte le immagini scaricate sul nodo, non solo quelle della run.

### C5 Kubelet pod start p95 on run nodes (s)

**Cosa mostra**: 95° percentile della durata di avvio dei pod da parte del kubelet sui nodi della run, due serie per nodo: SLI (esclude il pull delle immagini) e Total (lo include).

**Come si calcola**: `kubelet_pod_start_sli_duration_seconds_bucket` e `kubelet_pod_start_total_duration_seconds_bucket`, per nodo, limitati ai nodi dei pod della run.

**Unità**: secondi.

**Come leggerlo**: Total molto più alto di SLI significa che il tempo va nel pull delle immagini; entrambi alti significano che kubelet o runtime sono lenti su quel nodo (creazione dei container, volumi, CNI).

**Avvertenze**: l'elenco dei nodi viene dai pod campionati (campioni ogni 60 s, +/- 2 min); gli istogrammi coprono tutti i pod del nodo.

### C6 Cluster CPU requested vs allocatable (cores)

**Cosa mostra**: CPU richiesta dai pod in Pending e Running rispetto alla CPU allocabile di tutti i nodi, su tutto il cluster.

**Come si calcola**: somma della recording rule `namespace_cpu:kube_pod_container_resource_requests:sum` rispetto alla somma di `kube_node_status_allocatable{resource="cpu"}`.

**Unità**: core di CPU (richiesti e allocabili sullo stesso asse).

**Come leggerlo**: una richiesta vicina all'allocabile spiega i pod unschedulable anche se i nodi sembrano scarichi in termini di uso: lo scheduler ragiona sulle richieste.

**Avvertenze**: i totali del cluster non dicono nulla sulla frammentazione: i pod possono essere unschedulable in un cluster che nel complesso ha ancora CPU libera (vedi C8 per i singoli nodi).

### C7 Cluster memory requested vs allocatable

**Cosa mostra**: memoria richiesta dai pod in Pending e Running rispetto alla memoria allocabile di tutti i nodi, su tutto il cluster.

**Come si calcola**: somma di `namespace_memory:kube_pod_container_resource_requests:sum` rispetto a `kube_node_status_allocatable{resource="memory"}`.

**Unità**: byte, mostrati con prefissi binari (GiB, TiB).

**Come leggerlo**: come C6, per la memoria; per i pod di pipeline grandi la memoria è spesso il vincolo.

**Avvertenze**: come C6.

### C8 CPU requested percent per run node

**Cosa mostra**: CPU richiesta dai pod in Pending e Running divisa per la CPU allocabile, una linea per ogni nodo su cui hanno girato i pod della run.

**Come si calcola**: `kube_pod_container_resource_requests{resource="cpu"}` dei pod in Pending e Running per nodo, su `kube_node_status_allocatable{resource="cpu"}`, limitato ai nodi dei pod della run.

**Unità**: percentuale della CPU allocabile del nodo.

**Come leggerlo**: linee vicine al 100% significano che il nodo è pieno per i nuovi pod: i pod che non entrano restano unschedulable (S5) o finiscono su un altro nodo.

**Avvertenze**: i nodi della run vengono dai pod campionati (campioni ogni 60 s, +/- 2 min); un nodo che non ha mai ospitato un pod della run (per esempio perché era già pieno) non compare.

## D Pod detail

**Cosa mostra**: dettaglio a livello di container dei pod della run, eventualmente filtrato con la variabile **Pod**. Riga chiusa di default.

**Come si calcola**: vedi D1 e D2.

**Come leggerla**: aprila dopo aver trovato un pod sospetto in P1.

**Avvertenze**: il titolo della riga riporta `60 s samples, ±2 min`.

### D1 Waiting reasons of the run containers

**Cosa mostra**: numero di container della run selezionata che sono stati in ciascun motivo di attesa in qualche momento di ogni intervallo del grafico (ContainerCreating, PodInitializing, ImagePullBackOff, ErrImagePull, ...).

**Come si calcola**: `kube_pod_container_status_waiting_reason` = 1 in almeno un campione di ogni intervallo del grafico (`max_over_time` su `$__interval`, circa l'intervallo diviso 60, almeno 5 min), sommato per motivo, per i pod della run (filtrati dalla variabile Pod). Guardare tutto l'intervallo, e non solo il punto del grafico, mantiene visibili le attese brevi sugli intervalli lunghi (per esempio un pull di 6 minuti con "Last 1 day").

**Unità**: numero di container in ciascun motivo di attesa.

**Come leggerlo**: ContainerCreating o PodInitializing per molto tempo indicano un avvio lento (volumi, pull delle immagini); ImagePullBackOff o ErrImagePull indicano un problema di registry, credenziali o nome dell'immagine.

**Avvertenze**: campioni ogni 60 s, quindi le attese più brevi di circa un minuto possono non comparire. I pod mai schedulati (Unschedulable) non hanno ancora container, quindi qui non compaiono: la loro attesa è in S5 e P1. Sugli intervalli lunghi un punto conta i container che hanno atteso in qualunque momento di quell'intervallo, quindi la curva mostra quando i container hanno atteso, non esattamente per quanto.

### D2 Containers of the run pods

**Cosa mostra**: una riga per container: secondi dallo scheduling del pod all'avvio del container, secondi dalla fine degli init container all'avvio del container, e numero di riavvii.

**Come si calcola**: `kube_pod_container_state_started` meno `kube_pod_status_scheduled_time` (Started after scheduling) e meno `kube_pod_status_initialized_time` (Started after init); i riavvii da `kube_pod_container_status_restarts_total`.

**Unità**: Started after scheduling e Started after init in secondi (senza decimali); Restarts come conteggio.

**Come leggerlo**: mostra quale container di step ha atteso, per esempio uno step partito tardi dopo un primo step lungo. Un valore Restarts diverso da zero significa un container che va in crash.

**Avvertenze**: calcolata all'istante attuale sull'intervallo scelto, che deve contenere l'intera run; istanti esatti, ma solo per i container partiti e per i pod campionati almeno una volta; vuota per i container mai partiti.

## V Pipeline view

**Cosa mostra**: confronto di tutte le run della pipeline selezionata nell'intervallo scelto. Riga chiusa di default.

**Come si calcola**: vedi V1.

**Come leggerla**: usala per capire se la run selezionata è tipica per la sua pipeline.

**Avvertenze**: il titolo della riga riporta `60 s samples, ±2 min`.

### V1 PipelineRuns of the selected pipeline

**Cosa mostra**: una riga per ogni PipelineRun della pipeline selezionata, aggregata sui suoi pod. Colonne: PipelineRun, Pods, Pod span, Overhead, Unschedulable, Run, Overhead %, Max pod overhead, Pods over threshold.

**Come si calcola**: le stesse formule della riga S, raggruppate per etichetta della PipelineRun: Pods (S1), Pod span (S2), Overhead (S3), Unschedulable (S5), Run, Overhead % (S4), Max pod overhead (S6), Pods over threshold (S7).

**Unità**: Pods e Pods over threshold come conteggi; Pod span, Overhead, Unschedulable, Run e Max pod overhead in secondi (Overhead, Unschedulable e Run sono secondi-pod sommati sui pod della run); Overhead % in percentuale.

**Come leggerla**: ordina per Overhead o Overhead % per trovare le run che hanno sofferto; una run con un valore molto più alto delle altre è un caso da approfondire con le righe S e P.

**Avvertenze**: calcolata all'istante attuale sull'intervallo scelto: usa un intervallo che contenga tutte le run da confrontare; precisione +/- 2 min per pod; le run più vecchie di 15 giorni non ci sono più.

## N Namespace view

**Cosa mostra**: confronto di tutte le pipeline del namespace selezionato nell'intervallo scelto. Riga chiusa di default.

**Come si calcola**: vedi N1.

**Come leggerla**: usala per trovare quale pipeline del namespace perde più tempo prima che il lavoro inizi.

**Avvertenze**: il titolo della riga riporta `60 s samples, ±2 min`.

### N1 Pipelines of the selected namespace

**Cosa mostra**: una riga per ogni pipeline del namespace selezionato, aggregata su tutti i pod delle sue PipelineRun. Colonne: Pipeline, PipelineRuns, Pods, Overhead, Unschedulable, Init, Step start, Run, Overhead %, Pods over threshold.

**Come si calcola**: le stesse formule della riga S e il modello delle fasi, raggruppati per pipeline: Overhead (Pending), Unschedulable, Init e Step start (somme di differenze tra istanti esatti), Run, Overhead % e il conteggio dei pod oltre soglia.

**Unità**: PipelineRuns, Pods e Pods over threshold come conteggi; Overhead, Unschedulable, Init, Step start e Run in secondi-pod sommati su tutti i pod della pipeline; Overhead % in percentuale.

**Come leggerla**: confronta Overhead % e le somme di Init e Step start tra le pipeline: una pipeline con Init e Step start alti usa immagini grandi o numerose; una con Unschedulable alto chiede più risorse di quante il cluster ne offra.

**Avvertenze**: calcolata all'istante attuale sull'intervallo scelto; i valori sono somme su tutte le run, quindi crescono con il numero di run: confrontali con PipelineRuns e Pods; precisione +/- 2 min per pod.

## T Tekton health

**Cosa mostra**: salute di controller, webhook e resolver di Tekton, per capire se il tempo prima che il lavoro inizi si perde in Tekton stesso. Riga chiusa di default.

**Come si calcola**: metriche del controller Tekton e di Knative, e metriche dei container dei pod in `openshift-pipelines`. Non legate alla run selezionata.

**Come leggerla**: aprila quando Other wait (gating/queue) è alto e la causa non è Kueue (K).

**Avvertenze**: le metriche knative `kn_*` sono esportate dall'aggiornamento dell'operatore OpenShift Pipelines del 03/12/2026; i grafici sono vuoti se le metriche non vengono raccolte.

### T1 Running PipelineRuns and TaskRuns

**Cosa mostra**: PipelineRun e TaskRun in esecuzione, secondo il controller Tekton.

**Come si calcola**: `tekton_pipelines_controller_running_pipelineruns` e `tekton_pipelines_controller_running_taskruns`, massimo sulle repliche in HA.

**Unità**: numero di run.

**Come leggerlo**: il carico sul controller nel tempo. Confronta i picchi con i momenti delle run lente.

**Avvertenze**: conta tutti i namespace.

### T2 Runs waiting on resolution

**Cosa mostra**: PipelineRun e TaskRun in attesa che i resolver (git, bundles, hub, cluster) recuperino la loro definizione.

**Come si calcola**: `tekton_pipelines_controller_running_pipelineruns_waiting_on_pipeline_resolution`, `..._pipelineruns_waiting_on_task_resolution` e `..._taskruns_waiting_on_task_resolution_count`, massimo sulle repliche.

**Unità**: numero di run.

**Come leggerlo**: un valore persistente indica un resolver lento o in errore, che ritarda le run prima che venga creato qualunque pod (questo tempo è fuori dalle metriche dei pod delle righe S e P).

**Avvertenze**: le attese brevi sono normali e possono non comparire.

### T3 TaskRuns throttled

**Cosa mostra**: TaskRun trattenute dal controller Tekton per pressione sui nodi o per la quota del namespace.

**Come si calcola**: `tekton_pipelines_controller_running_taskruns_throttled_by_node` e `..._by_quota`, massimo sulle repliche.

**Unità**: numero di TaskRun.

**Come leggerlo**: qualunque valore sopra 0 spiega TaskRun che non ottengono un pod. By quota indica una ResourceQuota del namespace, by node la pressione sui nodi.

**Avvertenze**: la metrica esiste solo mentre una TaskRun è trattenuta: altrimenti il grafico è vuoto.

### T4 Controller work queue depth

**Cosa mostra**: profondità delle code di lavoro del controller Tekton, una linea per reconciler.

**Come si calcola**: `kn_workqueue_depth` del job `tekton-pipelines-controller`, con il nome del reconciler abbreviato.

**Unità**: numero di elementi in attesa in ciascuna coda.

**Come leggerlo**: vicino a zero è sano; una profondità che resta sopra zero significa che il controller non tiene il passo (vedi T5, T6, T9).

**Avvertenze**: vuoto se la metrica non viene raccolta.

### T5 Controller work queue latency p95 (s)

**Cosa mostra**: 95° percentile del tempo che gli elementi aspettano nelle code di lavoro del controller Tekton prima di essere elaborati.

**Come si calcola**: `kn_workqueue_queue_duration_seconds_bucket`, per reconciler.

**Unità**: secondi.

**Come leggerlo**: è il ritardo che il controller aggiunge a ogni evento (nuova PipelineRun, cambio di stato di una TaskRun). Valori di molti secondi spiegano un Other wait lungo e pause tra un task e l'altro.

**Avvertenze**: vuoto se la metrica non viene raccolta.

### T6 Controller reconcile latency p95 (s)

**Cosa mostra**: 95° percentile del tempo che il controller Tekton impiega a elaborare un elemento della coda di lavoro, cioè una riconciliazione.

**Come si calcola**: `kn_workqueue_process_duration_seconds_bucket`, per reconciler, in secondi.

**Unità**: secondi.

**Come leggerlo**: valori alti significano che ogni riconciliazione è lenta (PipelineRun grandi, API server o webhook lenti), cosa che fa crescere anche la latenza della coda (T5).

**Avvertenze**: vuoto se la metrica non viene raccolta.

### T7 Webhook request latency p95 (s)

**Cosa mostra**: 95° percentile della durata dell'handler di admission del webhook Tekton.

**Come si calcola**: `kn_webhook_handler_duration_seconds_bucket` del job `tekton-pipelines-webhook`, in secondi.

**Unità**: secondi.

**Come leggerlo**: ogni creazione o modifica di una risorsa Tekton passa dal webhook: valori alti rallentano la creazione di PipelineRun e TaskRun e possono causare timeout dell'API.

**Avvertenze**: vuoto se la metrica non viene raccolta.

### T8 Tekton pod restarts

**Cosa mostra**: riavvii dei container dei pod di controller, webhook e resolver di Tekton in `openshift-pipelines`.

**Come si calcola**: `increase(kube_pod_container_status_restarts_total)` sull'intervallo, sommato per deployment (rollout e repliche aggregati).

**Unità**: riavvii in ciascun intervallo del grafico (conteggio).

**Come leggerlo**: qualunque riavvio nella finestra di una run lenta è sospetto (crash, OOM kill); confronta con T10 per la memoria.

**Avvertenze**: compaiono anche i riavvii dovuti a rollout voluti.

### T9 Tekton pod CPU (cores)

**Cosa mostra**: uso di CPU dei pod di controller, webhook e resolver di Tekton, sommato sulle repliche di ciascun deployment.

**Come si calcola**: `rate(container_cpu_usage_seconds_total[5m])` per i pod `tekton-pipelines-*` in `openshift-pipelines`, sommato per deployment.

**Unità**: core di CPU.

**Come leggerlo**: un controller al limite di CPU viene rallentato (throttling) ed è lento (T4, T5); confronta con il limite del deployment.

**Avvertenze**: non mostra il limite: va letto sul Deployment.

### T10 Tekton pod memory

**Cosa mostra**: memoria (working set) dei pod di controller, webhook e resolver di Tekton, sommata sulle repliche di ciascun deployment.

**Come si calcola**: `container_memory_working_set_bytes` per i pod `tekton-pipelines-*` in `openshift-pipelines`, sommato per deployment.

**Unità**: byte, mostrati con prefissi binari (MiB, GiB).

**Come leggerlo**: una crescita costante fino al limite di memoria finisce con un OOM kill e un riavvio (T8).

**Avvertenze**: non mostra il limite.

## K Kueue (if installed)

**Cosa mostra**: code di ammissione e tempi di attesa di Kueue, e se i pod della run passano da Kueue. Riga chiusa di default.

**Come si calcola**: metriche di Kueue (`kueue_*`) e l'etichetta di coda dei pod della run.

**Come leggerla**: aprila quando Other wait (gating/queue) è alto.

**Avvertenze**: tutti i pannelli sono vuoti (o a 0) se Kueue non è installato o non è usato: nella console i pannelli non si possono nascondere in base a una condizione, quindi la riga resta.

### K1 Pending workloads by ClusterQueue

**Cosa mostra**: workload in attesa in Kueue per ClusterQueue e stato: `active` (pronti per l'ammissione) e `inadmissible` (quota insufficiente).

**Come si calcola**: `kueue_pending_workloads`, massimo per cluster queue e stato.

**Unità**: numero di workload.

**Come leggerlo**: `inadmissible` sopra zero per molto tempo significa che la quota della coda è esaurita: i pod sono bloccati dal gate e compaiono come Other wait. `active` dovrebbe svuotarsi rapidamente.

**Avvertenze**: vuoto se Kueue non è installato; riguarda tutto il cluster.

### K2 Admission wait p95 (s)

**Cosa mostra**: 95° percentile del tempo che i workload aspettano in Kueue prima dell'ammissione, per ClusterQueue.

**Come si calcola**: `kueue_admission_wait_time_seconds_bucket`.

**Unità**: secondi.

**Come leggerlo**: è la parte di Other wait dovuta a Kueue. Confrontala con l'Other wait dei pod in P1.

**Avvertenze**: vuoto se Kueue non è installato; nessun dato negli intervalli senza ammissioni.

### K3 Run pods with a Kueue queue label

**Cosa mostra**: numero di pod della PipelineRun selezionata che hanno un'etichetta di coda Kueue (0 se Kueue non è usato per questa run).

**Come si calcola**: conteggio dei pod della run con l'etichetta `kueue.x-k8s.io/queue-name` in `kube_pod_labels`; 0 se nessuno.

**Unità**: numero di pod (conteggio).

**Come leggerlo**: i pod senza etichetta non passano dal gating di Kueue. Se K3 vale 0 in un namespace che usa Kueue, l'etichetta mancante è il motivo per cui i pod non vengono messi in coda (per alcune pipeline l'etichetta può essere omessa di proposito).

**Avvertenze**: campioni ogni 60 s (+/- 2 min); i pod sotto il minuto possono mancare.
