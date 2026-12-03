# observability-pipeline

The in-cluster OpenTelemetry pipeline. Wave 2 of `base-apps`: after the
Operator (wave 0) and kube-prometheus-stack, Tempo and Loki (wave 1).

| File | What |
|---|---|
| `instrumentation.yaml` | `observability/python`: what the Operator injects into pods annotated `instrumentation.opentelemetry.io/inject-python: "observability/python"`. The golden chart writes that annotation for `observability.enabled` |
| `collector-gateway.yaml` | Deployment. OTLP in (pods and browsers); spanmetrics and servicegraph → Prometheus; tail sampling → Tempo; logs → Loki |
| `collector-agent.yaml` | DaemonSet. Container logs from `/var/log/pods`, Kubernetes metadata, `trace_id`/`span_id`/severity lifted from the line → gateway |
| `rbac.yaml` | read access for `k8sattributes` |
| `monitoring.yaml` | PodMonitors: derived metrics (8889) and the collectors' own health (8888) |
| `ingress.yaml` | `otel.prod.lab/v1/traces` for browser spans (CORS enforced by the gateway) |
| `shop-slo-rules.yaml`, `observed-shop-dashboard.yaml` | **generated** by `myLab/07-observed-shop/scripts/render-k8s.py`; edit them there |

## Contract with the golden chart

The chart's canary analysis (`rollout.analysis.prometheus`) queries
`traces_span_metrics_*` by `service_name`, `service_namespace`,
`service_version` and `k8s_namespace_name`. The gateway's spanmetrics must
keep `service.version`, `service.namespace` and `k8s.namespace.name` as
dimensions, under the default namespace. If one is dropped, every analysis
sees "no data", and the canary analysis treats that as a pass.

## Verified offline

- `otelcol-contrib validate` on both configs (image 0.115.1, the same as the
  local loop).
- The agent's `filelog` operators run on a sample CRI log: the ids land on the
  record, severity is parsed, and the temporary attributes are removed.
- `promtool check rules` on the generated PrometheusRule.
- `kubeconform -strict` against the CRD schemas: 11/11 resources.
