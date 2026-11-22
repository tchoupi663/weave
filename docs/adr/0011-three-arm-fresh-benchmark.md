# ADR-0011: Three-arm fresh-fault agent benchmark

- **Status:** Accepted
- **Date:** 2026-11-16
- **Deciders:** Product and engineering
- **Amends:** ADR-0008, ADR-0009

## Context

The first hosted benchmark compared Confined Run and Unconfined Run on replayed
incidents. It could not separate the value of the graph from the value of
confinement, and replaying closed incidents against a live cluster let later
events contaminate diagnoses. The benchmark also had no no-graph baseline.

## Decision

Run three arms on the same fresh incident:

1. **No-Graph Arm** — no topology or incident graph, no Region Scope; metrics,
   Kubernetes, logs, and source only.
2. **Graph Arm** — trigger-anchored suspect region handed over first, enforced
   by the MCP servers.
3. **Unconfined Graph Arm** — full observed architecture, no Region Scope.

Every arm is a fresh DSH context. All arms share the model, reasoning effort,
task prompt shape, tool protocol, fault fixture, and caps. Fault episodes are
fresh and sequential. Ground truth, benchmark files, and VCS metadata are
hidden during the run. Chaos Mesh experiment events are filtered from
Kubernetes events; they name the injected fault and would otherwise leak the
answer. Confined scopes are generated fresh from incident evidence for every
run.

Recorded repetitions are separate agent runs on the same incidents unless the
run explicitly states otherwise; a fault-instance repetition requires a new
episode.

## Consequences

- The no-graph arm is the graph-free baseline; it isolates whether the graph
  helps at all.
- The graph and unconfined graph arms isolate the value and cost of
  confinement.
- Accuracy is reported separately for root cause, failure mode, and route.
  Root cause is the primary metric.
- The DSH subagent API does not expose temperature or seed. Those parameters are
  provider defaults and are declared as a limitation; the benchmark still
  fixes model, reasoning effort, prompts, tools, fixtures, and sequence.
- Results from replayed incidents are retained as historical evidence but are
  not the controlled claim.
- A fresh incident with later cluster activity still needs event filtering and
  preferably evidence-window restriction; the event filter is mandatory.

## Alternatives considered

- **Keep two arms.** Rejected: it cannot say whether the graph itself helps.
- **Use only replayed incidents.** Rejected after a later StressChaos event
  contaminated a catalog diagnosis.
- **Run arms sequentially on one fault.** Rejected: slow and does not change
  the evidence; arms can run in parallel.
