# Undercar Implementation Plan

> **For agentic workers:** When execution is explicitly authorized, use superpowers:executing-plans to implement this plan task-by-task. Steps use checkboxes for tracking. Current authorization is documentation only: do not execute this plan, create the undercar repository, scaffold code, install packages, provision infrastructure, or restart services.

**Goal:** Deliver a measured, public-document context pilot shared by Codex, Claude Code, and Cursor, with portable deployment definitions and a small reviewed client bundle.

**Target repository:** Fresh `unset-sh/undercar`; this planning PR remains in legacy agent-kit until execution is authorized.

**Architecture:** Two thin processes, context and indexer, share one knowledge package. Git owns authoritative documents; PostgreSQL owns a rebuildable full-text/vector index. Client configuration and private infrastructure remain distinct from the service implementation.

**Tech Stack:** Bun/TypeScript workspaces, PostgreSQL + pgvector, MCP, Serena, OpenSpec, hosted embeddings, Langfuse, Docker Compose; existing private OpenTofu/Ansible for later deployment. Exact added dependency versions are reviewed and pinned when their milestone introduces them.

**Spec:** [Undercar design](../specs/2026-12-17-shared-ai-foundation-design.md). Read both before executing any task.

## Areas and delivery order

The [seven areas of work](../specs/2026-12-17-shared-ai-foundation-design.md#areas-of-work) separate responsibilities. Use this map to review an area without losing its prerequisites:

| Area | Tasks in this plan | Completion evidence |
| --- | --- | --- |
| Foundation | Milestone 1 contracts, repository and authenticated connections; milestone 5 identity checks | Three-client success/denial fixtures |
| Local context and planning | Milestone 1 minimal Serena validation; milestone 4 OpenSpec and managed clients | Correct worktree navigation, artifact ownership and resume tests |
| Retrieval | Milestones 2–3 ingestion, literal/text search, exact vectors and hybrid comparisons | Valid citations, freshness/deletion tests and measured retrieval |
| Evaluation | Milestone 1 datasets/tasks; milestone 2 baseline; milestone 3 comparisons and cleanup | Reproducible task results, bounded spending and retention evidence |
| Adoption and enforcement | Milestone 4 bundle/export/migration/CI; milestone 5 consumer cutover | Dry-run, rollback and tamper tests before real migration |
| Operations and recovery | Milestone 4 Compose; milestone 5 private deployment and restore | Reviewed infrastructure diff, first backup and isolated recovery |
| Skills and behavior | Milestone 1 inventory/routing cases; milestones 2–3 controlled comparison; milestone 4 selected bundle | Reviewed dispositions, negative-trigger checks and measured task benefit |

Delivery remains sequential: **connect → useful text retrieval → measured semantic retrieval → package and prove adoption → authorized rollout**. Areas are ownership boundaries, not additional services or milestones.

## Shared guidance boundary

Use the [proposed short working contract and four core skills](../specs/2026-12-17-shared-ai-foundation-design.md#proposed-short-working-contract): Investigate, Change, Review, and Resume/handoff. These are outlines, not installed files. Undercar teaches a reusable workflow; consumer branch names, permissions, commands, stack decisions and artifact paths stay in local maintained guidance. The Bun/service choices in this implementation plan describe Undercar itself, not requirements imposed on consuming repositories.

## Global constraints

- No implementation or deployment is authorized by this document. All tasks below are unchecked future work.
- Follow the [canonical decision register](../specs/2026-12-17-shared-ai-foundation-design.md#canonical-decisions-and-staged-delivery) for scope/budget, hosting, authentication, retention and backups. Its selected decisions govern this plan; experimental values remain hypotheses.
- No implementation authorization follows from merging these documents. Create the fresh repository only when execution is authorized; retain legacy consumers until their separately reviewed migration.
- No background coding workers, orchestrator, whole-code embeddings, external reranking, model judges or broad framework catalog in this pilot.
- One indexing job at a time initially. Provider failure falls back to full-text search; telemetry failure does not block retrieval. Live exports require verified cleanup; live Langfuse integration remains a rollout gate.
- Existing Langfuse stays separate and stopped until restart is authorized. No VM starts, deployment or service relocation during documentation work.
- Preserve exact dependency pins, frozen installs, user changes, existing consumer files, and Alex's commit identity. Use short existing-style commit subjects; no AI attribution.

## Delivery and decision gates

Alex approved reorganizing this plan into five sequential milestones. Each produces an independently reviewable result; a milestone can use several small PRs. All checkboxes remain future work. Approval of this plan is not implementation or deployment authorization.

| Milestone | Deliverable | Dependency |
| --- | --- | --- |
| 1. Prove the connection | Reviewed corpus, minimal endpoint, authenticated three-client smoke test | Implementation authorization |
| 2. Reliable text retrieval | Reproducible database fixture, ingestion, citations, baseline evaluation | Milestone 1 contracts |
| 3. Measured semantic retrieval | Budgeted embeddings, hybrid search, Langfuse comparisons | Milestone 2 baseline; provider and data-policy review before paid calls |
| 4. Package the working setup | Managed adapters, integration, migration/enforcement checks, portable deployment assets | Working and evaluated core |
| 5. Prepare deployment | Private infrastructure plan, recovery validation, controlled rollout | Separate deployment authorization before any live changes |

Choose and test MCP transport/authentication in Milestone 1. Exact homelab routing, VM identity, and secrets remain Milestone 5 decisions. If a disposable environment cannot exercise the selected authentication mechanism, record that gate as incomplete rather than claiming client parity. Start with Alex as the sole human user, dedicated scoped agent credentials separate from the owner/admin identity, and explicit repository permissions; no team-management UI or general identity platform.

Before paid calls in Milestone 3: select exact model/provider routes, verify rates and data handling, and authorize credentials and public inputs within the $5 total budget. Before live changes in Milestone 5: review placement, private infrastructure ownership, network, backups, and recovery objectives. pve-03 remains recommended, not reserved. Proposed recovery targets remain at most 24 hours of lost index state and recovery within one working day, subject to review and restore evidence.

## Configuration research

Apply the [research-informed configuration and tuning recommendations](../specs/2026-12-17-shared-ai-foundation-design.md#research-informed-configuration-and-tuning) within the five milestones. Values are experimental starting points; releases, provider routes, and hardware allocations remain subject to verification. No additional service or implementation milestone is introduced.

## Review focus

- A public-looking query contains private text: request-level authorization prevents external processing (Milestone 3).
- An update fails halfway through: readers retain the previous complete snapshot (Milestone 2).
- A cached citation is fetched after revocation or expiry: every retrieval path rechecks policy and returns an explicit unavailable result (Milestone 2).
- Concurrent requests or restoration of an old database would reuse the $5 allowance: durable reservations and post-restore reconciliation prevent renewed spending (Milestone 3).
- A release path changes or schema rollback is incompatible: persistent storage identity is retained and unsafe rollback is refused (Milestones 4–5).

## File and interface map

Paths below are relative to the future undercar repository unless explicitly prefixed with another repo. Legacy files live in agent-kit and must not be assumed present in Undercar. No repository, file scaffold, or empty package is created during planning.

| Area | Files | Responsibility |
| --- | --- | --- |
| Legacy references | agent-kit: `sync.mjs`, `checks/*.mjs`, `rules/*.md`, `templates/` | Inventory and selectively port useful behavior; preserve old consumers |
| Consumer migration | Undercar: `scripts/migrate-consumer.ts`, `scripts/doctor.ts`, `checks/consumer-migration.test.ts`, `checks/consumer-policy.test.ts` | Reviewed path changes, compatibility checks, and enforceable config policy |
| Consumer definitions | `templates/clients/{codex,claude,cursor}/`, `templates/sources/schema.json`, `templates/sources/public.example.json`, `tools/catalog.json` (minimal core profiles first) | Canonical bundle inputs and source contract |
| Export | `scripts/export-clients.ts`, `checks/client-export.test.ts` | Client-specific adapters from shared definitions |
| Shared types | `packages/knowledge/src/contracts.ts` | Manifest, identity, query/result, index, provider contracts |
| Knowledge | `packages/knowledge/src/{sources,indexing,retrieval,embeddings,telemetry}/`, `packages/knowledge/src/database/`, `packages/knowledge/migrations/` | All shared runtime behavior; unit tests beside code |
| Processes | `apps/context/src/main.ts`, `apps/context/src/mcp.ts`, `apps/indexer/src/main.ts` | Wiring, transport, scheduling; no duplicated knowledge policy |
| Evaluation | `evaluations/datasets/public-context.json`, `evaluations/run.ts`, `evaluations/reports/` | Versioned corpus/query cases and comparisons |
| Deployment | `deploy/services/{context,postgres}/compose.yaml`, `deploy/environments/example/compose.yaml`, `deploy/environments/example/settings.env.example`, `deploy/checks/`, app Dockerfiles | Portable assets, not private deployment |

Each runtime workspace gets its own manifest; the root declares `apps/*` and `packages/*` and one `bun.lock`. Define Undercar's `bun run check` from its own tests. Keep agent-kit's existing 56-test suite intact in that repo; do not claim those tests validate new runtime code. Do not add a generic utilities package or move existing tests solely for symmetry.

## Milestone 1: Prove the connection

**Areas:** Foundation, local context, evaluation definitions, skills/behavior inventory.

**Files:** Create `docs/compatibility.md`, `templates/sources/schema.json`, `templates/sources/public.example.json`, `evaluations/datasets/public-context.json`, `apps/context/src/{main,mcp}.ts`, and `checks/connection-smoke.test.ts`. After execution authorization, create the fresh repo with reviewed visibility/license/settings and minimal policy, then add workspace configuration when the first runnable app needs it. Selectively port agreed guidance; leave legacy sync destinations intact in agent-kit.

**Interfaces:** A version-1 `SourceManifest` declares approved origin, integration branch, included paths, document states, and external-processing policy. Pilot sources require `visibility: "public"`; passage export also requires `externalProcessing: "allowed"`. States are `current | proposed | historical | superseded`. Start with an MCP `status` operation against fixtures; never describe fixture results as a live index. Authentication resolves a server-side `AccessContext` for Alex and authorized repositories, not tool-supplied identity claims.

- [ ] When creating the new repository after authorization, record the source review commit, transfer the maintained design/plan, repair relative links, and preserve provenance/licenses for selected legacy assets. Keep a pointer in agent-kit; do not copy its obsolete policy wholesale.
- [ ] Select a small explicit public-document allowlist from unset, Undercar, and .github, plus explicitly selected still-authoritative legacy agent-kit documents. Review contradictions, authority/status, and supersession before indexing. Use directory-level manifest defaults with reviewed exceptions to avoid annotating every file. Record actual paths and revisions, not just repository names. Use about 20 real questions with expected sources, no-answer cases, and clear success criteria; reserve a subset for final comparison rather than tuning every case.
- [ ] Before any baseline task run, validate the pinned Serena tools interface in each actual client: active checkout, representative symbol/reference lookup, uncommitted rename and divergent worktree isolation. Record versions and native-search fallback. Use minimal disposable configuration; defer managed adapters and broader OpenSpec integration to Milestone 4.
- [ ] Review the linked rules/skills assessment against current canonical sources, local overrides, discovery links, generated exports and plugin routing. Classify exact paths as keep, simplify, project-specific or retire; preserve vendor provenance and service/state assets. Resolve policy conflicts before distribution. Outline the short contract and four core workflows from the design, checking overlap before creating new skills. Define trigger/non-trigger cases and two differently configured repository fixtures to verify local-policy discovery without hardcoded branches, commands, architecture or artifact paths. This inventory does not authorize deleting or editing current guidance.
- [ ] Select four representative public coding/documentation tasks and define expected behavior plus a human rubric or meaningful tests. Record what improvement would justify added complexity before seeing results. Use authorized interactive sessions only; any additional model spending needs its own allowance.
- [ ] Record tested Bun/client/MCP SDK versions and choose the transport/authentication mechanism supported by all three clients. Record native configuration requirements and the intended homelab connection model; do not introduce a custom auth system solely for this pilot.
- [ ] Write tests rejecting private manifests, unknown states, arbitrary origins/path escapes, missing credentials, invalid/revoked identities, and unauthorized scopes. Confirm failures using `bun test checks/connection-smoke.test.ts` before implementing the endpoint and source validation.
- [ ] Implement the smallest fixture-backed endpoint with explicit authenticated scope. Use minimal native configuration in each client; do not build the managed exporter, full tool catalog, or framework profiles yet. Do not expose a network service with test identities outside its isolated test environment.
- [ ] Demonstrate connection, successful status retrieval, and denied access in Codex, Claude Code, and Cursor using the chosen transport/authentication path. Record differences and incomplete gates. Test client/transport/authentication/API/manifest compatibility and useful rejection of unsupported combinations. Bundle-generation compatibility waits until Milestone 4, when a bundle exists.
- [ ] Run Undercar's `bun run check`; record which legacy checks were ported and why. Keep old agent-kit consumers unaffected. Commit the compatibility contract and smoke test as a focused reviewable change.

**Exit:** The selected connection method actually works across the three clients, and the initial source/evaluation corpus is reviewed. No hosted embeddings, production deployment, or org-wide client changes.

## Milestone 2: Build reliable text retrieval

**Areas:** Retrieval, evaluation baseline.

**Files:** Create `packages/knowledge/{package.json,src/contracts.ts,migrations/}`, `src/sources/{manifest,git}.ts`, `src/indexing/chunks.ts`, `src/database/snapshots.ts`, `src/retrieval/{search,fetch,status}.ts`, adjacent tests, `apps/indexer/src/main.ts`, and `evaluations/run.ts`. Introduce `deploy/environments/test/compose.yaml` now for a disposable pinned PostgreSQL/pgvector fixture; production assets come later.

**Interfaces:** `loadManifest(input: unknown): SourceManifest`; `collectSource(manifest, revision): Promise<SourceDocument[]>`; `publishSnapshot(snapshot: SourceSnapshot): Promise<void>`; `search(request: SearchRequest, access: AccessContext): Promise<SearchResult>`; `fetch(request: FetchRequest, access: AccessContext): Promise<SourcePassage>`; `status(access: AccessContext): Promise<IndexStatus[]>`. Define shared types once in `contracts.ts`. Search accepts repo scope, status/version filters, query text, and capped output budget; returns citations, source revisions, freshness, and effective mode.

- [ ] Add a reproducible database fixture with explicit test project/storage identity, dummy secrets, no production Docker context, and documented cleanup confined to test resources. Validate its resolved configuration before starting it in an authorized disposable environment.
- [ ] Write ingestion tests for chunk boundaries, exclusions, duplicates, invalid encodings, symlinks/path traversal, deleted paths, and partial failure before publication. Assert failed publication leaves the old complete snapshot active. Run `bun test packages/knowledge/src/sources packages/knowledge/src/indexing packages/knowledge/src/database` and confirm failures.
- [ ] Implement approved Git reads without executing repository scripts, heading-aware chunks, reviewed source-status metadata, retryable jobs, and transactional snapshot activation. Verify upstream public visibility and allowed origin before ingestion instead of trusting manifest labels. Refresh source eligibility independently of content indexing; use a proposed configurable 15-minute eligibility lifetime. At expiry or failed revalidation, deny serving the affected source until revalidated. Run one indexing job at a time initially; add workspace manifests only for packages now used.
- [ ] Write retrieval tests for current-repo/shared scope, explicit cross-repo access, denied repos, proposals/history, exact identifiers, no-answer results, stale revisions, bounded outputs, and malformed/oversized requests. Implement cited full-text retrieval plus separate literal path/identifier lookup; test punctuation-sensitive names and error strings. Reuse Milestone 1 authentication in every API/MCP operation.
- [ ] Implement a concrete initial snapshot policy: retain the active revision and ordinary superseded snapshots for 30 days. Current search uses the active revision; exact historical fetch is permitted only during retention and while the source remains authorized. Expired citations return `source_expired`, never silently substitute newer text. This 30-day index policy is an implementation proposal, separate from the accepted trace-retention period.
- [ ] On detected deletion/revocation, immediately deny access to all stored revisions and dependent retrieval caches, regardless of ordinary retention. Purge affected source text and vectors within 24 hours of detection from the active service, including fetched Git copies/object history, temporary files, staging snapshots and embedding caches without remaining authorized ownership. Test failed-job cleanup and shared-cache ownership; do not reuse their cached embeddings on reappearance without renewed policy checks. Backup copies follow the separately reviewed backup lifecycle. No query-result cache is needed initially.
- [ ] Test upstream public-to-private changes, unverifiable origins, expired eligibility, and deletion during failed reindexing, as well as fetch after revocation, expired historical citations, garbage collection, and restore of a stale snapshot. Responses include the indexed commit and last-successful eligibility/content-check times; distinguish detection lag from enforcement after detection. Restore must refresh current manifests/revocations before serving requests; if it cannot, retrieval stays unavailable. Cap corpus bytes/chunk count and reject or pause ingestion at its configured limit rather than silently deleting active sources.
- [ ] Establish a metadata-only evaluation event/report interface now, before embeddings. Run the reviewed fixed dataset to record correct-source retrieval, citation validity, latency, output size, and no-answer behavior. Keep reproducible corpus/configuration IDs and baseline results; ordinary tests make no external model calls.
- [ ] Run retrieval/database integration tests plus `bun run check`, then commit the independently usable text-search service and baseline.

**Exit:** A reproducible text-only service with current citations, recoverable indexing, explicit retention/deletion behavior, and a measured baseline. No vector model selection is required to review this result. Record native-search-plus-Serena and Undercar text-search results for the real-task baseline, not just passage retrieval scores. Preserve the current guidance baseline for the separate skills/behavior comparison.

## Milestone 3: Add measured semantic retrieval

**Areas:** Retrieval, evaluation and cleanup behavior.

**Files:** Create `src/embeddings/{provider,openrouter,budget}.ts`, `src/retrieval/hybrid.ts`, `src/telemetry/langfuse.ts`, vector/budget migrations, and adjacent tests. Extend `evaluations/run.ts`; add public comparison reports under `evaluations/reports/`, the maintenance command `scripts/cleanup-langfuse.ts`, and fixture tests in `checks/langfuse-cleanup.test.ts`.

**Interfaces:** `EmbeddingConfig` records provider route, model, dimensions, preprocessing/tokenizer/chunker revisions, normalization, distance metric, and query/document convention. `embedPublic(request, config): Promise<EmbeddingBatch>` requires explicit external-processing authorization. `reserveCost(requestId, maximumUsd): Promise<Reservation>` and `settleCost(reservationId, actualUsd)` use durable atomic accounting. `recordRetrieval(event: RetrievalEvent): void` exports metadata without raw queries/passages. `runEvaluation(cases, configuration): Promise<EvaluationReport>` uses the same corpus and criteria as the baseline.

- [ ] Before paid calls, review BGE-M3 and Qwen3 Embedding 8B as candidate models, then record two inexpensive OpenRouter routes, exact model settings, current rates/terms, public input approval, and credential delivery. NVIDIA remains optional; do not add another adapter without actually evaluating it. If a conservative cost bound is unavailable, do not call that route.
- [ ] Integrate Langfuse measurement before the first live semantic comparison. Test metadata-only exports, bounded queues, dropped-event reporting, unknown costs, and nonblocking failure. Use a mock receiver until live Langfuse access/restart is authorized. Record local baseline reports meanwhile; live reporting stays an explicit incomplete gate. Offline/mocked telemetry acceptance may allow Milestone 4 packaging to proceed; real Langfuse integration remains a rollout gate after its separately authorized restart. This avoids making Milestone 3 depend on an unauthorized Milestone 5 deployment.
- [ ] Inventory installed Langfuse release/edition and implement the Undercar-owned cleanup command against supported APIs with fixture tests. Verify the canonical retention/deletion policy through cutoff boundaries, complete pagination, observations/scores, asynchronous completion, blobs/copies, late ingestion, retries, outages and restore cleanup. Private Ansible owns scheduling, project configuration, alerts and credentials; deployment belongs to Milestone 5. No direct database deletion or live exports before evidence. Inspect serialized metadata-only exports; keep durable public-safe reports in Git and exclude raw conversations/hidden reasoning.
- [ ] Write tests asserting zero outbound calls for unapproved documents or queries, even when they mention public libraries; authorization is a policy decision, not a claim that an automatic classifier detects all private text. Test concurrent reservations near $5, uncertain timeouts, retries, provider failures, dimension mismatch, and incompatible model/index configurations.
- [ ] Implement one narrow provider adapter, content/configuration-keyed embedding cache, bounded batches/retries, and hybrid rank fusion. Use integer micro-USD for accounting, conservatively rounded reservations, and stable request IDs. Keep ambiguous/unfinished requests reserved; no automatic release when a request may have been billed. Every retry that could be billed gets its own reserved allowance.
- [ ] Add a post-restore spending gate: restored/copied budget state cannot resume outbound paid calls automatically. Require an operator reconciliation against provider-side usage and reservations outside the restored snapshot, or keep paid calls disabled. If reliable remaining credit cannot be established, reserve the uncertainty against the same $5 pilot cap; never assume a new allowance. Test restoration of an older ledger after later spending.
- [ ] Run `bun test packages/knowledge/src/embeddings packages/knowledge/src/retrieval packages/knowledge/src/telemetry` with mocks in CI. Add labeled full-text fallback when providers are unavailable; do not silently use another embedding model.
- [ ] Verify model/route contracts: BGE dense 1,024 and a supported Qwen dimension/instruction configuration. Do not assume Qwen 4,096 can use HNSW or truncate vectors; verify reduction/normalization if selected. Test response ordering, dimensions and finite values.
- [ ] Run the small tuning experiment from the design: compare heading-aware 400/800-token chunks, record overlap, start with 20 candidates per retrieval path and at most 5 passages/4,000 returned tokens. Keep held-out cases separate; tune chunking/context first, then compare models. Use exact vector search as the semantic baseline. Defer HNSW until latency measurements justify it, then compare filtered recall against exact search and verify release-specific scan settings.
- [ ] Run authorized comparisons within the cap using separate index versions, including the held-out cases. Require all access/deletion cases to pass and all citations to resolve. Hybrid retrieval must match or improve correct-source retrieval; also report latency, context size, cost, and small-sample limits. If it adds no value, retain text retrieval and investigate before expanding.
- [ ] Compare the four real tasks using native search plus Serena, Undercar text retrieval, and hybrid retrieval in fresh worktrees/sessions. Match client/model versions, prompts, permissions, source revisions, and budgets. Record correctness, corrections, elapsed time, observable context/token use, and known costs; repeat borderline results within approved budgets and report limitations. No critical correctness/access regression is acceptable. Retain text search as default unless hybrid adds demonstrated task value under the preregistered criteria; retrieval scores alone do not pass this gate.
- [ ] Evaluate candidate guidance against current guidance with model, client, tools and retrieval held constant. Include small-task non-triggers, stale/conflicting context, outages, resume handoff and contrasting local-policy fixtures. Treat correctness and reduced rework as primary; fewer calls alone is not success. Record correctness, corrections, unnecessary calls, context volume and unrelated edits; reject unhelpful complexity before testing combined changes.
- [ ] Commit implementation and nonsecret evaluation evidence in reviewable changes. Model switches activate a complete index atomically and retain an eligible previous index for rollback within the retention policy.

**Exit:** Measured evidence for or against the semantic layer, functioning budget/recovery controls, and verified telemetry behavior. No production deployment or silent increase of the budget.

## Milestone 4: Package the working setup

**Areas:** Local context/planning, adoption/enforcement, portable operations.

**Files:** Create `templates/clients/{codex,claude,cursor}/`, minimal `tools/catalog.json`, `scripts/export-clients.ts`, `checks/client-export.test.ts`, and `checks/context-pilot.test.ts`. Add app Dockerfiles, `deploy/services/{context,postgres}/compose.yaml`, `deploy/environments/example/{compose.yaml,settings.env.example}`, `deploy/checks/compose.test.ts`, and `deploy/README.md`. Add `scripts/{migrate-consumer,doctor}.ts` and migration/policy tests. Modify consumer destinations only through an expressly reviewed migration; leave agent-kit sync behavior unchanged for unmigrated consumers.

**Interfaces:** `exportClients(bundle, targetRoot, mode: "check" | "write")` reports managed changes/conflicts. Exact reviewed bundle revisions supply guidance; user-edited files are not overwritten. OpenSpec owns its generated artifacts. Compose uses stable project/storage identities, pinned images, health checks, a separate migration action, and explicit environment assembly.

- [ ] Package only the reviewed short working contract, useful core workflows and concise tool-selection reference; retain repository-specific rules locally. Use existing local entrypoints and policy sources rather than introducing another mandatory policy manifest. Do not duplicate OpenSpec planning or require all four skills for every task. Preserve explicit overrides and history, and verify trigger/non-trigger behavior across all three clients. Do not copy the whole legacy skill catalog or enable plugins as a side effect.
- [ ] Derive client templates from the configurations proven in Milestone 1. Add the bundle/API/manifest/client compatibility matrix now that managed generation exists. Test idempotence, user-edit conflicts, path escapes, unmanaged settings preservation, and server code excluded from the distributed bundle. Keep the legacy agent-kit entry point operational for unmigrated consumers; the new Undercar bundle uses its own explicit source and managed-file contract.
- [ ] Test pinned OpenSpec with project-local scope, the standard spec-driven schema, core workflow, short context and artifact-specific rules in a disposable fixture, document file ownership, and ensure Undercar does not regenerate the same artifacts. Verify a change/resume flow and a Serena code lookup in each client. Resolve contradictory delivery docs with generated-file fixtures and preserve edited files through update/rollback. Use one Serena tools-interface process per worktree; test divergent worktrees, branch changes and uncommitted renames. Defer REPL until separately evaluated. Use the pinned Serena release's client contexts and actual checkout, configure relevant language servers/exclusions, and verify cross-package lookup before narrowing workspace folders. Check Context7 documentation against installed dependency versions. Report any client/version limitations instead of claiming parity from discovery alone.
- [ ] Keep the catalog limited to the working core. Document optional framework integrations already discussed, including Drizzle, but defer implementing the full profile catalog until a concrete task needs it. Do not change permission grants or install unrelated tools.
- [ ] Add Compose checks rejecting unpinned images, secret values in examples, database host-port exposure, privileged containers/host sockets, and release-dependent volume names. Keep test fixture port access isolated and explicit; it is not the production exposure policy.
- [ ] Implement portable modules and a safe example assembly with one clear override per module. Fit the proposed 4-vCPU/8-GiB VM budget with OS headroom, using measurements to choose service limits. Budget PostgreSQL buffers, per-query memory and connection pools within its allocation, with OS/application headroom. Langfuse capacity is separate: inspect its installed release and measure its requirements; do not fit the current full Langfuse stack into this 8-GiB allowance or upgrade it implicitly. Validate using the pinned Compose CLI and dummy secrets with `config --quiet`.
- [ ] In an authorized disposable environment, test migrations, dependency failure, retries/restarts, release A-to-B data persistence, backup/restore, and refusal of incompatible-schema rollback. Explain that image rollback does not undo migrations.
- [ ] Run cross-client acceptance for public-doc retrieval, branch/index mismatch, unavailable-service fallback, source revocation, and model switching. Run the full repository checks and document actual results.
- [ ] Inventory unset's agent-related tracked/ignored assets and references without reading secrets. Record each exact path as keep-local, migrate, retire, or owner-private. Preserve domain instructions, project skills, OpenSpec work, source manifests, local credentials, and deployed service assets. Do not use wildcard `.agents` removal.
- [ ] Implement migration with check/dry-run output, refusal of modified or unowned files, reviewed removals only, provenance preservation, and rollback to the prior bundle/configuration. Inventory legacy refresh jobs and rule imports; the tested cutover switches updater, imports, pin, validator, and policy authority together for one consumer. Test that old automation cannot recreate removed files, and that rollback restores the matching old automation/checks. Unmigrated consumers remain untouched. Test on a disposable unset-like consumer before editing the actual monorepo.
- [ ] Add `doctor` checks for pinned source/hash integrity, correct native adapters, conflicting legacy paths, and authenticated endpoint availability. Separate offline configuration checks from live readiness. A wrapper or supported client hook is a default workflow, not a proof that arbitrary client sessions cannot bypass it.
- [ ] Test required CI policy against tampered bundles, unpinned updates, reintroduced retired paths, stale client adapters, and attempts to change the validator in the same PR. Prepare trusted-validator and workflow/policy-review protection with no agent ruleset-admin/bypass credentials. Load validator code from a separately trusted immutable revision and validate candidate files as data, with no privileged execution of their scripts. Test forged candidate hashes, self-modified validators, and pins to unreviewed releases. A trusted status-source app alone is insufficient if its workflow is editable. Test revocation and outage behavior; no requirement for meaningless tool-call counts.
- [ ] Verify all three clients actually follow representative context/Serena/OpenSpec tasks. Distinguish these observations from hard guarantees: CI proves configuration/output checks; service auth controls resources; neither proves internal reasoning. Document any unsupported hook behavior rather than inventing parity.
- [ ] Show Undercar and existing Langfuse as independent Compose projects following the same operating contract. Do not refactor or move Langfuse. Commit packaging and docs; defer organization-wide updates until pilot acceptance.

**Exit:** Reviewed client distribution, disposable-consumer migration/enforcement tests, and portable deployment assets proven against the core. Actual monorepo cleanup waits for a working replacement and its own reviewed PR. Building deployment assets does not authorize applying them.

## Milestone 5: Prepare deployment

**Areas:** Operations/recovery, controlled adoption.

Use the [December 17 deployment readiness review](../specs/2026-12-17-shared-ai-foundation-design.md#deployment-readiness-review--december-17-2026) as the evidence baseline: pve-03 capacity supports the proposed small VM, but nothing is reserved; CPU is overcommitted. Use the authentication and backup policies in the canonical decision register. Acceptance checks remain required. Snapshot retention does not establish a physical-erasure deadline.

**Files:** After confirming the authoritative private infrastructure repos, propose a dedicated `undercar-01/` OpenTofu stack and Ansible `roles/undercar/`, `playbooks/undercar.yml`, inventory entries, and private assembly. These names are proposed, not verified current paths; none belongs in the public Undercar or agent-kit repositories.

**Interfaces:** OpenTofu owns VM/state; Ansible deploys pinned portable release assets plus private configuration. Auth uses the mechanism proven in Milestone 1, with final homelab routing and scoped credentials. No second manually maintained copy of service definitions.

- [ ] Review pve-03 selection, VM ID, OS, network, ingress, and secrets. Verify dedicated agent credential scopes and revocation using a negative capability test: no ruleset administration, merge bypass, hypervisor access, direct database access, or provider-key exposure. Audit inherited credential sources without printing their values. If a client still inherits owner privileges, document it as an unmet enforcement gate rather than claiming protection from Undercar tokens alone. Recheck configured reservations, thin-pool headroom, and planned guest restarts. Back up OpenTofu state and commit provider locks for the new stack.
- [ ] Prepare a diff/plan containing only new Undercar resources; do not apply legacy definitions that would recreate existing guests or disks. Verify selected authentication works through the real planned ingress before claiming deployment readiness.
- [ ] Confirm nightly backup selection and inclusion of every persistent Undercar disk. Record prune/GC coverage, protected or replicated copies, behavior when backups stop, and the accepted backup-retention policy independently of active Langfuse expiry. Keep restored services isolated until source policy, retention cleanup and spending reconciliation pass. Specify database-consistent backup, off-VM state backup, retention, and the proposed recovery targets. Verify restoration in an isolated environment, including current-source policy refresh and the post-restore paid-call gate.
- [ ] Present concrete infrastructure changes for explicit deployment authorization. No apply, playbook deployment, VM start, or Langfuse restart before authorization. Unresolved host choices block deployment, not earlier local tests.
- [ ] After authorization only, provision and configure, verify authenticated access and client acceptance, check the first real backup and isolated restore, and record measured recovery. Keep existing Langfuse separate and use its approved endpoint. Schedule the pinned cleanup command through private Ansible only after its retention fixtures pass; verify alerting and deadline monitoring before enabling live exports.
- [ ] Once the service and client gates pass, migrate unset in a dedicated PR: add the reviewed Undercar pin/adapters and remove only inventoried replaced shared assets. Run product tests and configuration checks, confirm rollback, then migrate other active repos. Introduce checks in report-only mode for the migration PR, verify their trusted execution and tamper cases, then enable required checks and protected policy/workflow settings as part of controlled cutover. Do not strand a branch by requiring a check before it exists, and do not grant agent bypass access. Update the organization map as ownership changes actually land.
- [ ] Confirm no active consumers, scheduled jobs, or workflows fetch agent-kit before proposing its archive to Alex. Archival is separate authorization. Background workers, broad framework-profile expansion, and unrelated service retirement remain separate work.

**Exit:** Initially a reviewable deployment plan; actual rollout and recovery evidence only after separately authorized execution.

## Current plan validation

Self-review checked the design against all five milestones. Corpus and connection come first; a reproducible database and baseline precede embeddings; Langfuse instrumentation precedes semantic comparisons; managed distribution follows a proven core; live deployment stays separate. Retention, source freshness, credential separation, compatibility, real-task outcomes, and budget recovery have explicit tests. The design links supporting and contrary research; no paper is treated as proof that this exact stack improves work. The 30-day superseded-index retention and 24-hour active-service purge are proposed implementation defaults for review, not claims of running behavior.

Existing repository checks validate this documentation PR only. None of the future runtime tests has run. Merging documentation does not authorize implementation. The next action is review of the revised plan.
