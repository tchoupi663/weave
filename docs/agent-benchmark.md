# Agent Benchmark

This page records the local agent-investigation benchmark. The first recorded
run is a **pilot**: one repetition per scenario, one scenario at a time, because
the laptop GPU cannot run parallel investigations. It is evidence, not the
final matrix, and it contains mixed results.

## Protocol

- Target Profile: `deploy/targets/target-app/profile.yaml`.
- Nine fault scenarios with ground truth under
  `deploy/targets/target-app/scenarios/`, grouped by fault class in
  `deploy/targets/target-app/templates.yaml`.
- Paired arms on the same incident: `confined` (Region Scope enforced by the
  MCP servers, audited one-hop expansion) and `unconfined` (full observed
  architecture).
- Same model, prompt skeleton, tools, and caps in both arms.
- Model: `qwen3.5:4b`, thinking enabled, temperature 0, `num_ctx` 32768.
- Caps: 20 tool calls, 160,000 total tokens, 10 minutes wall time.
- Evidence baseline: 5 minutes, set through the history chart values for
  benchmark work; the product chart default stays 15 minutes.
- Scenarios are run one at a time; both arms of one incident run sequentially.

## Pilot result (2026-11-15, one repetition per scenario)

| scenario | arm | root-cause match | route match | failure-mode match | tokens | calls | denials | expansions | artifact dir |
| --- | --- | --- | --- | --- | ---: | ---: | ---: | ---: | --- |
| catalog-http-500 | confined | no (`gateway`) | yes | no | 146,701 | 20 | 2 | 0 | `pilot-20261115T164010Z` |
| catalog-http-500 | unconfined | **yes** (`catalog`) | yes | no | 97,977 | 20 | 0 | 0 | `pilot-20261115T164010Z` |
| auth-login-latency | confined | **yes** (`auth`) | no | no | 146,227 | 14 | 0 | 0 | `pilot-rest` |
| auth-login-latency | unconfined | no (`payment`) | no | no | 92,706 | 20 | 0 | 0 | `pilot-rest` |
| external-payment-outage | confined | no (`payment`) | yes | yes | 63,628 | 9 | 0 | 0 | `pilot-external` |
| external-payment-outage | unconfined | no (`payment`) | yes | no | 59,025 | 15 | 0 | 0 | `pilot-external` |
| postgres-outage | confined | no (`orders`) | yes | no | 141,032 | 16 | 0 | 0 | `pilot-postgres` |
| postgres-outage | unconfined | no (`orders`) | yes | no | 143,863 | 19 | 0 | 0 | `pilot-postgres` |
| catalog-crashloop | confined | no (`gateway`) | yes | no | 73,016 | 20 | 0 | 1 | `pilot-crashloop` |
| catalog-crashloop | unconfined | **yes** (`catalog`) | yes | no | 95,381 | 19 | 0 | 0 | `pilot-crashloop` |

Region recall: catalog `true`, auth `true`, external `false`, postgres `false`,
crashloop `false`. The dependency scenarios intentionally start with the root
cause outside the initial region; only the crashloop confined run performed an
expansion, and it still guessed `gateway`.

## Fixes found by running the pilot

- Auth latency fixture: `HTTPChaos.delay` is a duration string, not an object.
- Harness `kubectl` calls now carry the profile namespace; the first
  external/postgres `scale_zero` attempts targeted the default namespace.
- External and Postgres outage scenarios use `scale_zero` instead of pod
  deletion, which Deployment/StatefulSet controllers immediately undo.
- Crash-loop image swap now scales the old catalog pod to zero first; a rolling
  update with one replica kept the old healthy pod serving and produced no
  outage.
- Detected incidents interrupted by a history restart are closed with their
  stored window instead of remaining permanently open.
- Incident JSON decoding in the harness now uses explicit JSON tags.
- The harness reserves token budget for a final diagnosis and asks for one final
  answer when the tool-call cap is reached.

## Interpretation

- The 4B model can drive the tool loop but is not reliable at the final
  root-cause classification: two of five scenarios had one correct arm, three
  had none, and the correct failure mode was rare.
- Confinement did not produce a token advantage: confined runs used more tokens
  in four of five scenarios and performed one expansion (crashloop).
- The confined external and Postgres runs did not expand at all, so they could
  not reach the dependency root cause. The crashloop run expanded but still
  answered `gateway`.
- Catalog confined had two real scope denials; inspect the transcript before
  drawing conclusions from that run.
- These are pilot numbers, not repeated measurements. Do not quote them as a
  benchmark result or claim statistical significance.

## Not run

- A healthy negative-control episode in the harness.
- Additional repetitions of the fresh-fault three-arm run (only one repetition has been recorded).

## Reproduce

```bash
./scripts/agent-benchmark.sh --pilot   # first three scenarios, one repetition
./scripts/agent-benchmark.sh --full    # nine scenarios, three repetitions
```

The harness requires steady Simulator traffic on the Target App, a reachable
Weave API on `:8090`, and the Target App port-forward. It sets the 5-minute
benchmark baseline, applies the read-only RBAC, and mints a read-only kubeconfig
for the MCP servers. Run one scenario at a time if GPU memory is limited.



## Fault-class taxonomy

The Target Profile declares seven service-level fault classes. Four are covered
by the nine scenarios; three are declared as coming soon and are not yet
benchmarked. Classes are design patterns, not fixtures: a scenario names one
class in its `template` field. This taxonomy is service-level only; it does not
inject code-level defects, mutate source, or edit configuration.

| class | status | scenarios |
| --- | --- | --- |
| internal logic fault | covered | catalog-http-500, auth-login-latency |
| external dependency handling | covered | external-payment-outage, postgres-outage |
| deployment manifest error | covered | catalog-crashloop, orders-replicas-zero, payment-image-pull-backoff |
| resource and infrastructure fault | covered | catalog-cpu-stress, catalog-network-loss |
| data contract mismatch | coming soon | — |
| resource identity mismatch | coming soon | — |
| configuration mismatch | coming soon | — |

Coverage claim: **4 of 7 classes, at service level**. The coming-soon classes
need fault machinery the project does not have today (source mutations,
manifest or configuration editing, protocol-level schema changes). The
benchmark report must show them rather than quietly omitting them.

All nine scenarios now have detection and incident validation. Smoke results
on 2026-11-15:

- `catalog-cpu-stress` created a detection incident about 80 s after injection
  (Catalog product list latency). The p95 threshold was calibrated from 300 ms
  to 40 ms after observing 54–78 ms p95 under the 2-worker stress load.
- `catalog-network-loss` created a detection incident about 25 s after
  injection through the same catalog p95 rule. Packet loss raised retry
  latency before it produced a pure 5xx burst.
- `orders-replicas-zero` created an Order availability incident within about
  25 s of scaling orders to zero.
- `payment-image-pull-backoff` created a Payment availability incident within
  about 30 s of rolling out the non-existent image.

## Fresh-fault three-arm controlled run (2026-11-16)

This is the controlled result: nine **fresh fault episodes**, each investigated
by three independent fresh-context DSH agents, 27 runs total.

- **No graph**: no Weave graph, incident, or scope tools; metrics, Kubernetes,
  logs, and source only; full source access.
- **Graph**: the trigger-anchored suspect region handed over first, enforced by
  the MCP servers; fresh scope per run.
- **Unconfined graph**: full observed architecture, no Region Scope.

Controls: one model and reasoning effort for every run
(`deepseek-official/deepseek-flash`, effort `max`), identical task prompts and
tool protocol, one fresh fault per scenario, ground truth and benchmark files
hidden, Chaos Mesh experiment events filtered out of Kubernetes events, and DSH
session logs audited for wrapper-only tool use. The DSH subagent API does not
expose a temperature or seed setting, so those two raw parameters are fixed by
the provider default and are not independently controllable; this is recorded
as a limitation, not hidden.

| arm | runs | root cause | failure mode | route | median tokens | median duration | source calls | expansions |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| no graph | 9 | 9/9 | 9/9 | 8/9 | 273,686 | 52.0s | 24 | 0 |
| graph | 9 | 9/9 | 9/9 | 8/9 | 346,945 | 67.7s | 37 | 3 |
| unconfined graph | 9 | 9/9 | 9/9 | 8/9 | 361,009 | 59.6s | 35 | 0 |
| **total** | **27** | **27/27** | **27/27** | **24/27** | | | | |

All three arms identified the correct root cause and failure mode in every
fresh episode. The three route misses are all auth-login-latency: each arm
named the observed `POST /api/orders` symptom route, while the injected route
was `POST /api/auth/login`.

What this pass shows:

- The no-graph arm was the cheapest: roughly 24% fewer tokens than the
  unconfined graph arm and 21% fewer than the confined graph arm, with the same
  root-cause accuracy.
- The confined graph arm expanded three times and was correct each time:
  external outage, Postgres outage, and the auth incident whose dependency was
  outside the initial region.
- In this single pass, graph confinement added cost without improving
  root-cause accuracy over no-graph. That is a one-repetition observation, not
  a settled conclusion.
- Chaos event leakage was removed before the counted catalog episode; the
  pre-filter catalog run and other pilots are excluded from the 27.

Raw records: local `reports/agent-benchmark/fresh-three-arm-20261116/records.json` (gitignored).

The replay-based matrix below is retained as historical evidence. It is
superseded for controlled claims because it reused closed incidents against a
live cluster and could not freeze evidence.

## Hosted DSH agent run, five scenarios (2026-11-15)

Strategy changed after the 4B local-model pilot: use a fresh DSH subagent
(`deepseek-flash`, reasoning effort max) as the investigator, with no GPU and
no inherited conversation. The five MCP servers remain the tool boundary. A new
`weave-tool` CLI starts the matching server with the same `WEAVE_SCOPE_FILE`,
so the confined arm is still enforced by the MCP servers. Each subagent received
only a task file and the arm wrapper; ground truth, reports, specs, and `.git`
were hidden during the runs. Child session logs were audited: all investigation
commands went through the wrapper. Tokens are the DSH session usage totals
(including cache reads); duration is session creation to the last event.

| scenario | arm | root cause | route | mode | duration | input | output | cache read | total tokens | tool calls | expanded |
| --- | --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| catalog-http-500 | confined | ✅ | ✅ | ✅ | 168.3s | 41,191 | 27,227 | 552,576 | 620,994 | 23 | no |
| catalog-http-500 | unconfined | ✅ | ✅ | ✅ | 126.9s | 55,332 | 21,113 | 548,864 | 625,309 | 27 | no |
| auth-login-latency | confined | ✅ | ❌ | ✅ | 75.4s | 22,971 | 11,107 | 417,536 | 451,614 | 27 | no |
| auth-login-latency | unconfined | ✅ | ❌ | ✅ | 107.4s | 92,140 | 18,302 | 723,968 | 834,410 | 30 | no |
| external-payment-outage | confined | ✅ | ✅ | ✅ | 58.8s | 37,799 | 9,147 | 441,088 | 488,034 | 25 | yes |
| external-payment-outage | unconfined | ✅ | ✅ | ✅ | 156.4s | 33,498 | 25,528 | 692,992 | 752,018 | 29 | no |
| postgres-outage | confined | ✅ | ✅ | ✅ | 58.1s | 28,567 | 9,268 | 365,568 | 403,403 | 30 | yes |
| postgres-outage | unconfined | ✅ | ✅ | ✅ | 100.5s | 48,102 | 17,224 | 370,432 | 435,758 | 16 | no |
| catalog-crashloop | confined | ✅ | ✅ | ✅ | 64.8s | 26,080 | 9,876 | 404,864 | 440,820 | 16 | no |
| catalog-crashloop | unconfined | ✅ | ✅ | ✅ | 65.4s | 26,536 | 11,075 | 225,024 | 262,635 | 25 | no |

Hosted result: **10/10 root cause, 10/10 failure mode, 8/10 route.** Both arms
were correct on every scenario. The two route misses are the auth scenario:
the injected slow route is `POST /api/auth/login`, while the observed 5xx
breach appears on `POST /api/payments` because the gateway synchronously calls
auth before protected routes. That is a ground-truth ambiguity rather than a
wrong root cause.

The confined hosted runs correctly used `expand_scope` for the external and
Postgres dependency outages; the 4B confined runs did not. The hosted model
also correctly distinguished the crash-loop bad deployment from a healthy
catalog rollback using Kubernetes events and rollout history.

Raw records: local `reports/agent-benchmark/dsh-pilot-20261115/records.json` (gitignored).

## Historical replay matrix, nine scenarios × three repetitions (2026-11-15)

> **Superseded for controlled claims by the fresh-fault three-arm run above.**
> These runs are retained for comparison only.

The repeated benchmark used the same fresh-context DSH agents and wrapper
boundary: nine scenarios, three repetitions, both arms, 54 runs. Each arm was a
separate fresh context; no context was reused between runs. Confined scopes were
recreated before each repetition for the dependency scenarios so an earlier
expansion could not leak into a later run.

| scenario | class | root | mode | route | median tokens | confined expansions |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| catalog-http-500 | internal logic | 6/6 | 5/6 | 6/6 | 498,268 | 0 |
| auth-login-latency | internal logic | 6/6 | 6/6 | 3/6 | 385,788 | 0 |
| external-payment-outage | external dependency | 4/6 | 6/6 | 6/6 | 529,188 | 2 |
| postgres-outage | external dependency | 5/6 | 6/6 | 6/6 | 523,357 | 3 |
| catalog-crashloop | deployment manifest | 6/6 | 6/6 | 6/6 | 486,253 | 0 |
| orders-replicas-zero | deployment manifest | 6/6 | 3/6 | 6/6 | 271,377 | 0 |
| payment-image-pull-backoff | deployment manifest | 6/6 | 6/6 | 6/6 | 210,585 | 0 |
| catalog-cpu-stress | resource/infrastructure | 6/6 | 6/6 | 6/6 | 257,840 | 0 |
| catalog-network-loss | resource/infrastructure | 6/6 | 6/6 | 6/6 | 433,480 | 0 |

| arm | runs | root cause | failure mode | route | median tokens | median duration | source calls | expansions |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| confined | 27 | 24/27 | 26/27 | 25/27 | 363,908 | 83.2s | 160 | 5 |
| unconfined | 27 | 27/27 | 24/27 | 26/27 | 388,674 | 85.0s | 111 | 0 |

Overall: **51/54 root cause, 50/54 failure mode, 51/54 route**.

What the repeated runs show:

- The three root-cause misses are all confined dependency incidents: external
  outage repetitions 2 and 3, and Postgres outage repetition 3. The confined
  agent either stayed at payment/orders or expanded in the wrong direction.
  Unconfined was 27/27 on root cause.
- Orders replicas-zero is the weakest failure-mode scenario: 3/6 mode matches.
  Several runs call a scaled-to-zero deployment `dependency_unavailable`
  instead of `bad_deployment`.
- Auth routes remain a scoring ambiguity: 3/6 route matches because the breach
  surfaces on payments while the injected route is login.
- Repetition 3 catalog-http-500 unconfined diagnosed `resource_saturation` from
  a later StressChaos event; that miss is recorded with an evidence
  contamination note rather than silently dropped.
- Confined median tokens were about 6% lower than unconfined (363,908 versus
  388,674), but confined used more source calls. Restricting the source surface
  did not materially reduce token cost.
- Confined source access was limited to the region workloads; a payment source
  read from the catalog region returned `scope_denied`.

Invalidated runs: the first pass at repetitions 2 and 3 reused scope files that
had already been expanded by repetition 1, so those confined external/Postgres
runs did not test expansion. They are excluded from the 54 counted runs and
listed in the records metadata.

Raw records: local `reports/agent-benchmark/hosted-full-20261115/records.json` (gitignored).

The run used the trigger-anchored `incident-v2` evidence. A fresh catalog CPU
stress incident produced exactly `catalog`, `frontend`, and `gateway` as
suspect nodes, with two suspect edges. Confined source access was verified
against that scope: catalog source was readable, while a payment source read
returned `scope_denied`. `/api/declared` returned the repository, revision, and
per-workload source path used by the inspector's source links.
