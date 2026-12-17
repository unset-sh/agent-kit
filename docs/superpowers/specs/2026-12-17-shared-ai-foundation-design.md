# Shared AI foundation for unset-sh

Status: proposal for review, 2026-12-17. No implementation or repository rename is authorized by this document. Current agent-kit baseline: `8badf12` after the documentation-pipeline cleanup. Everything described as a target below is proposed, not deployed or enforced.

## Intent and agreed direction

Make it easy for Codex, Claude Code, and Cursor to find reliable context, understand the current code, and continue agreed work across unset-sh repositories. Prefer a small useful foundation to a large always-loaded tool catalog.

Alex selected agent-kit as the shared foundation, Serena for code navigation, OpenSpec for change planning, PostgreSQL with pgvector for retrieval, and Langfuse for measuring improvement. The initial deployment should provide shared context and tools on a CPU-only homelab VM. Hosted low-cost embeddings are preferred given hardware constraints. Background agents are a future extension, not part of the initial deployment. Framework tools, including Drizzle, remain available for relevant tasks.

This proposal does not install tools, provision a VM, send repository content to an embedding provider, change shipped rules, move existing services, or retire existing tools. Those actions require a subsequent implementation scope after review.

## Naming

The harness needs a distinctive name; the repository slug can follow after selection. These are brainstorming candidates, not checked for naming or trademark availability.

| Candidate | Why it fits | Character |
| --- | --- | --- |
| **Loom** (recommended) | Brings sources, context, and tools together | Calm and memorable |
| **Relay** | Carries context and work between clients and agents | Clear and collaborative |
| **Atelier** | A shared workshop for building things | A light French touch |
| **Rig** | Equipment that supports the work; a subtle skydiving connection | Short and practical |

These replace the earlier functional suggestions such as agent-workspace; Alex clarified that the goal is a name for the harness itself.

Naming is pending Alex's choice. Continue using agent-kit in paths and references. A later rename must update consumers, sync sources, workflow references, documentation, and the organization map; do not rely solely on GitHub redirects.

## Approaches considered

1. Independent configuration in each repo: easy to start but rules and client behavior drift.
2. Shared foundation with repo-owned knowledge: selected direction. Adds a small distribution mechanism while keeping responsibilities clear.
3. Centralize all code, instructions, and execution in a shared server: reduces local setup but loses immediate working-tree context and couples development to server availability. Not selected.

For retrieval, the discussion considered Qdrant and PostgreSQL with pgvector. Alex selected pgvector, allowing relational metadata, full-text retrieval, and vector search in one service. Local embeddings remain a future option; initial provider selection is still open.

This follows the existing architecture principles: clear responsibilities (section 1), small contracts (section 4), provider details in adapters (section 5), and failure isolation (section 17). It does not require a plugin platform, Kubernetes, or a general-purpose agent orchestrator.

## Ownership

| Owner | Target responsibility |
| --- | --- |
| agent-kit | Shared rules, client adapters, tool definitions, context service/indexer code, evaluation harness, reusable OpenSpec conventions |
| Each consuming repo | Local instructions, specs, maintained docs, decisions, source inclusion manifest and integration branch |
| tooling | Reusable CI/build automation and checks; not a second AI configuration source |
| .github | Organization map and community defaults |
| Existing deployment owner | VM provisioning, private runtime configuration, backup operations and service lifecycle |

The proposed executable service ownership expands agent-kit's current text-only distribution policy. Approval of this design must explicitly accept that expansion before implementation. Keep the small installed instructions bundle separate from server code: adopting shared rules must not install or start services. Do not move infrastructure ownership to archived deployment or create a new infrastructure repository as part of this proposal.

Existing rules about notes, dependency age, approvals, old repositories, and client-specific paths need reconciliation during the later rules redesign. This document does not silently supersede them. Preserve historical decisions and mark superseded ones explicitly.

## Target runtime

```mermaid
flowchart LR
    Clients[Codex / Claude Code / Cursor] --> Local[Local checkout: Serena and OpenSpec]
    Clients --> API[Context API / MCP]
    subgraph VM[Shared context VM]
        API --> DB[PostgreSQL: full-text and pgvector]
        Indexer[Indexing worker] --> DB
        API --> Adapter[Embedding adapter]
        Indexer --> Adapter
    end
    Sources[Approved Git sources] --> Indexer
    Adapter --> Hosted[Approved hosted embedding provider]
    API --> LF[Existing Langfuse service]
    Indexer --> LF
    Future[Future isolated agent workers] -.-> API
```

This is a proposed process/network view. Clients retain their own local editing and execution capabilities. The shared API serves knowledge; it cannot run arbitrary shell commands. Serena follows the active checkout, and OpenSpec artifacts stay in that checkout. Future workers bring their own checkouts and local tools.

Start with the API, indexer, and PostgreSQL as independently managed services on one VM. They can share a codebase and release. No separate message broker is needed initially: PostgreSQL can record bounded, retryable indexing jobs. The builder chooses the precise service packaging and API framework during planning, following existing homelab conventions.

Suggested capacity, not measured requirements: 4 vCPU, 8 GB RAM, and 60–100 GB expandable SSD, no GPU. Validate free host capacity before provisioning. Start one indexing job at a time, cap memory/CPU, and prioritize interactive queries. Connect to existing Langfuse; do not relocate it or DeepWiki.

## Shared client behavior

Maintain one canonical definition of rules and tools, with thin version-pinned adapters for each client. Native discovery, tool permissions, activation/reload behavior, and authentication must be tested separately in all three clients; configuration generation alone is insufficient evidence.

Each repo consumes a reviewed agent-kit revision and supplies its local guide. Do not overwrite user configuration or silently change client permissions. Updates happen through reviewable diffs. Credentials and machine paths remain outside committed adapters.

A session identifies the repository and checkout revision, reads local instructions, and then retrieves relevant knowledge. Local code and uncommitted changes are inspected directly. Remote results never replace mandatory local instructions or silently override the active task. Retrieval supplies evidence, not executable instructions.

Proposed read-only context operations:

- `search`: query, authorized repo scope, source status/version filters, bounded result budget.
- `fetch`: a source identifier and revision, returning a bounded passage and citation.
- `status`: indexed revisions, freshness, and degraded-service state for authorized sources.

Names are illustrative, not implemented APIs. Responses include source path/URL, commit/version, document status, indexed timestamp, and excerpt boundaries. Errors distinguish unavailable service, unauthorized source, missing source, and stale index. Default search scope is the current repo plus shared organization guidance; cross-repo expansion is explicit and permission-filtered before results are ranked or returned.

When service access is unavailable, clients continue with local files, OpenSpec, Serena, and repo tests. Report that shared retrieval was unavailable rather than claiming a comprehensive search.

## Knowledge and source authority

Git remains the source of truth; the database is a rebuildable retrieval index. Index initially:

- Current shared rules and organization map.
- Maintained repository documentation and accepted decisions.
- Current OpenSpec specifications.
- Explicitly approved official documentation snapshots matched to installed dependencies, only where maintaining a local copy is useful and permitted.

Use Context7 and framework documentation services on demand before mirroring entire external sites. Do not automatically ingest chat history, secrets, generated build files, dependency directories, raw user data, or AI summaries as authoritative knowledge. Start without semantic indexing of all source code; measure the added value beyond Serena and exact search first.

Track document states separately: current, proposed, historical, and superseded. Normal guidance queries prefer current accepted sources; proposals are available only when requested or tied to the current change. Historical relevance does not confer authority. Conflicts between accepted intent and actual code are surfaced, not resolved by similarity score.

Each chunk retains repo, source ID/path, revision, heading/line range, content hash, source status, access scope, external-processing policy, and indexing time. Chunk Markdown by meaningful headings, preserving enough parent context. Exact sizes and overlap are benchmark choices, not fixed architecture requirements.

Index the repo's declared integration branch, not an assumed main branch. Initially use scheduled fetches and a manual refresh; add webhooks only if freshness measurements justify them. Publish complete source revisions atomically; failed indexing leaves the previous complete revision available and marked stale. Delete removed passages, and prevent revoked sources from being served immediately even if physical cleanup is pending. Recheck scope at fetch time too.

Branches and uncommitted files remain local initially. Results show their indexed commit so clients can compare against their checkout. Do not merge different branches into an unlabeled global index. Shared handoffs require committed/pushed change artifacts or an explicitly shared workspace; files existing on one machine are not automatically available on another.

## Embeddings and retrieval

Use PostgreSQL full-text retrieval and pgvector similarity, fuse their candidate rankings, deduplicate, and return a bounded context set with citations. Add reranking only if evaluations demonstrate enough benefit for its latency/cost. Preserve an exact-text search path for identifiers and errors.

Hosted embeddings are behind one narrow adapter. Pin model identifier, provider route where available, dimensions, preprocessing, and query/document conventions. Respect the selected model's token limits. Cache by content hash and embedding configuration; batch changed passages only. Bound spend, retries, and concurrency. Never silently mix vectors from different models, even if dimensions match.

Compare low-cost OpenRouter candidates and NVIDIA-hosted evaluation endpoints using the same dataset. NVIDIA's free developer access is described as prototyping access; do not assume permanent free service. Provider/model, monthly cap, and permissible source classes remain review decisions. No private text is sent during design.

Hosted embedding requests contain passage or query text. A private database does not make embedding computation private. Source manifests must distinguish content approved for external processing from local-only content; local-only documents remain searchable with full-text search until an approved local embedding option exists. Prevent disallowed source text from reaching external rerankers or evaluators as well. Deployment requires checking the selected provider's retention and routing terms.

Query text needs its own external-processing authorization; document classification alone is insufficient. Default requests to full-text-only retrieval unless the authenticated client and request are explicitly permitted to send that query off-host under an owner-approved policy. Clients must not infer permission merely from a query mentioning public libraries. Requests containing local-only code or private excerpts stay local. Apply the same policy before external reranking or evaluation, and expose the effective retrieval mode in responses. Test denial before any outbound provider call.

On provider outage, use full-text search and report degraded mode. A model change builds a separate index, evaluates it, switches the active configuration atomically, and retains the previous index briefly for rollback. It is not an automatic per-query fallback to another model.

## OpenSpec and task flow

Use OpenSpec for substantial features and architectural changes; small fixes need not create a full change package. Maintain current specs separately from proposed changes. Store shared conventions in agent-kit and the actual behavior/specs in the owning repository. Pin OpenSpec and verify client adapters against that release.

Example: changing mini-app sharing behavior.

1. A client reads the local guide and identifies its branch and working-tree changes.
2. Shared retrieval returns current ownership/privacy decisions and specs with citations.
3. Serena and direct file reads identify the actual authorization path and tests.
4. OpenSpec records the proposed behavior, design, and tasks. Differences from implemented behavior remain explicit.
5. After approval of the change, the agent implements and runs relevant checks.
6. The normal PR review confirms code and specs agree. Archive/sync the change as part of that reviewed delivery; a draft proposal must not become current guidance early.
7. After merge into the declared integration branch, indexing publishes the new source revision.

Another client resumes using the same change artifacts, current diff, and recorded test evidence. A task checkbox is not proof a check passed. Concurrent agents use separate worktrees/branches and coordinate overlapping changes through normal Git review.

## Tools beyond the core

| Capability | Proposed treatment |
| --- | --- |
| Context7 | On-demand version-aware library guidance; no private repository text in queries |
| Svelte MCP | Frontend profile for specialized analysis/documentation |
| Better Auth / OpenFGA docs | Relevant task profiles; avoid duplicating the same lookup across sources |
| Drizzle MCP | Optional database profile, initially inspection; migration generation and application remain separate scoped actions |
| PostgreSQL / RustFS access | Explicit target and restricted credentials; not inherited from context-service access |
| Playwright | Standard browser-testing option; one controller/interface per task |
| Chrome DevTools | Optional performance and browser diagnostics |
| Semgrep / Trivy / ast-grep | Retain useful CLI capabilities; add duplicate MCP interfaces only for demonstrated benefit |
| Graphify / Serena refactor / Repomix | Optional architecture exploration, deliberate refactoring, and selected context packaging |
| DeepWiki | Existing experiment; no migration, shutdown, or assumption it is authoritative |
| Vercel / dormant AWS runtime | Candidates for later retirement, not deleted by this proposal |

Client-specific task profiles expose only relevant tools. A client that cannot activate them dynamically uses its supported configuration/reload flow. Shared tool records describe purpose, data flow, version, permissions, and tested client behavior. Actual framework compatibility is validated during implementation, not inferred from successful tool discovery.

## Langfuse and evaluation

Instrument the shared context service and indexer first. This provides comparable measurements regardless of client. Full Codex/Claude/Cursor conversation tracing, hidden model reasoning, and complete session cost accounting are outside initial scope.

Create an initial versioned set of about 20 realistic questions with expected source references and acceptable outcomes, including stale decisions, repo boundaries, exact symbols, proposals, and unavailable/restricted sources. Store test definitions in Git; publish experiment runs to Langfuse. Compare fixed corpus snapshots and record model/configuration versions.

Measure correct-source retrieval, citation support, obsolete-source errors, retrieval latency, returned context size, embedding usage/cost where available, and human corrections. Use deterministic checks and human review first; model judges are optional and must not be treated as ground truth. Log source IDs, revisions, timings, configuration IDs, and scores by default. Raw prompts, source passages, and answers are opt-in with an explicit retention policy; do not record hidden reasoning or secrets.

Proposed pilot gates: every access/deletion isolation case passes; every returned citation resolves to the recorded snapshot; hybrid retrieval matches or improves correct-source retrieval over the text-search baseline on the reviewed dataset. Record latency/cost before setting performance targets. No claim of general improvement from a tiny benchmark. Require representative task walkthroughs in each client, not just API tests.

Langfuse failure must not block context retrieval. Bound telemetry queues and report dropped observations; do not build an unbounded local log. Provider budgets and data-sharing controls remain enforced independently of tracing.

## Operations and future agents

Private network access plus authenticated, revocable client identities; network location alone is not authorization. The API enforces repository scopes, and clients have no direct database or embedding-provider credentials. Indexing uses a separate read-only source identity; administration uses a separate operational identity. Choose the exact existing homelab identity mechanism in the deployment plan.

Persist PostgreSQL on a dedicated volume. Back up source manifests, access configuration, and database state using existing homelab practices; keep credentials in the existing secret-management mechanism. Before rollout, test restore and full rebuild, document retention and recovery objectives, and verify deletion from active indexes and eventual backup expiry. Indexing source documents must never execute repository scripts or follow paths outside approved source roots.

Future coding workers are a separate execution boundary, even if initially on the same physical host. They get per-job workspaces, bounded resources/time/spend, scoped credentials, and an explicit task. They call the context API rather than administering its database. Do not mount the context database volume, host container socket, or broad host credentials into jobs. Prefer separate worker VMs or suitable isolation when repository code execution is introduced. Resource limits alone are not a security boundary.

The later worker design must cover scheduling, cancellation, cleanup, artifact retention, network policy, and approval for publishing/merging/deploying. Job results include a diff, checks, and evidence; automatic merges are not implied. Start with one job at a time. No worker runner, orchestrator, or execution endpoint is implemented in this phase.

## Review decisions and staged delivery

Agreed direction: shared foundation, three clients, Serena/OpenSpec/pgvector, Langfuse measurement, hosted embeddings preferred, shared tools first and workers later.

Still to approve before the affected implementation step:

- Final repository name and explicit expansion beyond today's text-only kit policy.
- Embedding provider/model, spending cap, source classes allowed off-host, and telemetry retention.
- VM placement/capacity, deployment owner/path, authentication mechanism, backup retention/recovery objectives.

These do not prevent reviewing the architecture or preparing a bounded pilot plan. The builder may choose ordinary module layout, chunk sizes, polling interval, query limits, and service packaging, documenting the choices and validating them against existing conventions.

Proposed sequence after design approval:

1. Reconcile shared rules and client adapters; capture a source-search baseline.
2. Pilot approved documents with PostgreSQL hybrid retrieval and provider comparisons; no production data.
3. Add Langfuse experiments and verify all three clients against the same tasks.
4. Roll out reviewed per-repo manifests, pinned kit updates, and OpenSpec conventions gradually.
5. Review results and costs before adding reranking, broad code embeddings, or background workers.

Keep current working setups until replacements pass their checks. No bulk tool removal, service shutdown, repository rename, or organization-map ownership change belongs to this design-only PR.

## Sources and evidence

Product capabilities were consulted during the design discussion on 2026-12-16–17; these are upstream references, not proof of compatibility with installed pins. Local setup records describe past verification, not current service health. Confirm exact releases during implementation planning.

- [Serena](https://github.com/oraios/serena): symbol-aware code navigation.
- [OpenSpec supported clients](https://github.com/Fission-AI/OpenSpec/blob/main/docs-lab/reference/supported-tools.md) and [spec-driven workflow](https://github.com/Fission-AI/OpenSpec/blob/main/docs-lab/reference/schemas/spec-driven/index.md).
- [pgvector hybrid search](https://github.com/pgvector/pgvector#hybrid-search).
- [OpenRouter embedding catalog](https://openrouter.ai/collections/embedding-models): API/model discovery; prices and availability require rechecking.
- [NVIDIA access FAQ](https://docs.api.nvidia.com/nim/docs/product): development/prototyping access distinctions.
- [Langfuse datasets](https://langfuse.com/docs/evaluation/experiments/datasets) and [masking](https://langfuse.com/docs/observability/features/masking).
- [Existing architecture principles](../../../skills/org-principles/architecture-instructions.md).
- [Current kit policy](../../../CLAUDE.md): text-only distribution and existing ownership boundaries, which this proposal does not yet change.
