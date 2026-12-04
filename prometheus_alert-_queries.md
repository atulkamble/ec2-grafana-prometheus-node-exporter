## Prometheus alert queries for an EC2 Linux server

These PromQL examples assume Prometheus scrapes **Node Exporter** under the job name `node-exporter`. Replace that label value with the job name in your `prometheus.yml`.

| Alert | Threshold | Suggested `for` |
|---|---:|---:|
| `NodeExporterDown` | Scrape fails | `2m` |
| `HighCPUUsage` | CPU usage above 80% | `5m` |
| `HighMemoryUsage` | Memory usage above 85% | `5m` |
| `RootDiskSpaceLow` | Root filesystem has less than 15% available | `10m` |

### 1. Node Exporter down

```promql
up{job="node-exporter"} == 0
```

`up` reports whether Prometheus could scrape the target. This alert can fire if the exporter stops, the server goes offline, or the network blocks the scrape.

### 2. High CPU usage

```promql
100 * (
  1 - avg by (job, instance) (
    rate(node_cpu_seconds_total{job="node-exporter", mode="idle"}[5m])
  )
) > 80
```

This calculates the average non-idle CPU percentage across all cores on each instance over the last five minutes.

### 3. High memory usage

```promql
100 * (
  1 - node_memory_MemAvailable_bytes{job="node-exporter"}
      / node_memory_MemTotal_bytes{job="node-exporter"}
) > 85
```

`MemAvailable` estimates how much RAM applications can still use, including reclaimable cache.

### 4. Low root disk space

```promql
100 * (
  node_filesystem_avail_bytes{job="node-exporter", mountpoint="/"}
  / node_filesystem_size_bytes{job="node-exporter", mountpoint="/"}
) < 15
```

Change `mountpoint="/"` to `mountpoint="/data"` to monitor a separate data volume.

## Add your first alert rule

Save this as `alerts.yml` alongside `prometheus.yml`.

```yaml
groups:
  - name: ec2-node-alerts
    rules:
      - alert: NodeExporterDown
        expr: up{job="node-exporter"} == 0
        for: 2m
        labels:
          severity: critical
        annotations:
          summary: "Node Exporter scrape failing on {{ $labels.instance }}"
```

Add the file to the top-level `rule_files` list in `prometheus.yml`.

```yaml
rule_files:
  - alerts.yml
```

Validate the rule and configuration from the Prometheus directory.

```bash
./promtool check rules alerts.yml
./promtool check config prometheus.yml
```

Reload or restart Prometheus, then open **`http://<prometheus-ip>:9090/alerts`**. The `for: 2m` setting keeps the alert **Pending** until the condition has held for two minutes, then it becomes **Firing**. Configure **Alertmanager** to send notifications.
