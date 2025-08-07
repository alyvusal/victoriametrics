# VictoriaMetrics

1. **vmagent**:
    1. scrapes metrics from node exporters (parameter: `promscrape.config`), and **vmagent** will be drop-in replacement for Prometheus
    2. then send data to **vminsert** node (paramater: `remoteWrite.url`)
        1. prometheus also could write to **vminsert** node (paramater: [`remote_write`](https://docs.victoriametrics.com/single-server-victoriametrics/#prometheus-setup)), in that case **vmagent** node not needed. (See [Data Ingestion](https://docs.victoriametrics.com/data-ingestion/) to find instructions for sending data to VictoriaMetrics from a variety of platforms)
2. **vminsert**:
    1. send data to **vmstorage** node (paramater: `storageNode`)
        1. [Other systems also](https://docs.victoriametrics.com/cluster-victoriametrics/#architecture-overview) could send data to **vminsert**
3. **vmselect**:
    1. queries data from storage (paramater: `storageNode`) and answers to **grafana** or **vmalert**
4. **vmalert**:
    1. executes a list of the given alerting or recording rules against configured **vmselect** (parameter: `datasource.url`)
    2. sends alert to **alertmanager** (parameter: `notifier.url`)
    3. Recording rules results are persisted via remote write protocol (parameter: `remoteWrite.url`)
    4. Restore [alerts state on restarts](https://docs.victoriametrics.com/vmalert/#alerts-state-on-restarts) (parameter: `remoteRead.url`)
5. **vmstorage**: Write data to volume
6. **vmbackup**: creates VictoriaMetrics data backups from instant snapshots.
7. **vmrestore**: restores data from backups created by vmbackup.
8. **vmauth**: can be used as proxy between ingress-controller and VictoriaMetrics components.

## Install

[Operator vs helm-chart](https://github.com/VictoriaMetrics/operator#operator-vs-helm-chart). Operator makes the same, simplifies it and provides advanced features

### with [operator](https://docs.victoriametrics.com/operator/)

- [components details](https://docs.victoriametrics.com/operator/resources/)
- [operator configuration and vars](https://docs.victoriametrics.com/operator/configuration/)

```bash
helm repo add vm https://victoriametrics.github.io/helm-charts/
helm upgrade -i vmoperator vm/victoria-metrics-operator \
  -n monitoring --create-namespace \
  --version 0.37.0

# Create cluster components (vminsert, vmselect, vmstorage)
kubectl apply -f k8s/kind/VMCluster.yaml

# Install VMAgent to scrape exporter metrics
kubectl apply -f k8s/kind/VMAgent.yaml

# create scrape config
kubectl apply -f k8s/kind/VMServiceScrape.yaml

# create alert, rule
kubectl apply -f k8s/kind/VMAlert.yaml
kubectl apply -f k8s/kind/VMRule.yaml

# Create auth + ingress and cluster components
# https://docs.victoriametrics.com/operator/auth/
# https://docs.victoriametrics.com/operator/resources/vmauth/
# https://docs.victoriametrics.com/operator/resources/vmuser/
kubectl apply -f k8s/kind/VMAuth-VMUser.yaml
kubectl get secret -n monitoring vmuser-vmuser -o jsonpath="{.data.username}" | base64 --decode
kubectl get secret -n monitoring vmuser-vmuser -o jsonpath="{.data.password}" | base64 --decode

# install grafana
helm install grafana grafana/grafana -n monitoring -f k8s/helm/values/grafana-helm-values.yaml
```

Access ui: [vmalert](http://vm-192.168.0.100.nip.io/vmalert/) and [vmui](http://vm-192.168.0.100.nip.io/vmui)

- add datasource with url without auth: [http://vmselect-vmcluster.monitoring.svc.cluster.local:8481/select/0/prometheus](.)
- or add url over ingress with auth [http://vm-192.168.0.100.nip.io/prometheus](.)

### [victoria-metrics-k8s-stack](https://docs.victoriametrics.com/helm/victoriametrics-k8s-stack/) with helm

```bash
helm repo add vm https://victoriametrics.github.io/helm-charts/

helm upgrade -i vm vm/victoria-metrics-k8s-stack \
  -n monitoring --create-namespace \
  --version 0.28.2 \
  -f k8s/helm/values/victoria-metrics-k8s-stack.yaml

# get grafana credentials
kubectl -n monitoring get secret vm-grafana -o=jsonpath='{.data.admin-user}' | base64 -d
kubectl -n monitoring get secret vm-grafana -o=jsonpath='{.data.admin-password}' | base64 -d
```

other standalone charts supports more config. For ex, victoria-metrics-agent supports custom scrape configs

### Cleanup

```bash
# Uninstall helm
kubectl get crd | xargs kubectl delete crd
```

## [Migration from Prometheus](https://docs.victoriametrics.com/operator/migration/)

So you can use familiar CRD objects: ServiceMonitor, PodMonitor, PrometheusRule, Probe and AlertmanagerConfig.

Or you can use VictoriaMetrics CRDs:

- `VMServiceScrape` (instead of `ServiceMonitor`) - defines scraping metrics configuration from pods backed by services. See details.
- `VMPodScrape` (instead of `PodMonitor`) - defines scraping metrics configuration from pods. See details.
- `VMRule` (instead of `PrometheusRule`) - defines alerting or recording rules. See details.
- `VMProbe` (instead of `Probe`) - defines a probing configuration for targets with blackbox exporter. See details.
- `VMAlertmanagerConfig` (instead of `AlertmanagerConfig`) - defines a configuration for AlertManager. See details.
- `VMScrapeConfig` (instead of `ScrapeConfig`) - define a scrape config using any of the service discovery options supported in victoriametrics.

Note that Prometheus CRDs are not supplied with the VictoriaMetrics operator, so you need to install them separately.

## REFERENCE

- [Components](https://docs.victoriametrics.com/#components)
- [Architecture overview](https://docs.victoriametrics.com/cluster-victoriametrics/#architecture-overview)
- [Scrape config examples](https://docs.victoriametrics.com/scrape_config_examples/)
  - [Prometheus service discovery](https://docs.victoriametrics.com/sd_configs)
- [Guides](https://docs.victoriametrics.com/guides/)
