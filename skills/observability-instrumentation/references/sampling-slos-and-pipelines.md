# Collector Pipelines, Sampling & Event-Based SLOs

Keep application SDKs thin: emit clean OTLP to a local Collector, and centralize
filtering, PII scrubbing, tail sampling, and multi-backend routing in Collector pipelines
so operational changes never require redeploying application code.

## 1. OTel Collector Topologies & Pipeline Ordering

### Two-Tier Production Topology

1. **Local Collector (sidecar / node DaemonSet on `127.0.0.1`):**
   - Receives OTLP from local apps (`http://localhost:4318` or `http://127.0.0.1:4317`).
   - Allows short SDK batch flush delays (e.g., `500ms–1000ms`) so telemetry evacuates
     immediately before an app crash, then re-batches efficiently for upstream transit.
   - Collects host/container metrics and enriches Kubernetes/cloud resources so resource
     detection never delays application startup.
   - **Security rule:** Bind local receivers to `127.0.0.1` (never open `0.0.0.0`
     unprotected). Never expose an OTel Collector directly to public internet RUM
     (browser/mobile) clients—place a hardened, rate-limiting proxy in front of it.
2. **Pooled Gateway Collectors (stateless + specialized pools):**
   - Offload CPU/RAM-heavy processing from application hosts; buffer downstream outages and
     isolate noisy high-volume services from low-volume ones.
   - Enforce TLS on all WAN hops between Collector tiers and backends.
   - Split pools by signal or workload (e.g., separate metrics/Prometheus scraping from
     stateful tail sampling) so backpressure in one pipeline never stalls another.

### Mandatory Processor Order

Order matters—processors execute sequentially, and tail sampling strips or finalizes trace
state before export:

```text
memory_limiter -> filter -> transform / redaction -> tail_sampling -> batch -> export
```

- **`memory_limiter` first:** Prevents Collector OOM crashes by applying backpressure
  before queues overflow.
- **`filter` before `transform`:** Drop useless noise (health checks, static assets) early
  so you don't burn CPU transforming discarded spans.
- **`transform` / PII redaction before `tail_sampling`:** Ensures sampling policies see
  normalized attributes and never buffer unredacted secrets longer than necessary.
- **`batch` last (before export):** Maximizes compression and reduces network round-trips.

## 2. Production Collector YAML (Redaction, Tail Sampling & Span Metrics)

```yaml
receivers:
  otlp:
    protocols:
      grpc:
        endpoint: 127.0.0.1:4317
      http:
        endpoint: 127.0.0.1:4318

processors:
  memory_limiter:
    check_interval: 1s
    limit_mib: 1536
    spike_limit_mib: 384

  filter/drop_noise:
    error_mode: ignore
    traces:
      span:
        - 'attributes["http.route"] == "/healthz"'
        - 'attributes["http.route"] == "/readyz"'

  transform/scrub_pii:
    error_mode: ignore
    trace_statements:
      - context: span
        statements:
          - delete_key(attributes, "http.request.header.authorization")
          - replace_pattern(attributes["url.query"], "(token|secret|key)=[^&]+", "$1=REDACTED")
          - replace_pattern(attributes["user.email"], ".*", "REDACTED")

  tail_sampling:
    decision_wait: 15s          # Wait for spans of a trace to finish (tune to p99 duration)
    num_traces: 100000          # In-memory trace cache size (default 50k can overflow fast)
    expected_new_traces_per_sec: 2000
    policies:
      - name: keep-errors
        type: status_code
        status_code: { status_codes: [ERROR] }
      - name: keep-slow-p99
        type: latency
        latency: { threshold_ms: 1000 }
      - name: keep-vip-tenants
        type: string_attribute
        string_attribute: { key: tenant.tier, values: ["enterprise", "canary"] }
      - name: sample-healthy-baseline
        type: probabilistic
        probabilistic: { sampling_percentage: 5 }

  batch:
    timeout: 2s
    send_batch_size: 1024

connectors:
  forward: {} # Passes clean spans from ingest pipeline into tail-sampling pipeline
  spanmetrics: # Derive exact RED metrics from 100% of spans BEFORE tail sampling drops fast 200s
    histogram:
      exponential: {}
    dimensions:
      - name: http.route
      - name: http.response.status_code

exporters:
  otlp/backend:
    endpoint: 127.0.0.1:14317 # Local tunnel / internal gateway collector
    compression: gzip
  debug:
    verbosity: detailed # Enable temporarily during connectivity verification

service:
  pipelines:
    traces/ingest:
      receivers: [otlp]
      processors: [memory_limiter, filter/drop_noise, transform/scrub_pii]
      exporters: [spanmetrics, forward]
    traces/sampled:
      receivers: [forward]
      processors: [tail_sampling, batch]
      exporters: [otlp/backend]
    metrics/from_spans:
      receivers: [spanmetrics]
      processors: [memory_limiter, batch]
      exporters: [otlp/backend]
```

> **Multi-replica tail sampling:** Every span of a trace must hit the **same** Collector
> instance. For >1 replica, put a stateless gateway tier using the **`loadbalancing`
> exporter (`routing_key: traceID`)** in front of the tail-sampling pool. Size RAM
> carefully—defaults (30s wait, 50k traces) can cost more in compute than egress saved.

## 3. Sampling Strategies & Accurate Weight Reconstruction

- **Delay sampling until costs demand it:** First drop health checks, remove redundant
  spans, enable compression, and derive metrics via `spanmetrics`. Always verify sampler
  compatibility with your analysis backend before enabling it.
- **Why uniform head sampling fails:** Keeping a flat 1% at entry misses rare p99.9
  errors, starves low-volume tenants dwarfed by whales, and cannot adapt to surges.
- **Consistent propagation:** When head-sampling, decide once at the edge and propagate
  the decision downstream so complete traces are kept or dropped together.
- **Dynamic & key-based sampling:** Key by `(http.route, status_class, tenant.tier)` with
  per-key target rates so errors and small tenants stay near 100% while healthy bursts
  scale down dynamically.
- **Record `sample_rate` for accurate reconstruction:** For rate $1/N$, record
  `sample_rate = N` on every kept event. Reconstruct totals as $\sum N_i$ and weighted
  sums as $\sum (\text{duration}_i \times N_i)$ rather than multiplying after aggregation.
- **Monitor pipeline freshness:** Emit low-volume synthetic canary traces tagged with a
  filterable marker so stalled queues or dropped telemetry surface immediately.

## 4. Event-Based SLIs, SLOs & Predictive Burn-Rate Alerting

Host/cause thresholds (`CPU > 80%`, `memory > 85%`) page on benign spikes, cause alert
fatigue ("normalization of deviance"), and miss partial brownouts. Auto-remediated
transient events (pod restarts, autoscaling) must **never** wake humans.

### Defining an Event-Based SLI

Evaluate **every qualifying wide event** rather than coarse time-series buckets:

```text
Qualifying event:  service.name == "checkout-api" AND http.route == "/checkout"
Good event:        http.response.status_code < 500 AND duration_ms < 500
SLI:               count(Good events) / count(Qualifying events)   [Target: 99.9% / 30d sliding]
```

- **Slow successes are bad events:** Including latency in the predicate captures degraded
  UX even when HTTP returns `200`.
- **Event-based vs. coarse time buckets:** A 6% failure brownout during one minute deducts
  6% proportionally under event-based SLIs instead of marking an entire "bad minute" slice
  failed and blowing a 99.99% budget instantly.

### Predictive Burn-Rate Alerting Rules

- **30-day sliding window:** Matches customer memory without calendar-month reset cliffs.
  Set internal SLOs stricter than external SLAs as an early safety margin.
- **Skip crude nonzero thresholds** (e.g., "page at 30% remaining budget"): they move the
  goalpost and freeze shipping early. Use **predictive burn alerts** instead.
- **Factor-of-4 baseline heuristic:** Size baseline lookback to roughly **1/4 of the
  lookahead window** using **proportional extrapolation** across traffic dips:
  - **Fast burn (immediate page):** 15m baseline projecting budget exhaustion in **1–4h**.
  - **Slow burn (business-hours ticket):** 6h baseline projecting exhaustion in **24h**.
- **Pair SLOs with observability:** SLOs decouple **symptom** from **cause**—every burn
  alert must link directly into wide events so responders run the Core Analysis Loop
  (diffing bad vs. good SLI events) to isolate the route, version, shard, or tenant fast.
