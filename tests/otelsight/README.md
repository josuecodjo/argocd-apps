# Collector pipeline tests (otelsight)

[otelsight](https://otelsight.io) replays recorded telemetry through the real
processors and connectors of the two collectors in
`declarative/apps/observability-pipeline/`, with no cluster. It checks the
assertions below, and on every pull request it compares the gateway with the
base branch and keeps one comment up to date
(`.github/workflows/otelsight.yml`).

## What the tests protect

The observed-shop SLO rules, its Grafana dashboard and the promotion verifier
all read span metrics from the gateway:
`traces_span_metrics_calls_total{service_name, span_kind, status_code}` and
`traces_span_metrics_duration_milliseconds_*`. Nothing else checks that
contract. A collector edit that drops a label, or adds a per-pod one, breaks
dashboards or multiplies Prometheus series, and nothing fails until someone
looks.

| File | Collector | Checks |
|---|---|---|
| `gateway.otelsight.yaml` | `otel-gateway` | health checks dropped; every recorded span, errors included, reaches Tempo; span metrics carry `service.name`, `span.kind`, `status.code`, `k8s.namespace.name`; server errors become error-status counts; no per-pod or per-request labels on span metrics; latency in milliseconds; logs reach Loki |
| `agent.otelsight.yaml` | `otel-agent` | `service.name` from the pod's `name` label, falling back to the container name; the helper key is removed |

Each check was proven to fail on the change it guards against: filter removed,
a dimension removed, a filter dropping errors, `k8s.pod.name` added, the
agent's transform broken.

The pull request diff fails on `errors-down>0%`, `removed`, `cardinality` and
`series-up>50%` (`otelsight.settings.yaml`). A small fixture cannot reveal
cardinality growth from new pod names, which is why the gateway tests refuse
known per-pod and per-request keys outright.

## What is real and what is simulated

| Component | In otelsight |
|---|---|
| `filter`, `transform` | run for real, identical output to `otelcol-contrib` |
| `spanmetrics`, `tail_sampling` | simulated: flushed or decided once, after the fixture |
| `k8sattributes`, `memory_limiter`, `batch` | pass-throughs: the fixtures carry the `k8s.*` attributes |
| `servicegraph` | **not supported**: the tests and the diff route `traces/derive` to `spanmetrics` only (`set:`), so its output is untested |
| receivers (`otlp`, `filelog`), exporters | not run: this checks what the pipelines output, not delivery |

otelsight 0.1.3 is built on Collector 0.166.0, the release both collectors run.
Upgrade them together: the image in both CRs, `myLab/07-observed-shop/docker-compose.yml`,
`collector-version` in `otelsight.settings.yaml`, and the otelsight pin in the
workflow.

## Running it locally

No install needed, Docker is enough:

```bash
docker run --rm -v "$PWD":/repo -w /repo ghcr.io/otelsight/otelsight:0.1.3 \
  run tests/otelsight/gateway.otelsight.yaml
docker run --rm -v "$PWD":/repo -w /repo ghcr.io/otelsight/otelsight:0.1.3 \
  run tests/otelsight/agent.otelsight.yaml
```

The pull request report (`otelsight report --base main`) needs git, which the
container image does not have. Use `brew install otelsight/tap/otelsight`, or let
CI produce it.

## Fixtures

`fixtures/observed-shop.{traces,logs}.otlp.json` are 300 spans and 300 log
records sampled from about 4 minutes of the observed-shop running locally
(`myLab/07-observed-shop`), with scenario E switched on for about 2 minutes.
That yields 8 server error spans and 22 spans over 500 ms. The `*.volume.json`
files hold the measured volume, which the diff uses to estimate monthly totals.

- **Redacted** by otelsight's default rules (IP addresses and the like). It is
  synthetic load-generator data, and the PII scan in every report checks it.
  This repository is public.
- **`k8s.*` resource attributes added after recording**: `k8s.namespace.name`
  `argo-dev-01`, `k8s.deployment.name` = the service, a stable fake
  `k8s.pod.name`, `k8s.node.name` `stormy`. In the cluster, `k8sattributes`
  adds these; otelsight runs it as a pass-through.
- **No health-check spans**: the load generator never calls them, so that test
  uses inline spans.

To refresh them: `make up`, then `make otelsight-record` in
`myLab/07-observed-shop` (run a scenario meanwhile). Add the `k8s.*` attributes,
copy the files here, and update the counts in `gateway.otelsight.yaml` (300).

## Findings from setting this up

- The shop's spans use the older HTTP semantic conventions (`http.status_code`,
  `http.target`). The `http.response.status_code` span-metrics dimension
  therefore never appears: 0 of 80 live series carry it, and nothing reads it.
- The local collector (`myLab/07-observed-shop`) has no `k8s.namespace.name`
  dimension, unlike the cluster gateway. `make otelsight-drift` there shows it.
