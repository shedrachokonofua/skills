# OpenTelemetry Auto-Instrumentation & SDK Architecture

Start **breadth-first**: wire automatic instrumentation across every service so you get an
end-to-end distributed trace skeleton within hours, then deepen instrumentation by
enriching existing spans with domain attributes only where business questions require it.

## 1. Clean Separation: OTel API vs. OTel SDK

OpenTelemetry decouples **emitting** telemetry from **processing and exporting** it:

- **OTel API** (`@opentelemetry/api`, `opentelemetry-api`, `opentelemetry` crate):
  - Lightweight interface with near-zero dependencies.
  - **Safe no-op by default:** if no SDK is registered, API calls never throw and allocate
    effectively nothing.
  - **Permanent v1.x stability:** OpenTelemetry commits to backward compatibility on v1.x
    (no v2.0 breaking split).
  - **Library rule:** Shared/internal libraries MUST import only the API, use it directly
    (never hide it behind a custom wrapper), emit telemetry on by default, and follow
    official Semantic Conventions.
- **OTel SDK** (`@opentelemetry/sdk-node`, `opentelemetry-sdk`, `opentelemetry_sdk`):
  - Registered **once** at application entrypoint **before** importing instrumented modules
    (any API call before provider registration is silently dropped as a no-op).
  - Wires `TracerProvider`, `MeterProvider`, and `LoggerProvider`, attaches Service
    Resources, configures `BatchSpanProcessor` / `PeriodicExportingMetricReader`, exports
    via OTLP, and calls `shutdown()` during graceful termination so buffered telemetry
    flushes before process exit.

## 2. Auto-Instrumentation Matrix by Runtime

Levels of automation vary by language runtime—always choose the highest-leverage native
hook available before hand-wiring boilerplate spans:

| Runtime | Auto-Instrumentation Mechanism | What It Automates | Caveats / Notes |
|---|---|---|---|
| **Node.js / TS** | `@opentelemetry/auto-instrumentations-node` via `node --require` (CJS) or `--import` (ESM) | SDK init, Express/Fastify/Koa, HTTP/Undici, pg/mysql/Prisma/Redis/Kafka, W3C propagation | Must load **before** app modules so module-load hooks patch libraries |
| **Python** | `opentelemetry-distro` + `opentelemetry-bootstrap -a install` + `opentelemetry-instrument` | SDK init, ASGI/WSGI (FastAPI/Django/Flask), requests/httpx, SQLAlchemy/psycopg, Celery | Works zero-code via CLI wrapper; set `OTEL_*` env vars at deploy time |
| **Java / JVM** | `-javaagent:opentelemetry-javaagent.jar` | Bytecode instrumentation for 100+ frameworks, JDBC, Netty, Spring, Kafka + auto-shutdown | Zero code edits; pair with `opentelemetry-api` for span attributes |
| **.NET** | `OpenTelemetry.AutoInstrumentation` agent or native DI `AddOpenTelemetry()` | Runtime `ActivitySource` / `Meter` built into .NET + ASP.NET, HttpClient, EF Core, gRPC | Native runtime hooks mean minimal overhead |
| **PHP 8.0+** | OpenTelemetry PHP C extension + contrib packages | Hooks framework/client methods at runtime + SDK bootstrap | Requires PHP 8.0+ extension installed in container image |
| **Ruby** | `opentelemetry-instrumentation-all` | Auto-discovers installed gems (Rails, Sidekiq, PG, Faraday) | Still requires manual SDK setup block at boot |
| **Go** | `opentelemetry-go-instrumentation` (eBPF) OR explicit middleware (`otelhttp`, `otelgrpc`) | eBPF gives zero-code boundary spans; middleware gives type-safe in-process context | Explicit `context.Context` passing is mandatory for child spans |
| **Rust** | No zero-code agent; idiomatic `tracing` + `tracing-opentelemetry` + `tower-http` | HTTP/gRPC middleware (`TraceLayer` / `OtelAxumLayer`) + `#[tracing::instrument]` | Wire `SdkTracerProvider` in `main()` and flush explicitly on exit |
| **Kubernetes** | OpenTelemetry Operator `Instrumentation` CRD + pod annotations | Injects Java, Node, Python, .NET, Go, Apache/nginx agents at admission time | **Never stack** with proprietary APM agents in the same pod (hooks collide) |

## 3. Production Bootstrap & Enrichment Snippets

### TypeScript / Node.js: Zero-Code CLI or `NodeSDK` Bootstrap

Zero-code invocation (no bootstrap file required—just configure via deployment environment):

```bash
OTEL_SERVICE_NAME=orders-api \
OTEL_RESOURCE_ATTRIBUTES="service.namespace=commerce,service.version=2.14.0,deployment.environment.name=production" \
OTEL_EXPORTER_OTLP_PROTOCOL=http/protobuf \
OTEL_EXPORTER_OTLP_ENDPOINT=http://localhost:4318 \
OTEL_TRACES_EXPORTER=otlp OTEL_METRICS_EXPORTER=otlp OTEL_LOGS_EXPORTER=otlp \
node --require @opentelemetry/auto-instrumentations-node/register dist/server.js
```

Programmatic `tracing.ts` (loaded first via `node --require ./dist/tracing.js dist/server.js`)
when you need fine-grained control over batch flush delay or disabling noisy fs spans:

```ts
import { NodeSDK } from "@opentelemetry/sdk-node";
import { getNodeAutoInstrumentations } from "@opentelemetry/auto-instrumentations-node";
import { OTLPTraceExporter } from "@opentelemetry/exporter-trace-otlp-proto";
import { BatchSpanProcessor } from "@opentelemetry/sdk-trace-base";
import { resourceFromAttributes } from "@opentelemetry/resources";
import { ATTR_SERVICE_NAME, ATTR_SERVICE_VERSION } from "@opentelemetry/semantic-conventions";

const exporter = new OTLPTraceExporter({ url: "http://localhost:4318/v1/traces" });
const sdk = new NodeSDK({
  resource: resourceFromAttributes({
    [ATTR_SERVICE_NAME]: "orders-api",
    [ATTR_SERVICE_VERSION]: "2.14.0",
    "service.namespace": "commerce",
    "deployment.environment.name": "production",
  }),
  // Shorter delay (1s vs 5s default) evacuates spans quickly to a local Collector on crash
  spanProcessor: new BatchSpanProcessor(exporter, { scheduledDelayMillis: 1000 }),
  instrumentations: [
    getNodeAutoInstrumentations({
      "@opentelemetry/instrumentation-fs": { enabled: false }, // Avoid noisy filesystem spans
    }),
  ],
});

sdk.start();
for (const sig of ["SIGTERM", "SIGINT"] as const) {
  process.on(sig, () => void sdk.shutdown().finally(() => process.exit(0)));
}
```

### Python: Zero-Code `opentelemetry-instrument` + Active-Span Enrichment

```bash
OTEL_SERVICE_NAME=pricing-svc \
OTEL_RESOURCE_ATTRIBUTES="service.namespace=commerce,service.version=1.9.3,deployment.environment.name=production" \
OTEL_EXPORTER_OTLP_ENDPOINT=http://localhost:4318 \
OTEL_EXPORTER_OTLP_PROTOCOL=http/protobuf \
opentelemetry-instrument uvicorn app.main:app --host 0.0.0.0 --port 8000
```

Inside route handlers, import only `opentelemetry.trace` (the API) to decorate the
auto-created server span and wrap only expensive internal stages in child spans:

```python
from opentelemetry import trace
from opentelemetry.trace import StatusCode

tracer = trace.get_tracer("commerce.pricing")

async def quote_endpoint(tenant_id: str, sku_count: int, promo_code: str | None):
    active = trace.get_current_span()  # Auto-created by ASGI instrumentation
    active.set_attributes({
        "tenant.id": tenant_id,
        "quote.sku_count": sku_count,
        "quote.has_promo": promo_code is not None,
    })
    with tracer.start_as_current_span("pricing.evaluate_rules") as child:
        result = await evaluate_discount_graph(tenant_id, sku_count, promo_code)
        child.set_attribute("pricing.rules_matched", result.rule_count)
        if result.fallback_used:
            child.set_status(StatusCode.ERROR, "fallback_tier_used")
        return result
```

### Rust: `tracing-opentelemetry` + OTLP Exporter + Explicit Shutdown

```rust
use opentelemetry::{global, KeyValue};
use opentelemetry_otlp::{SpanExporter, WithExportConfig};
use opentelemetry_sdk::{trace::SdkTracerProvider, Resource};
use tracing_subscriber::{layer::SubscriberExt, util::SubscriberInitExt};

pub fn init_telemetry(version: &'static str) -> SdkTracerProvider {
    let exporter = SpanExporter::builder()
        .with_tonic() // gRPC to local Collector
        .with_endpoint("http://127.0.0.1:4317")
        .build()
        .expect("otlp exporter");
    let resource = Resource::builder()
        .with_service_name("ledger-worker")
        .with_attributes([
            KeyValue::new("service.version", version),
            KeyValue::new("service.namespace", "commerce"),
            KeyValue::new("deployment.environment.name", "production"),
        ])
        .build();
    let provider = SdkTracerProvider::builder()
        .with_batch_exporter(exporter)
        .with_resource(resource)
        .build();
    global::set_tracer_provider(provider.clone());
    tracing_subscriber::registry()
        .with(tracing_opentelemetry::layer().with_tracer(global::tracer("ledger")))
        .init();
    provider // Call provider.shutdown() before main() returns
}
```

## 4. Required Service Resources & Semantic Conventions

- **Always define explicitly** (cannot be inferred from the host): `service.name`,
  `service.namespace`, `service.version`, `service.instance.id`,
  `deployment.environment.name`.
- **Offload slow resource detectors:** Run cloud/Kubernetes metadata detectors
  (`resourcedetection`, `k8sattributes`) in the **local Collector** instead of the app SDK
  so external metadata API calls do not slow container startup.
- **Follow Semantic Conventions (nouns for telemetry verbs):** Use `http.route` (template),
  `http.request.method`, `http.response.status_code`, `db.system`, `db.operation.name`,
  `messaging.system`, `error.type`. Keep custom domain attributes under a clean prefix
  (`app.*`, `tenant.*`, `order.*`) and document them for your team.

## 5. Verification & Broken-Trace Troubleshooting Checklist

1. **Confirm Collector receipt first:** Attach the `debug` exporter (`verbosity: detailed`)
   to the local Collector pipeline to verify spans, metrics, and logs arrive before
   debugging remote backends.
2. **Audit Resource attributes:** Verify `service.name`, `service.version`, and
   `deployment.environment.name` appear identically on traces, metrics, and logs.
3. **Missing span in the middle of a connected trace:** The instrumentation package for
   that specific client/library is missing or was imported *before* SDK initialization.
4. **Broken trace (split into multiple separate traces across services):**
   - Inspect both partial traces for a matching `CLIENT` span and `SERVER` span.
   - **One is missing:** HTTP/RPC client or server instrumentation is not installed on that
     side.
   - **Both exist, different trace IDs:** Verify both SDKs use the same propagator (default
     W3C `tracecontext,baggage` vs legacy `b3`/`xray`). If formats match, inspect wire
     headers: missing `traceparent` means the client failed to **inject**; present
     `traceparent` means the server failed to **extract** (or a proxy stripped it).
