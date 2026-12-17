# Foregoer Implementation Plan

> **For agentic workers:** When execution is explicitly authorized, use superpowers:executing-plans to implement this plan task-by-task. Steps use checkboxes for tracking. Current authorization is documentation only: do not execute this plan, create scaffolding, install packages, provision infrastructure, or restart services.

**Goal:** Deliver a measured, public-document context pilot shared by Codex, Claude Code, and Cursor, with portable deployment definitions and a small reviewed client bundle.

**Architecture:** Two thin processes, context and indexer, share one knowledge package. Git owns authoritative documents; PostgreSQL owns a rebuildable full-text/vector index. Client configuration and private infrastructure remain distinct from the service implementation.

**Tech Stack:** Bun/TypeScript workspaces, PostgreSQL + pgvector, MCP, Serena, OpenSpec, hosted embeddings, Langfuse, Docker Compose; existing private OpenTofu/Ansible for later deployment. Exact added dependency versions are reviewed and pinned when their milestone introduces them.

**Spec:** [Foregoer design](../specs/2026-12-17-shared-ai-foundation-design.md). Read both before executing any task.

## Global constraints

- No implementation or deployment is authorized by this document. All tasks below are unchecked future work.
- Initial access: Alex using Codex, Claude Code, and Cursor.
- Pilot: explicitly approved public documents and public-safe queries only; selected unset docs plus shared agent-kit/.github guidance.
- Total pilot budget: $5 USD. Compare two low-cost OpenRouter embedding candidates; NVIDIA optional. No recurring paid service assumption.
- Trace retention: 30 days. Raw conversation logging off. Store benchmark definitions and selected comparison results in Git.
- No private source ingestion in the pilot. Private/local-only support is a later scope, not accidentally enabled by the data model.
- Current repository name and sync destinations stay until an explicit, compatible migration is reviewed. No repository rename, automatic bundle updates, or bulk tool retirement.
- Service code may live in agent-kit under the accepted design, but distribution stays a small reviewed bundle. Update existing policy/checks explicitly rather than weakening them to pass.
- No background coding workers, orchestrator, whole-code embeddings, external reranking, or model judges in this pilot.
- One indexing job at a time initially. Hosted provider failure degrades to full-text search; Langfuse failure does not block queries.
- Existing Langfuse remains a separate deployment and is currently stopped. Restart requires deployment authorization, not merely approval of this plan.
- Preserve exact dependency pins, frozen installs, user changes, existing consumer files, and Alex's commit identity. Use short existing-style commit subjects; no AI attribution.

## Delivery and decision gates

Alex approved reorganizing this plan into five sequential milestones. Each produces an independently reviewable result; a milestone can use several small PRs. All checkboxes remain future work. Approval of this plan is not implementation or deployment authorization.

| Milestone | Deliverable | Dependency |
| --- | --- | --- |
| 1. Prove the connection | Reviewed corpus, minimal endpoint, authenticated three-client smoke test | Implementation authorization |
| 2. Reliable text retrieval | Reproducible database fixture, ingestion, citations, baseline evaluation | Milestone 1 contracts |
| 3. Measured semantic retrieval | Budgeted embeddings, hybrid search, Langfuse comparisons | Milestone 2 baseline; provider and data-policy review before paid calls |
| 4. Package the working setup | Managed adapters, OpenSpec/Serena integration, portable deployment assets | Working and evaluated core |
| 5. Prepare deployment | Private infrastructure plan, recovery validation, controlled rollout | Separate deployment authorization before any live changes |

Choose and test MCP transport/authentication in Milestone 1. Exact homelab routing, VM identity, and secrets remain Milestone 5 decisions. If a disposable environment cannot exercise the selected authentication mechanism, record that gate as incomplete rather than claiming client parity. Start with Alex and explicit repository permissions; no team-management UI or general identity platform.

Before paid calls in Milestone 3: select exact model/provider routes, verify rates and data handling, and authorize credentials and public inputs within the $5 total budget. Before live changes in Milestone 5: review placement, private infrastructure ownership, network, backups, and recovery objectives. pve-03 remains recommended, not reserved. Proposed recovery targets remain at most 24 hours of lost index state and recovery within one working day, subject to review and restore evidence.

## Review focus

- A public-looking query contains private text: request-level authorization prevents external processing (Milestone 3).
- An update fails halfway through: readers retain the previous complete snapshot (Milestone 2).
- A cached citation is fetched after revocation or expiry: every retrieval path rechecks policy and returns an explicit unavailable result (Milestone 2).
- Concurrent requests or restoration of an old database would reuse the $5 allowance: durable reservations and post-restore reconciliation prevent renewed spending (Milestone 3).
- A release path changes or schema rollback is incompatible: persistent storage identity is retained and unsafe rollback is refused (Milestones 4–5).

## File and interface map

All paths below are proposed future files unless identified as existing. No empty package or directory is created until its task needs it.

| Area | Files | Responsibility |
| --- | --- | --- |
| Existing distribution | `sync.mjs`, `checks/sync.test.mjs`, `checks/shipped.test.mjs`, `rules/*.md`, `templates/AGENTS.md`, `templates/CLAUDE.md` | Preserve tested sync behavior; make changes explicit |
| Consumer definitions | `templates/clients/{codex,claude,cursor}/`, `templates/sources/schema.json`, `templates/sources/public.example.json`, `tools/catalog.json` (minimal core profiles first) | Canonical bundle inputs and source contract |
| Export | `scripts/export-clients.ts`, `checks/client-export.test.ts` | Client-specific adapters from shared definitions |
| Shared types | `packages/knowledge/src/contracts.ts` | Manifest, identity, query/result, index, provider contracts |
| Knowledge | `packages/knowledge/src/{sources,indexing,retrieval,embeddings,telemetry}/`, `packages/knowledge/src/database/`, `packages/knowledge/migrations/` | All shared runtime behavior; unit tests beside code |
| Processes | `apps/context/src/main.ts`, `apps/context/src/mcp.ts`, `apps/indexer/src/main.ts` | Wiring, transport, scheduling; no duplicated knowledge policy |
| Evaluation | `evaluations/datasets/public-context.json`, `evaluations/run.ts`, `evaluations/reports/` | Versioned corpus/query cases and comparisons |
| Deployment | `deploy/services/{context,postgres}/compose.yaml`, `deploy/environments/example/compose.yaml`, `deploy/environments/example/settings.env.example`, `deploy/checks/`, app Dockerfiles | Portable assets, not private deployment |

Each runtime workspace gets its own manifest; the root declares `apps/*` and `packages/*` and one `bun.lock`. Keep the current `bun run check` tests intact and extend that command to include new checks as they exist. Do not add a generic utilities package or move existing tests solely for symmetry.

## Milestone 1: Prove the connection

**Files:** Create `docs/compatibility.md`, `templates/sources/schema.json`, `templates/sources/public.example.json`, `evaluations/datasets/public-context.json`, `apps/context/src/{main,mcp}.ts`, and `checks/connection-smoke.test.ts`. Modify root workspace configuration when this first runnable app needs it. Reconcile only relevant existing policy/checks in `CLAUDE.md` and `rules/`; keep `sync.mjs` destinations unchanged.

**Interfaces:** A version-1 `SourceManifest` declares approved origin, integration branch, included paths, document states, and external-processing policy. Pilot sources require `visibility: "public"`; passage export also requires `externalProcessing: "allowed"`. States are `current | proposed | historical | superseded`. Start with an MCP `status` operation against fixtures; never describe fixture results as a live index. Authentication resolves a server-side `AccessContext` for Alex and authorized repositories, not tool-supplied identity claims.

- [ ] Select a small explicit public-document allowlist from unset, agent-kit, and .github. Review contradictions, authority/status, and supersession before indexing. Record actual paths and revisions, not just repository names. Use about 20 real questions with expected sources, no-answer cases, and clear success criteria; reserve a subset for final comparison rather than tuning every case.
- [ ] Record tested Bun/client/MCP SDK versions and choose the transport/authentication mechanism supported by all three clients. Record native configuration requirements and the intended homelab connection model; do not introduce a custom auth system solely for this pilot.
- [ ] Write tests rejecting private manifests, unknown states, arbitrary origins/path escapes, missing credentials, invalid/revoked identities, and unauthorized scopes. Confirm failures using `bun test checks/connection-smoke.test.ts` before implementing the endpoint and source validation.
- [ ] Implement the smallest fixture-backed endpoint with explicit authenticated scope. Use minimal native configuration in each client; do not build the managed exporter, full tool catalog, or framework profiles yet. Do not expose a network service with test identities outside its isolated test environment.
- [ ] Demonstrate connection, successful status retrieval, and denied access in Codex, Claude Code, and Cursor using the chosen transport/authentication path. Record differences and incomplete gates.
- [ ] Run the existing `bun run check` plus new tests. Commit the compatibility contract and working smoke test as a focused reviewable change.

**Exit:** The selected connection method actually works across the three clients, and the initial source/evaluation corpus is reviewed. No hosted embeddings, production deployment, or org-wide client changes.

## Milestone 2: Build reliable text retrieval

**Files:** Create `packages/knowledge/{package.json,src/contracts.ts,migrations/}`, `src/sources/{manifest,git}.ts`, `src/indexing/chunks.ts`, `src/database/snapshots.ts`, `src/retrieval/{search,fetch,status}.ts`, adjacent tests, `apps/indexer/src/main.ts`, and `evaluations/run.ts`. Introduce `deploy/environments/test/compose.yaml` now for a disposable pinned PostgreSQL/pgvector fixture; production assets come later.

**Interfaces:** `loadManifest(input: unknown): SourceManifest`; `collectSource(manifest, revision): Promise<SourceDocument[]>`; `publishSnapshot(snapshot: SourceSnapshot): Promise<void>`; `search(request: SearchRequest, access: AccessContext): Promise<SearchResult>`; `fetch(request: FetchRequest, access: AccessContext): Promise<SourcePassage>`; `status(access: AccessContext): Promise<IndexStatus[]>`. Define shared types once in `contracts.ts`. Search accepts repo scope, status/version filters, query text, and capped output budget; returns citations, source revisions, freshness, and effective mode.

- [ ] Add a reproducible database fixture with explicit test project/storage identity, dummy secrets, no production Docker context, and documented cleanup confined to test resources. Validate its resolved configuration before starting it in an authorized disposable environment.
- [ ] Write ingestion tests for chunk boundaries, exclusions, duplicates, invalid encodings, symlinks/path traversal, deleted paths, and partial failure before publication. Assert failed publication leaves the old complete snapshot active. Run `bun test packages/knowledge/src/sources packages/knowledge/src/indexing packages/knowledge/src/database` and confirm failures.
- [ ] Implement approved Git reads without executing repository scripts, heading-aware chunks, reviewed source-status metadata, retryable jobs, and transactional snapshot activation. Run one indexing job at a time initially; add workspace manifests only for packages now used.
- [ ] Write retrieval tests for current-repo/shared scope, explicit cross-repo access, denied repos, proposals/history, exact identifiers, no-answer results, stale revisions, bounded outputs, and malformed/oversized requests. Implement cited full-text retrieval and reuse Milestone 1 authentication in every API/MCP operation.
- [ ] Implement a concrete initial snapshot policy: retain the active revision and ordinary superseded snapshots for 30 days. Current search uses the active revision; exact historical fetch is permitted only during retention and while the source remains authorized. Expired citations return `source_expired`, never silently substitute newer text. This 30-day index policy is an implementation proposal, separate from the accepted trace-retention period.
- [ ] On deletion/revocation, immediately deny access to all stored revisions and dependent retrieval caches, regardless of ordinary retention. Purge affected source text and vectors within 24 hours from the active service; do not reuse their cached embeddings on reappearance without renewed policy checks. Backup copies follow the separately reviewed backup lifecycle. No query-result cache is needed initially.
- [ ] Test fetch after revocation, expired historical citations, garbage collection, and restore of a stale snapshot. Restore must refresh current manifests/revocations before serving requests; if it cannot, retrieval stays unavailable. Cap corpus bytes/chunk count and reject or pause ingestion at its configured limit rather than silently deleting active sources.
- [ ] Establish a metadata-only evaluation event/report interface now, before embeddings. Run the reviewed fixed dataset to record correct-source retrieval, citation validity, latency, output size, and no-answer behavior. Keep reproducible corpus/configuration IDs and baseline results; ordinary tests make no external model calls.
- [ ] Run retrieval/database integration tests plus `bun run check`, then commit the independently usable text-search service and baseline.

**Exit:** A reproducible text-only service with current citations, recoverable indexing, explicit retention/deletion behavior, and a measured baseline. No vector model selection is required to review this result.

## Milestone 3: Add measured semantic retrieval

**Files:** Create `src/embeddings/{provider,openrouter,budget}.ts`, `src/retrieval/hybrid.ts`, `src/telemetry/langfuse.ts`, vector/budget migrations, and adjacent tests. Extend `evaluations/run.ts`; add public comparison reports under `evaluations/reports/`.

**Interfaces:** `EmbeddingConfig` records provider route, model, dimensions, preprocessing revision, and query/document convention. `embedPublic(request, config): Promise<EmbeddingBatch>` requires explicit external-processing authorization. `reserveCost(requestId, maximumUsd): Promise<Reservation>` and `settleCost(reservationId, actualUsd)` use durable atomic accounting. `recordRetrieval(event: RetrievalEvent): void` exports metadata without raw queries/passages. `runEvaluation(cases, configuration): Promise<EvaluationReport>` uses the same corpus and criteria as the baseline.

- [ ] Before paid calls, record two inexpensive OpenRouter routes, exact model settings, current rates/terms, public input approval, and credential delivery. NVIDIA remains optional; do not add another adapter without actually evaluating it. If a conservative cost bound is unavailable, do not call that route.
- [ ] Integrate Langfuse measurement before the first live semantic comparison. Test metadata-only exports, bounded queues, dropped-event reporting, unknown costs, and nonblocking failure. Use a mock receiver until live Langfuse access/restart is authorized. Record local baseline reports meanwhile; live reporting stays an explicit incomplete gate.
- [ ] Verify enforcement of 30-day trace retention on the installed Langfuse version before exporting live traces. No raw conversation logging, hidden reasoning, external model judges, or unreviewed evaluator text exports.
- [ ] Write tests asserting zero outbound calls for unapproved documents or queries, even when they mention public libraries; authorization is a policy decision, not a claim that an automatic classifier detects all private text. Test concurrent reservations near $5, uncertain timeouts, retries, provider failures, dimension mismatch, and incompatible model/index configurations.
- [ ] Implement one narrow provider adapter, content/configuration-keyed embedding cache, bounded batches/retries, and hybrid rank fusion. Use integer micro-USD for accounting, conservatively rounded reservations, and stable request IDs. Keep ambiguous/unfinished requests reserved; no automatic release when a request may have been billed. Every retry that could be billed gets its own reserved allowance.
- [ ] Add a post-restore spending gate: restored/copied budget state cannot resume outbound paid calls automatically. Require an operator reconciliation against provider-side usage and reservations outside the restored snapshot, or keep paid calls disabled. If reliable remaining credit cannot be established, reserve the uncertainty against the same $5 pilot cap; never assume a new allowance. Test restoration of an older ledger after later spending.
- [ ] Run `bun test packages/knowledge/src/embeddings packages/knowledge/src/retrieval packages/knowledge/src/telemetry` with mocks in CI. Add labeled full-text fallback when providers are unavailable; do not silently use another embedding model.
- [ ] Run authorized comparisons within the cap using separate index versions, including the held-out cases. Require all access/deletion cases to pass and all citations to resolve. Hybrid retrieval must match or improve correct-source retrieval; also report latency, context size, cost, and small-sample limits. If it adds no value, retain text retrieval and investigate before expanding.
- [ ] Commit implementation and nonsecret evaluation evidence in reviewable changes. Model switches activate a complete index atomically and retain an eligible previous index for rollback within the retention policy.

**Exit:** Measured evidence for or against the semantic layer, functioning budget/recovery controls, and verified telemetry behavior. No production deployment or silent increase of the budget.

## Milestone 4: Package the working setup

**Files:** Create `templates/clients/{codex,claude,cursor}/`, minimal `tools/catalog.json`, `scripts/export-clients.ts`, `checks/client-export.test.ts`, and `checks/context-pilot.test.ts`. Add app Dockerfiles, `deploy/services/{context,postgres}/compose.yaml`, `deploy/environments/example/{compose.yaml,settings.env.example}`, `deploy/checks/compose.test.ts`, and `deploy/README.md`. Modify sync only through an expressly reviewed managed-path migration.

**Interfaces:** `exportClients(bundle, targetRoot, mode: "check" | "write")` reports managed changes/conflicts. Exact reviewed bundle revisions supply guidance; user-edited files are not overwritten. OpenSpec owns its generated artifacts. Compose uses stable project/storage identities, pinned images, health checks, a separate migration action, and explicit environment assembly.

- [ ] Derive client templates from the configurations proven in Milestone 1. Test idempotence, user-edit conflicts, path escapes, unmanaged settings preservation, and server code excluded from the distributed bundle. Preserve the current root `sync.mjs` entry point/consumer compatibility during migration.
- [ ] Test pinned OpenSpec in a disposable fixture, document file ownership, and ensure Foregoer does not regenerate the same artifacts. Verify a change/resume flow and a Serena code lookup in each client. Report any client/version limitations instead of claiming parity from discovery alone.
- [ ] Keep the catalog limited to the working core. Document optional framework integrations already discussed, including Drizzle, but defer implementing the full profile catalog until a concrete task needs it. Do not change permission grants or install unrelated tools.
- [ ] Add Compose checks rejecting unpinned images, secret values in examples, database host-port exposure, privileged containers/host sockets, and release-dependent volume names. Keep test fixture port access isolated and explicit; it is not the production exposure policy.
- [ ] Implement portable modules and a safe example assembly with one clear override per module. Fit the proposed 4-vCPU/8-GiB VM budget with OS headroom, using measurements to choose service limits. Validate using the pinned Compose CLI and dummy secrets with `config --quiet`.
- [ ] In an authorized disposable environment, test migrations, dependency failure, retries/restarts, release A-to-B data persistence, backup/restore, and refusal of incompatible-schema rollback. Explain that image rollback does not undo migrations.
- [ ] Run cross-client acceptance for public-doc retrieval, branch/index mismatch, unavailable-service fallback, source revocation, and model switching. Run the full repository checks and document actual results.
- [ ] Show Foregoer and existing Langfuse as independent Compose projects following the same operating contract. Do not refactor or move Langfuse. Commit packaging and docs; defer organization-wide updates until pilot acceptance.

**Exit:** Reviewed client distribution and portable deployment assets proven against the working core. Building deployment assets does not authorize applying them.

## Milestone 5: Prepare deployment

**Files:** After confirming the authoritative private infrastructure repos, propose a dedicated `foregoer-01/` OpenTofu stack and Ansible `roles/foregoer/`, `playbooks/foregoer.yml`, inventory entries, and private assembly. These names are proposed, not verified current paths; none belongs in public agent-kit.

**Interfaces:** OpenTofu owns VM/state; Ansible deploys pinned portable release assets plus private configuration. Auth uses the mechanism proven in Milestone 1, with final homelab routing and scoped credentials. No second manually maintained copy of service definitions.

- [ ] Review pve-03 selection, VM ID, OS, network, ingress, and secrets. Recheck configured reservations, thin-pool headroom, and planned guest restarts. Back up OpenTofu state and commit provider locks for the new stack.
- [ ] Prepare a diff/plan containing only new Foregoer resources; do not apply legacy definitions that would recreate existing guests or disks. Verify selected authentication works through the real planned ingress before claiming deployment readiness.
- [ ] Confirm nightly backup selection and inclusion of every persistent Foregoer disk. Specify database-consistent backup, off-VM state backup, retention, and the proposed recovery targets. Verify restoration in an isolated environment, including current-source policy refresh and the post-restore paid-call gate.
- [ ] Present concrete infrastructure changes for explicit deployment authorization. No apply, playbook deployment, VM start, or Langfuse restart before authorization. Unresolved host choices block deployment, not earlier local tests.
- [ ] After authorization only, provision and configure, verify authenticated access and client acceptance, check the first real backup and isolated restore, and record measured recovery. Keep existing Langfuse separate and use its approved endpoint.
- [ ] Roll out selected repo manifests and bundle pins gradually. Background workers, framework-profile expansion, broad tool retirement, and repository renaming remain separate work.

**Exit:** Initially a reviewable deployment plan; actual rollout and recovery evidence only after separately authorized execution.

## Current plan validation

Self-review checked the design against all five milestones. Corpus and connection come first; a reproducible database and baseline precede embeddings; Langfuse instrumentation precedes semantic comparisons; managed distribution follows a proven core; live deployment stays separate. Retention and budget recovery have explicit tests. The 30-day superseded-index retention and 24-hour active-service purge are proposed implementation defaults for review, not claims of running behavior.

Existing repository checks validate this documentation PR only. None of the future runtime tests has run. Merging documentation does not authorize implementation. The next action is review of the revised plan.
