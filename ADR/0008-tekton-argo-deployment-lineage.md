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

[Tekton PipelineRuns](https://tekton.dev/docs/pipelines/pipelineruns/) execute builds. A run UID identifies one execution; an image digest identifies image content.

[Argo CD](https://argo-cd.readthedocs.io/en/stable/core_concepts/) applies deployment configuration from Git. An [Application](https://argo-cd.readthedocs.io/en/stable/user-guide/application-specification/) identifies its source and destination; an [ApplicationSet](https://argo-cd.readthedocs.io/en/stable/user-guide/application-set/) generates Applications, often for different environments. The deployment repository is the GitOps repository. A sync applies its configuration. Synced/Healthy status describes current state; it does not identify the image an earlier Pod ran.

## Context

Given a running application, which source commit and PipelineRuns produced its images, even after earlier runs and rollout resources disappear?

Two different executions can produce identical content. These illustrative run UIDs differ, while the image digest is the same; the digest is shortened.

```mermaid
flowchart TB
  R1["Run UID<br/>11111111-1111-4111-8111-111111111111"] --> I["Image digest<br/>sha256:abcd...7890"]
  R2["Run UID<br/>22222222-2222-4222-8222-222222222222"] --> I
```

We must save the relationship between the selected run, its image and the GitOps change. Argo applies that change but cannot infer the selected run from identical images. If the relationship was never captured, a query must list matching runs and explain that the selected run is unknown.

## Scope

Provide an optional OpenShift Pipelines integration for Tekton builds and Argo workloads, initially Deployments, ReplicaSets and Pods. Use Konflux build-service as the reference workload; other installations need not use Konflux. Exclude promotion automation, Snapshot/Release ingestion, new core Tekton APIs and signing services. Full artifacts and logs stay in existing stores.

## Decision Drivers

Retain deployment history independently of CI pruning. Preserve evidence behind each relationship and make incomplete answers useful.

## Decision

Build lineage on retained CDEvents. They are the shared record of what happened across builds, promotion and deployment. Producers or adapters create the events; ingestion validates and preserves them; queries follow event relationships and their supporting evidence. CDEvents is the contract, not an optional export format.

Use CDEvents v0.5.1 with a versioned lineage profile: agreed identity fields, evidence references and relationship rules, numbered so consumers know which rules apply. Kubernetes ownership, image resolution and promotion observations must enter that contract too; database links cannot become a second, unexplained source of lineage.

Prefer a Go lineage service with PostgreSQL outside etcd for the retained events and query view. Results remains the CI archive; registries retain artifact content. Reuse existing event receivers/transformers where they meet the contract, and compare storage in Results before accepting placement. The design adds no lineage CRDs or writes to Tekton/Argo reconciliation.

### Architectural Overview

```mermaid
flowchart TB
  T["Tekton native CloudEvents<br/>PipelineRun / TaskRun"] --> C["Producer adapters<br/>map source facts into CDEvents"]
  A["Argo CD Notifications<br/>templated webhooks"] --> C
  X["Already-conformant CDEvents"] --> N["CDEvents ingestion boundary<br/>validate envelope, profile and identity"]
  G["Git promotion records"] --> E["Read-only evidence collection<br/>emit linked observation events"]
  K["Kubernetes ownership / Pods"] --> E
  O["OCI descriptors + Results"] --> E
  C --> N
  E --> N
  N -->|"Commit before acknowledging or checkpointing"| P[("PostgreSQL outside etcd<br/>Original CDEvents + evidence<br/>versioned relationship view")]
  U["Running application<br/>or saved resource UID"] --> Q["Authorize query and follow saved links"]
  P --> Q
  Q --> R["Per-container images, source and runs<br/>Evidence, missing links and candidate builds"]
```

### Implementation Details

The lineage service has the following four components:

- Producer adapters and read-only collectors supply CDEvents and missing evidence.
- Ingestion validates the CDEvents/profile contract and trusted producer identity.
- Storage retains original events and builds a versioned relationship view.
- A query API follows event-backed relationships the caller may read.

#### What producers actually send

The [supplied talk](https://www.youtube.com/watch?v=JFSBQUZMIAE), published November 24, 2025, demonstrates Argo notification templates feeding CDviz, not native Argo CD CDEvents support. At roughly 7:45-10:45 it explains the webhook/template/receiver path; around 12:20 it discusses the proposal. Receiving events and its RBAC are future work in the closing questions.

| Source inspected | Existing output | Mapping needed here |
| --- | --- | --- |
| Tekton Pipeline at `dff65f9f2609554fed00a6ad4cbd18c197e0ca2d` | The enabled `tekton-events-controller` sends HTTP CloudEvents in the `tektonv1` format to `config-events.sink`. The documented example includes an embedded PipelineRun or TaskRun. | Convert lifecycle meaning into CDEvents. A completed PipelineRun is not automatically a build or artifact-published event. |
| Argo CD Notifications; proposal PR 24106 | Triggers are configured to render webhook templates. A template can construct a CDEvent or send Application JSON to a transformer. The proposal has not been merged. | Pin and validate the template/transformer; define the service subject and preserve Application/operation evidence. |
| Existing conformant CDEvents producer | Full context, subject and optional customData sent using the CDEvents binding. | Validate and retain; do not reconstruct or silently rewrite accepted events. |

CloudEvents defines transport metadata; CDEvents adds delivery-specific meaning and subjects. Argo Events is a separate project, not proof of native support in Argo CD. These are source snapshots, not a claim about the installed versions in an unavailable reference cluster.

#### Tekton: native message to CDEvent

The native message has CloudEvents headers and a resource body. This is an abbreviated, invented example following the documented shape:

```http
Content-Type: application/json
ce-specversion: 1.0
ce-id: tekton-delivery-1
ce-source: /apis/tekton.dev/v1/namespaces/ci/pipelineruns/web-build-1
ce-type: dev.tekton.event.pipelinerun.successful.v1
ce-subject: web-build-1
ce-time: 2026-11-18T19:00:00Z
```

```json
{
  "pipelineRun": {
    "metadata": {
      "name": "web-build-1",
      "namespace": "ci",
      "uid": "11111111-1111-4111-8111-111111111111"
    },
    "spec": {"pipelineRef": {"name": "web-build"}},
    "status": {
      "completionTime": "2026-11-18T19:00:00Z",
      "conditions": [{"type": "Succeeded", "status": "True"}]
    }
  }
}
```

The adapter maps completion/outcome and retains the original producer reference. This proposed CDEvent is derived from that message, not an example of native Tekton output. The namespaced `customData.lineage` fields are our profile additions:

```json
{
  "context": {
    "specversion": "0.5.1",
    "id": "normalized-tekton-1",
    "source": "urn:lineage:tekton:build-cluster",
    "type": "dev.cdevents.pipelinerun.finished.0.3.0",
    "timestamp": "2026-11-18T19:00:00Z"
  },
  "subject": {
    "id": "urn:k8s:build-cluster:pipelinerun:11111111-1111-4111-8111-111111111111",
    "content": {"pipelineName": "web-build", "outcome": "success"}
  },
  "customData": {
    "lineage": {
      "producerEventId": "tekton-delivery-1",
      "producerEventSource": "/apis/tekton.dev/v1/namespaces/ci/pipelineruns/web-build-1",
      "clusterID": "build-cluster",
      "namespaceUID": "33333333-3333-4333-8333-333333333333",
      "runUID": "11111111-1111-4111-8111-111111111111"
    }
  }
}
```

The namespace UID requires an authorized lookup; it is not inferred from the namespace name. The producer event ID and source are copied from the native CloudEvent headers.

Capture checkout, declared image outputs and child TaskRun evidence separately, then link their events. Do not invent `build.finished` or `artifact.published` merely because a run succeeded. Results/API backfill supplies surviving records when push events are missed.

#### Argo: notification to CDEvent

Two existing routes are useful: a Notifications template emits CDEvents JSON directly, as in the talk; or an Application webhook goes through the CDviz `argocd_notifications` transformer. An abbreviated input to the second route looks like this:

```json
{
  "timestamp": "2026-11-18T19:20:00Z",
  "app": {
    "metadata": {
      "name": "web",
      "namespace": "argocd",
      "uid": "44444444-4444-4444-8444-444444444444"
    },
    "spec": {"destination": {"namespace": "prod", "name": "destination"}},
    "status": {
      "health": {"status": "Healthy"},
      "operationState": {
        "phase": "Succeeded",
        "finishedAt": "2026-11-18T19:20:00Z",
        "syncResult": {"revision": "bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb"}
      }
    }
  }
}
```

A configured successful-deployment mapping can report the Application-level claim below. Its artifact is GitOps configuration, not proof of a running OCI image. A null workload/selected-run identity remains unknown:

```json
{
  "context": {
    "specversion": "0.5.1",
    "id": "normalized-argocd-1",
    "source": "urn:lineage:argocd:control-cluster",
    "type": "dev.cdevents.service.deployed.0.3.0",
    "timestamp": "2026-11-18T19:20:00Z"
  },
  "subject": {
    "id": "urn:argocd:control-cluster:application:44444444-4444-4444-8444-444444444444",
    "content": {
      "environment": {"id": "destination/prod"},
      "artifactId": "pkg:git/example/web-config@bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb"
    }
  },
  "customData": {
    "lineage": {
      "applicationUID": "44444444-4444-4444-8444-444444444444",
      "gitopsRevision": "bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb",
      "evidenceStatus": "application-sync-observed",
      "workloadUID": null,
      "selectedRunUID": null
    }
  }
}
```

This is a proposed, corrected example, not output verified from a running Argo installation. Bind `environment.id` to registered cluster/namespace identities before using it for lineage. Bare Healthy status, current image summaries or a Git revision cannot fill missing apply, Pod-image or build-selection links.

#### Collection, validation and storage

```mermaid
sequenceDiagram
  participant T as Tekton events controller
  participant A as Argo Notifications
  participant I as CDEvents receiver/adapters
  participant E as Read-only evidence collectors
  participant P as Retained CDEvents and query view
  T->>I: Native CloudEvent + run JSON
  A->>I: Templated CDEvent or Application webhook
  I->>I: Authenticate producer, map if needed, validate
  E->>I: Linked workload/promotion/image observation events
  I->>P: Commit event bytes, evidence references and known links
  P-->>I: Durable commit
  I-->>T: Acknowledge delivery
  I-->>A: Acknowledge delivery
  Note over I,E: Advance each API watch checkpoint only after its own commit
```

Receive HTTP using the CDEvents CloudEvents binding. In binary mode `ce-specversion` is `1.0`, `Content-Type` is `application/json`, and the full CDEvent is the body. Headers `ce-id`, `ce-source`, `ce-type`, `ce-subject` and `ce-time` must agree with its context/subject. Body `context.specversion` is independently `0.5.1`; event-type versions here are `0.3.0`.

Authenticate the configured producer and derive tenant/cluster scope from trusted configuration. Validate the source envelope, declared event schema and approved lineage profile. Never fetch arbitrary producer-supplied schema URLs. Retain accepted original bytes where policy allows; give transformed events their own stable identity and a traceable source reference. Do not relabel a 0.4/0.5 message as 0.5.1.

Reuse CDviz receiver/transformer plumbing where it fits, rather than building another generic webhook stack. Its inspected Argo transformer emits 0.5.0, takes the first multi-source input and can infer deployment from health alone. The talk's demo also mixes `context.version` and older event types with incorrect CloudEvents version/type headers. Neither mapping establishes this ADR's contract unchanged. Pin, adapt and test mappings before adoption; receiver reuse does not settle storage, authorization or operator ownership.

The lineage-specific Go workers list/watch allowed APIs for missing UIDs, ownership, container imageIDs and operation evidence, and fetch approved promotion/OCI records. They emit versioned observation events whose supporting fields remain traceable. Standard CDEvents types are used only where their meaning fits; additional observation types/profile schemas require explicit definition and review. Queries derive relationships from retained events, not from uncited database joins.

A Kubernetes collector would emit an observation like the one below, rather than only adding database rows. This illustrative custom type still needs its own reviewed profile schema. It records an observed Pod/owner/image relationship; it does not claim which build was selected or that the two image digests have been resolved:

```json
{
  "context": {
    "specversion": "0.5.1",
    "id": "workload-observation-1",
    "source": "urn:lineage:kubernetes:destination",
    "type": "dev.cdeventsx.lineage-workload.observed.0.1.0",
    "timestamp": "2026-11-18T19:20:30Z"
  },
  "subject": {
    "id": "urn:k8s:destination:pod:55555555-5555-4555-8555-555555555555",
    "content": {
      "kind": "Pod",
      "namespaceUID": "77777777-7777-4777-8777-777777777777",
      "uid": "55555555-5555-4555-8555-555555555555",
      "controllerOwner": {
        "kind": "ReplicaSet",
        "uid": "66666666-6666-4666-8666-666666666666"
      },
      "containers": [{
        "name": "web",
        "requestedImage": "quay.io/example/web@sha256:aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
        "imageID": "containerd://sha256:bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb",
        "state": "running"
      }]
    }
  },
  "customData": {
    "lineage": {
      "clusterID": "destination",
      "resourceVersion": "12345",
      "imageResolution": "unresolved"
    }
  }
}
```

Push delivery can be duplicated, out of order or lost across outages. Establish stable producer/derived-event identity and deduplication in the prototype. Acknowledge an ingested event only after durable commit; acknowledge later enrichment separately, without changing earlier event bytes. Unsupported mappings, rejected input, missed watches and unavailable evidence must remain visible.

#### Capture-to-query process

| Step | Action and retained result |
| --- | --- |
| Capture | Save registered cluster IDs, namespace/object UIDs, resourceVersions, observation times and allowed supporting fields. Record each watch's start and last saved position. |
| Normalize | Apply explicit producer mappings and validate the pinned event/profile schemas. Missing fields stay unknown. If normalization fails, retain allowed source fields with the failure reason. |
| Persist | Commit original bytes, the JSONB view and known links together before acknowledging delivery or advancing a checkpoint. Identical retries keep the first receipt time; conflicting event IDs require rejection or a new correction ID. |
| Query | Start from a live or saved workload UID. Follow authorized links with row/depth limits and cycle detection. Return each container's image, evidence, candidate builds and gaps. |
| Replay | Filter by event time and when evidence became known, including link resolution. Later discoveries must not rewrite earlier answers. Expired evidence leaves gaps. |

API reads are not one snapshot. Relisting after watch expiry recovers surviving resources, not deleted Pod imageIDs or owner UIDs that were never captured.

#### Reference workflows

The selected current reference uses [Kargo](https://docs.kargo.io/user-guide/core-concepts/) ring promotion and Konflux Operator, a controller that creates other resources. Infrastructure revision `c05ae304f2306a99c91f10d5a20a86ebcdfe1795` pins operator source/image tag `2c522a51296f01b4cf32a4540386ae0a253bb3fb` for ring 0. This establishes desired configuration only; actual exports and live access are unavailable.

```mermaid
flowchart TB
  K["Kargo promotion / immutable GitOps revision"] --> A["Generated Argo Application<br/>destination + source + sync operation"]
  A --> C["Resource actually applied by Argo<br/>Konflux UID + selected operator artifact"]
  C --> B["Operator creates KonfluxBuildService UID"]
  B --> D["Operator applies build-service Deployment UID"]
  D --> R["Controller ownerReference<br/>ReplicaSet UID"]
  R --> P["Controller ownerReference<br/>Pod UID / container imageID"]
  P -. "Still require proof" .-> E["Selected build + immutable image<br/>copy/promotion records + source commit"]
```

Verify actual UIDs and the running operator artifact. Argo applies the parent resource; it does not directly apply the generated Deployment. Reading these reference-specific owner resources does not make Konflux a requirement for the generic integration.

The older direct-deployment path below is historical; its overlay/promotion paths are absent from the inspected current configuration. The build and deployment use different image repositories. Dashed edges identify execution evidence that published configuration does not supply.

```mermaid
flowchart TB
  S["build-service source: 4f3863f..."] --> B["Tekton build definition<br/>IMAGE_URL / IMAGE_DIGEST<br/>CHAINS-GIT_URL / CHAINS-GIT_COMMIT"]
  B -. "Copy/release and selected-run receipts missing" .-> P["PR 15213 merged: 2026-11-02"]
  P --> G["GitOps merge: 07cd1db..."]
  G --> O["Production overlay<br/>source ref + image tag: 4f3863f..."]
  O --> A["Configured ApplicationSet<br/>present when inspected: 2026-11-23"]
  A --> U["Generated Application<br/>verify effective path and destination"]
  U -. "Actual sync and workload capture missing" .-> W["Workload UID / runtime image"]
```

The base historical ApplicationSet defaults to staging; its name alone cannot establish production routing. A source-SHA tag proves neither an immutable image digest nor which PipelineRun was selected.

#### Consumer query interface

Propose a read-only HTTP API returning a versioned graph. CLI and Console clients can share it; neither UI is committed by this ADR. Tenant identity comes from the authenticated caller, not a request parameter.

This illustrative endpoint is not implemented or supported:

```text
POST /v1alpha1/lineage:query
{
  "root": {
    "clusterID": "registered-destination",
    "namespaceUID": "namespace-uid",
    "kind": "Deployment",
    "uid": "deployment-uid"
  },
  "eventCutoff": "2026-11-18T19:20:00Z",
  "knowledgeCutoff": "2026-11-18T19:21:00Z"
}
```

Return `schemaVersion`, effective cutoffs, typed nodes/edges, per-container image observations, evidence references, candidate builds and gaps. For example, a user selects a workload and sees its image plus two matching PipelineRuns, with the selected run marked unknown. Distinguish unavailable capture from no match. Report truncation and bind continuation tokens to the authorized query; clients must show partial results as partial.

#### Proposed delivery stages

These milestones need stakeholder agreement. They do not remove the current spike's placement comparison or replay-fixture requirements.

| Stage | Deliverable and gate |
| --- | --- |
| 1. Validate resolution paths | Use a local read-only probe against approved live APIs/exports and Results. Check reference-workflow answers and gaps before committing to a supported CLI or durable history. |
| 2. Retain observed state | After placement approval, add scoped collectors, validated ingestion and the query interface. Prove byte retention, identity, checkpoints and authorization. |
| 3. Historical replay and operations | Add versioned link resolution and both time cutoffs. Demonstrate deletion/expiry, migration/rollback and backup/restore before support or capacity claims. |

#### Argo adapter and evidence

Argo and workload clusters may differ. Register both identities and resolve destination names/servers through trusted configuration. Generated Applications provide actual destinations; an ApplicationSet template alone is desired configuration.

| Input | Fields and checks |
| --- | --- |
| Application identity/destination | UID, resourceVersion, namespace UID; `spec.destination.name`, `server`, `namespace`; trusted installation and cluster IDs. |
| Effective rendering | `spec.source`/`spec.sources`, resolved revisions paired with source indexes, approved path/chart/Helm/Kustomize/plugin inputs and operation overrides. Redact sensitive values. |
| Sync execution | Original sync request, `operation.sync.dryRun`, operationState phase/timestamps and syncResult revisions, sources and resource results. Capture before a later operation overwrites them. |
| Per-resource results | Group/version/kind/namespace/name, status, hook/sync phases and images. The pinned Argo type does not contain a workload UID here. |
| Workload identity | Deployment UID/generation/template; ReplicaSet/Pod controller ownerReference UIDs; each container's requested image, raw imageID, state and observation time. |
| Tracking | Approved tracking method, instance label key and installation ID. Match annotations to the resource's own identity; copied annotations are not management proof. |

Tracking establishes Argo management, not Kubernetes ownership or proof of a specific sync. Label-only collisions stay ambiguous. A GET after sync, matching template or Healthy/Synced status cannot establish which UID/template an earlier operation applied. Retain evidence binding that operation to the actual object; otherwise return candidate GitOps revisions. Demonstrating this binding on supported Argo versions remains a prototype gate.

| Relationship | Evidence needed |
| --- | --- |
| Pod to workload | Registered cluster, namespace UID and container identity; controller ownerReference UIDs through ReplicaSet to Deployment. Names/selectors cannot distinguish recreation. |
| Image to build | Repository-qualified digest, PipelineRun/child TaskRun UIDs, declared outputs and outcomes. Equal content does not select a run or identify the serving registry. |
| Build to source | Configured checkout mapping with repository and resolved full commit. Resolver refSource can identify the Pipeline/Task definition instead of application code; retain multiple inputs separately. |
| Promotion to deployment | A selected run/artifact tied to an immutable GitOps commit or override change, then retained Argo apply evidence for the workload UID/template. |

Map `IMAGE_URL`, `IMAGE_DIGEST` and checkout outputs explicitly; Chains-oriented names alone do not prove signed provenance. Prefer supported structured artifact evidence once its contract is validated. TEPs 0192/0193 remain proposals, so the integration cannot require their proposed API or reinterpret older observations.

#### Worked trace after pruning

This illustrates a complete trace assuming all supporting records are retained:

```mermaid
flowchart TB
  S["Application source repository S<br/>full commit A"] --> R["PipelineRun UID R<br/>child TaskRun evidence + outcome"]
  R --> I["Declared image repository<br/>OCI index digest D"]
  I --> E["Promotion record selects R and D"]
  E --> G["GitOps repository G<br/>immutable commit B"]
  G --> A["Argo Application UID U<br/>saved operation + render inputs"]
  A -->|"Saved apply evidence"| W["Deployment UID W<br/>applied generation + template"]
  W --> X["ReplicaSet UID X"]
  X --> P["Pod UID O / container web<br/>requested image D + raw imageID I"]
  I -->|"Verified descriptor path + platform"| M["Platform manifest digest M"]
  M -. "Verified runtime interpretation" .-> P
```

After R is pruned, saved evidence can still return source A and run R for matching Pods. After X/O disappear, query saved O at its observation time; do not show its old image as a current Pod. Keep source commit A separate from GitOps commit B. Preserve raw imageID: unsupported formats or missing OCI descriptors leave the image match unresolved. Report sidecars, replicas and different rollouts separately.

#### Event profile and relationship language

Use CDEvents' envelope and a stricter profile identified by `schemaUri`. Put scoped resource references, producer inputs/outputs, GitOps values and per-container supporting fields in customData. Use JSON Pointers to identify evidence fields.

```text
CDEvent {
  context: {specversion, source, id, type, timestamp, schemaUri,
            chainId?, links?}
  subject: {id, source?, content}
  customData: {resourceRefs, inputs, outputs, gitops, containers, evidence}
}
```

Use stable administrator-assigned cluster IDs and namespace UIDs bound to tenants by trusted configuration. Replacement clusters/namespaces get distinct identities. Event IDs remain stable on retry and unique across producers within a tenant; reject collisions and keep missing link targets unresolved.

CDEvents links target event context IDs, not Kubernetes UIDs or evidence-record IDs. PATH.from describes progression from the preceding event. This profile uses RELATION/TRIGGER for the causing event and RELATION/ARTIFACT for an artifact event. Keep Kubernetes ownership and Argo management as separately typed evidence. chainId groups events; it does not prove causality or completeness.

Pin envelope, event-type and profile versions separately. Released fixtures use context.specversion 0.5.1; resolve the pinned specification's older specversion prose in conformance checks. RFC 3339 formats timestamps but does not synchronize clocks or prove causality; RFC 6901 defines the evidence pointers.

#### PostgreSQL storage

```text
events(tenant, source, id, event_time timestamptz,
       received_at timestamptz, raw bytea, payload jsonb)
links(tenant, from_source, from_id, target_id, target_source?,
      type, kind, known_at timestamptz)
```

Key events by tenant/source/id, with IDs also unique across producers in a tenant. Preserve original bytes in BYTEA and a JSONB copy for queries; retain supporting source evidence alongside them. Record unresolved links and version their resolution/expiry. Filter known_at by the knowledge cutoff so later resolution cannot change earlier answers. Label collector observation time when source time is unavailable.

Use B-tree indexes for identities, link endpoints and time filters; GIN where JSONB queries need it. Bound recursive queries. No graph extension is required; optional pg_stat_statements needs preloading. Measure query time, storage size and restore duration rather than assuming capacity.

## Considered Options

| Placement | Benefits | Costs and limits |
| --- | --- | --- |
| Separate PostgreSQL service, preferred | Independent deployment retention; original-byte evidence; atomic event/link writes; query changes independent of CI archives. | Another service/database, migrations and support ownership. Capture can lag; some CI identity indexes are duplicated. |
| Extend Tekton Results | Reuse archive APIs, namespace authorization and generic Records. | Still needs Argo/runtime collectors, historical queries and CD retention. Compare encoded original bytes or durable pointers under actual API-size and parent-retention limits. |
| Live APIs / do nothing | No history service or database. | Only surviving records remain queryable; missing historical evidence cannot be reconstructed. |

| Backend | Benefits | Costs and limits |
| --- | --- | --- |
| PostgreSQL, proposed | Transactions, JSONB alongside BYTEA, row security and recursive SQL without a graph extension. | Versioned migrations, recovery procedures and measured traversal limits. |
| SQLite | Small local setup used in the offline PoC. | Single-connection PoC does not establish shared tenant isolation, HA or recovery. |
| Graph database | Native relationship/path queries. | Another operating and permission model; no demonstrated query advantage over PostgreSQL here. |

The preference follows retention and transaction needs, not a measured performance win. Compare the same fixtures and authorization/operating responsibilities before deciding placement.

## Consequences

Captured history can outlive CI resources. The service adds operational work and may lag source APIs. Missed capture, absent promotion receipts, unsigned claims and expired evidence can prevent a complete trace. Adapters need updates when source fields or schemas change.

## Dependencies

Validate deployed Tekton, Argo, Kubernetes, Results and PostgreSQL versions against the profile. Artifact metadata/storage proposals may supply future evidence; they are not deployment prerequisites.

## Security & Compliance

Collectors get scoped read access, no Secret API access or deployment writes. If tracking settings come from argocd-cm, grant get only on that named ConfigMap. Authenticate ingestion, derive tenant/cluster identity from trusted configuration and authorize every referenced namespace, including saved identities after deletion/recreation.

Git and registry fetchers use separate read-only identities. The registry adapter reads descriptors directly using deployment-managed pull-only credentials, such as a mounted file; rotation must not capture credentials or require Secret API access. Restrict repositories, destinations and redirects before attaching credentials. Verify content against the requested digest. Missing credentials, unavailable descriptors or unsupported media types leave explicit gaps.

Apply tenant row security to evidence, events and links. Runtime database roles must not own tables or have SUPERUSER/BYPASSRLS. A shared digest must not reveal another tenant's builds; historical queries use current caller permissions. Exclude credential-bearing URLs and sensitive render values. Retain original signed bytes only when policy permits; redacted/reserialized copies cannot replace them for verification.

## Compatibility & Migration

Collection is opt-in. Backfill surviving resources/archives only; existing pipelines keep working. Complete traces may need configured producer results. Version schema migrations and restores. Rollback stops collection/query access without changing Tekton or Argo reconciliation; retain the database for inspection.

## Operational Readiness

Collector/query ownership, database operations and retention need agreement. The Pipelines integration team and installation owner are proposed participants, not committed staffing. Name backup/recovery owners before acceptance. Monitor capture lag, validation failures, unresolved links and query limits; test recovery and coordinate Results/registry retention.

Capture before upstream expiry. Kubernetes rollout history, Argo operations and Results records have separate limits. Results' watcher may allow requested deletion after its finalizer storage deadline even without confirmed storage; the service cannot treat that finalizer as a history guarantee.

## Testability

| Case | Required result |
| --- | --- |
| Pruned runs/Pods/ReplicaSets; same-name new UID | Retained UID chains answer historical queries; replacements stay separate. |
| Cold start, expired watch, outage during pruning | Record capture boundaries and missing history, never invented observations. |
| Multiple builds, missing promotion/copy/apply evidence | Return candidates or gaps, never a guessed selected run/revision or registry origin. |
| Multi-container/replica/rollout; multi-source Argo; index/platform mismatch | Preserve each container/source association and require verified descriptor paths. |
| Failed/partial/dry-run sync, overwritten operation, copied tracking annotation | Only bind resources covered by saved apply evidence. |
| Duplicate/conflicting IDs, out-of-order links, cycles, late resolution | Stable retries, rejected conflicts, bounded traversal and no changes to earlier replay answers. |
| Tenant isolation, expired evidence, restored backup | Hide unauthorized records, mark expiry and reproduce answers for retained evidence/resolution history. |

## PoCs

Historical public capture and SQLite PoCs demonstrate collection or synthetic replay, not this profile, PostgreSQL or authenticated provenance. Isolated synthetic Results/PostgreSQL checks are narrower than validation of the actual reference deployment.

## Acceptance Criteria

| Gate | Required evidence |
| --- | --- |
| Contract/review | Security, Pipelines/Results and Argo reviewers agree on identity, mappings, profile rules, unsupported cases and ownership. |
| Placement | Equivalent fixtures through real Results API and separate PostgreSQL prototypes; compare bytes, retention, authorization and operating costs. |
| Reference workflow | Actual current-Konflux exports establish routing, tracking, applied parent resource, operator artifact and workload UIDs. Missing access, copy or selected-run receipts remain blockers to a complete trace. |
| Correctness | Worked trace after deletion and all Testability outcomes, including missing evidence and both time cutoffs. |
| Operations | Measure ingestion, query and retention behavior. Test migration, rollback and backup/restore before supported rollout. |

## References

- [Released custom-event envelope schema](https://github.com/cdevents/spec/blob/df02ce0b6563a13bf35cc109993b03b18da8a14a/custom/schema.json).
- [Tekton event formats](https://github.com/tektoncd/pipeline/blob/dff65f9f2609554fed00a6ad4cbd18c197e0ca2d/docs/events.md) and [event-controller configuration](https://github.com/tektoncd/pipeline/blob/dff65f9f2609554fed00a6ad4cbd18c197e0ca2d/config/config-events.yaml).
- [Argo notification webhooks](https://github.com/argoproj/argo-cd/blob/4c145a90834b8068f517d854aa07f4e8f0817392/docs/operator-manual/notifications/services/webhook.md); [unmerged CDEvents proposal #24106](https://github.com/argoproj/argo-cd/pull/24106) and [pinned proposal](https://github.com/argoproj/argo-cd/blob/dcfaf6414c30b0c5403e0d6ae7920b7e4ac31e74/docs/proposals/argocd-cdevents-integration.md).
- [Talk demo templates](https://github.com/argo-multiverse-labs/local-cluster/blob/0b8ee13b5aa9182843d7fbebc0506c8d6b85e7be/argo-cdviz/argocd/notifications-cdevents.yaml); [CDviz collector](https://github.com/cdviz-dev/cdviz-collector/tree/37d4c9716981ccb1f2faf381e58d38c4d5f9ccbc) and [Argo transformer](https://github.com/cdviz-dev/transformers-community/blob/c0f53205e7a23a1b9c83937f6e99aee4c4a287e0/argocd_notifications/to_v0_5.vrl).
- [CDEvents CloudEvents binding](https://github.com/cdevents/spec/blob/df02ce0b6563a13bf35cc109993b03b18da8a14a/cloudevents-binding.md), [PipelineRun example](https://github.com/cdevents/spec/blob/df02ce0b6563a13bf35cc109993b03b18da8a14a/conformance/pipelinerun_finished.json) and [service-deployed example](https://github.com/cdevents/spec/blob/df02ce0b6563a13bf35cc109993b03b18da8a14a/conformance/service_deployed.json).
- [ADR process and product/upstream scope](./0001-adopt-adrs.md).
- [CDEvents v0.5.1 specification](https://github.com/cdevents/spec/blob/df02ce0b6563a13bf35cc109993b03b18da8a14a/spec.md), [event links](https://github.com/cdevents/spec/blob/df02ce0b6563a13bf35cc109993b03b18da8a14a/links.md), [CI events](https://github.com/cdevents/spec/blob/df02ce0b6563a13bf35cc109993b03b18da8a14a/continuous-integration.md) and [deployment events](https://github.com/cdevents/spec/blob/df02ce0b6563a13bf35cc109993b03b18da8a14a/continuous-deployment.md).
- [Argo Application fields](https://github.com/argoproj/argo-cd/blob/7cbfbe9b3677e33f8bd500797fb4ea10bed047b5/pkg/apis/application/v1alpha1/types.go), [tracking](https://github.com/argoproj/argo-cd/blob/7cbfbe9b3677e33f8bd500797fb4ea10bed047b5/docs/user-guide/resource_tracking.md) and [multiple sources](https://github.com/argoproj/argo-cd/blob/7cbfbe9b3677e33f8bd500797fb4ea10bed047b5/docs/user-guide/multiple_sources.md).
- Konflux reference: [build-service build](https://github.com/konflux-ci/build-service/blob/4f3863f7bc1c31c2b627716b75182453933e56b9/.tekton/build-service-push.yaml), [promotion PipelineRun](https://github.com/redhat-appstudio/infra-deployments/blob/d544ce36099dd5f34049fef8532766e1027fbb55/.tekton/build-service-prod-overlay-update.yaml), [promotion Task](https://github.com/redhat-appstudio/infra-deployments/blob/d544ce36099dd5f34049fef8532766e1027fbb55/.tekton/tasks/promote-component.yaml) and [merged promotion PR 15213](https://github.com/redhat-appstudio/infra-deployments/pull/15213).
- Konflux desired state: [production overlay](https://github.com/redhat-appstudio/infra-deployments/blob/d544ce36099dd5f34049fef8532766e1027fbb55/components/build-service/production/base/kustomization.yaml) and [build-service ApplicationSet](https://github.com/redhat-appstudio/infra-deployments/blob/d544ce36099dd5f34049fef8532766e1027fbb55/argo-cd-apps/base/member/infra-deployments/build-service/build-service.yaml).
- Current reference configuration: [operator/ring promotion layout](https://github.com/redhat-appstudio/infra-deployments/blob/c05ae304f2306a99c91f10d5a20a86ebcdfe1795/components/konflux-operator/README.md), [Argo ApplicationSet](https://github.com/redhat-appstudio/infra-deployments/blob/c05ae304f2306a99c91f10d5a20a86ebcdfe1795/argo-cd-apps/overlays/rd-dev/konflux-operator/konflux-operator-appset.yaml) and [ring-0 operator pin](https://github.com/redhat-appstudio/infra-deployments/blob/c05ae304f2306a99c91f10d5a20a86ebcdfe1795/components/konflux-operator/rings/ring-0/base/invariant/kustomization.yaml).
- Pinned operator ownership: [Konflux reconciliation](https://github.com/konflux-ci/konflux-ci/blob/2c522a51296f01b4cf32a4540386ae0a253bb3fb/operator/internal/controller/konflux/konflux_controller.go), [Build Service reconciliation](https://github.com/konflux-ci/konflux-ci/blob/2c522a51296f01b4cf32a4540386ae0a253bb3fb/operator/internal/controller/buildservice/konfluxbuildservice_controller.go) and [controller-reference application](https://github.com/konflux-ci/konflux-ci/blob/2c522a51296f01b4cf32a4540386ae0a253bb3fb/operator/pkg/tracking/tracking.go).
- [Tekton PipelineRun](https://github.com/tektoncd/pipeline/blob/3449daa318e7868447688b4dfbc6ab4e5c838d3c/pkg/apis/pipeline/v1/pipelinerun_types.go), [TaskRun](https://github.com/tektoncd/pipeline/blob/3449daa318e7868447688b4dfbc6ab4e5c838d3c/pkg/apis/pipeline/v1/taskrun_types.go), [resolver provenance](https://github.com/tektoncd/pipeline/blob/3449daa318e7868447688b4dfbc6ab4e5c838d3c/pkg/apis/pipeline/v1/provenance.go) and [checkout commit result](https://github.com/tektoncd/catalog/blob/ee409b23543881457c2f35cbd630ea55732b1856/task/git-clone/0.9/git-clone.yaml).
- [Kubernetes ownership fields](https://github.com/kubernetes/apimachinery/blob/398326f9ce6a1007d932b935b675435d6f5e1ad2/pkg/apis/meta/v1/types.go), [container status](https://github.com/kubernetes/api/blob/a2c84304d35fb510370c5281c8e3a2234cc81e46/core/v1/types.go) and [watch history](https://github.com/kubernetes/website/blob/542bad2ab92dd6ee7916b2b916d84cda64c77f6c/content/en/docs/reference/using-api/api-concepts.md).
- [OCI image indexes](https://github.com/opencontainers/image-spec/blob/4feed4a6674e59d301b9294f187ac46acb2de99f/image-index.md).
- [Results watcher/deletion](https://github.com/tektoncd/results/blob/9d8626118d5582ae95b28107afbdd5b6ba551c9c/docs/watcher/README.md), [retention](https://github.com/tektoncd/results/blob/9d8626118d5582ae95b28107afbdd5b6ba551c9c/docs/retention-policy-agent/README.md) and [Record storage](https://github.com/tektoncd/results/blob/9d8626118d5582ae95b28107afbdd5b6ba551c9c/pkg/api/server/db/model.go).
- PostgreSQL: [JSONB](https://www.postgresql.org/docs/current/datatype-json.html), [binary data](https://www.postgresql.org/docs/current/datatype-binary.html), [recursive SQL](https://www.postgresql.org/docs/current/queries-with.html), [row security](https://www.postgresql.org/docs/current/ddl-rowsecurity.html), [pg_stat_statements](https://www.postgresql.org/docs/current/pgstatstatements.html).
- [RFC 3339](https://www.rfc-editor.org/rfc/rfc3339) and [RFC 6901](https://www.rfc-editor.org/rfc/rfc6901).
- Proposed [TEP-0192](https://github.com/tektoncd/community/pull/1298) and [TEP-0193](https://github.com/tektoncd/community/pull/1301); [Results API TEP](https://github.com/tektoncd/community/blob/main/teps/0021-results-api.md).
- Historical [capture PoC](https://github.com/waveywaves/release-trace/blob/b4adc1ac60a4a9b5bba2070cdf8e0656134ab7a7/docs/collector.md) and [offline history PoC](https://github.com/waveywaves/release-trace/blob/b4adc1ac60a4a9b5bba2070cdf8e0656134ab7a7/docs/offline.md).


## Change Log

2026-12-01: Restored detailed diagrams, contracts, delivery stages and evidence gates while retaining beginner explanations and removing repeated prose.
