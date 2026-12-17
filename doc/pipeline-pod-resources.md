# Tekton Pod Resource Monitoring: panel reference

Reference for every panel of the console dashboard `Tekton Pod Resource Monitoring` (`dashboards/pipeline-pod-resources.yaml`, ConfigMap `tekton-pod-resources-monitoring` in `openshift-config-managed`). The OpenShift console shows only the panel title, never the `description` field, so each title starts with a short **panel code** in square brackets (`[C3] CPU Throttling`) and this file has one section per code, with the code in the heading so it can be searched. The `description` of each panel (kept for a Grafana import) starts with the same code and links to the section.

Codes: one letter per dashboard row plus the position of the panel in the row.

| Letter | Row | Codes |
|--------|-----|-------|
| L | Pod lifecycle | L1 |
| C | CPU | C1 to C7 |
| M | Memory | M1 to M5 |

All rows are expanded; all panels are time-series graphs.

## Introduction

Purpose: right-size the CPU and memory requests and limits of the pods of Tekton PipelineRuns, and find pods that are throttled or at risk of being OOM-killed. For the time pods spend before their work starts (scheduling, image pulls, init containers) see the companion dashboard [Tekton Pipeline Pod Latency](pipeline-pod-latency.md).

How to use it:

- Pick **Namespace** at the top, then one or more **PipelineRun** (multi-select, `All` allowed) and optionally one or more **Pod** (multi-select, `All` allowed). Every panel is filtered by all three variables.
- The Namespace list contains the namespaces with Tekton PipelineRun pods. The PipelineRun list comes from the label `tekton.dev/pipelineRun` of the pods (`kube_pod_labels`), the Pod list from the pods of the selected runs. Both lists also include pods seen recently and already deleted (`max_over_time` over the variable interval); a run whose pods were deleted long before the end of the range can still be shown with `All` (which becomes the regular expression `.+`).
- All panels follow the console time range: pick a range that contains the run. Data older than 15 days (platform Prometheus retention) is gone.

Pod identity: every query keeps only the pods that carry the label `tekton.dev/pipelineRun` of the selected runs, by joining with `kube_pod_labels` on namespace and pod. The join is evaluated at each graph point, so a pod appears only while kube-state-metrics reports it (from creation until deletion).

### Units

- **Percentages** (C1, C2, C3, M1, M2) are shown with the `%` sign. Values above 100 % are possible and meaningful for the "vs Request" panels.
- **CPU** is in **cores** (1 = one CPU, 0.25 = 250 millicores). Throttled time (C4) is in CPU-seconds per second, which is also a number of cores.
- **Memory** (M4, M5) uses binary prefixes: KiB, MiB, GiB.
- **Counts** (pods, containers) are plain numbers; large ones get a suffix: `k` = thousand, `m` = **million** (not milli).

### Data sources and precision

- **Requests, limits, phases, OOM kills**: kube-state-metrics (`kube_pod_container_resource_requests`, `kube_pod_container_resource_limits`, `kube_pod_status_phase`, `kube_pod_container_status_terminated_reason`, `kube_pod_container_status_last_terminated_reason`, `kube_pod_labels`), from the Kubernetes API. Sampled every 60 s: pods living less than about a minute may be missing.
- **Usage and throttling**: cAdvisor metrics from the kubelet (`container_cpu_usage_seconds_total`, `container_memory_working_set_bytes`, `container_cpu_cfs_*`), restricted to real containers (`container!=""`, so the pod-level cgroup is never added to the containers). CPU usage and throttling are rates over a **5-minute window**: they are smoothed, they reach their real level only after the pod has run for a few minutes, and they fade out over up to 5 minutes after the pod ends. Pods shorter than a scrape interval or two have no rate at all.
- **Containers summed per pod**: most panels sum the containers of a pod (`sum by (pod)`). Tekton runs the steps of a task one after the other, but every step container exists for the whole life of the pod and its request is reserved for the whole time. So at a given moment usage mostly comes from the running step, while requests and limits are the sum over all steps. The init containers are not included in requests and limits (kube-state-metrics exports them in separate metrics). C2 and M2 work per container instead, because limits are enforced per container.
- **Per-pod legend**: series are labelled by pod only; this is unambiguous because a single namespace is selected.

Rule of thumb for right-sizing: set the request close to the typical usage (C1 around 100 % while the heavy step runs), keep memory usage below about 80 % of the limit (M2), and treat sustained throttling (C3, C4) as a sign that the CPU limit is too low for the work.

## L Pod lifecycle

**What it shows**: the timeline of the pods of the selected runs. Expanded by default.

**How it is computed**: see L1.

**How to read it**: use it to find the time window of the task to inspect in rows C and M.

**Caveats**: row title notes `60 s samples`.

### L1 Pod Lifecycle

**What it shows**: number of pods of the selected runs in each phase (Pending, Running, Succeeded, Failed) at each point in time, one line per phase and task.

**How it is computed**: count of pods with `kube_pod_status_phase` = 1 for each phase, grouped by task name. The task name is the label `tekton.dev/task` (name of the Task resource) when present, otherwise `tekton.dev/pipelineTask` (name of the task in the pipeline). Four queries, legend `<Phase> - <task>`.

**Unit**: number of pods.

**How to read it**: it is the timeline of the run: which tasks were Pending, when they ran and how they ended. A Failed line next to a non-zero M3 (OOM Kill) points at a memory problem.

**Caveats**: Succeeded and Failed pods keep being counted until they are deleted (pruning), so those lines stay flat after the run ends. kube-state-metrics is sampled every 60 s, so pods living less than about a minute may be missing. The phase is per pod, not per step. Pods without either task label appear with an empty task name (`Running - `).

## C CPU

**What it shows**: CPU usage against requests and limits, throttling, and the configured values. Expanded by default.

**How it is computed**: cAdvisor CPU counters as 5-minute rates, compared with the kube-state-metrics requests and limits.

**How to read it**: C1 for the request, C2 to C5 for the limit and throttling, C6 and C7 as reference values.

**Caveats**: row title notes `5 min rates`.

### C1 CPU Usage vs Request

**What it shows**: CPU usage of each pod as a percentage of its CPU request.

**How it is computed**: `rate(container_cpu_usage_seconds_total[5m])` summed over the containers of the pod, divided by the sum of the CPU requests greater than 0 (`kube_pod_container_resource_requests{resource="cpu"}`).

**Unit**: percent of the request.

**How to read it**: the main right-sizing panel for CPU. Values consistently well below 100 % (for example below 50 %) mean the request is larger than needed and wastes schedulable capacity; values above 100 % mean the pod uses more than it requested, borrowing idle CPU of the node, which works only while the node has spare CPU. Look at the peak of the heaviest step, not at the average over the pod.

**Caveats**: the request is the sum over all step containers while usage mostly comes from the step running at that moment, so pods with many steps look under-used even when the heavy step is right-sized. Pods without any CPU request have no line. 5-minute rate: short pods are under-represented.

### C2 CPU Usage vs Limit (worst container)

**What it shows**: for each pod, the highest ratio of CPU usage to CPU limit among its containers that have a limit.

**How it is computed**: per container, `rate(container_cpu_usage_seconds_total[5m])` divided by the CPU limit of that container (only limits greater than 0); then the maximum over the containers of the pod.

**Unit**: percent of the limit.

**How to read it**: close to 100 % means a container is at its hard cap and is being throttled: confirm with C3 and C4. Usage averaged over 5 minutes can stay below 100 % even when the container is throttled in short bursts.

**Caveats**: containers without a CPU limit are ignored; pods without any CPU limit have no line. The value belongs to one container, possibly a different one over time (the heaviest step at that moment).

### C3 CPU Throttling

**What it shows**: how often the containers of each pod are throttled: share of CFS scheduling periods (about 100 ms each) in which a container hit its CPU quota and was paused.

**How it is computed**: `increase(container_cpu_cfs_throttled_periods_total[5m])` divided by `increase(container_cpu_cfs_periods_total[5m])`, both summed over the containers of the pod.

**Unit**: percent of CFS periods.

**How to read it**: 0 is ideal. As a rule of thumb, sustained values above about 25 % slow down CPU-bound steps noticeably. It tells how often the pod is held back, not how much time it loses: use C4 for that.

**Caveats**: only containers with a CPU limit have CFS periods; pods without limits have no line. A multi-threaded step can be throttled even when its average usage is below the limit, because the quota is consumed in bursts.

### C4 CPU Throttled Time (cores)

**What it shows**: CPU time lost per second because of throttling, accumulated over all CPUs.

**How it is computed**: `rate(container_cpu_cfs_throttled_seconds_total[5m])` summed over the containers of the pod.

**Unit**: CPU-seconds per second, that is a number of cores.

**How to read it**: compare it with C6 (CPU Limit): limit plus throttled time is an estimate of the CPU the pod would use without the cap (see C5). Example: limit 2.65 and throttled 4.25 means the pod asks for about 6.9 cores but gets 2.65.

**Caveats**: the throttled time is accumulated over the threads waiting on every CPU, so it is an upper bound of the extra CPU that would be used without the limit, not an exact measure. Pods without CPU limits have no line.

### C5 CPU Estimated Demand (cores)

**What it shows**: estimated real CPU demand of each pod: the CPU limit you would need to remove throttling.

**How it is computed**: sum of the CPU limits greater than 0 of the containers of the pod plus C4.

**Unit**: cores.

**How to read it**: a starting point for a new CPU limit. Prefer the value during the heavy step and round with some headroom; then re-check C3 after the change.

**Caveats**: a heuristic, and an upper bound for the reasons given in C4. Pods without CPU limits have no line. Pod total: to size a single step, look at its own limit and at C2.

### C6 CPU Limit (cores)

**What it shows**: CPU limit configured for each pod, summed over its containers.

**How it is computed**: sum of `kube_pod_container_resource_limits{resource="cpu"}` per pod.

**Unit**: cores.

**How to read it**: the reference line for C4 and C5. Flat lines are expected: limits do not change during the life of a pod.

**Caveats**: containers without a limit are not counted; pods without any limit have no line. The value is the sum over all step containers, but each container is capped by its own limit, not by this sum.

### C7 CPU Request (cores)

**What it shows**: CPU request configured for each pod, summed over its containers.

**How it is computed**: sum of `kube_pod_container_resource_requests{resource="cpu"}` per pod.

**Unit**: cores.

**How to read it**: this is what the scheduler reserves on the node for the whole life of the pod and the CPU share the pod is guaranteed under contention. Large requests make pods harder to schedule (see the Unschedulable time in the latency dashboard).

**Caveats**: summed over all step containers, although the steps run one at a time; init containers are not included.

## M Memory

**What it shows**: memory usage against requests and limits, OOM kills, and the configured values. Expanded by default.

**How it is computed**: cAdvisor working-set memory (instant values, no rate) compared with the kube-state-metrics requests and limits.

**How to read it**: M1 for the request, M2 and M3 for the limit and OOM kills, M4 and M5 as reference values.

**Caveats**: memory usage is sampled at each scrape: a spike shorter than the scrape interval can be missed.

### M1 Memory Usage vs Request

**What it shows**: working-set memory of each pod as a percentage of its memory request.

**How it is computed**: `container_memory_working_set_bytes` summed over the containers of the pod, divided by the sum of the memory requests greater than 0 (`kube_pod_container_resource_requests{resource="memory"}`).

**Unit**: percent of the request.

**How to read it**: values consistently below about 50 % suggest the request is too large; values above 100 % mean the pod uses more than it reserved, which makes it a candidate for eviction when the node runs short of memory.

**Caveats**: instantaneous value at each scrape, so short peaks between two scrapes are not seen. Same remark on summed step requests as C1. Pods without any memory request have no line.

### M2 Memory Usage vs Limit (worst container)

**What it shows**: for each pod, the highest ratio of working-set memory to memory limit among its containers that have a limit.

**How it is computed**: per container, `container_memory_working_set_bytes` divided by the memory limit of that container (only limits greater than 0); then the maximum over the containers of the pod.

**Unit**: percent of the limit.

**How to read it**: approaching 100 % means a container is at risk of being OOM-killed; keep some headroom (for example peaks below 80 to 90 %). Check M3 when a pod failed.

**Caveats**: containers without a memory limit are ignored; pods without any memory limit have no line. A memory spike shorter than the scrape interval can kill a container without ever showing here.

### M3 OOM Kill

**What it shows**: number of containers of each pod that were terminated by the kernel because they exceeded their memory limit.

**How it is computed**: per pod, count of containers whose current termination reason (`kube_pod_container_status_terminated_reason`) or last termination reason (`kube_pod_container_status_last_terminated_reason`) is `OOMKilled`.

**Unit**: number of containers.

**How to read it**: any value above 0 means a step was OOM-killed, which normally fails the TaskRun. Raise the memory limit of that step (see M2 and M4).

**Caveats**: the value stays until the pod is deleted. Empty means no OOM kill.

### M4 Memory Limit

**What it shows**: memory limit configured for each pod, summed over its containers.

**How it is computed**: sum of `kube_pod_container_resource_limits{resource="memory"}` per pod.

**Unit**: bytes, shown with binary prefixes (MiB, GiB).

**How to read it**: the reference for M2: the step that gets close to its own limit is the one at risk.

**Caveats**: containers without a limit are not counted; pods without any limit have no line. The kernel applies the limit per container, not to this sum.

### M5 Memory Request

**What it shows**: memory request configured for each pod, summed over its containers.

**How it is computed**: sum of `kube_pod_container_resource_requests{resource="memory"}` per pod.

**Unit**: bytes, shown with binary prefixes (MiB, GiB).

**How to read it**: this is what the scheduler reserves on the node; compare it with the actual usage in M1 to decide whether to lower or raise it.

**Caveats**: summed over all step containers, although the steps run one at a time; init containers are not included.
