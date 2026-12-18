# Runtime Observability for Kubescape Node-Agent

| | |
|---|---|
| Status | Draft – discussion |
| Author | Matthias Bertschy (@matthyx) |
| Date | 2026-12-18 |
| Roadmap | [2.1 Runtime observability](https://github.com/kubescape/project-governance/blob/main/ROADMAP.md#21-runtime-observability) |
| Action item | [A7, 2026-12-14 maintainers' quarterly meeting](https://github.com/kubescape/project-governance/blob/main/meetings/2026-12-14-maintainers-quarterly.md#action-items) |
| Target repos | `kubescape/node-agent`, `kubescape/helm-charts` |

## 1. Summary

Kubescape `node-agent` already observes process execution, file access, network
connections, DNS queries, HTTP requests, capabilities, and kernel-surface
syscalls through Inspektor Gadget eBPF tracers. Today those signals feed
in-cluster detection rules, behavioral learning (`ApplicationProfile`), and
periodic network snapshots (`NetworkStream`), while users who want raw forensic
visibility must deploy a separate eBPF observability agent (such as Pixie)
alongside Kubescape.

This proposal makes runtime observability a **first-class open-source output**
of `node-agent`: a dedicated, bounded, privacy-aware pipeline (`pkg/runtimeobservability`)
that streams normalized runtime events over **OpenTelemetry OTLP Logs/Events**
(plus optional low-cardinality derived metrics) to any OTLP-compatible
collector or backend (OpenTelemetry Collector, ClickHouse, SigNoz, OpenSearch,
Grafana Loki, Datadog, etc.).

The driving use case is **security forensics**: answering *what happened on a
workload before, during, and after an incident*—with full container, Kubernetes
workload, and process-lineage context—while keeping **workload runtime
observability** strictly isolated from **agent self-telemetry** (`pkg/otelsetup`)
and **security detection/enforcement** (`pkg/rulemanager`, `pkg/sandboxpolicy`).

---

## 2. Motivation & What Exists Today (Verified)

### Why build this now

1. **Duplicate eBPF overhead in clusters:** Teams running Kubescape already pay
   the kernel hook and BTF cost for Inspektor Gadget tracers. Deploying a second
   eBPF daemon solely to ship process, file, DNS, and socket events duplicates
   kernel probes, memory, and operational complexity.
2. **Post-incident forensics:** Alerting rules (`pkg/rulemanager`) answer *which
   known bad rule fired*. Forensics requires the surrounding timeline—which
   commands ran in the pod, which sensitive files were opened, which domains
   were resolved, and which outbound IPs were contacted—even when no detection
   rule tripped at the time.
3. **OpenTelemetry ecosystem maturity:** Standardizing on OTLP lets users route
   events into their existing telemetry lake without Kubescape owning a new
   storage engine or UI.

### What exists today in `kubescape/node-agent`

- **eBPF tracers (`pkg/containerwatcher/v2/tracers/tracer_factory.go`):**
  `TracerFactory.CreateAllTracers` registers `procfs`, `syscall`, `exec`,
  `exit`, `fork`, `open`, `capabilities`, `symlink`, `kmod`, `hardlink`, `ssh`,
  `http`, `network`, `dns`, `randomx`, `ptrace`, `iouring`, `unshare`, `bpf`,
  and `top`. Tracers are staggered on startup (`TracerManager.StartAllTracers`
  in `pkg/containerwatcher/v2/tracer_manager.go`) to control kernel memory.
- **Event pipeline (`pkg/containerwatcher/v2/container_watcher.go`, `event_handler_factory.go`):**
  Tracers push events into `OrderedEventQueue` (`ordered_event_queue.go`),
  `EventEnricher` (`event_enricher.go`) attaches `ProcessTree` lineage, and an
  `ants` worker pool calls `EventHandlerFactory.ProcessEvent`, followed
  immediately by `enrichedEvent.Event.Release()`.
- **Dispatcher & deduplication (`pkg/containerwatcher/v2/event_handler_factory.go`):**
  `EventHandlerFactory` fans out events to registered managers (`handlers`,
  `ruleOnlyHandlers`, `thirdPartyEventReceivers`), runs `dedupCache` (2s–10s TTLs
  setting `enrichedEvent.Duplicate`), and maintains a 10s
  `removedContainerGracePeriod` in `containerCache` so in-flight terminal
  events of short-lived containers are not dropped.
- **Existing OTEL self-telemetry (`pkg/otelsetup/`, `pkg/metricsmanager/otel/`):**
  `pkg/otelsetup/setup.go` wraps `github.com/kubescape/go-logger/otelsetup` to
  export node-agent's own health metrics (`node_agent_*`), rule slow-eval
  traces, structured `SecurityAlert` log records (`EmitAlertLogRecord`),
  `ProfileLifecycleTracker` spans (`lifecycle.go`), and gVisor start/stop/health
  records (`runtime_start.go`, `gvisor_health_linux.go`).
- **Network streaming (`pkg/networkstream/v1/network_stream.go`):**
  Aggregates `NetworkEventType` and `DnsEventType` per entity into periodic
  snapshots over HTTP using Kubescape-specific `armotypes.NetworkStream` JSON,
  not OTLP.
- **Alert exporters (`pkg/exporters/exporter.go`, `exporters_bus.go`):**
  Designed around discrete `RuleFailure`, `MalwareResult`, and `FimEvent`
  alerts (Alertmanager, Syslog, CSV, HTTP, Stdout), not high-throughput raw
  kernel event streams.

### Concrete gaps verified in the current codebase

1. **Tracer gating couples visibility to detection/profiling:** Each tracer's
   `IsEnabled(cfg)` currently checks `cfg.EnableApplicationProfile || cfg.EnableRuntimeDetection`
   (or `cfg.EnableNetworkTracing` / `cfg.EnableHttpDetection`). An
   observability-only node-agent deployment cannot activate tracers without
   enabling profiling or rule evaluation.
2. **Lifecycle events lack fan-out handlers:** `ExitEventType` and
   `ForkEventType` are consumed by `EventEnricher` to update `ProcessTree`, but
   neither has an entry in `EventHandlerFactory.handlers`.
3. **Zero-retention and alert-oriented dedup assumptions:**
   `ContainerWatcher` calls `enrichedEvent.Event.Release()` immediately after
   `ProcessEvent` returns, so no downstream async exporter may retain raw gadget
   pointers. Furthermore, `dedupCache` marks repeated events `Duplicate` on
   short alert/profiling windows, whereas forensic streams require explicit
   per-stream controls (e.g., CEL path filtering and windowed connection counts).
4. **Global OTEL SDK providers cannot safely carry raw eBPF streams:**
   `go-logger/otelsetup` configures a single global `LoggerProvider` with a
   small batch queue and shares `OTEL_EXPORTER_OTLP_*` settings with agent logs
   and `SecurityAlert` records. Routing thousands of eBPF events per second
   through that global provider would trigger queue drops on agent health logs
   and alerts, and would break deployments that send agent self-telemetry to one
   destination and forensic workload events to another.
5. **Metadata lag on new containers:** `objectcache.K8sObjectCache.GetSharedContainerData`
   can lag container startup by several seconds while Kubernetes pod watches
   catch up, whereas Inspektor Gadget's `ContainerCollection` already carries
   `Container.K8s.PodUID`, `Namespace`, and `PodName` from CRI/containerd at
   container creation. Waiting naively on `K8sObjectCache` would drop or
   misattribute the earliest events of short-lived containers.

---

## 3. Goals & Non-Goals

### Goals

- **OSS-first delivery in `kubescape/node-agent`:** Ship a complete, vendor-neutral
  runtime observability pipeline usable with any standard OTLP receiver.
- **Strict isolation from security and self-telemetry:**
  - Never block the `EventHandlerFactory` worker pool on network I/O, DNS, or
    collector backpressure.
  - Never starve `pkg/otelsetup` agent self-telemetry or `SecurityAlert` export.
  - Never mutate kernel eBPF filter maps (`gadget_mntns_filter_map`) in a way
    that blinds `rulemanager`, `containerprofilemanager`, or `sandboxpolicy`.
- **Standard OTLP Logs/Events data model:** Emit structured OTLP `LogRecord`s
  using OpenTelemetry Semantic Conventions (`k8s.*`, `container.*`, `process.*`,
  `file.*`, `network.*`, `dns.*`, `http.*`) plus a minimal `kubescape.*`
  namespace for workload correlation (`kubescape.event.family`,
  `kubescape.workload.id`) and idempotent ingestion (`log.record.uid`).
- **Built-in volume and cost controls:** Default CEL keep-predicates for
  high-volume `open` and `syscall` streams, optional windowed aggregation for
  `network` connections, and a per-node byte-rate cap.
- **Privacy by default:** Built-in redaction of sensitive CLI flags/URLs in
  `argv` and auth headers/query parameters in `http` events before export.
- **Complete drop-ledger observability:** Every dropped, filtered, rate-capped,
  or evicted record is accounted for by family and reason via metrics and
  periodic summary logs—no silent data loss.
- **Layered configuration:** Static Helm/`config.json` defaults in Phase 1,
  followed by dynamic pod/namespace label and CRD targeting in Phase 2 for
  on-demand forensic capture.
- **Clean multi-context support:** Handle Kubernetes pods, node/host activity
  (`utils.IsHostContainer`), and standalone container deployments uniformly.
- **Contributor-ready decomposition:** Break the implementation into small,
  well-scoped packages and issues suitable for junior contributors.

### Non-Goals (v1)

- Replacing alert exporters (`pkg/exporters/`) or changing `SecurityAlert`
  delivery semantics.
- Shipping a new storage backend, query engine, or web UI in Kubescape (users
  connect their own OTLP collector/store).
- Distributed tracing spans (`OTEL Traces`) for container/process lifecycles or
  HTTP spans (explicitly deferred to a later phase once event schemas stabilize).
- Userspace uprobe TLS interception or HTTP payload body capture.
- Kernel-space per-pod filtering via `gadget_mntns_filter_map` (filtering must
  happen in userspace inside the observability pipeline so detection remains
  unconditionally active).

---

## 4. Target Architecture

The runtime observability subsystem sits alongside existing consumers on
`EventHandlerFactory` as a non-blocking `EnrichedEventReceiver` and
`ContainerReceiver` in a new package `pkg/runtimeobservability`.

```mermaid
flowchart LR
  subgraph Kernel["Kernel & eBPF Layer"]
    IG["Inspektor Gadget Tracers (exec, exit, open, net, dns, http, syscall, ...)"]
  end

  subgraph Core["pkg/containerwatcher/v2"]
    OEQ["OrderedEventQueue"]
    EE["EventEnricher (ProcessTree)"]
    EHF["EventHandlerFactory.ProcessEvent"]
    CC["ContainerCollection Callbacks"]
  end

  subgraph Existing["Existing Lanes (Isolated)"]
    SEC["RuleManager / ProfileManager / Malware / SandboxPolicy"]
    SELF["Agent Self-Telemetry (pkg/otelsetup + pkg/metricsmanager/otel)"]
  end

  subgraph Obs["pkg/runtimeobservability (New OSS Pipeline)"]
    GATE["1. Userspace Scope Gate (Namespace / Label / Policy)"]
    FILT["2. Dedicated CEL Volume Filter (open / syscall, fail-open)"]
    RED["3. Pure Extractor & Redactor (Deep Copy before Release)"]
    CHAN["4. Bounded Intake Channel (Non-Blocking)"]
    ATTR["5. Async Attribution Buffer (PodUID + K8sObjectCache, Bounded)"]
    SUM["6. Optional Net Summarizer + Per-Node Byte Rate Cap"]
    SEND["7. Serialized Byte-Bounded FIFO Retry Sender (OTLP gRPC + gzip)"]
  end

  EXT["User OTLP Collector / Lake (OTLP Logs + Self-Telemetry Metrics)"]

  IG --> OEQ --> EE --> EHF
  EHF --> SEC
  EHF --> GATE --> FILT --> RED --> CHAN --> ATTR --> SUM --> SEND --> EXT
  CC --> GATE
  CC --> ATTR
  Obs -. "drop ledger & optional low-card metrics" .-> SELF
  SELF -. "OTLP / Prometheus" .-> EXT
```

### Why a dedicated `pkg/runtimeobservability` pipeline?

1. **Isolation from `pkg/otelsetup`:** `pkg/otelsetup` delegates to
   `kubescape/go-logger/otelsetup`, which configures global `LoggerProvider` /
   `MeterProvider` / `TracerProvider` instances meant for low-volume agent logs,
   metrics, and alerts. `pkg/runtimeobservability` constructs its own
   `collogspb.LogsServiceClient` (`go.opentelemetry.io/proto/otlp/collector/logs/v1`)
   pointed at dedicated config/env endpoints (`runtimeObservability.endpoint` /
   `OTEL_RUNTIME_OBSERVABILITY_ENDPOINT`).
2. **Exact serialized-byte memory bounding:** Holding Go `LogRecord` /
   `ExportedEvent` object graphs in a retry queue consumes ~4x more heap than
   their serialized protobuf bytes. Serializing batches into `[]byte` jobs once
   before queueing lets the sender enforce a hard MiB memory cap (`maxBufferBytes`),
   enforce the receiver's 4 MiB gRPC message limit, evict the **oldest**
   queued batches during prolonged collector outages (preserving the freshest
   forensics), and resend byte-identical batches so `log.record.uid` remains
   stable for backend deduplication.
3. **Partial-acknowledgment and failure accounting:** Direct use of
   `LogsServiceClient.Export` exposes `ExportLogsPartialSuccess.RejectedLogRecords`
   and gRPC status codes so the drop ledger distinguishes `collector_rejected`,
   `export_failed`, `buffer_evicted`, and `too_large` cleanly.
4. **Zero impact on `EventHandlerFactory` latency:** `ReportEnrichedEvent`
   performs only in-memory scope checking, optional fast CEL filtering, deep-copy
   extraction/redaction, and a non-blocking `select` send onto the intake
   channel before `ContainerWatcher` calls `enrichedEvent.Event.Release()`.

### 4.1 Extension points & library boundaries

`pkg/runtimeobservability` is designed so its building blocks remain reusable,
well-tested Go libraries for both OSS contributors and downstream
distributions without exposing downstream-specific concepts in OSS code:

- **Lightweight, schema-free subpackages:** `pkg/runtimeobservability/sender`,
  `pkg/runtimeobservability/ratelimit`, `pkg/runtimeobservability/summarizer`,
  and `pkg/runtimeobservability/redact` must stay independent of
  `pkg/containerwatcher`, Inspektor Gadget/eBPF types, and Kubernetes client
  packages. This separation lets contributors test each package in isolation and
  is enforced by an import-boundary unit test.
- **`RecordEncoder` (`Encode(*extract.RuntimeRecord) (*logspb.LogRecord, error)`):**
  Defaults to the OTel SemConv + `kubescape.*` schema defined in Section 5, while
  allowing alternative encoders (such as OCSF mappings, custom SIEM schemas, or
  downstream contracts) to swap serialization without duplicating intake,
  attribution, rate limiting, or retry delivery.
- **`ScopeGate` (`Evaluate(*ebpfevents.EnrichedEvent) ScopeDecision`):**
  Abstracts workload filtering so Phase 1 static namespace/label checks,
  Phase 2 CRD policies, and custom distribution gates share one non-blocking
  pre-extraction hook. Returning an immutable `ScopeDecision` value
  (`{Allowed bool, Families FamilySet, DisableDefaultFilters bool, PolicyVersion uint64, ExpiresAt time.Time}`,
  where a zero `ExpiresAt` means unbounded / never expires)
  guarantees that the scope gate and the downstream CEL volume filter evaluate
  the **exact same policy snapshot** for each event, even across concurrent
  policy updates or expirations.
- **`ExtractorRegistry` & `SubmitLogRecord`:** Allows `ThirdPartyEventReceivers`
  tracers and non-eBPF runtime sources (such as gVisor `RuntimeObservation`
  events) to plug in custom event extractors or submit pre-built OTLP
  `LogRecord`s into the same rate limiter, drop ledger, and byte-bounded retry
  sender—without adding special-case fields to OSS `RuntimeRecord`. To preserve
  the privacy guarantee uniformly, records submitted via `SubmitLogRecord` must
  either pass through the pipeline's redactor before enqueueing or carry a
  documented pre-redaction contract in the submitting extension.
- **No dead hooks:** Every exported interface method and sender option (such as
  `sender.Job` `NoRetry` and `OnDrop func()` callbacks) must have an OSS caller
  or dedicated unit test so external contributors can verify its behavior
  directly in this repository.

---

## 5. OpenTelemetry Signal Model & Event Schema

### 5.1 Signal model

Workload runtime events are exported as **OTLP Logs/Events**
(`ExportLogsServiceRequest` -> `ResourceLogs` -> `ScopeLogs` -> `LogRecord`):

- `LogRecord.event_name`: stable dot-separated event identifier (e.g.,
  `kubescape.runtime.process.exec`).
- `LogRecord.time_unix_nano`: kernel event timestamp (`EnrichedEvent.Timestamp`)
  for synchronous hook/tracepoint events (`exec`, `open`, `network`, etc.); for
  periodic poll observations (`syscall`), this is the collection read timestamp
  rather than the exact syscall execution time (see Section 5.3).
- `LogRecord.observed_time_unix_nano`: time the event entered the exporter.
- `LogRecord.severity_number`: `SEVERITY_NUMBER_INFO` (with `WARN` reserved for
  optional saturation/diagnostic events).
- `LogRecord.body`: concise human-readable summary string (e.g.,
  `"exec /usr/bin/curl"`, `"open /var/run/secrets/kubernetes.io/serviceaccount/token"`).
- `LogRecord.attributes`: typed OTel attributes (no JSON parsing required for
  indexed queries).

> **OTLP integer typing rule:** OTLP `AnyValue.int_value` is a signed 64-bit
> integer (`int64`). Any unsigned 64-bit kernel identifier (such as a mount
> namespace ID) that can exceed `math.MaxInt64` **must** be encoded as a decimal
> string attribute, never cast to `int64`.

### 5.2 Resource & common correlation envelope

**Resource attributes** (emitted once per `ResourceLogs` batch):

| Attribute | Source | Example |
|---|---|---|
| `service.name` | Fixed | `"kubescape-node-agent"` |
| `service.version` | `RELEASE` env / build info | `"v0.3.426"` |
| `k8s.cluster.name` | `clusterData.ClusterName` | `"prod-eu-west-1"` |
| `k8s.node.name` | `cfg.NodeName` | `"ip-10-0-1-42"` |
| `host.name` | `os.Hostname()` | `"ip-10-0-1-42"` |
| `kubescape.schema.version` | Constant | `"1.0"` |

**Common correlation envelope** (attached to each `LogRecord`, omitting empty fields):

| Attribute | Type | Notes |
|---|---|---|
| `log.record.uid` | `string` | Unique UUIDv4 per exported record; primary deduplication key across retries |
| `kubescape.event.family` | `string` | Stable collector routing key: `process`, `file`, `network`, `dns`, `http`, `security` |
| `kubescape.event.type` | `string` | Underlying `utils.EventType` (`exec`, `open`, `network`, ...) |
| `kubescape.source.context` | `string` | `"kubernetes"`, `"host"`, or `"standalone"` |
| `kubescape.workload.id` | `string` | Canonical Kubescape workload ID (`wlid://...`) when Kubernetes-attributed |
| `k8s.namespace.name` | `string` | Pod namespace (omitted for host events) |
| `k8s.pod.name` | `string` | Pod name (omitted for host events) |
| `k8s.pod.uid` | `string` | Sticky Pod UID from IG `ContainerCollection` / `K8sObjectCache` |
| `k8s.container.name` | `string` | Container name |
| `container.id` | `string` | Runtime container ID (normalized to node ID in host mode) |
| `container.image.name` | `string` | Container image tag |
| `container.image.digest` | `string` | Container image digest / ID |
| `process.pid` | `int` | Host/namespace PID from event |
| `process.parent_pid` | `int` | Parent PID |
| `process.executable.name` | `string` | `comm` |
| `process.parent.executable.name` | `string` | `pcomm` |
| `user.id` | `int` | Numeric UID (when present) |
| `group.id` | `int` | Numeric GID (when present) |

### 5.3 Event catalog

| `utils.EventType` | `kubescape.event.family` | `LogRecord.event_name` | Key Family Attributes (SemConv / `kubescape.*`) | Default Volume Control |
|---|---|---|---|---|
| `exec` | `process` | `kubescape.runtime.process.exec` | `process.executable.path`, `process.parent.executable.path`, `process.working_directory`, `process.command_args` (redacted), `kubescape.file.upper_layer`, `kubescape.process.lineage` (allowlisted JSON tree, no `Cmdline`) | Unconditional (hybrid lineage attached here only; depth capped) |
| `exit` | `process` | `kubescape.runtime.process.exit` | `process.exit.code`, `kubescape.process.exit_signal` | Unconditional |
| `open` | `file` | `kubescape.runtime.file.open` | `file.path`, `kubescape.file.operation` (`read`/`write`), `kubescape.file.flags` (`[]string`), `kubescape.file.is_dir`, `kubescape.file.sensitive` (`bool`) | **CEL-filtered** (default: credential, secret, key, SSH, kubeconfig, `.env` paths) |
| `symlink` | `file` | `kubescape.runtime.file.symlink` | `file.path` (`newPath`), `kubescape.file.target_path` (`oldPath`), `kubescape.file.operation` (`symlink`), `process.executable.path` | Unconditional |
| `hardlink` | `file` | `kubescape.runtime.file.hardlink` | `file.path` (`newPath`), `kubescape.file.target_path` (`oldPath`), `kubescape.file.operation` (`hardlink`), `process.executable.path` | Unconditional |
| `network` | `network` | `kubescape.runtime.network.connection` | `destination.address`, `destination.port`, `network.transport` (`tcp`/`udp`), `network.io.direction` (`ingress`/`egress`), `process.executable.path`, `kubescape.network.dst_k8s` (`ns/name`), plus optional `kubescape.network.summary.count`, `first_seen`, `last_seen` | **Optional windowed summary** (`networkSummaryWindow`, e.g., `10s`) |
| `dns` | `dns` | `kubescape.runtime.dns.query` | `dns.question.name`, `dns.question.type`, `dns.response_code`, `dns.answers`, `server.address`, `server.port`, `network.transport` | Unconditional (answered responses; forwarded queries follow `RuleOnlyEvent` exclusion unless opted in) |
| `http` | `http` | `kubescape.runtime.http.request` | `http.request.method`, `url.path`, `url.query` (redacted), `http.response.status_code`, `network.io.direction`, `source.address`, `destination.address`, `destination.port` | Opt-in family (headers & query secrets redacted) |
| `capabilities` | `security` | `kubescape.runtime.security.capability` | `kubescape.security.capability`, `kubescape.security.syscall` | Opt-in family, unconditional within family |
| `ptrace` | `security` | `kubescape.runtime.security.ptrace` | `process.executable.path` | Opt-in family, unconditional within family |
| `kmod` | `security` | `kubescape.runtime.security.kmod` | `kubescape.security.kernel_module`, `kubescape.security.syscall`, `process.executable.path` | Opt-in family, unconditional within family |
| `unshare` | `security` | `kubescape.runtime.security.unshare` | `process.executable.path`, `kubescape.file.upper_layer` | Opt-in family, unconditional within family |
| `bpf` | `security` | `kubescape.runtime.security.bpf` | `process.executable.path`, `kubescape.security.bpf_cmd`, `kubescape.security.bpf_attr_size` | Opt-in family, unconditional within family |
| `iouring` | `security` | `kubescape.runtime.security.iouring` | `kubescape.security.iouring_opcode`, `kubescape.security.iouring_flags`, `kubescape.security.iouring_identifier` | Opt-in family, unconditional within family |
| `ssh` | `security` | `kubescape.runtime.security.ssh` | `source.address`, `source.port`, `destination.address`, `destination.port` | Opt-in family, unconditional within family |
| `syscall` | `security` | `kubescape.runtime.security.syscall` | `kubescape.security.syscall`, `kubescape.event.timing` (`"interval_poll"`) | Opt-in family, **CEL-filtered** (default: privilege, mount, namespace, ptrace, module, bpf, keyctl syscalls) |

> **Syscall interval-poll semantics:** Unlike hook-driven tracers (`exec`,
> `open`, `network`), `SyscallTracer` (`pkg/containerwatcher/v2/tracers/syscall.go`,
> `pkg/utils/datasource_event.go`) polls per-container syscall bitmaps every
> `syscallPollInterval` (default `5s`), emitting at most one entry per observed
> syscall number per interval, stamped at read/collection time and carrying no
> invocation count. Consumers must treat `syscall` records with
> `kubescape.event.timing = "interval_poll"` as presence-within-interval
> observations, not exact execution timestamps or call counts.

**Explicitly excluded or deferred in v1:**
- `fork`: opt-in debug only (high volume; `exec` + `ProcessTree` lineage covers forensics without per-fork noise).
- `procfs`: startup backfill for `ProcessTree` and `ApplicationProfile`, not a runtime syscall event.
- `randomx`, `dnsGateway`, `*Authorization`: internal detection/enforcement signals, not general workload observability.

### 5.4 Metrics model (two strict tiers)

1. **Tier 1 — Always-on exporter health & drop ledger (emitted via `pkg/otelsetup` Meter):**
   - `node_agent.runtime_obs.events_exported.total{family}` (Counter)
   - `node_agent.runtime_obs.events_dropped.total{family,reason}` (Counter), where
     `reason` is a closed enum:
     - `intake_full` (non-blocking channel count overflow)
     - `intake_bytes_limit` (retained intake byte cap or per-record size cap exceeded)
     - `attribution_limit` (attribution buffer count or byte cap exceeded)
     - `attribution_expired` (pod metadata unresolved before 30s TTL)
     - `rate_capped` (per-node byte rate cap exceeded)
     - `buffer_evicted` (oldest never-attempted serialized batch evicted during outage)
     - `export_failed_permanent` (definitive non-retryable RPC error on a job with no prior ambiguous attempt — collector never persisted the batch)
     - `export_unconfirmed` (ambiguous delivery outcome: any job that had at least one transport/timeout/unavailable attempt and never received a confirmed acceptance—including `PartialSuccess.RejectedLogRecords` on a retry—even if a subsequent retry fails permanently, returns partial success, is evicted, or hits shutdown)
     - `shutdown_dropped` (definitive drop during `Stop()` for records never attempted: unresolved records in `attributionBuffer`, unsent intake records, and queued jobs with zero prior attempts when `shutdownGrace` expires)
     - `collector_rejected` (`PartialSuccess.RejectedLogRecords` reported by receiver on a job with `hadAmbiguousAttempt == false`, attributed by per-family request batching or `"mixed"` fallback)
     - `too_large` (single record exceeds `maxExportRequestBytes`)
   - `node_agent.runtime_obs.events_filtered.total{family}` (Counter — intentional CEL filter drops)
   - `node_agent.runtime_obs.events_gated.total` (Counter — scope-gate exclusions)
   - `node_agent.runtime_obs.network_folded.total` (Counter — connections folded into summary rows)
   - `node_agent.runtime_obs.buffer_bytes` (ObservableGauge — current queued + in-flight serialized bytes)
2. **Tier 2 — Opt-in derived workload metrics (off by default):**
   - `node_agent.runtime_obs.workload_events.total{k8s.namespace.name,kubescape.event.family}`
   - **Cardinality guardrail:** Derived metrics may **never** carry `k8s.pod.name`,
     `container.id`, `process.pid`, `destination.address`, or `file.path` labels.
     High-cardinality dimensions belong strictly in OTLP `LogRecord`s.

---

## 6. Pipeline Integration, Lifecycle & Reliability Invariants

### 6.1 Decoupling tracer activation and dispatch

- **Tracer `IsEnabled(cfg)`:** Update tracer `IsEnabled` checks (in
  `pkg/containerwatcher/v2/tracers/`) so a tracer starts whenever **either** its
  existing feature flag is enabled **or** `cfg.RuntimeObservability.NeedsEventType(eventType)`
  is true—while continuing to honor explicit disable flags (`DExec`, `DOpen`,
  `DNetwork`, `DHttp`, `DSeccomp`, etc.). When `runtimeObservability.enabled` is
  `false`, zero additional tracers start. For Phase 2 dynamic policies that target
  families not enabled at startup, see Layer 2 (`TracerManager.EnsureTracerStarted`
  reconciliation and `scope.preactivateFamilies`).
- **Exit events (`ExitEventType`):** Add `ExitEventType` to
  `EventHandlerFactory.handlers` (`pkg/containerwatcher/v2/event_handler_factory.go`)
  so `runtimeobservability` receives process exit events without altering
  existing `ContainerProfileManager` or `RuleManager` subscriptions.
- **`RuleOnlyEvent` handling:** Keep `utils.IsRuleOnlyEvent` isolated to
  `ruleOnlyHandlers` (`dnsQuery`) so forwarded DNS error/query traffic does not
  pollute standard `dns` observability unless explicitly opted in.
- **Bypassing `dedupSkipSet`:** The observability receiver must **not** be added
  to `EventHandlerFactory.dedupSkipSet`. Alert deduplication (`dedupCache`
  2s–10s TTLs) is tuned for alerting; forensic streams apply their own CEL
  predicates and network summarization window instead.

### 6.2 Zero-retention copy & bounded extraction invariant

`ContainerWatcher` invokes `enrichedEvent.Event.Release()` immediately after
`EventHandlerFactory.ProcessEvent` returns (`pkg/containerwatcher/v2/container_watcher.go`).
Therefore, the synchronous intake path (`ReportEnrichedEvent`) must extract,
redact, and deep-copy all scalar fields, strings, and slices (`argv`, `dns.answers`)
before pushing an owned `*RuntimeRecord` onto the bounded intake channel. No
worker or background goroutine may hold a reference to `utils.K8sEvent` or
`ebpfevents.EnrichedEvent`.

To bound memory retained by queued owned records:
- **Per-record extraction caps:** Limit lineage tree depth (default `16`
  ancestors), `argv` slice length/bytes (default `64` args / `4 KiB`), and
  variable path/query string lengths (default `4 KiB`) during extraction,
  recording a truncation flag when exceeded.
- **Total intake byte cap (`intakeMaxBytes`):** In addition to the channel slot
  count (`4,096`), track estimated retained bytes atomically (`intakeBytes`).
  Reserve each owned record's estimated byte size on enqueue and release it on
  dequeue/drop; if the `16 MiB` intake byte cap would be exceeded, drop the
  record immediately as `intake_bytes_limit`.

### 6.3 Sticky identity & bounded async attribution

Short-lived containers (e.g., init containers or crash-looping jobs) often emit
`exec`, `open`, or `network` events before `K8sObjectCache.GetSharedContainerData`
finishes populating from the Kubernetes API watch:

1. **Fast synchronous lookup:** Register the exporter as a `ContainerReceiver`
   on `ContainerWatcher` (or read `ContainerCollection` directly) to capture
   `Container.K8s.PodUID`, `Namespace`, and `PodName` at container-create time
   and store the container's first resolved `k8s.pod.uid` in a bounded LRU
   (`maxStickyIdentities = 16384`). Sticky identity guarantees a container's
   `k8s.pod.uid` never changes mid-lifetime.
2. **Host and standalone bypass:** Events where `utils.IsHostContainer` or
   `SourceContext` is `host` or `standalone` skip Kubernetes attribution
   immediately and use `nodeName` / host identity.
3. **Bounded async attribution buffer:** Events still missing `kubescape.workload.id`
   (`wlid://...`) or `k8s.pod.uid` enter an exporter-owned `attributionBuffer`
   bounded by **record count (`4,096`)**, **estimated bytes (`16 MiB`)**, and
   **TTL (`30s`)**:
   - On each 1s tick, pending records retry `K8sObjectCache.GetSharedContainerData`.
   - **PID/Pod-name reuse guard:** Before adopting metadata from `GetPod(ns, podName)`,
     verify `pod.UID == scd.PodUID` and verify either `pod.UID == record.PodUID`
     or `podContainsContainer(pod, record.ContainerID)`. A reused pod name must
     never attach the new pod's workload identity to the old container's events.
   - Records that expire at `30s` or hit the buffer cap are dropped and counted
     under `attribution_expired` or `attribution_limit`.

### 6.4 Backpressure, retry sender & memory bounds

- **Non-blocking intake:** `ReportEnrichedEvent` pushes to a bounded channel
  (default `intakeChannelSize = 4096`, total retained `intakeMaxBytes = 16 MiB`).
  If the channel is full or the byte reservation fails, the record is dropped
  immediately and counted as `intake_full` or `intake_bytes_limit`—never
  blocking eBPF event processing.
- **Windowed network summarization (optional):** When `networkSummaryWindow > 0`
  (clamped to `[1s, 10m]`), the exporter goroutine folds `network` events sharing
  `(k8s.pod.uid, container.id, pid, uid, exePath, comm, direction, dstIP, dstPort, proto, dstResolved)`
  into a single summary `LogRecord` carrying `count`, `first_seen`, and
  `last_seen`. Both a key cap (`maxSummaryKeys = 10000`) and a retained-byte
  flush threshold (`maxSummaryBytes = 8 MiB`, accounting for map overhead and
  per-key variable strings such as up to 4 KiB `exePath` values) trigger an
  early flush so port-scan floods with long distinct executable paths cannot
  exhaust memory.
- **Per-node byte rate limiter:** Before serialization, a fixed-window byte
  limiter (`maxBytesPerMinute`, `0` = unlimited) guards downstream collectors
  from runaway workloads. When tripped, subsequent records in the window are
  counted as `rate_capped`, and one structured diagnostic notice is emitted per
  saturated window so operators know the gap is intentional.
- **Byte-bounded FIFO retry sender:**
  - Batches are grouped by `kubescape.event.family` and split below
    `maxExportRequestBytes = 4 MiB - 64 KiB` (uncompressed protobuf size,
    respecting standard OTLP gRPC 4 MiB limits). Grouping requests per family
    ensures OTLP's batch-level `PartialSuccess.RejectedLogRecords` attributes
    cleanly to the affected `family` (with `family="mixed"` as a defensive
    fallback).
  - Each chunk is serialized once to `[]byte` and queued in a byte-bounded FIFO
    (`defaultExportBufferBytes = 64 MiB`), compressed with `gzip` by default.
    Each `exportJob` carries a sticky `hadAmbiguousAttempt` flag set on any
    transport, deadline, or `Unavailable` error where the collector may have
    persisted the request without returning an acknowledgment.
  - `inFlight = 2` worker goroutines send requests with `attemptTimeout = 5s`
    and full-jitter exponential backoff (`1s` to `30s`) up to `giveUp = 5m`.
  - gRPC `ConnectParams.Backoff.MaxDelay` is capped at `10s` so agents recover
    promptly after collector restarts.
  - When a new job exceeds `bufferBytes`, the **oldest** queued job(s) are
    evicted (`buffer_evicted`, or `export_unconfirmed` if `hadAmbiguousAttempt`
    is already set) to retain the most recent forensic events.
  - **Sticky uncertainty across retries:** Once `hadAmbiguousAttempt` is set on
    a job, unless a later attempt receives explicit collector confirmation,
    **every** terminal failure—including a subsequent permanent error such as
    `PermissionDenied`, `giveUp` exhaustion, or shutdown timeout—must classify
    the unaccepted records as `export_unconfirmed` (`delivery_unknown`) rather
    than `export_failed_permanent` or `shutdown_dropped`.
  - **OTLP partial-success settlement:** For a batch of `N` records returning
    `PartialSuccess` with `R` rejections (clamped to `[0, N]`), retries stop:
    `N - R` records are acknowledged (`events_exported.total`), and the `R`
    rejected records are classified as `export_unconfirmed` (`delivery_unknown`)
    when `hadAmbiguousAttempt == true` (because an earlier timed-out attempt may
    already have persisted them), or as `collector_rejected` (`definitively_dropped`)
    when `hadAmbiguousAttempt == false`.
  - Permanent errors (`InvalidArgument`, `Unauthenticated`, `PermissionDenied`,
    `Unimplemented`) on a job with `hadAmbiguousAttempt == false` fail fast as
    `export_failed_permanent`.

### 6.5 Ownership & graceful shutdown

`Exporter.Stop()` enforces deterministic teardown:
1. Acquire intake mutex, set `stopped = true`, and close the intake channel.
2. Cancel the background ticker/wait loop, drain remaining intake items, flush
   the network summarizer and any attribution records that resolve immediately,
   and drop any remaining unresolved `attributionBuffer` records (counting them
   under `shutdown_dropped`).
3. Ask the retry sender to stop backoff sleeps and attempt one final flush within
   a bounded grace window (`shutdownGrace = 2s`), then cancel its context and
   `Wait()` for all sender and exporter goroutines (`sync.WaitGroup`). Any
   queued `exportJob`s still unsent when `shutdownGrace` expires are settled as
   `shutdown_dropped` if `hadAmbiguousAttempt == false`, or `export_unconfirmed`
   if `hadAmbiguousAttempt == true`.
4. Close the gRPC `ClientConn` and clear caches.

---

## 7. Security, Privacy & Redaction

- **Transport security & auth:**
  - `https://` and `grpcs://` endpoints enforce TLS; optional `tls.caFile`,
    `tls.certFile`, `tls.keyFile` support private CAs and mTLS.
  - Plaintext `http://` / `grpc://` / `host:port` is permitted **only** for
    unauthenticated in-cluster DaemonSet-to-local-Collector communication; when
    `headersSecretRef` or auth headers are configured, TLS (`https://` /
    `grpcs://`) is required unless `allowInsecureHeaders: true` is explicitly
    set.
  - Generic headers (e.g., `Authorization: Bearer ...` or custom header pairs)
    are injected from Kubernetes `Secret`-backed env vars or files—never
    hardcoded in `config.json` or logged.
- **Privacy-by-default redaction (enabled by default, configurable opt-out):**
  - **Command-line (`argv`) & process-lineage safety:** Mask values following
    sensitive flags (`--password`, `--token`, `--secret`, `--api-key`, `-p`,
    etc.), `KEY=VALUE` assignments for secret-named keys, bearer/JWT tokens, and
    `user:pass@host` credentials embedded in URLs. Because `node-agent`'s
    `ProcessTree` (`pkg/processtree/conversion/convert.go`,
    `pkg/processtree/container/container_processtree.go`) joins raw arguments
    into `Cmdline` and propagates them to every ancestor node, `kubescape.process.lineage`
    must serialize an **explicit field allowlist** (`pid`, `ppid`, `comm`, `path`,
    `uid`, `gid`, `upper_layer`) and **omit `Cmdline` at every tree depth** so
    neither child nor ancestor credentials leak.
  - **HTTP redaction (when `http` family is enabled):** Mask sensitive auth
    headers (`Authorization`, `Cookie`, `Set-Cookie`, `X-API-Key`,
    `Proxy-Authorization`) to `scheme + last 4 characters` plus a
    non-reversible SHA-256 correlation fingerprint (so analysts can correlate
    reused credentials across workloads without exporting raw secrets)—and
    for secrets of length `<= 4`, omit the trailing suffix completely
    (`scheme + [REDACTED]` + fingerprint) so a short token is never exported in
    full. Redact secret-named URL query parameters (`token`, `key`, `secret`,
    `signature`, `AWSAccessKeyId`, etc.).
- **Fail-safe degradation:** A malformed CEL override or redaction edge case
  logs a warning and degrades cleanly (fail-open for CEL filter compilation so a
  bad predicate never silently drops an entire stream; never panic or crash the
  `node-agent` DaemonSet).

---

## 8. Configuration & User Experience (Layered)

### Layer 1 — Phase 1: Static `config.json` & Helm `values.yaml`

Disabled by default (`runtimeObservability.enabled: false`). Operators enable it
in Helm values with explicit endpoint, event families, and budgets:

```yaml
runtimeObservability:
  enabled: false
  endpoint: "otel-collector.monitoring.svc:4317" # grpc://, grpcs://, https://, or host:port
  compression: "gzip"                            # gzip | none
  headersSecretRef: ""                           # optional K8s Secret for auth headers
  families:
    process: true                                # exec, exit
    file: true                                   # open (CEL-filtered), symlink, hardlink
    network: true                                # network
    dns: true                                    # dns
    http: false                                  # http (opt-in)
    security: false                              # capabilities, ptrace, kmod, unshare, bpf, iouring, ssh, syscall (CEL-filtered)
  filters:
    fileOpenCEL: ""                              # overrides default sensitive-path CEL predicate
    syscallCEL: ""                               # overrides default privileged-syscall CEL predicate
    disableDefaultFilters: false
  scope:
    includeNamespaces: []                        # empty = all non-excluded namespaces
    excludeNamespaces: ["kube-system"]
    includeHost: false
  redaction:
    enabled: true
    extraSensitiveFlags: []
  limits:
    intakeChannelSize: 4096
    intakeMaxBytes: 16777216                     # 16 MiB
    exportBufferBytes: 67108864                  # 64 MiB
    exportGiveUpSeconds: 300                     # 5m
    maxBytesPerMinute: 0                         # 0 = unlimited
    networkSummaryWindow: "10s"                  # 0s = emit every raw connection
    networkSummaryMaxBytes: 8388608              # 8 MiB retained-byte flush cap
  derivedMetrics:
    enabled: false                               # Tier 2 low-cardinality workload counters
```

**Reference OpenTelemetry Collector pipeline** (complete runnable config routing
per-record by `kubescape.event.family`):

```yaml
receivers:
  otlp:
    protocols:
      grpc:
        endpoint: 0.0.0.0:4317

connectors:
  routing:
    default_pipelines: [logs/other]
    table:
      - context: log
        condition: log.attributes["kubescape.event.family"] == "process"
        pipelines: [logs/process]
      - context: log
        condition: log.attributes["kubescape.event.family"] == "network"
        pipelines: [logs/network]
      - context: log
        condition: log.attributes["kubescape.event.family"] == "file"
        pipelines: [logs/file]
      - context: log
        condition: log.attributes["kubescape.event.family"] == "dns"
        pipelines: [logs/dns]

exporters:
  debug:
    verbosity: basic
  otlp/backend:
    endpoint: backend-collector.monitoring.svc:4317
    tls:
      insecure: true

service:
  pipelines:
    logs/in:
      receivers: [otlp]
      exporters: [routing]
    logs/process:
      receivers: [routing]
      exporters: [otlp/backend]
    logs/network:
      receivers: [routing]
      exporters: [otlp/backend]
    logs/file:
      receivers: [routing]
      exporters: [otlp/backend]
    logs/dns:
      receivers: [routing]
      exporters: [otlp/backend]
    logs/other:
      receivers: [routing]
      exporters: [otlp/backend, debug] # forwards opt-in http/security/custom families
```

### Layer 2 — Phase 2: Dynamic Scoping for On-Demand Forensics

Once Phase 1 is stable, users often want **zero-restart forensic capture** on a
specific workload (for example, turning on raw unfiltered `open` and `security`
events for one suspicious pod for 30 minutes without flooding the cluster):

1. **Pod / Namespace Label Opt-In & Immediate Revocation:**
   - Optional `scope.requireLabel: "kubescape.io/runtime-observability"` mode
     (default `"true"` value match).
   - **Positive-only verdict cache with watch-driven invalidation:** Because
     Kubernetes pod labels can lag container creation, `ScopeGate` caches only
     enrolled (`true`) decisions (`{ScopeDecision, PolicyVersion, ExpiresAt}`)
     in a bounded map, never caching `false` on a newly started pod whose labels
     have not yet arrived. To ensure label removal revokes capture promptly,
     `ScopeGate` subscribes to Pod and Namespace update/delete events from
     `K8sObjectCache` / informer callbacks and **immediately evicts** affected
     container entries whenever a pod or namespace label changes or a container
     stops.
2. **Dynamic Policy CRDs (`RuntimeObservabilityPolicy` / `ClusterRuntimeObservabilityPolicy`):**
   - Follows the RBAC-aligned namespaced/cluster-scoped precedence pattern from
     Kubescape's scoped runtime rules proposal (`ClusterRuntimeObservabilityPolicy`
     takes cluster-wide precedence; `RuntimeObservabilityPolicy` scopes to its
     own namespace).
   - Supports pod/namespace `matchLabels` selectors, per-policy family overrides,
     `disableDefaultFilters: true` for temporary full-fidelity capture, and an
     optional `spec.expiresAt` timestamp.
   - **Snapshot consistency, omitted expiry & re-evaluation of overlapping policies:**
     `ScopeGate.Evaluate` returns one immutable `ScopeDecision` per event that
     both the scope check and the CEL volume filter consume together. An omitted
     `spec.expiresAt` yields a zero `time.Time`, which is treated as
     **unbounded (never expires)**. On **every** evaluation—including cache
     hits—`ScopeGate` checks `decision.ExpiresAt.IsZero() || now.Before(decision.ExpiresAt)`
     and verifies `decision.PolicyVersion` against the active policy generation.
     When a cached winning policy expires (for example, a temporary
     `ClusterRuntimeObservabilityPolicy` overriding a permanent namespaced
     `RuntimeObservabilityPolicy`), `ScopeGate` treats the cached entry as stale
     and **recomputes precedence across all remaining matching policies** before
     falling back to static defaults, even when no Kubernetes watch event
     arrives, backed by a periodic sweep that evicts expired entries.
   - Watched via the existing `pkg/watcher/dynamicwatcher` machinery and applied
     atomically inside `ScopeGate`—no `node-agent` restart and no changes to
     kernel `gadget_mntns_filter_map`.
3. **Dynamic Tracer Activation for Late-Enabled Families:**
   - Because `TracerManager.StartAllTracers` (`pkg/containerwatcher/v2/tracer_manager.go`)
     currently skips tracers whose `IsEnabled(cfg)` was `false` at startup,
     Phase 2 adds two complementary mechanisms:
     - **Dynamic tracer reconciliation (`TracerManager.EnsureTracerStarted`):**
       When a dynamic policy enables a previously inactive family (for example,
       `http` or `security`), `ScopeGate` triggers `EnsureTracerStarted`
       serialized through a single-flight loader (preserving staggered eBPF
       startup memory behavior and honoring `D*` disable kill switches).
     - **Optional static pre-activation (`scope.preactivateFamilies`):**
       Deployments that prefer immutable kernel probe sets at boot can list
       families to pre-attach in `TracerManager` while keeping userspace
       `ScopeGate` closed until a label or policy matches.

---

## 9. Phased Implementation Plan & Contributor Task Breakdown

The work is structured into four milestones. **Phase 0 — Independent
Observability Prerequisites** (Inspektor Gadget metrics/log bridges, alert
exporter delivery metrics, and `NetworkStream` HTTP transport injection) can land
ahead of or in parallel with this proposal since they fix existing OSS telemetry
gaps with immediate callers.

Within Milestone 1 and Milestone 2, maintainers upstream the hardened low-level
primitives (`RO-2a`, `RO-4`, `RO-5`, `RO-7`, `RO-8`), while the per-family
extractors, `argv` redaction, OTLP encoding, packaging, and tests are split into
self-contained, parallelizable tasks—including multiple **`Good First Issue`**
entries ready for junior contributors.

### Milestone 1 — Foundations & Pure Components (Parallelizable)

| ID | Task | Difficulty | Target Package | Dependencies | Acceptance Criteria |
|---|---|---|---|---|---|
| **RO-1** | Config structs, validation, and `NeedsEventType` helper | Good First Issue | `pkg/config/` | None | Add `RuntimeObservabilityConfig` to `pkg/config/config.go` (default `Enabled: false`); validate endpoint scheme, duration bounds, and buffer minimums; add unit tests covering defaults, validation errors, and `NeedsEventType`. |
| **RO-2a** | HTTP header & query redactor with correlation fingerprint | Maintainer Foundation | `pkg/runtimeobservability/redact/` | None | Pure `RedactHTTP(headers, rawQuery)` masking auth headers to `scheme + last 4 + SHA-256 fingerprint` (omitting suffix when length `<= 4`) and scrubbing secret query params; table-driven unit tests asserting raw secrets never appear in output. |
| **RO-2b** | Command-line (`argv`) secret & URL-credential redactor | Good First Issue | `pkg/runtimeobservability/redact/` | None | Pure `RedactArgs([]string, extraFlags)` masking secret flags, `KEY=VALUE` secrets, bearer/JWTs, and `user:pass@host` URLs; table-driven unit tests including edge cases and no-op opt-out mode. |
| **RO-3a** | Process family extractors (`exec`, `exit`) | Good First Issue | `pkg/runtimeobservability/extract/` | RO-2b | Pure functions mapping `exec` and `exit` (`utils.K8sEvent`) into owned structs with allowlisted `ProcessTree` lineage (`pid`, `ppid`, `comm`, `path`, `uid`, `gid`, `upper_layer`, depth-capped, omitting `Cmdline` at every depth); unit tests covering full encoded `exec` records with distinct parent and child secrets asserting neither leaks. |
| **RO-3b** | File family extractors (`open`, `symlink`, `hardlink`) | Good First Issue | `pkg/runtimeobservability/extract/` | None | Pure functions mapping `open`, `symlink`, and `hardlink` into owned structs plus a sensitive-path classifier; unit tests covering nil/empty fields and link target paths. |
| **RO-3c** | Network, DNS & HTTP family extractors | Good First Issue | `pkg/runtimeobservability/extract/` | None | Pure functions deep-copying `network`, `dns`, and `http` events into owned structs; unit tests covering IPv4/IPv6, DNS answers slice copy, and HTTP header/query redaction. |
| **RO-3d** | Security family extractors (`capabilities`, `ptrace`, `kmod`, `unshare`, `bpf`, `iouring`, `ssh`, `syscall`) | Good First Issue | `pkg/runtimeobservability/extract/` | None | Pure functions mapping all 8 security-family event types into owned structs; unit tests for every event type including optional/empty fields. |
| **RO-4** | Windowed `network` connection summarizer | Maintainer Foundation | `pkg/runtimeobservability/summarizer/` | None | Single-goroutine `NetSummarizer` folding connections by 11-tuple key within `[1s, 10m]` window, enforcing both `maxKeys = 10000` and `maxSummaryBytes = 8 MiB` early flushes plus `maxCount` overflow; deterministic clock-injected unit tests including long distinct `exePath` strings. |
| **RO-5** | Per-node fixed-window byte rate limiter | Maintainer Foundation | `pkg/runtimeobservability/ratelimit/` | None | Single-goroutine `ByteLimiter` enforcing `maxBytesPerMinute`, returning a `Saturation` marker at most once per saturated window (`0` = unlimited); clock-injected unit tests. |
| **RO-6** | OTLP `RecordEncoder`, per-family protobuf builder & 4 MiB chunker | Intermediate | `pkg/runtimeobservability/otlp/` | RO-3a..RO-3d | Define `RecordEncoder` interface + default OTel SemConv encoder grouping `collogspb.ExportLogsServiceRequest` batches by `kubescape.event.family` under `4 MiB - 64 KiB`, handling single-record `too_large` drops and UUIDv4 `log.record.uid`; unit tests verifying protobuf encoding, per-family batching, uint64 string formatting, and chunk boundaries. |

### Milestone 2 — Pipeline, Retry Sender & `ContainerWatcher` Integration

| ID | Task | Difficulty | Target Package | Dependencies | Acceptance Criteria |
|---|---|---|---|---|---|
| **RO-7** | Dedicated CEL volume filter (`open` & `syscall`) | Maintainer Foundation | `pkg/runtimeobservability/` | RO-1 | Instantiate dedicated `nacel.NewCEL` engine with default `open` and `syscall` keep predicates; validate predicates at startup with probe events so invalid expressions fail open with a warning instead of dropping streams; unit tests for compile-fail, eval-error fail-open, and override expressions. |
| **RO-8** | Byte-bounded FIFO OTLP retry sender & import-boundary tests | Maintainer Foundation | `pkg/runtimeobservability/sender/` | RO-6 | Implement `ExportSender` with `[]byte` jobs (`NoRetry`, `OnDrop func()`, sticky `hadAmbiguousAttempt`), `64 MiB` cap, oldest-eviction, `inFlight = 2`, `5s` attempt timeout, full-jitter backoff (`1s`–`30s`), `10s` gRPC `ConnectParams` cap, `export_failed_permanent` vs `export_unconfirmed` vs never-sent `shutdown_dropped`, `PartialSuccess` handling (`N - R` acknowledged, `R` classified as `collector_rejected` when `hadAmbiguousAttempt == false` or `export_unconfirmed` when `hadAmbiguousAttempt == true`, with no further retry), and `2s` graceful shutdown drain; unit tests using mock `LogsServiceServer` covering outages, two-attempt timeout-then-`PermissionDenied` sticky ambiguity, both first-attempt and post-timeout `PartialSuccess` paths (asserting no further retry), never-sent shutdown drops, eviction order, `NoRetry`/`OnDrop`, `-race`, and an import-boundary test pinning `sender`, `ratelimit`, `summarizer`, and `redact` free of `containerwatcher`/eBPF/k8s imports. |
| **RO-9** | Sticky PodUID & bounded async attribution buffer | Advanced | `pkg/runtimeobservability/` | RO-3a..RO-3d | Implement `ContainerCallback` sticky `PodUID` LRU (`16384` cap), host/standalone immediate bypass, and `4096`-record / `16 MiB` / `30s` TTL attribution buffer with `Pod.UID` + `podContainsContainer` reuse checks; unit tests covering pod-name reuse, expired TTL drops, and byte-cap drops. |
| **RO-10** | Exporter orchestrator, intake byte bounds, extension wiring & drop ledger | Intermediate | `pkg/runtimeobservability/` | RO-1..RO-9 | Wire `EnrichedEventReceiver` + `ContainerReceiver` + `ScopeGate` + `RecordEncoder` + `ExtractorRegistry` + `SubmitLogRecord` + byte-bounded intake (`4096` / `16 MiB`) + exporter goroutine + `Stop()` (`wg.Wait()`) + Tier 1 drop-ledger metrics (`node_agent.runtime_obs.*`) + 1m summary log; end-to-end in-process OTLP collector tests verifying sender-side exact conservation (including shutdown with unresolved attribution and never-sent queued jobs), independent receiver UID uniqueness (including ack-withheld timeout scenarios), stalled-consumer large-record intake limits, and custom encoder/extractor registration. |
| **RO-11** | `ContainerWatcher`, `TracerIsEnabled` & `cmd/main.go` wiring | Intermediate | `pkg/containerwatcher/v2/`, `cmd/` | RO-1, RO-10 | Decouple tracer `IsEnabled` via `NeedsEventType` (respecting `D*` flags), add `ExitEventType` to `EventHandlerFactory.handlers`, register `runtimeobservability` on `thirdPartyEventReceivers` + `ContainerWatcher.RegisterContainerReceiver`, and call `Stop()` on shutdown. |

### Milestone 3 — Packaging, Docs & Verification

| ID | Task | Difficulty | Target Package / Repo | Dependencies | Acceptance Criteria |
|---|---|---|---|---|---|
| **RO-12** | Helm chart values, Secret mount & docs | Good First Issue | `kubescape/helm-charts`, `kubescape/node-agent/docs/` | RO-11 | Expose `runtimeObservability.*` in Helm `values.yaml` and ConfigMap/DaemonSet templates (disabled by default), add optional `Secret` env injection, and document collector routing + attribute reference. |
| **RO-13** | Component test, Collector config validation & load/drop-regression check | Intermediate | `pkg/runtimeobservability/`, `tests/` | RO-11 | Add component/integration test running `node-agent` against an in-process OTLP collector, validate the reference Collector routing config with two families sharing one `ResourceLogs` batch and verify backend delivery for every enabled family (`process`, `file`, `network`, `dns`, and opt-in `http`/`security`), and verify under sustained event load that enabling `runtimeObservability` adds zero regressions to `EbpfEventsDroppedAsOf()` or detection latency. |

### Milestone 4 — Dynamic Scoping & Derived Metrics (Phase 2)

| ID | Task | Difficulty | Target Package | Dependencies | Acceptance Criteria |
|---|---|---|---|---|---|
| **RO-14** | Userspace label scope gate (positive-only cache & watch invalidation) | Good First Issue | `pkg/runtimeobservability/` | RO-10 | Implement `ScopeGate.Evaluate` returning immutable `ScopeDecision`, supporting namespace allow/deny lists and `kubescape.io/runtime-observability` pod/namespace label matching with positive-only caching + immediate Pod/Namespace update invalidation + `RemoveContainer` eviction; unit tests for startup label lag and label removal on a running pod with `runtimeDetectionEnabled: false`. |
| **RO-15** | `RuntimeObservabilityPolicy` CRDs & dynamic tracer reconciliation | Advanced | `kubescape/storage`, `pkg/watcher/`, `pkg/containerwatcher/v2/`, `pkg/runtimeobservability/` | RO-14 | Define `RuntimeObservabilityPolicy` / `ClusterRuntimeObservabilityPolicy` CRD schemas (`selector`, `families`, `filters`, optional `expiresAt`), wire `dynamicwatcher` updates + per-evaluation `ScopeDecision` snapshot & zero-safe wall-clock expiry re-evaluation (even on cache hits) + `TracerManager.EnsureTracerStarted` (and `scope.preactivateFamilies`); tests for enrollment, label/policy revocation, two-pod ordinary `open` filtering where only the enrolled pod exports and its next event after `expiresAt` is filtered even on a cache hit, and overlapping-policy precedence where an expired temporary cluster policy falls back to a permanent namespaced policy without a watch event. |
| **RO-16** | Opt-in Tier 2 derived workload metrics | Good First Issue | `pkg/runtimeobservability/` | RO-10 | Add `node_agent.runtime_obs.workload_events.total{k8s.namespace.name,kubescape.event.family}` gated behind `derivedMetrics.enabled` with tests asserting no high-cardinality attributes are attached. |

---

## 10. Verification Strategy & Resource Budgets

### Verification plan

1. **Unit & race suite (`CGO_ENABLED=1 go test -race ./pkg/runtimeobservability/...`):**
   - Every extractor (including parent+child secret lineage isolation), redactor
     pattern, CEL filter fail-open path, stalled-consumer large-record intake
     byte limit, network summarizer window/cap flush, rate limiter saturation
     transition, sender retry/eviction/partial-acknowledgment, pod-UID reuse
     guard, and dynamic enrollment/revocation/expiry.
2. **In-process OTLP collector integration test (sender conservation + independent receiver uniqueness):**
   - Start a local gRPC `LogsServiceServer` that deduplicates retried deliveries
     by `log.record.uid` (`unique_received`), feed synthetic `EnrichedEvent`s
     across all families (including repeated connections folded by the network
     summarizer), trigger collector outage + recovery + shutdown, and assert
     two independent invariants:
     - **Sender-side exact conservation (disjoint outcomes):**
       `acknowledged + definitively_dropped + delivery_unknown + network_folded + filtered + gated == submitted`,
       where `acknowledged` = `events_exported.total`, `delivery_unknown` =
       `events_dropped.total{reason="export_unconfirmed"}`, and `definitively_dropped`
       sums all non-ambiguous drop reasons (`intake_full`, `intake_bytes_limit`,
       `attribution_limit`, `attribution_expired`, `rate_capped`, `buffer_evicted`,
       `too_large`, `collector_rejected`, `export_failed_permanent`,
       `shutdown_dropped`).
     - **Receiver-side uniqueness:** `unique_received <= acknowledged + delivery_unknown`,
       with zero duplicate UIDs post-dedup.
   - Include dedicated tests for:
     - **Ambiguous delivery:** mock collector persists a request and withholds
       every acknowledgment until `giveUp`, verifying the batch counts under
       `delivery_unknown` without double-counting against `unique_received`.
     - **Two-attempt ambiguous-then-permanent failure:** attempt 1 persists and
       times out, then attempt 2 returns `PermissionDenied`; verify sticky
       `hadAmbiguousAttempt` keeps the batch under `export_unconfirmed`
       (`delivery_unknown`) rather than `export_failed_permanent`.
     - **Partial success after lost acknowledgment:** attempt 1 persists both
       records in a 2-record batch and times out, then attempt 2 returns
       `PartialSuccess` accepting 1 and rejecting 1; verify retries stop, 1 is
       acknowledged, 1 is classified as `export_unconfirmed` (not
       `collector_rejected`), and `unique_received <= acknowledged + delivery_unknown`
       holds (`2 <= 1 + 1`).
     - **Shutdown with pending work:** call `Stop()` while unresolved
       attribution records and never-sent queued jobs remain past
       `shutdownGrace`, verifying they count as `shutdown_dropped` so the
       sender-side conservation equation balances.
3. **Full-agent load & drop-regression check:**
   - Run the existing sustained eBPF load benchmark in `pkg/containerwatcher/v2`
     with `runtimeObservability.enabled=false` (confirming 0 overhead) and
     `enabled=true` against a local collector (confirming `EventHandlerFactory`
     worker latency and `EbpfEventsDroppedAsOf()` stay within baseline).

### Resource budgets (defaults)

| Component | Default Bound | Worst-Case Impact |
|---|---|---|
| Disabled (`enabled: false`) | No goroutines, no extra tracers, no buffers | `0 B` heap, `0%` CPU |
| Intake channel | `4,096` records, `16 MiB` retained byte cap (`intakeMaxBytes`) | `<= 16 MiB` |
| Attribution buffer | `4,096` records, `16 MiB` payload cap, `30s` TTL | `<= 16 MiB` |
| Sticky PodUID LRU | `16,384` container IDs | `~2 MiB` |
| Network summarizer | `10,000` active 11-tuple keys, `8 MiB` retained-byte flush cap (`networkSummaryMaxBytes`) | `<= 8 MiB` |
| Export retry queue | `64 MiB` serialized protobuf bytes | `<= 64 MiB` (evicts oldest) |

---

## 11. Open Questions for Maintainer Review

1. **Attribute naming — OTel SemConv + `kubescape.*` vs. OCSF:** This proposal
   uses OpenTelemetry Semantic Conventions with a small `kubescape.*` prefix
   for Kubernetes/forensic fields not yet standardized in OTel. Should we keep
   native OTel SemConv as the primary wire schema and leave OCSF translation to
   downstream collectors, or emit OCSF-aligned attribute names directly?
2. **Default enabled families:** Should Phase 1 enable `process`, `file`
   (CEL-filtered), `network`, and `dns` by default when `runtimeObservability.enabled=true`,
   leaving `http` and `security` opt-in—or require explicit family opt-in?
3. **Transport protocol in v1:** Is `OTLP/gRPC` sufficient for Phase 1 (covering
   OTel Collector, SigNoz, ClickHouse, Grafana Alloy, etc.), with `OTLP/HTTP`
   protobuf deferred to a follow-up task?
4. **Long-term overlap with `pkg/networkstream/v1/`:** Once OTLP `network` and
   `dns` streaming (with `networkSummaryWindow`) matures, should `NetworkStream`
   eventually migrate onto `pkg/runtimeobservability` or remain separate for
   existing SaaS consumers?
5. **Unifying gVisor `RuntimeObservation` records:** `pkg/otelsetup/runtime_start.go`
   currently emits gVisor `container_started`/`container_stopped` records on the
   self-telemetry logger. Should gVisor runtime events route into
   `pkg/runtimeobservability` in Phase 2 so forensic timelines share one stream?
6. **Phase 2 CRD API group & naming:** Does `RuntimeObservabilityPolicy` /
   `ClusterRuntimeObservabilityPolicy` fit under `kubescape.io/v1beta1`
   (matching `VEXSource` and scoped rules), or under `spdx.softwarecomposition.kubescape.io`?
