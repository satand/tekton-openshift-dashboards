# Tekton OpenShift dashboards

Dashboards for the OpenShift web console (Observe > Dashboards, administrator perspective) to monitor the pods of Tekton / OpenShift Pipelines PipelineRuns. They are plain ConfigMaps with the label `console.openshift.io/dashboard: "true"` in the `openshift-config-managed` namespace, built on the platform Prometheus metrics (kube-state-metrics, cAdvisor, kube-scheduler, kubelet, Tekton controller). No Grafana instance is needed.

## Dashboards

| File | Console title | Purpose | Panel reference |
|------|---------------|---------|-----------------|
| `dashboards/pipeline-pod-latency.yaml` | Tekton Pipeline Pod Latency | Time pods spend before their work starts (scheduling, image pulls, init containers, step start), with cluster, Tekton and Kueue context | [doc/pipeline-pod-latency.md](doc/pipeline-pod-latency.md) ([Italian](doc/pipeline-pod-latency.it.md)) |
| `dashboards/pipeline-pod-resources.yaml` | Tekton Pod Resource Monitoring | CPU and memory usage against requests and limits, throttling and OOM kills, to right-size task pods | [doc/pipeline-pod-resources.md](doc/pipeline-pod-resources.md) ([Italian](doc/pipeline-pod-resources.it.md)) |

The console renders only panel titles, never the panel `description`: read the panel reference files to understand what each panel shows and how to interpret it.

## Install

Requires cluster-admin rights (the ConfigMaps go into `openshift-config-managed`):

```sh
oc apply -f dashboards/
```

The dashboards appear in the console a few seconds later under Observe > Dashboards. To remove one, delete its ConfigMap.

## Requirements

- OpenShift with the default platform monitoring stack.
- OpenShift Pipelines (Tekton): pods are selected by the `tekton.dev/pipelineRun` label.
- Optional: Kueue, for the Kueue row of the latency dashboard (empty otherwise).

## Limits

Durations and states come from metrics sampled by Prometheus (kube-state-metrics every 60 s), not from Kubernetes events: expect about +/- 2 minutes of precision per pod and missing data for pods that live less than a minute. Data older than the platform Prometheus retention (15 days by default) is not available. Details are in the panel reference files.
