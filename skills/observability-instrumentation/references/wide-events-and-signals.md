# Wide Structured Events, Signals, Context & Core Analysis Loop

True observability means answering **any** novel question about production state—including
failure modes you never anticipated—without shipping new instrumentation. That capability
rests on **arbitrarily wide structured events** stitched into distributed traces, strict
cardinality discipline on metrics, safe context propagation, and the **Core Analysis Loop**.

## 1. Arbitrarily Wide Structured Canonical Events

A structured event (or canonical root span) is a single searchable map of key-value pairs
recording **everything relevant that happened while one unit of work interacted with a
service**. OpenTelemetry keeps an open span in memory until `end()`, making the active
request span the ideal container to buffer and collate a wide event.

### The Three-Stage Wide-Event Lifecycle

| Request Stage | What to Attach to the Active Span | Examples |
|---|---|---|
| **1. Entry** | Request parameters, route template, caller identity, runtime/build metadata (via Resource) | `http.route`, `service.version`, `host.availability_zone`, `client.app_version` |
| **2. Execution** | Every high-cardinality domain fact discovered, feature flags, cache/DB behavior, retries | `tenant.id`, `user.id`, `order.id`, `feature.new_ranker`, `cache.hit`, `db.rows_read`, `retry.attempt` |
| **3. Exit / Error** | Outcome, timing, business totals, structured error details | `http.response.status_code`, `order.total_cents`, `error.type`, `error.retryable`, `exception.message` |

Example of one canonical root span emitted at request exit (replaces dozens of fragmented log lines):

```json
{
  "trace_id": "4bf92f3577b34da6a3ce929d0e0e4736", "span_id": "00f067aa0ba902b7",
  "name": "POST /orders", "duration_ms": 412, "status": "OK",
  "resource": { "service.name": "orders-api", "service.version": "2.14.0", "deployment.environment.name": "production" },
  "attributes": {
    "http.route": "/orders", "http.response.status_code": 200,
    "tenant.id": "acct_9412", "tenant.tier": "enterprise", "user.id": "usr_38201",
    "order.id": "ord_77182", "order.total_cents": 18900, "cart.item_count": 4,
    "feature.checkout_v2": true, "cache.inventory_hit": false,
    "db.query_count": 3, "db.shard": "shard-07", "payment.provider": "stripe"
  }
}
```

### Why One Wide Span Beats 40 Log Lines

- **Preserves connective tissue:** Scattered `console.log` lines split one unit of work
  across dozens of rows that must be re-joined by `request_id` at query time. Metrics
  collapse requests into disconnected pre-aggregated counters where you can never ask
  *"which specific tenant on build `v2.14` hit a cache miss AND a slow shard?"*.
- **Arbitrary width & schema evolution:** Mature services routinely attach **50 to 300+
  dimensions** per canonical event. Avoid rigid backend schemas that force you to predict
  every debugging field up front.
- **Reconciling OTel's 128-attribute default limit:** OpenTelemetry defaults to `128`
  unique attributes per span to prevent runaway memory allocation (OOM crashes that also
  destroy telemetry). Keep keys flat and typed (string, bool, int, float, homogeneous
  array); if your wide-event design intentionally exceeds 128 fields, raise
  `OTEL_SPAN_ATTRIBUTE_COUNT_LIMIT` deliberately (e.g., `256` or `512`) and enforce a
  value-length cap (`OTEL_SPAN_ATTRIBUTE_VALUE_LENGTH_LIMIT=2048`) so giant payloads never
  bloat SDK memory.

## 2. Signal Selection & Cardinality Discipline

Replace the legacy "three siloed browser tabs" mindset with a **single correlated braid**
linked by **hard context** (`trace_id`, `span_id`, exemplars) and **soft context**
(attributes, resources):

- **Spans / Wide Events (default for request-scoped facts):**
  - Record request-scoped quantities (`cart.value_cents`, `batch.size`, `tokens.output`,
    `sql.query_count`) as **span attributes**, not standalone metrics.
  - Embrace unbounded **high cardinality** (`user.id`, `tenant.id`, `session.id`,
    `request.id`, `shard.id`, `build.id`)—needles in haystacks live here.
- **Metrics (aggregates, process-wide health, and exact unsampled counts):**
  - **Strict low cardinality:** Every unique `(metric_name, label_tuple)` creates a new
    time series in TSDBs. NEVER put `user.id`, `trace_id`, `order.id`, or raw URL paths
    into metric attributes.
  - Reserve dedicated `Meter` instruments for: (1) process-wide gauges not tied to a single
    request (heap, event-loop lag, goroutines, DB connection pool saturation), and
    (2) exact unsampled counters when trace sampling is active.
  - Prefer **exponential bucket histograms** (`Base2ExponentialBucketHistogram`) for
    latency/size distributions—they adapt automatically across orders of magnitude and can
    be summed accurately across service instances.
  - Enable **Exemplars** so high-latency histogram buckets carry a hard pointer
    (`trace_id`, `span_id`) straight into a slow wide trace.
- **Logs (four legitimate OpenTelemetry roles):**
  1. Untraceable legacy systems or third-party appliances (databases, proxies).
  2. Correlating infrastructure/kernel events with application behavior.
  3. Non-request-bound work (cron schedules, startup/shutdown lifecycle, background sweeps).
  4. Parsing operational logs into metrics or structured records in the Collector.
  - When emitting app logs alongside traces, use an OTel log bridge or structured JSON
    logger that auto-injects `trace_id` and `span_id` from the active context.

## 3. Context Propagation, Baggage & Async Workflows

Wall-clock timestamps cannot reliably order distributed work due to clock drift, NTP
skew, GC pauses, and event-loop stalls. Rely on **explicit context propagation**:

- **Hard context (W3C `traceparent` / `tracestate`):** Serialized automatically into HTTP,
  gRPC, and message headers by registered propagators so child spans link cleanly into a
  single causal DAG.
- **Soft context (`baggage`) — strict safety rules:**
  - `baggage` transmits key-value pairs across service hops so downstream spans can copy
    upstream context (e.g., `tenant.tier`, `workflow.correlation_id`).
  - **Critical hazard:** Once added to `baggage`, entries propagate to **every** downstream
    call—including third-party external APIs—and cannot be removed by callers downstream.
  - **Never** store PII, credentials, emails, tokens, or large payloads in `baggage`. Limit
    it to short, non-sensitive opaque routing/correlation keys, and explicitly copy only
    approved keys onto spans via a span processor or helper.
- **Async queues & batch consumers ("tree of trees"):**
  - Do **not** force a single parent-child trace across long-delayed queues, multi-hour
    workflows, or a batch consumer processing 50 messages from 50 different user requests.
  - Instead, extract each message's producer `SpanContext`, start a **new root trace** for
    the consumer batch (or worker), and attach **Span Links** pointing to the producer span
    contexts. Links let you measure exact **queue wait time** (`consumer.start -
    producer.end`) and fan-in/fan-out causality without unreadable multi-hour waterfalls.

```ts
import { context, propagation, ROOT_CONTEXT, SpanKind, trace } from "@opentelemetry/api";

const tracer = trace.getTracer("commerce.fulfillment");

// Producer: inject W3C traceparent into message headers
export function buildMessageHeaders(headers: Record<string, string> = {}) {
  propagation.inject(context.active(), headers);
  return headers;
}

// Batch consumer: start a fresh trace linked to every producer span context
export async function processBatch(messages: Array<{ id: string; headers: Record<string, string> }>) {
  const links = messages
    .map((msg) => trace.getSpanContext(propagation.extract(ROOT_CONTEXT, msg.headers)))
    .filter((ctx): ctx is NonNullable<typeof ctx> => Boolean(ctx))
    .map((ctx) => ({ context: ctx }));

  return tracer.startActiveSpan(
    "orders.batch.consume",
    { kind: SpanKind.CONSUMER, links, attributes: { "messaging.batch.message_count": messages.length } },
    ROOT_CONTEXT,
    async (span) => {
      try {
        await handleOrders(messages);
      } finally {
        span.end();
      }
    },
  );
}
```

## 4. The Core Analysis Loop & Observability-Driven Development (ODD)

Exhaustive troubleshooting runbooks go stale quickly because distributed systems fail in
novel multi-causal combinations. Keep lightweight service orientation docs (owner,
on-call, dependencies, escalation) and rely on live wide-event instrumentation for root
cause analysis via the **4-stage Core Analysis Loop**:

1. **Start from a symptom:** An SLO burn alert, error spike, or customer report surfaces an
   anomalous region (e.g., latency > 1.5s or HTTP 5xx).
2. **Verify anomaly vs. baseline:** Confirm the deviation against surrounding normal
   traffic on a heatmap or distribution—not just an average.
3. **Diff every dimension (anomalous cohort vs. baseline cohort):** Slice across all wide
   event attributes and rank fields by the magnitude of divergence between the anomalous
   slice and healthy baseline (e.g., 98% of slow spans share `db.shard=shard-07`,
   `tenant.id=acct_9412`, or `service.version=2.14.1`).
4. **Iterate with human judgment:** Machines scan hundreds of dimensions instantly;
   engineers supply domain context (intended rollout vs. regression) and refine filters or
   inspect an exemplar trace waterfall until the causal mechanism is confirmed.

**Observability-Driven Development (ODD) habit:** Before merging any feature, ask *"What
span attributes will prove this works—or pinpoint why it fails—within 5 minutes of
deploy?"*. Ship behind feature flags or canaries, attach the flag state and version to the
active span, and watch production wide events immediately after rollout.
