---
id: ADR-0008
title: Trace Tekton builds to Argo CD deployments
date: 2026-11-18
status: proposed
authors: ["@waveywaves"]
reviewers: []
tags: [pipelines, gitops, traceability]
---

# ADR-0008: Tekton to Argo deployment lineage

## Prerequisites

[Tekton PipelineRuns](https://tekton.dev/docs/pipelines/pipelineruns/) execute builds. An [Argo CD Application](https://argo-cd.readthedocs.io/en/stable/core_concepts/) deploys Git configuration; an [ApplicationSet](https://argo-cd.readthedocs.io/en/stable/user-guide/application-set/) generates Applications.

## Context

Trace workload images to source commits and build runs, including after pruning. Two runs can produce the same digest. Save which run was selected for the GitOps change; Argo cannot infer that choice from identical images.

## Scope

Cover Tekton builds and Argo-managed Deployments, ReplicaSets and Pods. Konflux build-service is a reference workload, not a prerequisite. Promotion automation, signing services and new core Tekton APIs remain outside scope.

## Decision Drivers

Compare evidence coverage with the components an installation must maintain. Consider API load, capture gaps, storage, upgrades and recovery. Continuous changes alone do not establish that polling is inefficient.

## Decision

Keep implementation selection open. Compare the earlier CDEvents proposal with continuous watch/pull collection before choosing transport, representation or storage placement. No broker or database placement is approved by this ADR.

[CDEvents defines event meaning](https://github.com/cdevents/spec/blob/df02ce0b6563a13bf35cc109993b03b18da8a14a/spec.md); pub/sub distributes messages. Watch/pull collectors can also produce CDEvents. An internal observation model avoids that mapping but still needs versioned identities and relationship rules.

### Architectural Overview

The alternatives share an authorized query API returning a versioned graph, evidence and missing links to CLI or Console clients. A user could see two matching builds with the selected run marked unknown.

#### A. Push and CDEvents, with optional durable pub/sub

```mermaid
flowchart TB
  P["Tekton / Argo notifications"] --> A["Adapters validate and map to CDEvents"]
  A --> D["Direct HTTP receiver"]
  A --> B["Alternative: durable broker and subscription"]
  D --> S["Retained evidence and relationships"]
  B --> S
  E["Read-only workload / Git / OCI enrichment"] --> A
  S --> Q["Authorized query API"]
```

The earlier design uses direct HTTP ingestion. A broker adds buffering and independent consumers, but requires a chosen durable implementation, retention and delivery policies. A background thread alone does not establish durability.

[Inspected Tekton output](https://github.com/tektoncd/pipeline/blob/dff65f9f2609554fed00a6ad4cbd18c197e0ca2d/docs/events.md) is native CloudEvents. [Argo Notifications](https://github.com/argoproj/argo-cd/blob/4c145a90834b8068f517d854aa07f4e8f0817392/docs/operator-manual/notifications/services/webhook.md) supports templates/webhooks. Both need reviewed mappings for this contract. Reuse suitable receivers; broker delivery cannot recover evidence never published.

#### B. Continuous watch/pull and retained observations

```mermaid
flowchart TB
  C["One service: background collector"] -->|"list/watch"| K["Tekton / Argo / Kubernetes APIs"]
  C -->|"read as needed"| R["Results / Git / OCI registries"]
  C --> N["Validate native observations"]
  N --> S["Retained evidence and relationships"]
  S --> Q["Authorized query API"]
```

Use [client-go informers](https://pkg.go.dev/k8s.io/client-go/informers) for Kubernetes-backed resources, and source-appropriate reads elsewhere. A watch is a client-initiated stream, not periodic batch polling. Save observations before advancing collection checkpoints; on restart, resume or relist and record gaps. Expired watch history cannot reconstruct deleted objects.

### Implementation Details

Both retained-history options need scoped collectors, durable observations and relationship resolution. PostgreSQL is a candidate; compare extending Results using the same evidence and retention requirements. Full logs and artifacts stay in existing stores.

Keep cluster/namespace/object UIDs, container imageIDs and observation times. Separate Kubernetes ownership from Argo management. Bind a sync to the actual workload and verify OCI index/platform relationships; status or a matching tag alone is insufficient. Return candidates when promotion/apply evidence is absent.

## Considered Options

| Approach | Benefit | Installation and maintenance cost |
| --- | --- | --- |
| Direct CDEvents push | Shared event contract; no added broker. | Producer templates, mappings, receiver availability and recovery from missed deliveries. |
| CDEvents with durable pub/sub | Buffering, fan-out and replay within broker retention. | Broker capacity/HA, permissions, upgrades, subscriptions and failed-delivery handling; database history still needed. |
| Continuous watch/pull | No need for a producer webhook or broker. | API credentials/load, watch recovery, adapter upgrades and history storage. |
| Periodic polling | Simple where watch/change feeds are unavailable. | Interval-dependent delays and missed intermediate states; measure API cost. |
| On-demand reads / no history service | Lowest added deployment burden. | Depends on surviving APIs/archives; cannot promise history after deletion. |

Broker guarantees depend on implementation and configured [delivery policies](https://knative.dev/docs/eventing/event-delivery/). Watch history is also [bounded](https://kubernetes.io/docs/reference/using-api/api-concepts/#efficient-detection-of-changes). Neither guarantees complete lineage.

## Consequences

Retained observations can survive upstream pruning. Every history option adds maintenance and can miss evidence. CDEvents improves interchange; an internal model narrows integration work but creates a contract to maintain.

## Dependencies

Validate supported Tekton, Argo, Kubernetes and Results versions. Chains-oriented output names do not prove signed provenance. Structured artifact APIs may supply future inputs; they are not prerequisites.

## Security & Compliance

Use scoped read-only identities, trusted tenant/cluster registration and namespace authorization. Authenticate push publishers and ingestion. Avoid Secret API access. Registry reads use separately managed pull credentials. Retain only permitted evidence and authorize historical queries using current permissions.

## Compatibility & Migration

Collection is opt-in. Backfill surviving records only. Version stored observations; rollback stops collection/query access without changing Tekton or Argo reconciliation.

## Operational Readiness

Assign collector, broker and database responsibilities where applicable. Monitor capture lag, gaps and query limits. Agree retention, credential rotation and backup/restore procedures before support.

## Testability

Compare identical fixtures covering pruning/recreation, absent promotion/apply evidence, multiple builds/containers, OCI index mismatch and tenant isolation. Exercise duplicate/out-of-order delivery, expired watches and outages. Historical answers must distinguish event time from when evidence became known.

## Acceptance Criteria

Compare read-only resolution paths, then prototype retained history. Measure API load, delivery lag, storage and recovery effort under the same workload; name who operates each added component. Complete replay/restore tests and reviewer agreement before selecting an implementation. Actual Konflux exports remain unavailable; synthetic fixtures do not validate that deployment.

## References

The linked producer, CDEvents, Kubernetes and delivery specifications ground this comparison. The [previous detailed proposal](https://github.com/waveywaves/architecture/blob/627f21d72c8f364173286fd795eaff304c1358de/ADR/0008-tekton-argo-deployment-lineage.md) retains payload examples and unresolved evidence gates.

## Change Log

| Date | Author | Change Summary |
| --- | --- | --- |
| 2026-12-01 | @waveywaves | Restored detailed diagrams, contracts, delivery stages and evidence gates. |
| 2026-12-02 | @waveywaves | Condensed the proposal and compared collection alternatives and operating costs. |
