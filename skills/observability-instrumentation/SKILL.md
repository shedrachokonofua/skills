---
name: observability-instrumentation
description: >-
  Instrument services and telemetry pipelines using OpenTelemetry auto-instrumentation,
  wide structured canonical events, semantic conventions, context propagation, OTel
  Collector pipelines, dynamic/tail sampling, and event-based SLO burn alerts. Use when
  adding or auditing telemetry in TypeScript/Node, Python, Go, Rust, Java, or .NET
  services, migrating from unstructured logs or noisy threshold alerts, fixing broken
  distributed traces, or designing Collector sampling and redaction configs.
---

# Observability & OpenTelemetry Instrumentation

Design telemetry so engineers can diagnose **unknown-unknowns** in production without
shipping new code. Combine **OpenTelemetry auto-instrumentation** (for instant
cross-service skeletons and standard context propagation) with **arbitrarily wide
structured events** (enriching the active root span with high-cardinality business
context per request) and **symptom-based SLOs**.

## Pre-Flight Instrumentation Checklist

1. **Auto-instrument before writing manual spans.** Attach the runtime agent or
   framework instrumentation package first so HTTP, gRPC, database, cache, and queue
   boundaries emit standard spans and propagate W3C `traceparent` automatically.
2. **Separate OTel API from OTel SDK.** Import only the OTel API inside libraries and
   domain modules (zero-overhead no-op when unconfigured); configure the SDK once at
   process bootstrap before loading instrumented modules, and call `shutdown()` on exit.
3. **Set Service Resources explicitly.** Always define `service.name`, `service.version`,
   `service.namespace`, `service.instance.id`, and `deployment.environment.name`—these
   cannot be auto-detected reliably and power version-regression analysis.
4. **Emit one wide canonical span per service hop.** Decorate the active span with
   high-cardinality business attributes (`tenant.id`, `order.id`, `feature.flag`,
   `cache.hit`, `batch.size`) instead of scattering dozens of `console.log` lines.
5. **Protect metric cardinality.** Keep unbounded IDs (`user.id`, `request.id`, raw URLs)
   on **spans and wide events**, never as metric labels. Use route templates
   (`http.route: "/orders/{id}"`) and **exemplars** on metrics.
6. **Handle async boundaries cleanly.** Propagate W3C context across queues, start a new
   consumer trace for long-lived or batched jobs, and attach **span links** to producer
   contexts. Never place PII or secrets in `baggage`.
7. **Export OTLP to a local Collector.** Point SDKs at `http://localhost:4318`
   (`http/protobuf`) or `http://127.0.0.1:4317` (gRPC) with a short batch delay for crash
   evacuation; keep heavy filtering, redaction, and tail sampling in Collector pipelines.
8. **Alert on event-based SLO burn, not host thresholds.** Replace `CPU > 80%` pages with
   multi-window error-budget burn alerts backed by wide events for fast Core Analysis Loop
   debugging.

## Core Decision Tables

### Auto-Instrumentation vs. Active-Span Enrichment vs. Manual Spans

| Layer | When to Use | What It Covers | Rule |
|---|---|---|---|
| **Auto-instrumentation** | Every service on day 1 (breadth-first) | HTTP servers/clients, gRPC, SQL/NoSQL, Redis, queues, W3C propagation | Never hand-roll spans for frameworks or drivers with existing OTel support |
| **Active-span enrichment** | Every request handler & domain boundary | `tenant.id`, `user.id`, `order.id`, `cart.cents`, `feature.flag`, `cache.hit`, outcome | **Default choice** for business context; fewer, wider spans beat span sprawl |
| **Manual child spans** | Expensive internal stages or uninstrumented boundaries | Pricing engine, PDF render, custom protocol, fan-out batch worker | Create only when internal timing or isolated failure attribution matters |

### Choosing the Right Telemetry Signal

| Signal | Best For | Cardinality Rule | Grounding Principle |
|---|---|---|---|
| **Spans / Wide Events** | Per-request business context, latency breakdown, debugging novel failures | **Embrace high cardinality** (`user.id`, `tenant.id`, `build.id`, `order.id`) | One wide structured event per unit of work preserves full "connective tissue" |
| **Metrics** | Cheap long-term trends, saturation gauges, exact unsampled counts | **Strict low cardinality** (`service.name`, `http.route`, `status_class`) | Use exponential histograms + **exemplars** to jump straight to failing traces |
| **Logs** | Untraceable legacy systems, infra correlation, non-request cron/boot jobs | Structured JSON only; auto-inject `trace_id` + `span_id` | Never dump 40 unstructured lines per request when one wide span works |

### Sampling Strategy Selection

| Strategy | When to Use | Pros | Tradeoffs / Rules |
|---|---|---|---|
| **100% + Filter First** | Default starting point until storage/egress hurts | Zero blind spots; simple | Drop noisy health checks and redundant spans at the Collector first |
| **Head-Based Consistent** | Extreme edge volume where buffering is infeasible | Low Collector RAM; complete traces via propagated decision | Drops rare errors & slow tail requests unless keyed dynamically |
| **Dynamic / Key-Based** | Skewed tenants or bursty traffic | Target events/sec per key; protects low-volume tenants | Must record effective `sample_rate` on every event for accurate sums/counts |
| **Tail-Based Buffered** | Production microservices needing 100% error + p99 capture | Keeps all errors, slow traces, VIP tenants; samples fast 200s | Needs `loadbalancing` exporter by `traceID` + sized RAM pool |

## The Golden Pattern: Auto-Instrument + Enrich Active Span

Let auto-instrumentation create the HTTP and database spans, then enrich the active span
with high-cardinality domain attributes as facts are discovered during execution:

```ts
import { SpanStatusCode, trace } from "@opentelemetry/api";

export async function checkoutHandler(req: Request, res: Response) {
  const span = trace.getActiveSpan(); // Created automatically by HTTP instrumentation
  span?.setAttributes({
    "tenant.id": req.auth.tenantId,
    "user.id": req.auth.userId,
    "feature.checkout_v2": req.flags.checkoutV2,
    "cart.item_count": req.body.items.length,
  });
  try {
    const order = await placeOrder(req.body);
    span?.setAttributes({
      "order.id": order.id,
      "order.total_cents": order.totalCents,
      "payment.provider": order.provider,
      "cache.inventory_hit": order.inventoryFromCache,
    });
    res.status(200).json({ orderId: order.id });
  } catch (err) {
    span?.recordException(err as Error);
    span?.setStatus({ code: SpanStatusCode.ERROR, message: (err as Error).message });
    span?.setAttribute("error.type", (err as Error).name);
    throw err;
  }
}
```

## Banned Antipatterns -> Exact Fixes

| Antipattern | Why It Fails | Exact Fix |
|---|---|---|
| 40 `console.log`/`logger.info` calls per request | Loses connective tissue; forces brittle log stitching | Accumulate fields onto the active root span; emit one wide event |
| Raw URL (`/users/8421`) or `user.id` in metric labels | Exponential TSDB time-series explosion / OOM | Use templated `http.route` on metrics; put IDs on spans + exemplars |
| Hand-rolling HTTP/DB spans alongside auto-instrumentation | Duplicate nested spans and double maintenance | Use runtime auto-instrumentation; enrich `getActiveSpan()` instead |
| Wrapping OTel API in a custom library logging/tracing facade | Breaks context propagation and forces config per library | Depend directly on the OTel API; emit by default (safe no-op) |
| Putting PII, auth tokens, or payloads in `baggage` | Propagates transitively to external APIs and cannot be removed | Keep `baggage` to opaque routing keys; scrub PII in Collector |
| Uniform 1% head sampling across all traffic | Drops rare 500s, p99.9 latency outliers, and small tenants | Filter noise first, then tail-sample (100% errors/slow) or key-sample |
| Paging on `CPU > 80%` or auto-healed transient blips | Potential-cause noise drives alert fatigue and misses brownouts | Page on multi-window event-based SLO error-budget burn alerts |
| Exposing Collector publicly or skipping `sdk.shutdown()` | DoS risk on Collector; buffered spans lost on deploy/crash | Bind local Collector to `127.0.0.1`; flush SDK in `SIGTERM` hook |

## Reference Guides

Load these references for implementation templates and deep operational rules:

- **[references/otel-autoinstrumentation-and-sdk.md](references/otel-autoinstrumentation-and-sdk.md)** —
  Read when setting up zero-code agents or SDK bootstrap across Node/TypeScript, Python,
  Rust, Java, .NET, Go, or Kubernetes Operator, configuring required Service Resources, or
  troubleshooting missing/broken distributed traces.
- **[references/wide-events-and-signals.md](references/wide-events-and-signals.md)** —
  Read when designing wide canonical event schemas, balancing attribute limits and metric
  cardinality, handling `baggage` and async queue **span links**, or running the 4-stage
  Core Analysis Loop and Observability-Driven Development (ODD).
- **[references/sampling-slos-and-pipelines.md](references/sampling-slos-and-pipelines.md)** —
  Read when configuring OTel Collector YAML (`memory_limiter`, OTTL PII redaction,
  `tail_sampling`, `spanmetrics`, 2-tier `loadbalancing`), weighting sampled events with
  `sample_rate`, or authoring event-based SLIs and predictive SLO burn alerts.
