# Grafana Cloud dashboard

Import `kubernetes-learning-cloud.json` into the same Grafana Cloud stack that
receives the Prometheus remote_write samples and Alloy logs from this lab.

## Import

1. Open the Grafana UI for your cloud stack.
2. Open **Dashboards**, then **New → Import** (or the dashboard Import action).
3. Upload `kubernetes-learning-cloud.json`.
4. For **Grafana Cloud Prometheus**, select the provisioned cloud metrics source.
5. For **Grafana Cloud Loki**, select the provisioned cloud logs source.
6. Import, then view the last hour. The dashboard refreshes every 30 seconds.

Use the cloud data sources, not `http://prometheus:9090` or `http://loki:3100`:
those addresses belong to the local Kubernetes network. The Cloud dashboard
reads the cloud copies that the collectors upload.

## Panels

- A note explaining the scope of the data collected.
- Prometheus self-scrape health, active time series, process memory, pending
  remote_write samples, scrape duration and scrape sample count.
- Five-minute total log count and a case-insensitive count of lines containing
  `error`.
- Log rate by Pod, all `krishna` logs and matching error lines.

The current manifests scrape only Prometheus itself. They do not collect
application/node CPU metrics or Kubernetes inventory metrics. Alloy collects
logs from `krishna`, including the website, PostgreSQL and any probe-practice
Pods in that namespace. An empty error log panel can mean no errors matched.

## Validation and access limit

The dashboard JSON was parsed and all six PromQL expressions and three LogQL
metric expressions were executed successfully against the matching local
backends. This is not verification of rendering in Grafana Cloud.

At diagnosis, Prometheus reported zero pending samples and a recent successful
remote send. Alloy reported successful cloud HTTP 204 uploads and zero dropped
entries. There were also historical transient network errors. These observations
describe that check, not a guarantee of future delivery.

Direct cloud queries using the existing ingestion tokens were rejected because
the tokens lack read scopes. Browser control was unavailable, and no Grafana
dashboard-management credential was available, so this file has **not** been
saved to the cloud account automatically. It contains no credentials.

References:

- [Import dashboards](https://grafana.com/docs/grafana-cloud/learn-and-build/visualizations/dashboards/build-dashboards/import-dashboards/)
- [Query cloud metrics with the HTTP API](https://grafana.com/docs/grafana-cloud/send-data/metrics/metrics-prometheus/query-http-api/)
