# Weave topology contract

This is the contract between the Weave services behind `weave-api`, the
Operator UI, and the future Agent/benchmark consumers. The live topology contract remains v1; history,
incidents, and the incident timeline are the v2 incident-replay contract.

## Runtime

Weave runs as four services in `weave-system`; [ADR-0006](adr/0006-weave-service-decomposition.md)
records the split. The browser and Agent contracts below are unchanged from the
single-process release, and `weave-api` is their only origin.

- `weave-live` follows `hubble-relay.kube-system.svc.cluster.local:80` over gRPC
  for L4, accepts OTLP HTTP/protobuf traces at `POST /v1/traces` from Grafana
  Beyla for HTTP L7, serves the live snapshot/SSE/reset, and pushes accepted
  observations to `weave-history`.
- `weave-history` owns DuckDB edge metrics and SQLite incidents, evidence, and
  recording gaps. It serves the incident and timeline resources.
- `weave-inventory` reads the Argo CD desired workload inventory for
  `target-app-local` through a read-only API token and serves lifecycle change
  events.
- `weave-api` serves the built UI from `/app/web/dist` and proxies the `/api/*`
  paths to the owning service.

All services watch one namespace, `weave`, and none calls the Kubernetes API;
Weave needs no Kubernetes RBAC. No service modifies the Target App, installs
Cilium policies, or inserts a proxy. `weave-history` and `weave-inventory` are
single-replica with `Recreate`, each on its own ReadWriteOnce PVC: `weave-data`
(SQLite + DuckDB) and `weave-inventory-data` (SQLite). Internal service
contracts are in [`weave-internal-api.md`](weave-internal-api.md).

## Topology semantics

**Node.** A logical workload observed in the watched namespace, or the single
`Source IP` endpoint. The ID is `workload:<namespace>/<workload>` for a
workload, and `source-ip` for the external entry.

**Edge.** One ordered `(source, target, destination port)` tuple. Replies are
discarded and folded into the request direction. Edge IDs are
`<source-id>-><target-id>:<port>`. An edge has L4 counters always, and may also
carry an `l7` object when a matching HTTP client span was observed.

**Protocol.** Inferred from Cilium's named-port label on the destination; falls
back to HTTPS for 443/8443, HTTP for common HTTP ports, and TCP otherwise.

**Connections.** Counted from non-reply TCP SYN observations. **Events** count
unique non-reply flows after deduplication. These are L4 observations, not
requests, bytes, latency, or HTTP status.

**Filtering.**

- Destination must be in the watched namespace.
- DNS/control-plane destinations are excluded with it.
- Replies are excluded.
- Same-workload traffic is excluded.
- `reserved:host` or `reserved:world` sources are accepted only when entering
  `frontend:443`; they become the aggregate `Source IP`.
- Host traffic to auth, catalog, orders, payment, external, or gateway is
  kubelet probe traffic and is dropped.
- Duplicate flow UUIDs are ignored.
- Only `FORWARDED` L3/L4 flows are eligible.

**Window.** Counters are cumulative from process start or the last reset. Each
edge also carries 60 activity buckets covering the five-minute window. A
reset clears both.

### HTTP L7 observations

L7 is observed by Grafana Beyla, a separate privileged eBPF DaemonSet. Beyla
does not sit in the Target App request path. It instruments only the `gateway`
Deployment. Gateway client spans cover Gateway → Auth/Catalog/Orders/Payment;
gateway server spans cover Frontend → Gateway. Weave accepts those spans and
attaches them to the already-observed L4 edge. A server span is accepted only
when its peer resolves to a watched workload, so kubelet probes are dropped.

- One accepted span is one completed request. `requests` and `responses` are
  therefore equal unless a future observer can record a request without a
  response.
- For a client span, the source workload comes from the span resource
  (`k8s.deployment.name`) and the target comes from the HTTP authority
  (`server.address`). For a server span, the resource is the target and the
  peer address resolves to the source workload. The L4 edge resolves an
  address or port when the span does not name the workload.
- `port` comes from `server.port`; `method`, path, status code, and client
  duration come from the span attributes.
- The route is method plus normalized path. Query strings, headers, and bodies
  are never stored. Dynamic path segments (UUIDs, numeric IDs, `pNNN` product
  IDs) normalize to `:id`; at most five routes are exposed, ordered by request
  count.
- Latency is **client-observed for four edges and server-observed for
  Frontend → Gateway**. `latency_source` is `client`, `server`, or `mixed`.
  It is not a Cilium proxy latency.
- Status classes are `2xx`, `3xx`, `4xx`, `5xx`, and `other`.
- Cumulative and five-minute values are separate. L4 events and L7 requests
  are never summed.

The Cilium L7 visibility policy was evaluated and rejected: its Envoy proxy
added a 15.5% weighted p95 regression. Do not reintroduce it as the L7 source.

## HTTP API

### `GET /api/topology`

Returns the full snapshot. Empty collections are `[]`, never `null`. Activity
arrays are shortened to five entries in this excerpt; the real arrays always
contain 60.

```json
{
  "generated_at": "2026-11-09T21:53:28Z",
  "started_at": "2026-11-09T21:52:50Z",
  "namespace": "weave",
  "window_seconds": 300,
  "nodes": [
    {
      "id": "workload:weave/gateway",
      "workload": "gateway",
      "name": "API Gateway",
      "kind": "Deployment",
      "namespace": "weave",
      "role": "hub",
      "pods": ["gateway-695dbf5dc9-xg8tc"],
      "ips": ["10.244.3.214"],
      "connections": 1481,
      "events": 7393,
      "first_seen": "2026-11-09T21:53:15Z",
      "last_seen": "2026-11-09T21:53:28Z"
    }
  ],
  "edges": [
    {
      "id": "workload:weave/frontend->workload:weave/gateway:8080",
      "source": "workload:weave/frontend",
      "target": "workload:weave/gateway",
      "protocol": "HTTP",
      "port": 8080,
      "connections": 1468,
      "events": 7340,
      "first_seen": "2026-11-09T21:53:15Z",
      "last_seen": "2026-11-09T21:53:28Z",
      "activity": [0, 0, 0, 12, 0],
      "l7": {
        "protocol": "HTTP",
        "latency_source": "server",
        "requests": 724,
        "responses": 724,
        "status": {"2xx": 724, "3xx": 0, "4xx": 0, "5xx": 0, "other": 0},
        "latency_ms": {"p50": 1.2, "p95": 4.4},
        "window": {
          "requests": 724,
          "responses": 724,
          "status": {"2xx": 724, "3xx": 0, "4xx": 0, "5xx": 0, "other": 0},
          "latency_ms": {"p50": 1.2, "p95": 4.4},
          "activity": [0, 0, 0, 12]
        },
        "routes": [
          {"method": "GET", "path": "/api/products/:id", "requests": 435, "responses": 435, "status": {"2xx": 435, "3xx": 0, "4xx": 0, "5xx": 0, "other": 0}}
        ],
        "first_seen": "2026-11-09T21:53:15Z",
        "last_seen": "2026-11-09T21:53:28Z"
      }
    }
  ],
  "activity": [0, 0, 0, 12, 0],
  "totals": {"nodes": 9, "edges": 8, "connections": 1491, "events": 7439, "l7_edges": 5, "l7_requests": 1573, "l7_responses": 1573},
  "hubble": {
    "connected": true,
    "last_flow_at": "2026-11-09T21:53:28Z",
    "observed_flows": 7439,
    "observed_l7_observations": 1573
  }
}
```

`activity` always has 60 entries. `last_error` is present when Relay has failed.

### `GET /api/stream`

Server-Sent Events. Sends `retry: 1500`, then `event: topology` with the same
snapshot payload every second. The browser reconnects automatically.

### `POST /api/reset`

Clears all topology state, including L7 observations, and restarts the
cumulative clock. Returns `{"status":"reset"}`. It does not reset the Target
App; that is the Simulator's `/admin/reset` path.

### `POST /v1/traces`

OTLP HTTP/protobuf trace receiver for Beyla, served by `weave-live`. It reads only client spans in
the watched namespace, keeps their HTTP method, normalized path, status,
duration, source Deployment, and destination service/port, and discards
headers, query strings, and bodies. It returns an empty OTLP export response
with HTTP 200. Malformed payloads return 400; oversized payloads return 413.

### `GET /api/health` and `GET /health`

`GET /health` is the local process probe on every service and always returns
HTTP 200 while that process is alive. `GET /api/health` is served by
`weave-api` only and aggregates the three backends with a one-second timeout:

```json
{
  "status": "degraded",
  "hubble_connected": true,
  "observed_flows": 7439,
  "recording_gaps": 1,
  "dropped_observations": 4,
  "gap_active": false,
  "dependencies": {"live": "ok", "history": "unavailable", "inventory": "ok"}
}
```

`status` is `degraded` when any dependency is unavailable or degraded. The
legacy fields `hubble_connected` and `observed_flows` are preserved. A history
outage does not stop the live topology; it produces recording gaps reported by
`weave-live`. Liveness probes never depend on another service. When history
reports detection status, the aggregate adds `detection_enabled`,
`rules_loaded`, `rule_pack_version`, `alerts_created`, `incidents_created`,
`detection_suppressed_gaps`, `detection_evaluations`, and
`last_detection_evaluation`.

### `POST /api/incidents`

Request:

```json
{"start":"2026-11-14T09:30:00Z","end":"2026-11-14T09:32:00Z","symptom":"Catalog returns 500","scope":"gateway->catalog"}
```

Creates an Incident, computes the evidence snapshot, stores it in SQLite, and
returns the Incident with HTTP 201.

### `GET /api/incidents`

Returns incidents newest first. `?limit=` defaults to 50, maximum 200.

### `GET /api/incidents/{id}`

Returns one Incident including its materialized evidence. Unknown id returns
404.

### `PATCH /api/incidents/{id}`

Accepts any subset of `{"status":"open|closed","notes":"..."}`. Returns the
updated Incident.

### `POST /api/incidents/{id}/recompute`

Recomputes evidence from the stored window and returns the updated Incident.
This is the normal action after history is backfilled.

### Detected incidents and Alerts

SLA-driven detection runs inside `weave-history`. A sustained breach of a
declared SLA rule creates an Alert and, for the first Alert of a group, an
incident with `origin` `detection`. Manual incidents omit `origin` and
`trigger`; their JSON shape and evidence are unchanged.

```json
{
  "origin": "detection",
  "trigger": {
    "rule_id": "catalog-products-5xx",
    "rule_version": "target-app-v1",
    "scope": {"kind": "route", "method": "GET", "path": "/api/products"},
    "metric": "error_rate_5xx",
    "observed": 1.0,
    "threshold": 0.01,
    "breach_bucket": "2026-11-15T14:04:50Z",
    "detected_at": "2026-11-15T14:05:17Z"
  }
}
```

`GET /api/incidents/{id}/alerts` returns the Alerts grouped into the incident.
An empty list is `{"alerts":[]}`; an unknown incident returns 404.

### `GET /api/metrics/edges` and `GET /api/metrics/routes`

Range queries over the persisted edge and route buckets, used by the Agent
tools and the benchmark. `from` and `to` are RFC3339 and required; `bucket` is
`5s` (default) or `1m` for edges, and `5s` for routes. Filters are additive
`edge_id`, `method`, and `path` query parameters. Responses are
`{"bucket_seconds":5,"from":"...","to":"...","rows":[...]}`; rows are `[]`
when empty, never `null`. Invalid timestamps, `from >= to`, an unknown bucket,
or route bucket `1m` return 400.

### `GET /api/incidents/{id}/timeline`

Returns:

```json
{
  "window": {"start":"2026-11-14T10:11:35Z","end":"2026-11-14T10:13:35Z"},
  "context": {"start":"2026-11-14T09:56:35Z","end":"2026-11-14T10:13:35Z"},
  "bucket_seconds": 5,
  "suspect_edges": ["workload:weave/gateway->workload:weave/catalog:8082"],
  "frames": [
    {"at":"...","edges":[{"edge_id":"...","requests":12,"status_4xx":0,"status_5xx":0,"error_rate":0,"p95_ms":2.4,"anomaly":false}]},
    {"at":"...","edges":[{"edge_id":"...","requests":12,"status_4xx":0,"status_5xx":10,"error_rate":0.833,"p95_ms":2.4,"anomaly":true}]}
  ]
}
```

`window` is the incident's own window and marks the transition point in the
playback. `context` is the full frame span: the incident's 15-minute baseline
through the incident window end. The frames start at `context.start`, so the UI
can show the system working before the incident and then the affected period.
The UI scrubs these frames. It does not query `GET /api/topology?at=...`; that
historical full-graph resource remains deferred.

The response also carries a top-level `gaps` array of recording intervals:

```json
"gaps": [{"from":"2026-11-14T10:09:12Z","to":"2026-11-14T10:09:41Z"}]
```

A gap is not zero traffic; it means observations were not recorded. The UI labels
it as missing recording.

### `GET /api/changes?from=&to=&limit=`

Returns lifecycle change events in the interval, newest first. `from` and `to`
are RFC3339; default is the last 24 hours. Each event carries `source`
(`declared`, `live`, `observed`), `type`, `workload`, `kind`, and `details`.
Change Events are not L4 Events.

### `GET /api/declared`

Returns the declared facts for each workload and the Git revision that declares
them. This is desired state, not observed traffic. The UI reads it once and
joins it onto observed nodes by `name`. A workload outside the declared build
layout (for example a third-party image) has an empty `source_path`; the UI
shows the image and no link rather than inventing a path.

```json
{
  "reconciled": "2026-11-15T19:56:58Z",
  "source": {
    "repo_url": "https://github.com/example/app.git",
    "path": "deploy/charts/app",
    "target_revision": "main",
    "revision": "87b48eb00a6d7e1705dd2c841719e1e9bb91a219"
  },
  "workloads": [
    {
      "name": "catalog",
      "kind": "Deployment",
      "image": "app:dev",
      "command": "/app/catalog",
      "source_path": "services/app/cmd/catalog",
      "live": true
    }
  ]
}
```

`source.revision` is the revision Argo CD last compared or synced; it is empty
when Argo does not report one. `source_path` is a declared fact from the build
layout, never an inference from traffic. Updates once per reconcile interval
(30s); the endpoint reports stale data rather than failing when Argo is
unreachable.

## Configuration

Each service reads only its own variables; the chart sets them.

| Service | Environment | Default | Meaning |
| --- | --- | --- | --- |
| `weave-live` | `LISTEN_ADDR` | `:8080` | HTTP listen address |
| | `HUBBLE_RELAY_ADDR` | `hubble-relay.kube-system.svc.cluster.local:80` | Relay gRPC target |
| | `WATCH_NAMESPACE` | `weave` | Observed namespace |
| | `WINDOW` | `5m` | Activity window, 1m–1h |
| | `HISTORY_URL` | empty | Observation-feed target; empty disables the feed |
| `weave-history` | `LISTEN_ADDR` | `:8080` | HTTP listen address |
| | `WATCH_NAMESPACE` | `weave` | Namespace folded into edge IDs |
| | `DATA_DIR` | `/data` | SQLite and DuckDB directory |
| | `FLUSH_GRACE` | `15s` | Delay before a bucket is flushed |
| | `SLA_RULES_FILE` | empty | SLA rule pack; empty disables detection |
| | `DETECTION_INTERVAL` | `5s` | Rule evaluation cadence |
| | `BASELINE_MINUTES` | `15` | Evidence baseline for new incidents |
| | `GROUPING_WINDOW` | `2m` | Window for joining Alerts into one Incident |
| | `COOLDOWN` | `5m` | Suppression window after a detected Incident closes |
| `weave-inventory` | `LISTEN_ADDR` | `:8080` | HTTP listen address |
| | `WATCH_NAMESPACE` | `weave` | Namespace used to filter declared workloads |
| | `DATA_DIR` | `/data` | SQLite directory |
| | `LIVE_URL` | `http://weave-live:8080` | Observed-workload feed target |
| | `ARGOCD_URL` | empty | Base URL of the Argo CD API |
| | `ARGOCD_TOKEN` | empty | Read-only Argo API token |
| | `ARGOCD_APP` | `target-app-local` | Argo Application to read |
| | `ARGOCD_NAMESPACE` | `weave` | Namespace used to filter declared workloads |
| `weave-api` | `LISTEN_ADDR` | `:8080` | HTTP listen address |
| | `WEB_DIR` | `web/dist` | Built UI directory |
| | `LIVE_URL` | `http://weave-live:8080` | Live backend |
| | `HISTORY_URL` | `http://weave-history:8080` | Incident backend |
| | `INVENTORY_URL` | `http://weave-inventory:8080` | Change-event backend |

## UI contract

- Two workspaces, selected in the top bar: `Topology` and `Incidents`. The
  incident workspace is deep-linkable with `?view=incidents`.
- A node or edge click opens the inspector. The inspector shows only fields
  present in the snapshot.
- Live edge titles show `protocol · port` and, for HTTP edges, the error rate.
  They do not show L4/L7 jargon.
- The live flow heatmap is the five-minute Activity Window; its expanded state
  shows window total, peak bucket, average, and active buckets.
- An incident shows its symptom/window/status, a scrub timeline that starts
  with the baseline and marks the incident transition, a suspect graph with
  per-frame error rates and quantities, evidence, onset, changes, notes, and
  close/reopen controls.
- Incident graph edge labels carry error percentage and quantities, not
  protocol labels. Nodes are draggable; edges and nodes focus on hover; edges
  are selectable.
- The timeline is the only place a recorded frame is presented. `Live topology`
  opens the current graph, not a historical reconstruction.
- The UI never calls the Kubernetes API, Argo CD, the Target App, Cilium, or
  Beyla directly. It reads the Weave API only.
