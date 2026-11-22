# ADR-0010: Trigger-anchored suspect region

- **Status:** Accepted
- **Date:** 2026-11-15
- **Deciders:** Product and engineering
- **Amends:** ADR-0005

## Context

Detection incidents use a trigger: the SLA rule scope that breached, either one
Edge or one Route. The evidence builder used the earliest anomalous edges and
then grew the suspect region through all connected anomalous edges. A shared
hub such as the API Gateway made this too broad: a catalog latency incident
pulled orders and payment into the suspect region because those sibling edges
had small, low-volume latency wobbles. The agent then saw and could read code
for services that were never part of the failing path.

## Decision

For detected Incidents, anchor localization on the trigger:

- Edge-scoped trigger: start with the named Edge.
- Route-scoped trigger: start with the observed Edges that carry the Route.
- Walk upstream through anomalous Edges that terminate at the path entry.
- Walk downstream through anomalous Edges that leave the path terminal.
- Never walk sideways through a hub to sibling Edges.
- Manual Incidents have no trigger and keep the legacy connected-anomaly
  fallback.

The evidence algorithm version becomes `incident-v2`.

## Consequences

- A latency incident on `gateway -> catalog` returns exactly catalog, frontend,
  and gateway, not every service behind the gateway.
- The confined agent's source paths are limited to the Root Cause candidates
  and their caller path, reducing token cost and accidental search breadth.
- A downstream dependency that is itself anomalous still enters the region
  through the downstream walk; a dependency that is not anomalous remains
  outside and is reachable only through an audited Scope Expansion.
- Incidents created before this change keep their stored `incident-v1`
  evidence; they are not rewritten. New incidents carry the new algorithm
  version.
- The benchmark must rebuild or recreate scope files when comparing against
  incidents created before this change.
