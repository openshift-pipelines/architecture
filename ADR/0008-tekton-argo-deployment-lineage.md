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

[Tekton PipelineRuns](https://tekton.dev/docs/pipelines/pipelineruns/) execute builds. [Argo Applications](https://argo-cd.readthedocs.io/en/stable/core_concepts/) deploy Git configuration; [ApplicationSets](https://argo-cd.readthedocs.io/en/stable/user-guide/application-set/) generate Applications.

## Context

Trace deployed images to source commits and build runs after pruning. Identical digests can come from different runs; save the selected build-to-GitOps relationship because Argo cannot infer it.

## Scope

Cover generic Tekton and Argo installations, including Deployments, ReplicaSets and Pods. Retain optional Kargo promotion evidence. Promotion automation, signing services and core API changes remain outside scope.

## Decision Drivers

Compare evidence coverage, onboarding and operating effort. Continuous changes alone do not establish polling inefficiency.

## Decision

Keep implementation, transport and storage selection open until the alternatives are compared on representative installations.

[CDEvents defines event meaning](https://github.com/cdevents/spec/blob/df02ce0b6563a13bf35cc109993b03b18da8a14a/spec.md); pub/sub distributes messages. Either collection model can use CDEvents. Internal observations still need a versioned contract.

### Architectural Overview

Both models expose an authorized graph API for CLI/Console clients, returning evidence, gaps and candidate builds when selection is unknown.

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

Direct HTTP avoids a broker. Durable pub/sub adds buffering and independent consumers, with extra capacity and delivery policies. A background thread does not establish durability.

[Tekton CloudEvents](https://github.com/tektoncd/pipeline/blob/dff65f9f2609554fed00a6ad4cbd18c197e0ca2d/docs/events.md) and [Argo webhook templates](https://github.com/argoproj/argo-cd/blob/4c145a90834b8068f517d854aa07f4e8f0817392/docs/operator-manual/notifications/services/webhook.md) need reviewed CDEvents mappings. Brokers cannot recover unpublished evidence.

#### B. Continuous watch/pull and retained observations

```mermaid
flowchart TB
  C["One service: background collector"] -->|"list/watch"| K["Tekton / Argo / Kubernetes APIs"]
  C -->|"read as needed"| R["Results / Git / OCI registries"]
  C --> N["Validate native observations"]
  N --> S["Retained evidence and relationships"]
  S --> Q["Authorized query API"]
```

Reuse [client-go informers](https://pkg.go.dev/k8s.io/client-go/informers). Watches stream changes; poll other sources as needed. Save observations before checkpointing. Resume or relist after interruption and report missing history.

### Implementation Details

Collectors and queries can share one Go service. Compare PostgreSQL with extending Results; preserve full logs/artifacts in existing stores.

Retain cluster/namespace/object identities, container imageIDs and timestamps. Separate Argo management from ownership; require saved apply evidence and verified OCI index/platform relationships.

Where [Kargo](https://docs.kargo.io/user-guide/core-concepts/) is used, retain Promotion/Stage/Freight references, artifact digests and resulting GitOps commits. Capture build selection and Argo apply evidence separately.

## Considered Options

| Approach | Benefit | Installation and maintenance cost |
| --- | --- | --- |
| Direct CDEvents push | Shared contract; no broker. | Producer configuration, receiver availability and missed deliveries. |
| Durable pub/sub | Buffering, fan-out, bounded replay. | Broker operations, consumer lag and history storage. |
| Continuous watch/pull | No producer webhooks necessary. | API access, watch recovery and history storage. |
| Periodic polling | Simple without change feeds. | Delay, missed transitions and API load. |
| On-demand reads / no history | Lowest added deployment burden. | Only surviving API/archive evidence. |

Broker guarantees depend on [delivery policies](https://knative.dev/docs/eventing/event-delivery/); [watch history is bounded](https://kubernetes.io/docs/reference/using-api/api-concepts/#efficient-detection-of-changes). Neither guarantees complete lineage.

### Onboarding and configuration drift

| Model | Onboarding benefit and cost | Drift to manage |
| --- | --- | --- |
| Push | Outbound delivery suits sites without central API access. Configure triggers/templates, subscriptions, TLS and publisher identity; manage a broker if added. | Templates, endpoint URLs, credentials and mapping versions can diverge across teams. Central defaults reduce repeated setup; overrides remain. |
| Watch/pull | Central configuration avoids producer changes. Register APIs, scoped RBAC and credentials; ensure collector reachability or deploy local collectors. | Namespace selectors, permissions, source-version mappings and credentials can diverge or silently reduce coverage. |

Version configuration for both models and audit coverage. Drift depends on installation layout; no quantity is measured here.

### Bottlenecks by installation layout

| Layout | Push risks to measure | Watch/pull risks to measure |
| --- | --- | --- |
| Small, single cluster | Broker overhead may exceed need. | Collector/database overhead and API load. |
| Many clusters/versions or bursty builds | Template drift, ingress pressure, broker quotas, and consumer backlog. | Watch count, relists, API throttling and adapter compatibility. |
| Egress-only or disconnected sites | Requires a reachable receiver/broker; long outages can exceed delivery retention. | Central API access may be impossible; local collection still needs storage/export arrangements. |

Existing brokers retain tenancy/quota obligations. Both models share database write limits and Git/registry rate limits.

## Consequences

Retained history survives pruning when captured. CDEvents aids interchange; all models need maintained mappings and explicit gaps.

## Dependencies

Validate source versions. Chains-oriented names do not prove signed provenance; future artifact APIs are optional inputs.

## Security & Compliance

Use scoped read-only identities and trusted tenant/cluster registration. Authenticate ingestion, avoid Secret API access, and manage registry pull credentials separately. Authorize historical queries using current permissions.

## Compatibility & Migration

Opt in; backfill surviving records only. Version observations. Rollback stops collection/query access without changing reconciliation.

## Operational Readiness

Assign owners. Monitor capture gaps; agree retention, credential rotation and backup/restore.

## Testability

Test pruning/recreation, missing promotion/apply evidence, multiple builds/containers, OCI mismatch and tenant isolation. Exercise duplicates, expired watches and outages. Distinguish event time from knowledge time.

## Acceptance Criteria

Prototype resolution, then retention. Compare configuration touchpoints per application/cluster, onboarding steps, drift/coverage failures, API load, lag, storage and recovery under identical workloads. Complete replay/restore tests and reviewer agreement before choosing.

## References

The [earlier proposal](https://github.com/waveywaves/architecture/blob/627f21d72c8f364173286fd795eaff304c1358de/ADR/0008-tekton-argo-deployment-lineage.md) retains detailed examples.

## Change Log

| Date | Author | Change Summary |
| --- | --- | --- |
| 2026-12-01 | @waveywaves | Restored detailed diagrams, contracts, delivery stages and evidence gates. |
| 2026-12-02 | @waveywaves | Condensed the proposal and compared collection alternatives and operating costs. |
| 2026-12-02 | @waveywaves | Added onboarding, drift, bottlenecks and optional Kargo evidence. |
