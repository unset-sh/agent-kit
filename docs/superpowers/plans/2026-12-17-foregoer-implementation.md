# Foregoer Implementation Plan

> **For agentic workers:** When execution is explicitly authorized, use superpowers:executing-plans to implement this plan task-by-task. Steps use checkboxes for tracking. Current authorization is documentation only: do not execute this plan, create scaffolding, install packages, provision infrastructure, or restart services.

**Goal:** Deliver a measured, public-document context pilot shared by Codex, Claude Code, and Cursor, with portable deployment definitions and a small reviewed client bundle.

**Architecture:** Two thin processes, context and indexer, share one knowledge package. Git owns authoritative documents; PostgreSQL owns a rebuildable full-text/vector index. Client configuration and private infrastructure remain distinct from the service implementation.

**Tech Stack:** Bun/TypeScript workspaces, PostgreSQL + pgvector, MCP, Serena, OpenSpec, hosted embeddings, Langfuse, Docker Compose; existing private OpenTofu/Ansible for later deployment. Exact added dependency versions are reviewed and pinned in Task 1.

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

Treat this as one dependency-ordered pilot with separately reviewable changes: client/source contract (Tasks 1–2), knowledge service (3–6), measured pilot (7), deployment assets (8), private provisioning and rollout (9). Do not roll out the client bundle across the org before the pilot passes.

Before Task 1 implementation: Alex must authorize implementation. Resolve the selected client/OpenSpec versions and managed-file contract in that first PR. Before Task 5 live calls: select exact provider/model routes, review data handling, and authorize credentials and public evaluation inputs within the accepted budget. Before Task 9: select final host/VM identity/network, authentication/ingress, private deployment owner, and backup/recovery targets. pve-03 is recommended but not reserved. Proposed recovery targets are 24-hour maximum index-state loss and recovery within one working day; these remain review targets, not guarantees.

The deferred choices block only their dependent steps. Local fixtures, mocks, and design validation do not require selecting a homelab IP or paid provider in advance. A plan change affecting scope or data handling comes back for review.

## Review focus

Five important conditions must have explicit tests:

1. A public-looking query includes private pasted text: external embedding requires request authorization; source visibility alone grants nothing (Task 5).
2. Indexing fails halfway through a source update: readers see the old complete revision, never a partial mixture (Task 3).
3. Access is revoked after search but before fetch: fetch rechecks scope and refuses the old result (Task 4).
4. Two requests approach the final budget cents concurrently: reservations prevent starting requests beyond the $5 cap (Task 5).
5. A deployment switches release directories: the database identity and data persist; rollback cannot silently undo an incompatible migration (Task 8).

## File and interface map

All paths below are proposed future files unless identified as existing. No empty package or directory is created until its task needs it.

| Area | Files | Responsibility |
| --- | --- | --- |
| Existing distribution | `sync.mjs`, `checks/sync.test.mjs`, `checks/shipped.test.mjs`, `rules/*.md`, `templates/AGENTS.md`, `templates/CLAUDE.md` | Preserve tested sync behavior; make changes explicit |
| Consumer definitions | `templates/clients/{codex,claude,cursor}/`, `templates/sources/schema.json`, `templates/sources/public.example.json`, `tools/catalog.json`, `tools/profiles/*.json` | Canonical bundle inputs and source contract |
| Export | `scripts/export-clients.ts`, `checks/client-export.test.ts` | Client-specific adapters from shared definitions |
| Shared types | `packages/knowledge/src/contracts.ts` | Manifest, identity, query/result, index, provider contracts |
| Knowledge | `packages/knowledge/src/{sources,indexing,retrieval,embeddings,telemetry}/`, `packages/knowledge/src/database/`, `packages/knowledge/migrations/` | All shared runtime behavior; unit tests beside code |
| Processes | `apps/context/src/main.ts`, `apps/context/src/mcp.ts`, `apps/indexer/src/main.ts` | Wiring, transport, scheduling; no duplicated knowledge policy |
| Evaluation | `evaluations/datasets/public-context.json`, `evaluations/run.ts`, `evaluations/reports/` | Versioned corpus/query cases and comparisons |
| Deployment | `deploy/services/{context,postgres}/compose.yaml`, `deploy/environments/example/compose.yaml`, `deploy/environments/example/settings.env.example`, `deploy/checks/`, app Dockerfiles | Portable assets, not private deployment |

Each runtime workspace gets its own manifest; the root declares `apps/*` and `packages/*` and one `bun.lock`. Keep the current `bun run check` tests intact and extend that command to include new checks as they exist. Do not add a generic utilities package or move existing tests solely for symmetry.

## Task 1: Reviewed source and client contracts

**Files:** Modify existing `CLAUDE.md`, `rules/org.md`, `rules/working.md`, and affected checks only where the new scope requires it. Create `templates/sources/schema.json`, `templates/sources/public.example.json`, `checks/source-manifest.test.mjs`, and a short compatibility decision in `docs/`. Preserve existing `sync.mjs` destinations.

**Interfaces:** A version-1 `SourceManifest` declares an allowlisted repository URL, integration branch, included paths, document states, and external-processing policy. For the pilot require `visibility: "public"`; external passage processing still requires `externalProcessing: "allowed"`. States are `current | proposed | historical | superseded`. Unknown status is not treated as current.

- [ ] Record exact tested Bun, client, Serena, OpenSpec, MCP SDK, and database candidate versions; retain current pins where compatible. Identify native client discovery paths and overlapping files before generating adapters.
- [ ] Write manifest tests for an accepted public fixture and rejection of private sources, unknown statuses, traversal paths, arbitrary repository origins, and unsupported schema versions. Run `bun test checks/source-manifest.test.mjs`; confirm new behavior fails before implementation.
- [ ] Implement schema/validation and update scoped policy wording. Keep executable server source out of the installed bundle; retain existing refusals unless an expressly reviewed contract change replaces them.
- [ ] Run `bun run check`: existing 56 tests and new checks pass. Document unresolved native compatibility honestly.
- [ ] Commit a focused contract/policy change for review; no source content is fetched or exported off-host.

## Task 2: Three client adapters and OpenSpec integration

**Files:** Create `tools/catalog.json`, task profiles, client templates, `scripts/export-clients.ts`, `checks/client-export.test.ts`. Modify sync only after the managed path contract from Task 1 is reviewed. Keep the root `sync.mjs` entry point compatible if internals move.

**Interfaces:** `exportClients(bundle, targetRoot, mode: "check" | "write")` returns planned managed-file changes and conflicts. Inputs identify an exact reviewed bundle revision; writes are confined to approved paths. Existing user edits cause a conflict, not an overwrite. OpenSpec owns its generated artifacts; Foregoer must not independently regenerate the same file.

- [ ] Add fixture tests for all three clients, idempotence, edited-file conflicts, path escapes, unmanaged settings preservation, and server code excluded from bundle output. Run `bun test checks/client-export.test.ts`; confirm failures.
- [ ] Implement canonical-to-client export and minimal task profiles, including optional Context7, Svelte, Better Auth/OpenFGA docs, and Drizzle inspection. Do not hardcode local machine paths, credentials, or new permissions.
- [ ] Install pinned OpenSpec only in a disposable authorized fixture during execution, verify its native file ownership, and test that Foregoer exports do not overwrite it. Do not initialize every consuming repo.
- [ ] Run export tests plus `bun run check`; manually verify rules/skills discovery and actual task invocation in Codex, Claude Code, and Cursor. Record unavailable clients as incomplete gates.
- [ ] Commit adapters separately from the knowledge runtime.

## Task 3: Public source ingestion and atomic snapshots

**Files:** Create `packages/knowledge/package.json`, `src/contracts.ts`, `src/sources/manifest.ts`, `src/sources/git.ts`, `src/indexing/chunks.ts`, `src/database/snapshots.ts`, initial migration, and adjacent tests. Add workspace configuration only now. Create `apps/indexer/src/main.ts` when it first runs this path.

**Interfaces:** `loadManifest(input: unknown): SourceManifest`; `collectSource(manifest, revision): Promise<SourceDocument[]>`; `publishSnapshot(snapshot: SourceSnapshot): Promise<void>`. Documents carry repo/path/revision, status, scope, content hash, and citation boundaries. `SourceSnapshot` identifies a complete repo revision, not a partially committed batch.

- [ ] Write tests using local public fixtures for heading-aware chunks, exclusions, deletion, duplicate content, invalid encodings, symlinks/path traversal, and a failure between chunk insertion and publication. Assert the active snapshot remains unchanged on failure.
- [ ] Confirm failures with `bun test packages/knowledge/src/sources packages/knowledge/src/indexing packages/knowledge/src/database`.
- [ ] Implement allowlisted Git reads without running source scripts; parse document status from reviewed metadata. Use staged records and transactional activation of a complete snapshot. Use one retryable indexing worker initially; failed jobs preserve the prior complete revision.
- [ ] Run database integration tests against a disposable pinned PostgreSQL instance, confirm deletion/revocation behavior and restart-safe job retry. Fixtures must not reach external providers.
- [ ] Commit ingestion plus its usable indexer entry point.

## Task 4: Cited full-text context API and MCP

**Files:** Create `src/retrieval/search.ts`, `src/retrieval/fetch.ts`, `src/retrieval/status.ts`, `apps/context/` entry points and adapter tests. Add a versioned public benchmark dataset in `evaluations/datasets/public-context.json` now, before vector search exists.

**Interfaces:** `search(request: SearchRequest, access: AccessContext): Promise<SearchResult>`; `fetch(request: FetchRequest, access: AccessContext): Promise<SourcePassage>`; `status(access): Promise<IndexStatus[]>`. Search accepts explicit repo scope, status/version filters, query text, and a capped result budget. AccessContext is server-derived; never trust identity claims in tool arguments. Results expose citations, revision, freshness, and effective retrieval mode. Fetch rechecks access.

- [ ] Write tests for default current-repo/shared scope, explicit cross-repo scope, denied repos, proposed/historical filtering, exact identifiers, stale snapshots, inaccessible fetch after revocation, and bounded outputs. Assert fabricated citations are impossible because each passage maps to a stored source revision.
- [ ] Run the new retrieval and transport tests and confirm failure.
- [ ] Implement text retrieval, shared authorization, and thin MCP transport. Choose tested SDK adapters rather than writing a protocol implementation. Use test identities locally; do not expose an unauthenticated network service while deployment identity is undecided.
- [ ] Run tests and record baseline correct-source retrieval, latency, and context size on the fixed public dataset. Test oversized/malformed requests and provider-independent offline operation.
- [ ] Commit an independently usable text-search service; vector retrieval is not a prerequisite for reviewing this task.

## Task 5: Budgeted hosted embeddings and hybrid search

**Files:** Create `src/embeddings/provider.ts`, `src/embeddings/openrouter.ts`, `src/embeddings/budget.ts`, `src/retrieval/hybrid.ts`, vector/budget migration, and adjacent tests.

**Interfaces:** `EmbeddingConfig` records provider route, model, dimensions, preprocessing revision, and query/document convention. `embedPublic(request, config): Promise<EmbeddingBatch>` consumes explicitly authorized public input. `reserveCost(requestId, maximumUsd): Promise<Reservation>` and `settleCost(reservationId, actualUsd)` use durable atomic accounting. Provider actual-cost reconciliation never retroactively authorizes an over-budget request.

- [ ] Before any real API request, record the chosen two model routes, current rates/terms, authorized public corpus and query list, and credential provisioning method. If a reliable conservative cost bound cannot be established, do not call that route.
- [ ] Write tests asserting no outbound call for unapproved input, even for public-library queries; two concurrent reservations cannot exceed $5; repeated content reuses cached vectors; changed models cannot search old vector spaces; dimension mismatch fails explicitly; timeout yields labeled full-text fallback.
- [ ] Confirm failures, then implement the adapter, persistent reservation ledger, content/configuration-keyed cache, batching, retries, and rank fusion. Avoid a generic provider plugin framework; add a second adapter only if NVIDIA is actually evaluated.
- [ ] Run `bun test packages/knowledge/src/embeddings packages/knowledge/src/retrieval`. Test restart recovery of unsettled reservations and rate-limited responses without duplicate spending. Use mocked providers for ordinary CI.
- [ ] Run authorized public experiments within the cap and commit code plus nonsecret model/configuration metadata. Build separate index versions for each embedding configuration; do not change the active model silently.

## Task 6: Langfuse measurement from the pilot's first comparison

**Files:** Create `src/telemetry/langfuse.ts`, its tests, `evaluations/run.ts`, and a reviewed report format under `evaluations/reports/`.

**Interfaces:** `recordRetrieval(event: RetrievalEvent): void` accepts source IDs/revisions, configuration, timing, mode, usage/cost availability, and scores; raw source/query text is absent by default. `runEvaluation(cases, configuration): Promise<EvaluationReport>` uses a fixed source snapshot and expected source references.

- [ ] Implement this task alongside Tasks 4–5: capture the text baseline first and have measurement ready before live embedding comparisons. Do not postpone instrumentation until after pilot results.
- [ ] Write tests for metadata-only export, redaction, bounded queues during outages, unavailable cost represented as unknown, and evaluation provenance. Confirm failures with `bun test packages/knowledge/src/telemetry`.
- [ ] Implement the adapter and comparison runner. Use a mock receiver until restart/access to existing Langfuse is authorized; do not start its stopped VM as a test side effect.
- [ ] Verify 30-day retention is actually configurable/enforced on the installed Langfuse version before storing live traces. If not, document and review the deletion mechanism first. Dataset definitions and selected public comparison reports remain in Git.
- [ ] Commit instrumentation and evaluation independently. Human review validates citation support; do not substitute an unreviewed model judge.

## Task 7: End-to-end pilot acceptance across clients

**Files:** Create `checks/context-pilot.test.ts`, safe cross-client fixtures, and `docs/pilot-results.md`. Modify `bun run check` to include the completed relevant suites.

**Interfaces:** Uses the reviewed client bundle, search/fetch/status service, versioned index, and evaluation report from previous tasks. No new source authority or API capability.

- [ ] Test one public-document task in each client, an OpenSpec change/resume flow, a code lookup with Serena, service-unavailable fallback, and a branch newer than the shared index. Handoffs require committed artifacts or an explicitly shared workspace.
- [ ] Test model-index switching/rollback, denied source access after cached search, indexing crash/retry, and concurrent budget reservations end-to-end. Run `bun test checks/context-pilot.test.ts` and the full repository check.
- [ ] Require every access/deletion case to pass and every citation to resolve. Hybrid retrieval must match or improve the reviewed baseline; report latency, context size, cost, and small-dataset limitations. If it does not improve value, retain the text baseline and investigate instead of expanding scope.
- [ ] Record actual client versions, commands/results, and incomplete checks. Commit the report for review before organization-wide adoption.

## Task 8: Portable Compose definitions and lifecycle validation

**Files:** Create `apps/context/Dockerfile`, `apps/indexer/Dockerfile`, `deploy/services/context/compose.yaml`, `deploy/services/postgres/compose.yaml`, `deploy/environments/example/{compose.yaml,settings.env.example}`, `deploy/checks/compose.test.ts`, and `deploy/README.md`.

**Interfaces:** One explicit Compose project, pinned images, persistent storage independent of release path, file-based secrets where supported, separate migration action, and observable health states. Environment assembly includes portable modules with one explicit override per module. No homelab addresses or real secrets in the application repo.

- [ ] Write checks rejecting unpinned images, database host ports, secret values in example settings, privileged containers/host sockets, and release-dependent volume identities. Verify references and inclusion paths in the full assembled model.
- [ ] Implement modules and safe example configuration. Allocate within the proposed 4-vCPU/8-GiB VM envelope with headroom for the OS; finalize limits using pilot observations, not arbitrary identical limits for every service.
- [ ] Validate using the pinned Compose CLI with dummy secrets and `docker compose ... config --quiet`. In an authorized disposable environment, test migrations, unhealthy dependencies, process restarts, and release A-to-B switching without data loss. No production Docker context is used.
- [ ] Rehearse backup/restore and incompatible-schema rollback refusal. Confirm image rollback does not claim to undo migrations. Document stable storage ownership and startup retry behavior.
- [ ] Show Langfuse as a second example of the same operating contract, keeping its existing deployment and storage unchanged. Commit deployment assets; creating them is not authorization to deploy them.

## Task 9: Private provisioning plan and controlled rollout

**Files:** Only after identifying the authoritative private repos, propose a dedicated `foregoer-01/` OpenTofu stack and `roles/foregoer/`, `playbooks/foregoer.yml`, inventory entries, and private environment assembly in Ansible. These are proposed names, not verified existing paths. Do not create them in agent-kit or modify unrelated stacks.

**Interfaces:** OpenTofu owns VM resources/state; Ansible installs a pinned Foregoer release and private environment; the application repo owns portable modules. Infrastructure consumes release assets instead of maintaining a second service-definition copy.

- [ ] Review pve-03 selection, VM ID, network, OS image, authentication/ingress, and secret delivery. Recheck configured reservations, thin-pool headroom, and pending guest starts. Protect OpenTofu state and commit provider locks for the new stack.
- [ ] Prepare a plan/diff that contains only new Foregoer resources. Do not reuse existing Swarm definitions that create blank disks over existing IDs. Define authenticated client access; private networking alone is insufficient.
- [ ] Specify nightly backup inclusion of every persistent Foregoer disk, database-consistent recovery steps, and off-VM state backup. Review the proposed 24-hour RPO/one-working-day recovery target and demonstrate it in a disposable restore before claiming readiness.
- [ ] Present the concrete infrastructure plan and deployment changes for explicit authorization. No `apply`, playbook deployment, VM start, or Langfuse restart before that point.
- [ ] After authorization only: provision, configure, verify authenticated access, check first backup and isolated restore, then run the same client acceptance tests. Keep Langfuse on its existing VM and use its approved API boundary.
- [ ] Roll out to selected repos via pinned updates. Leave background workers, other tooling removals, and repository renaming for separate decisions.

## Current plan validation

This document has been checked against the design for source authority, client parity, data handling, costs, freshness, offline behavior, composition, and recovery. Task 6 overlaps Tasks 4–5 intentionally so measurements exist from the first comparison. Provider/authentication choices and private repo paths remain explicit execution gates; no guessed secrets, endpoints, or infrastructure identities are embedded in the plan.

Repository documentation checks can validate this PR, but none of the future runtime tests above has run. Merging documentation would not authorize implementation. The next action is review of this plan and its remaining decisions.
