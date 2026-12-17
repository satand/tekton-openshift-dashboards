# Tekton Pipeline Pod Latency: panel reference

Reference for every panel of the console dashboard `Tekton Pipeline Pod Latency` (`pipeline-pod-latency.yaml`, ConfigMap `tekton-pod-latency-monitoring`). The OpenShift console shows only the panel title, never the `description` field, so each title starts with a short **panel code** in square brackets (`[S3] Overhead pod time`) and this file has one section per code, with the code in the heading so it can be searched. The `description` of each panel (kept for a Grafana import) starts with the same code and links to the section.

Codes: one letter per dashboard row plus the position of the panel in the row.

| Letter | Row | Codes |
|--------|-----|-------|
| S | PipelineRun summary | S1 to S11 |
| P | Pods of the PipelineRun | P1 |
| C | Cluster context during the run | C1 to C8 |
| D | Pod detail (collapsed) | D1, D2 |
| V | Pipeline view (collapsed) | V1 |
| N | Namespace view (collapsed) | N1 |
| T | Tekton health (collapsed) | T1 to T10 |
| K | Kueue, if installed (collapsed) | K1 to K3 |

## Introduction

Purpose: tell whether a slow PipelineRun is slow because of its own work or because of the time the pods spend before the work starts (waiting for a node, image pulls, init containers, step start), and show the cluster and Tekton context at the same time.

How to use it:

- Pick **Namespace**, **Pipeline** and **PipelineRun** at the top (they depend on each other). **Pod** is optional and filters the per-pod table (P1) and the pod detail row (D); the summary statistics (S) and the other rows do not depend on it. **Over-threshold limit** (30, 60, 120 or 300 s, default 60) is the Pending time above which a pod counts as "over threshold" (S7, V1, N1).
- The **time range must contain the whole run** (for example the last 2 days). Tables and statistics are evaluated at the current time over the selected length of the range, not over a custom end time: read them as "the last N hours". Graphs follow the range as usual. Data older than 15 days (platform Prometheus retention) is gone.
- Rows S, P and C are expanded; D, V, N, T and K are collapsed (a collapsed row sends no queries until opened).

Precision: the dashboard is built on metrics sampled by Prometheus, not on Kubernetes events. kube-state-metrics is scraped every 60 s, so durations obtained by counting samples have a resolution of one scrape interval at each boundary (measured error about +/- 2 min per pod); pods living less than about a minute may be missing. Rows S, P, D, V and N carry the note `(60 s samples, ±2 min)` in their title; rows C and K have none (their panels C4, C5, C8 and K3 use sampled series only for the node or queue-label lists) and say so in the panel description and in this file.

### Units

Every panel section below has a **Unit** line. How the console shows the values:

- **Durations** are in **seconds**. The console never converts them to minutes or hours: a value of `59,819 s` is about 16.6 hours (divide by 60 for minutes, by 3600 for hours). Table columns show whole seconds with the `s` suffix (for example `420 s`) and sort numerically.
- **Pod-seconds**: totals over many pods (for example S3, S5 and the Overhead, Unschedulable and Run columns of V1 and N1) add up the seconds of every pod, so 10 pods waiting 60 s each make 600 s. They are not wall time and can exceed the duration of the run.
- **Percentages** (Overhead %, C8) are shown with the `%` sign; Overhead % has one decimal.
- **Counts** (pods, runs, containers, workloads) are plain numbers; large ones get a suffix: `k` = thousand, `m` = **million** (not milli), `b` = billion.
- **Bytes** (C7, T10) use binary prefixes: KiB, MiB, GiB, TiB.
- **CPU** (C6, T9) is in cores (1 = one CPU, 0.25 = 250 millicores).
- **S10** is in **minutes** of pod time, and the console shows the bare number without a unit.

### Phase model

All pod phases below are per pod and then summed, averaged or counted by the panels.

- **Pending** (overhead): 60 s times the number of samples in which the pod was in phase Pending (`kube_pod_status_phase`). It is everything before the step containers run.
- **Run**: 60 s times the number of samples in phase Running.
- **Scheduling**: Pending minus the time between the pod being scheduled and its first container starting (`kube_pod_status_scheduled_time`, `kube_pod_container_state_started`), never below 0. It is the wait before the scheduler placed the pod. For pods that never started it is the whole Pending time.
- **Unschedulable**: 60 s times the number of samples with `kube_pod_status_unschedulable` = 1, that is the time the scheduler reported no fitting node. It is part of Scheduling.
- **Other wait (gating/queue)**: Scheduling minus Unschedulable, never below 0: scheduling gates, Kueue admission, controller delays and other waits that are not a lack of node capacity.
- **Init**: time from scheduling to the end of the init containers (`kube_pod_status_initialized_time` minus `kube_pod_status_scheduled_time`): image pulls of the init containers, entrypoint copy, workspace preparation. Exact timestamps (second precision).
- **Step start**: time from the end of the init containers to the start of the first step container (`kube_pod_container_state_started`): step image pull and container creation. Exact timestamps.

Rule of thumb for reading the phases: a high Unschedulable means node capacity; a high Init or Step start means image pulls or volume attach; a high Other wait means gating, queues or the controller (see Kueue K and Tekton health T).

Observed on the reference run `rmsd-run-002-hfw42` (2026-12-16): median Init 4 s and median Step start 2 s on pods with complete timestamps, while some pods were unschedulable for up to 16.6 hours.

## S PipelineRun summary

**What it shows**: the totals and medians of the selected PipelineRun, all pods together. Singlestats, expanded by default.

**How it is computed**: every statistic is restricted to the pods that carry the label `tekton.dev/pipelineRun` of the selected run (`kube_pod_labels`) and built from the phase model above.

**How to read it**: start here. If Overhead % is small, the run is slow because of its work; if it is large, look at the phase split (S10) and the per-pod table (P1).

**Caveats**: row title notes `60 s samples, ±2 min`. The totals add up the time of pods that run in parallel, so they can exceed the wall time of the run.

### S1 Pods

**What it shows**: number of pods of the selected PipelineRun seen in the selected range, including pods that were deleted and pods that never started.

**How it is computed**: count of distinct pods with the run label in `kube_pod_labels` over the range.

**Unit**: number of pods (count).

**How to read it**: it is the denominator of everything else. Compare it with the number of TaskRuns you expect.

**Caveats**: pods that lived less than about a minute may be missing; if the range does not contain the whole run, the count is partial.

### S2 Pod span

**What it shows**: estimated wall time covered by the pods of the run, from the first pod creation to the last pod end.

**How it is computed**: latest pod end minus earliest pod creation, over pods that started. Pod end is estimated as the first container start plus the Run time; pod creation as the first container start minus the Pending time.

**Unit**: seconds of wall time.

**How to read it**: it approximates the PipelineRun duration. The difference with the duration shown by Tekton is the time the controller spends before the first pod is created and after the last pod ends.

**Caveats**: precision about +/- 2 min; pods that never started are excluded; no value if no pod started.

### S3 Overhead pod time

**What it shows**: total time the run pods spent in phase Pending (scheduling, image pulls, init containers, container creation), before the step containers run.

**How it is computed**: sum over the run pods of the Pending time.

**Unit**: pod-seconds (seconds summed over all pods, so it can exceed the wall time).

**How to read it**: it is a sum over pods, so many parallel pods add up. Large values with a small S2 mean many pods waiting at the same time; with a large S2 the value alone does not say whether one pod waited long or many pods waited a little (a long run with many pods looks the same): use S6 for the worst pod, S11 for the shape over time, and break it down with S10 and P1.

**Caveats**: sampled every 60 s (+/- 2 min per pod); sub-minute pods may be missing.

### S4 Overhead percent

**What it shows**: share of the pod time spent before the work starts.

**How it is computed**: sum of Pending divided by the sum of Pending plus Running, over the run pods.

**Unit**: percent of the pod time (one decimal).

**How to read it**: a high percentage means the run is dominated by latency, not by its work. Short tasks naturally have a higher percentage than long tasks for the same fixed overhead.

**Caveats**: pod level, not step level; time after the Running phase is not counted; +/- 2 min per pod matters for short pods.

### S5 Unschedulable pod time

**What it shows**: total time the scheduler reported run pods as unschedulable (no node with enough resources).

**How it is computed**: sum over the run pods of 60 s times the samples of `kube_pod_status_unschedulable` = 1.

**Unit**: pod-seconds (seconds summed over the run pods).

**How to read it**: any large value is a capacity problem, not a Tekton problem. Check C1, C2 (scheduler queues and attempts) and C6 to C8 (requested versus allocatable resources).

**Caveats**: it is part of the Pending time (S3), not additional to it. Pods stuck unschedulable for hours (never started) are counted for the whole time they existed within the range (deleted pods stop counting). **Empty means 0**: when no pod of the run was unschedulable the query returns no data and the console shows no value; this is the most common case and is a good result. Example: in the simulated run `sim-fast-l4dks` (namespace `latency-sim-test`) it is empty, in `sim-scheduling-787x5` it is 4 to 7 minutes per blocked pod.

### S6 Worst pod overhead

**What it shows**: longest Pending time of a single pod of the run.

**How it is computed**: maximum over the run pods of the Pending time.

**Unit**: seconds (one pod).

**How to read it**: it points at the pod to look for in the table P1 (sort by Overhead). A single large value with a normal median means one stuck pod (for example one unschedulable task), not a general problem.

**Caveats**: +/- 2 min; includes pods that never started (their Pending time grows until the pod is deleted).

### S7 Pods over threshold

**What it shows**: number of run pods whose Pending time exceeds the selected **Over-threshold limit**.

**How it is computed**: count of run pods with Pending time greater than the variable; 0 if none.

**Unit**: number of pods (count).

**How to read it**: with the default 60 s, it counts the pods that waited more than a minute before their work started. Change the limit at the top to see how the count moves.

**Caveats**: because of the +/- 2 min precision, limits of 30, 60 and 120 s are indicative (the error is of the same order as the limit); only 300 s is clearly above it, and even then pods close to the limit can fall on either side.

### S8 Median init

**What it shows**: median time between pod scheduling and the end of the init containers.

**How it is computed**: median over the run pods of `kube_pod_status_initialized_time` minus `kube_pod_status_scheduled_time` (exact timestamps).

**Unit**: seconds.

**How to read it**: a few seconds is normal when the init images are cached on the node. Tens of seconds or more points at slow image pulls of the init containers or slow volume and workspace preparation (see C4).

**Caveats**: only for pods sampled at least once; pods that never started have no value; pods are selected by sampled series. Empty means no pod of the run has started (or was sampled yet), not 0 s.

### S9 Median step start

**What it shows**: median time between the end of the init containers and the start of the first step container.

**How it is computed**: median over the run pods of `kube_pod_container_state_started` (first container) minus `kube_pod_status_initialized_time` (exact timestamps).

**Unit**: seconds.

**How to read it**: it is mostly the image pull of the step images and the container creation. High values mean large or uncached step images, or a slow registry (see C4, C5).

**Caveats**: only for pods sampled at least once; pods that never started have no value. Empty means no pod of the run has started (or was sampled yet), not 0 s.

### S10 Pod time by phase (minutes)

**What it shows**: a horizontal bar chart with the total time of the run pods in each phase, in minutes: Other wait (gating/queue), Unschedulable, Init, Step start and Run.

**How it is computed**: the phase model above, summed over the run pods. The first four bars add up to the Pending time (S3), Run is the Running time.

**Unit**: minutes of pod time (seconds summed over the run pods and divided by 60); the console shows the bare number, without a unit label.

**How to read it**: the longest bar before Run is where the overhead comes from: Unschedulable means node capacity; Init and Step start mean image pulls or volumes; Other wait means gating, queues (Kueue, K) or the controller (T).

**Caveats**: Init and Step start use exact timestamps while the others are counted from samples, so the bars do not add up exactly (+/- 2 min per pod). Bars of pods without timestamps (never started) fall into Other wait or Unschedulable. Bars are **sorted by length**, longest first, because the console scales every bar to the first one (with a fixed order a short first bar would push the others out of the panel or hide them all). A phase without time has **no bar**: a missing Unschedulable bar means no pod was unschedulable (read it as 0), and missing Init and Step start bars mean no pod started. Renders one instant query evaluated at now.

### S11 Run pods by state

**What it shows**: number of pods of the run in each state over time: Pending, Running, Unschedulable.

**How it is computed**: count of run pods with `kube_pod_status_phase` Pending or Running, and `kube_pod_status_unschedulable` = 1, at each graph point (0 if none). Follows the console time range.

**Unit**: number of pods at each point in time.

**How to read it**: shows the shape of the run: Pending pods piling up while nothing runs is a scheduling or gating problem; Unschedulable above 0 for a long time is a capacity problem. Compare it with the cluster graphs of row C.

**Caveats**: 60 s samples; sub-minute pods may be missing; graph resolution is about the range divided by 60.

## P Pods of the PipelineRun

**What it shows**: the per-pod table of the selected run, expanded by default.

**How it is computed**: see P1.

**How to read it**: sort by the phase you suspect and pick the pods to inspect in row D.

**Caveats**: row title notes `60 s samples, ±2 min`.

### P1 Pods of the PipelineRun

**What it shows**: one row per pod of the selected PipelineRun, including pods that never started. Columns: Pod, Task, Node, Overhead (Pending), Scheduling, Unschedulable, Init, Step start, Run, Overhead %, Other wait (gating/queue).

**How it is computed**: the phase model above, per pod, joined with the Tekton task label and the node of the pod (`kube_pod_labels`, `kube_pod_info`). Times in seconds, Overhead % as a percentage.

**Unit**: Overhead, Scheduling, Unschedulable, Init, Step start, Run and Other wait in seconds of that pod (no decimals); Overhead % in percent (one decimal); Pod, Task and Node are text.

**How to read it**: sort by Overhead to find the pod to blame, then read its split: Unschedulable (capacity), Other wait (gating or queue), Init and Step start (image pulls, volumes). Empty Init and Step start on a pod mean it never started. The Node column shows whether the slow pods share a node (see C4, C5, C8); `-` means the pod was never scheduled (no node yet), which goes with a large Unschedulable or Other wait.

**Caveats**: evaluated at now over the selected range, which must contain the whole run; precision +/- 2 min for the sampled columns (Overhead, Scheduling, Unschedulable, Run, Other wait), exact for Init and Step start; deleted pods are shown as long as they were sampled; pods living less than about a minute may be missing.

## C Cluster context during the run

**What it shows**: scheduler, kubelet and capacity graphs that explain pod waits. Expanded by default.

**How it is computed**: platform metrics (kube-scheduler, kubelet, kube-state-metrics); the graphs C4, C5 and C8 are limited to the nodes where the run pods ran.

**How to read it**: look at this row when the run has unschedulable or slow-starting pods (S5, S9, P1).

**Caveats**: the scheduler graphs are cluster-wide, not per run. Graphs use the console time range.

### C1 Scheduler pending pods by queue

**What it shows**: pods waiting in the kube-scheduler queues (active, backoff, unschedulable, gated), cluster-wide.

**How it is computed**: `scheduler_pending_pods` summed by queue.

**Unit**: number of pods in each queue.

**How to read it**: a growing `unschedulable` queue means pods that no node can host (capacity); `gated` pods wait for a scheduling gate to be removed (for example Kueue admission); `backoff` and `active` should stay near zero.

**Caveats**: cluster-wide, so it includes pods of other workloads.

### C2 Schedule attempts per minute by result

**What it shows**: kube-scheduler scheduling attempts per minute by result (scheduled, unschedulable, error), cluster-wide.

**How it is computed**: `rate(scheduler_schedule_attempts_total[5m])` times 60, summed by result.

**Unit**: scheduling attempts per minute.

**How to read it**: many `unschedulable` results mean pods are waiting for node resources. `error` should be zero.

**Caveats**: cluster-wide; a retried unschedulable pod produces many attempts, so the rate is not the number of pods.

### C3 Scheduler pod scheduling SLI p95 (s)

**What it shows**: 95th percentile of the time from the first scheduling attempt of a pod to its binding to a node, including the retries while the pod is unschedulable. The time a pod spends behind a scheduling gate (for example Kueue admission) is not included: the clock starts when the gates are removed and the pod enters the scheduler queue.

**How it is computed**: `histogram_quantile(0.95, rate(scheduler_pod_scheduling_sli_duration_seconds_bucket[interval]))`, cluster-wide.

**Unit**: seconds.

**How to read it**: a few milliseconds to a few seconds is normal for pods that fit at the first attempt. A high value usually means a lack of capacity, not a slow scheduler: pods that do not fit are retried and each retry adds to the time (cluster data over 7 days: median 0.005 s for pods bound at the first attempt, 6.6 s with 5 attempts, 137 s with 15 or more attempts; the p95 of the pods with 15 or more attempts was above 5000 s). Confirm with C1 (unschedulable queue) and C2 (unschedulable attempts), and with S5 and S10 for the run. A slow or overloaded scheduler is rare; it would show high values together with low unschedulable counts in C1 and C2.

**Caveats**: cluster-wide, so it mixes all workloads and says nothing about the selected run by itself; the histogram has no pod label. No data for intervals without scheduled pods. It is the wait since the first attempt, so it is not the whole Pending time of a pod (gating, image pulls and init containers come before or after).

### C4 Image pull p95 on run nodes (s)

**What it shows**: 95th percentile of the image pull duration on each node where the run pods ran.

**How it is computed**: `kubelet_image_pull_duration_seconds_bucket` per node, restricted to the nodes of the run pods (from `kube_pod_info`) that still exist at each point in time.

**Unit**: seconds.

**How to read it**: high values explain high Init or Step start (S8, S9, P1) and point at big images or a slow registry. Compare nodes: one slow node suggests a node or network problem.

**Caveats**: per-pod image pull time is not available: infer it from Init and Step start. The node list comes from sampled pods (60 s samples, +/- 2 min); the pull histogram covers all images pulled on the node, not only those of the run.

### C5 Kubelet pod start p95 on run nodes (s)

**What it shows**: 95th percentile of the kubelet pod start duration on the run nodes, two series per node: SLI (excludes image pulls) and Total (includes image pulls).

**How it is computed**: `kubelet_pod_start_sli_duration_seconds_bucket` and `kubelet_pod_start_total_duration_seconds_bucket`, per node, restricted to the nodes of the run pods.

**Unit**: seconds.

**How to read it**: Total much higher than SLI means the time goes in image pulls; both high means the kubelet or the runtime are slow on that node (container creation, volumes, CNI).

**Caveats**: node list from sampled pods (60 s samples, +/- 2 min); histograms cover all pods of the node.

### C6 Cluster CPU requested vs allocatable (cores)

**What it shows**: CPU requested by Pending and Running pods against the allocatable CPU of all nodes, cluster-wide.

**How it is computed**: sum of the recording rule `namespace_cpu:kube_pod_container_resource_requests:sum` against the sum of `kube_node_status_allocatable{resource="cpu"}`.

**Unit**: CPU cores (requested and allocatable on the same axis).

**How to read it**: requested close to allocatable explains unschedulable pods, even if the nodes look idle in terms of usage: the scheduler works on requests.

**Caveats**: cluster-wide totals say nothing about fragmentation: pods can be unschedulable on a cluster that still has free CPU in total (see C8 for the single nodes).

### C7 Cluster memory requested vs allocatable

**What it shows**: memory requested by Pending and Running pods against the allocatable memory of all nodes, cluster-wide.

**How it is computed**: sum of `namespace_memory:kube_pod_container_resource_requests:sum` against `kube_node_status_allocatable{resource="memory"}`.

**Unit**: bytes, shown with binary prefixes (GiB, TiB).

**How to read it**: same as C6 for memory; memory is often the constraint for large pipeline pods.

**Caveats**: same as C6.

### C8 CPU requested percent per run node

**What it shows**: CPU requested by Pending and Running pods divided by the allocatable CPU, one line per node where the run pods ran.

**How it is computed**: `kube_pod_container_resource_requests{resource="cpu"}` of Pending and Running pods per node over `kube_node_status_allocatable{resource="cpu"}`, restricted to the nodes of the run pods.

**Unit**: percent of the allocatable CPU of the node.

**How to read it**: lines close to 100% mean the node is full for new pods: pods that do not fit stay unschedulable (S5) or move to another node.

**Caveats**: run nodes come from sampled pods (60 s samples, +/- 2 min); a node that never hosted a run pod (for example because it was already full) does not appear.

## D Pod detail

**What it shows**: container-level detail of the run pods, optionally filtered with the **Pod** variable. Collapsed by default.

**How it is computed**: see D1 and D2.

**How to read it**: open it after finding a suspect pod in P1.

**Caveats**: row title notes `60 s samples, ±2 min`.

### D1 Waiting reasons of the run containers

**What it shows**: number of containers of the selected run that were in each waiting reason at some point of each graph interval (ContainerCreating, PodInitializing, ImagePullBackOff, ErrImagePull, ...).

**How it is computed**: `kube_pod_container_status_waiting_reason` = 1 at any sample within each graph interval (`max_over_time` over `$__interval`, about the range divided by 60, at least 5 min), summed by reason, for the run pods (filtered by the Pod variable). Looking at the whole interval, not only at the graph point, keeps short waits visible on long ranges (for example a 6-minute image pull with "Last 1 day").

**Unit**: number of containers in each waiting reason.

**How to read it**: ContainerCreating or PodInitializing for a long time is slow start (volumes, image pull); ImagePullBackOff or ErrImagePull is a registry, credentials or image name problem.

**Caveats**: 60 s samples, so waits shorter than about a minute may not appear. Pods that were never scheduled (Unschedulable) have no containers yet, so they do not appear here: their wait is in S5 and P1. On long ranges a point counts the containers that waited at any time in that interval, so the curve shows when containers waited, not exactly for how long.

### D2 Containers of the run pods

**What it shows**: one row per container: seconds from pod scheduling to container start, seconds from the end of the init containers to container start, and restart count.

**How it is computed**: `kube_pod_container_state_started` minus `kube_pod_status_scheduled_time` (Started after scheduling) and minus `kube_pod_status_initialized_time` (Started after init); restarts from `kube_pod_container_status_restarts_total`.

**Unit**: Started after scheduling and Started after init in seconds (no decimals); Restarts as a count.

**How to read it**: it shows which step container waited, for example a late step after a long first step. A non-zero Restarts count means a crashing container.

**Caveats**: evaluated at now over the selected range, which must contain the whole run; exact timestamps, but only for containers that started and for pods sampled at least once; empty for containers never started.

## V Pipeline view

**What it shows**: comparison of all runs of the selected pipeline in the selected range. Collapsed by default.

**How it is computed**: see V1.

**How to read it**: use it to see whether the selected run is typical for its pipeline.

**Caveats**: row title notes `60 s samples, ±2 min`.

### V1 PipelineRuns of the selected pipeline

**What it shows**: one row per PipelineRun of the selected pipeline, aggregated over its pods. Columns: PipelineRun, Pods, Pod span, Overhead, Unschedulable, Run, Overhead %, Max pod overhead, Pods over threshold.

**How it is computed**: the same formulas as row S, grouped by PipelineRun label: Pods (S1), Pod span (S2), Overhead (S3), Unschedulable (S5), Run, Overhead % (S4), Max pod overhead (S6), Pods over threshold (S7).

**Unit**: Pods and Pods over threshold as counts; Pod span, Overhead, Unschedulable, Run and Max pod overhead in seconds (Overhead, Unschedulable and Run are pod-seconds summed over the pods of the run); Overhead % in percent.

**How to read it**: sort by Overhead or Overhead % to find the runs that suffered; a run with a much higher value than its peers is a case for rows S and P.

**Caveats**: evaluated at now over the selected range: use a range that contains all the runs to compare; precision +/- 2 min per pod; runs older than 15 days are gone.

## N Namespace view

**What it shows**: comparison of all pipelines of the selected namespace in the selected range. Collapsed by default.

**How it is computed**: see N1.

**How to read it**: use it to find which pipeline of the namespace loses most time before its work starts.

**Caveats**: row title notes `60 s samples, ±2 min`.

### N1 Pipelines of the selected namespace

**What it shows**: one row per pipeline in the selected namespace, aggregated over all its PipelineRun pods. Columns: Pipeline, PipelineRuns, Pods, Overhead, Unschedulable, Init, Step start, Run, Overhead %, Pods over threshold.

**How it is computed**: the same formulas as row S and the phase model, grouped by pipeline: Overhead (Pending), Unschedulable, Init and Step start (sums of exact timestamp differences), Run, Overhead % and the count of pods over the threshold.

**Unit**: PipelineRuns, Pods and Pods over threshold as counts; Overhead, Unschedulable, Init, Step start and Run in pod-seconds summed over all pods of the pipeline; Overhead % in percent.

**How to read it**: compare Overhead % and the Init and Step start sums across pipelines: a pipeline with large Init and Step start uses big or many images; one with large Unschedulable asks for more resources than the cluster offers.

**Caveats**: evaluated at now over the selected range; values are sums over all runs, so they grow with the number of runs: compare them with PipelineRuns and Pods; precision +/- 2 min per pod.

## T Tekton health

**What it shows**: health of the Tekton controller, webhook and resolvers, to tell whether the time before the work starts is lost in Tekton itself. Collapsed by default.

**How it is computed**: Tekton controller and Knative metrics, and container metrics of the pods in `openshift-pipelines`. Not tied to the selected run.

**How to read it**: open it when Other wait (gating/queue) is high and Kueue (K) is not the cause.

**Caveats**: the knative `kn_*` metrics are exported since the OpenShift Pipelines operator upgrade of 2026-12-03; the graphs are empty if the metrics are not scraped.

### T1 Running PipelineRuns and TaskRuns

**What it shows**: PipelineRuns and TaskRuns currently running, as reported by the Tekton controller.

**How it is computed**: `tekton_pipelines_controller_running_pipelineruns` and `tekton_pipelines_controller_running_taskruns`, maximum over the HA replicas.

**Unit**: number of runs.

**How to read it**: the load on the controller over time. Compare the peaks with the times of slow runs.

**Caveats**: counts all namespaces.

### T2 Runs waiting on resolution

**What it shows**: PipelineRuns and TaskRuns waiting for the resolvers (git, bundles, hub, cluster) to fetch their definition.

**How it is computed**: `tekton_pipelines_controller_running_pipelineruns_waiting_on_pipeline_resolution`, `..._pipelineruns_waiting_on_task_resolution` and `..._taskruns_waiting_on_task_resolution_count`, maximum over replicas.

**Unit**: number of runs.

**How to read it**: a sustained value points at a slow or failing resolver, which delays runs before any pod is created (this time is outside the pod metrics of rows S and P).

**Caveats**: short waits are normal and may not show.

### T3 TaskRuns throttled

**What it shows**: TaskRuns held back by the Tekton controller because of node pressure or namespace quota.

**How it is computed**: `tekton_pipelines_controller_running_taskruns_throttled_by_node` and `..._by_quota`, maximum over replicas.

**Unit**: number of TaskRuns.

**How to read it**: any value above 0 explains TaskRuns that do not get a pod. By quota points at a ResourceQuota of the namespace, by node at node pressure.

**Caveats**: the metric exists only while a TaskRun is throttled: the graph is empty otherwise.

### T4 Controller work queue depth

**What it shows**: depth of the Tekton controller work queues, one line per reconciler.

**How it is computed**: `kn_workqueue_depth` of the `tekton-pipelines-controller` job, with the reconciler name shortened.

**Unit**: number of items waiting in each queue.

**How to read it**: close to zero is healthy; a depth that stays above zero means the controller is not keeping up (see T5, T6, T9).

**Caveats**: empty if the metric is not scraped.

### T5 Controller work queue latency p95 (s)

**What it shows**: 95th percentile of the time items wait in the Tekton controller work queues before being processed.

**How it is computed**: `kn_workqueue_queue_duration_seconds_bucket`, per reconciler.

**Unit**: seconds.

**How to read it**: it is the delay the controller adds to every event (new PipelineRun, TaskRun status change). Values of many seconds explain a long Other wait and gaps between tasks.

**Caveats**: empty if the metric is not scraped.

### T6 Controller reconcile latency p95 (s)

**What it shows**: 95th percentile of the time the Tekton controller spends processing one work queue item, that is one reconcile.

**How it is computed**: `kn_workqueue_process_duration_seconds_bucket`, per reconciler, in seconds.

**Unit**: seconds.

**How to read it**: high values mean each reconcile is slow (large PipelineRuns, slow API server or webhooks), which also grows the queue latency (T5).

**Caveats**: empty if the metric is not scraped.

### T7 Webhook request latency p95 (s)

**What it shows**: 95th percentile of the Tekton webhook admission handler duration.

**How it is computed**: `kn_webhook_handler_duration_seconds_bucket` of the `tekton-pipelines-webhook` job, in seconds.

**Unit**: seconds.

**How to read it**: every create or update of a Tekton resource goes through the webhook: high values slow down PipelineRun and TaskRun creation and can cause API timeouts.

**Caveats**: empty if the metric is not scraped.

### T8 Tekton pod restarts

**What it shows**: container restarts of the Tekton controller, webhook and resolver pods in `openshift-pipelines`.

**How it is computed**: `increase(kube_pod_container_status_restarts_total)` over the interval, summed by deployment (rollouts and replicas aggregated).

**Unit**: restarts in each graph interval (count).

**How to read it**: any restart in the window of a slow run is a suspect (crash, OOM kill); compare with T10 for memory.

**Caveats**: restarts caused by deliberate rollouts also appear.

### T9 Tekton pod CPU (cores)

**What it shows**: CPU usage of the Tekton controller, webhook and resolver pods, summed over the replicas of each deployment.

**How it is computed**: `rate(container_cpu_usage_seconds_total[5m])` for the pods `tekton-pipelines-*` in `openshift-pipelines`, summed by deployment.

**Unit**: CPU cores.

**How to read it**: a controller at its CPU limit is throttled and slow (T4, T5); compare with the limit of the deployment.

**Caveats**: does not show the limit: look it up on the Deployment.

### T10 Tekton pod memory

**What it shows**: working-set memory of the Tekton controller, webhook and resolver pods, summed over the replicas of each deployment.

**How it is computed**: `container_memory_working_set_bytes` for the pods `tekton-pipelines-*` in `openshift-pipelines`, summed by deployment.

**Unit**: bytes, shown with binary prefixes (MiB, GiB).

**How to read it**: steady growth up to the memory limit ends in an OOM kill and a restart (T8).

**Caveats**: does not show the limit.

## K Kueue (if installed)

**What it shows**: Kueue admission queues and wait times, and whether the run pods go through Kueue at all. Collapsed by default.

**How it is computed**: Kueue metrics (`kueue_*`) and the queue label of the run pods.

**How to read it**: open it when Other wait (gating/queue) is high.

**Caveats**: all panels are empty (or 0) if Kueue is not installed or not used: panels cannot be hidden conditionally in the console, so the row stays.

### K1 Pending workloads by ClusterQueue

**What it shows**: workloads waiting in Kueue by ClusterQueue and status: `active` (ready to be admitted) and `inadmissible` (insufficient quota).

**How it is computed**: `kueue_pending_workloads`, maximum by cluster queue and status.

**Unit**: number of workloads.

**How to read it**: `inadmissible` above zero for a long time means the quota of the queue is exhausted: the pods are gated and show up as Other wait. `active` should drain quickly.

**Caveats**: empty if Kueue is not installed; cluster-wide.

### K2 Admission wait p95 (s)

**What it shows**: 95th percentile of the time workloads wait in Kueue before admission, by ClusterQueue.

**How it is computed**: `kueue_admission_wait_time_seconds_bucket`.

**Unit**: seconds.

**How to read it**: it is the Kueue part of Other wait. Compare it with the Other wait of the pods in P1.

**Caveats**: empty if Kueue is not installed; no data for intervals without admissions.

### K3 Run pods with a Kueue queue label

**What it shows**: number of pods of the selected PipelineRun carrying a Kueue queue-name label (0 if Kueue is not used for this run).

**How it is computed**: count of run pods with the label `kueue.x-k8s.io/queue-name` in `kube_pod_labels`; 0 if none.

**Unit**: number of pods (count).

**How to read it**: pods without the label bypass Kueue gating. If K3 is 0 on a namespace that uses Kueue, the missing label is the reason the pods are not queued (the label may be left out on purpose for some pipelines).

**Caveats**: 60 s samples (+/- 2 min); sub-minute pods may be missing.
