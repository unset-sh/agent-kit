# Build Undercar on verified working contracts

Research reviewed December 17, 2026. **The proposed stack remains suitable, but four details need explicit acceptance gates: client-generated files, vector dimensions, literal identifier search, and Langfuse retention.** Start with local code navigation and an independently useful text-retrieval service, then add exact semantic search and measure task outcomes. Keep shared context on the proposed CPU-only VM and Langfuse separately sized. Treat configuration values below as experiments, not established performance results. No software was installed, paid embedding request made, service restarted, or implementation begun. This report informs the existing five milestones; it does not authorize execution or replace the reviewed design.

## Pin behavior before generating client configuration

The research distinguishes release evidence from actual compatibility. A documentation page establishes an available feature; it does not prove our installed clients, SDK, authentication flow, and configuration generator work together.

| Area | Evidence reviewed | Consequence for implementation |
| --- | --- | --- |
| Serena | Tagged v2.1.0 configuration | Verify artifact, dependencies and effective settings before choosing a pin |
| OpenSpec | v2.4.1 release and tagged documentation | Resolve conflicting delivery descriptions through disposable generation fixtures |
| pgvector | v1.0.0 tagged changelog and README | Validate PostgreSQL/image combination and changed scan defaults |
| Langfuse | Current v4 documentation; existing installation uninspected | Inventory installed server, edition and SDK compatibility before integration |
| Clients and MCP | Versioned protocol guidance; incomplete local-client evidence | Record installed builds and prove each connection independently |

**Serena should run locally, bound to the actual checkout.** Its tagged configuration defines `codex`, `claude-code`, and `ide` contexts, with `ide` covering Cursor. Tool and REPL interfaces have separate inclusion/exclusion settings; filtering tools does not constrain REPL APIs. The REPL operates with the process's privileges, and trust settings are not a sandbox. Old configuration can also differ from fresh trust defaults. These distinctions make effective configuration inspection necessary. [Serena v2.1.0 configuration](https://raw.githubusercontent.com/oraios/serena/v2.1.0/docs/02-usage/050_configuration.md)

Our recommended starting point is one tools-interface process per worktree, selected language servers, and explicit exclusions for generated output and dependencies. Avoid shared mutable project activation across sessions. Restrict monorepo folders only after cross-package navigation succeeds. Acceptance should cover divergent symbols in two worktrees, uncommitted renames, branch switches, missing language servers, symlink boundaries and native-search fallback. Evaluate REPL later only if its batching improves measured tasks.

OpenSpec v2.4.1 documents project-local skill scope, edited-file protection and dry-run previews. However, its tagged supported-tools document still describes command delivery while its tagged profiles document says version 2 retired delivery settings in favor of skills. **Do not derive permanent adapter paths from these inconsistent descriptions.** The release was listed December 12 and was still inside the repository's seven-day third-party wait on the research date. Reassess the release at implementation time. [Release notes](https://github.com/Fission-AI/OpenSpec/releases), [tagged supported tools](https://raw.githubusercontent.com/Fission-AI/OpenSpec/v2.4.1/docs/supported-tools.md), [tagged profiles](https://raw.githubusercontent.com/Fission-AI/OpenSpec/v2.4.1/docs-lab/customize/profiles.md)

Use standard `spec-driven`, core workflows and project-local ownership as the proposed baseline. Keep shared context short and domain specifications in their owning repositories. Undercar should record generator versions and file ownership; OpenSpec should own its generated artifacts. Fixture tests must capture actual outputs for all three clients, verify discovery and change/resume/archive behavior, preserve modified files, and exercise update/rollback without unconditional force.

For remote retrieval, use a standard authenticated MCP transport supported by the chosen SDK and actual client builds. Claude documents local and remote MCP connections; the versioned MCP authorization specification defines protected-resource discovery and token validation. Neither establishes three-client parity for our installation. Record client build, SDK, protocol, authentication method, discovery and successful/denied calls together. [Claude MCP](https://code.claude.com/docs/en/mcp), [MCP authorization](https://modelcontextprotocol.io/specification/2025-11-25/basic/authorization)

Codex's installed configuration was not inspected, and the attempted Cursor documentation URL redirected elsewhere; both remain verification work. Context7 should receive public-safe, version-specific documentation questions. Its source-reading features are experimental and unnecessary initially alongside Serena. Drizzle MCP publisher/package and capabilities were not verified; retain it as optional, with database permissions enforcing any claimed read-only boundary. [Context7 tools](https://github.com/upstash/context7/blob/master/packages/mcp/README.md)

## Establish lexical correctness before tuning vectors

PostgreSQL full-text search parses and normalizes text; it can remove punctuation and stopwords. A `simple` dictionary does not turn it into literal matching. **Keep exact path and identifier lookup separate** for strings such as `foo.bar`, package names and error codes. Weight headings separately from prose, use a consistent query/document search configuration, and consider trigram indexing only if measured substring lookup needs acceleration. [Text-search controls](https://www.postgresql.org/docs/18/textsearch-controls.html), [pg_trgm](https://www.postgresql.org/docs/18/pgtrgm.html)

Apply source authorization, active-revision and document-status filters to every retrieval branch and citation fetch. Test punctuation-sensitive identifiers, stopword-only input, duplicate headings, malformed queries and unauthorized matches. Return the indexed revision and source status so agents can compare results with their working tree.

Add exact vector search in milestone three, retaining it as the filtered-recall reference. pgvector 1.0.0's tagged changelog dates its release December 8 and confirms HNSW iterative scans are enabled by default. Its README distinguishes vector storage from approximate-index limits: HNSW supports up to 2,000 dimensions for `vector` and 4,000 for `halfvec`. [Tagged changelog](https://raw.githubusercontent.com/pgvector/pgvector/v1.0.0/CHANGELOG.md), [tagged README](https://raw.githubusercontent.com/pgvector/pgvector/v1.0.0/README.md)

Approximate retrieval is justified only when exact search misses a measured latency target. First inspect query plans and source-filter indexes. If HNSW is introduced, compare filtered recall against exact results across narrow and broad scopes, use transaction-local tuning and bound scan work. Candidate `ef_search` values of 40, 80 and 160 form a small experiment; they are not an optimized recommendation. Do not fill underfull results with unauthorized or superseded content.

| Retrieval variable | Proposed experiment | Evidence required |
| --- | --- | --- |
| Chunks | Heading-aware 400 versus 800 tokens | Preserve code/list meaning and parent context within model limits |
| Overlap | None across intact sections; small recorded overlap for long splits | Deduplicated final output |
| Candidates | Up to 20 lexical and 20 vector results | Correct-source retrieval under scope filters |
| Fusion | Equal-weight RRF, starting rank constant 60 | Deterministic ties and comparison with lexical-only results |
| Response | At most five passages and 4,000 total tokens | Citation metadata included in budget |
| Adoption | Same tasks with native/Serena, text, and hybrid | Equal correctness plus useful time/context/correction improvement |

Tune on development questions, then evaluate held-out cases without adjusting to their results. Four tasks and approximately 20 questions can establish pilot usefulness, not statistical proof of general superiority. Distinguish passage recall, citation precision and task completion; better similarity scores alone do not justify more infrastructure.

## Preserve each embedding model's actual contract

BGE-M3 produces 1,024-dimensional dense embeddings and does not require query instructions. Qwen3-Embedding-8B supports dimensions from 32 to 4,096 and demonstrates query instructions that differ from document inputs. NVIDIA's Nemotron endpoint requires the correct query/passage mode. **A generic API field cannot erase these model-specific requirements.** [BGE-M3 model card](https://huggingface.co/BAAI/bge-m3), [Qwen model card](https://huggingface.co/Qwen/Qwen3-Embedding-8B), [NVIDIA API](https://docs.api.nvidia.com/nim/reference/nvidia-nemotron-3-embed-1b-infer)

Compare BGE-M3 dense 1,024 with Qwen using a route-verified supported dimension, potentially 1,024. Qwen's full 4,096 output exceeds both cited HNSW limits; exact search remains a path, but arbitrary vector truncation is not a valid fix. Verify dimensional reduction and normalization behavior. Hosted dense endpoints must not be assumed to expose every sparse or multi-vector feature advertised by a model.

OpenRouter exposes dimensions, input type and provider preferences, but route-level support needs a small authorized contract probe. Restrict routing to reviewed providers, reject unsupported required parameters, and prevent unreviewed fallback. Catalog prices are starting evidence, not a guarantee of the billable route. NVIDIA availability and durable free access remain unverified. [Embedding API](https://openrouter.ai/docs/api/api-reference/embeddings/submit-an-embedding-request), [provider routing](https://openrouter.ai/docs/guides/routing/provider-selection)

The index identity should include model, route, dimensions, distance metric, normalization, instruction template, tokenizer and chunker revisions. Cache final input bytes with embedding-affecting configuration and mode. Activate complete model-specific snapshots atomically. Begin with one bounded batch request at a time; validate output count, ordering, dimensions and finite values. Rechunk oversized inputs rather than silently truncate.

Public source approval does not authorize every query. Check external-processing permission before each outbound request, including retries. Reserve each potentially billed attempt against the existing $5 allowance; unknown timeout charges remain reserved. A restored budget ledger must reconcile with external usage before paid calls resume. Contract tests should include permuted outputs, invalid vectors, unsupported dimensions, duplicate ingestion, rate limiting, price changes and ambiguous billing. Provider failure should yield an explicit lexical-only mode.

## Make evaluation useful without assuming paid retention

**Automatic project retention is documented as a self-hosted Enterprise feature.** Core evaluation and datasets are available without a license, but that does not establish automatic 30-day deletion. Dataset copies and audit logs are outside ordinary project event retention, and experiment traces/scores can expire while run records remain. [Retention](https://langfuse.com/docs/administration/data-retention), [licensing](https://langfuse.com/self-hosting/license-key)

A supported trace-deletion API makes operator-managed cleanup a candidate alternative. It is not yet a validated retention system: verify installed-version coverage, cutoff/pagination semantics, asynchronous completion, retries, ingestion/blob storage, dataset copies and backup lifecycle. Keep live export gated until a licensed feature or reviewed deletion path proves the accepted policy. Continue offline public-safe reports and the planned mock receiver meanwhile. [Deletion API](https://langfuse.com/docs/administration/data-deletion)

Record task/corpus/configuration identifiers, expected and returned source IDs, correctness, corrections, elapsed time and known cost. Omit conversations, passage/query text and hidden reasoning. Inspect serialized exports and failure payloads rather than assuming instrumentation is metadata-only. Capture all controlled pilot observations, bound queues, and keep retrieval operational during exporter failure. Preserve selected reports in Git independently of Langfuse expiry. [Masking guidance](https://langfuse.com/docs/observability/features/masking)

The current v4 Compose guide describes seven services and at least four cores, 16 GiB memory and 100 GiB disk. This is separate from Undercar's proposed 8-GiB VM and does not authorize upgrading the stopped installation. Inventory its installed server, edition and SDK compatibility first; successful connection is not sufficient compatibility evidence. [Compose deployment](https://langfuse.com/self-hosting/deployment/docker-compose), [compatibility](https://langfuse.com/docs/compatibility)

## Keep deployment portable and authority explicit

Compose includes preserve module-relative paths and detect resource conflicts; dependency conditions distinguish healthy services and successfully completed jobs. Stable named volumes separate storage identity from containers. These mechanisms support the proposed service-module/environment-assembly layout, but startup ordering does not provide runtime recovery. [Compose include](https://docs.docker.com/reference/compose-file/include/), [startup order](https://docs.docker.com/compose/how-tos/startup-order/), [volumes](https://docs.docker.com/reference/compose-file/volumes/)

Pin image digests and Compose, validate assembled configuration with dummy secrets, and keep environment-specific credentials outside portable modules. Run coordinated migrations separately; test failed migration, database reconnect, release persistence and incompatible rollback refusal. Avoid a production database host port, privileged containers and Docker-socket access.

A provisional memory experiment could give PostgreSQL 4 GiB, `shared_buffers` 1 GiB, `work_mem` 4 MiB and pools of five context plus two indexer connections. These are unvalidated starting values. Query operations multiply memory use, so inspect peak process memory and temporary-file spills under concurrent ingestion/retrieval before increasing limits. Leave OS/cache/application headroom. [PostgreSQL memory configuration](https://www.postgresql.org/docs/18/runtime-config-resource.html)

Restore backups into an isolated environment, verify complete snapshots and citations, refresh access policy, and reconcile spending before enabling service. A consistent database dump does not capture cluster roles automatically; backup and recovery must cover the actual chosen scope. Measure the existing proposed 24-hour data-loss and one-working-day recovery targets. [PostgreSQL backup reference](https://www.postgresql.org/docs/15/app-pgdump.html)

Separate indexer, API caller, human administrator and future worker identities. GitHub App installation tokens support narrower repository/permission grants and expire after an hour; this is a candidate later mechanism, not authorization to create credentials now. Audit inherited owner tokens, SSH agents and home mounts without exposing values. An Undercar token cannot isolate an agent that independently possesses administrator credentials. [Installation tokens](https://docs.github.com/en/apps/creating-github-apps/authenticating-with-a-github-app/generating-an-installation-access-token-for-a-github-app)

Keep the proposed 15-minute source-eligibility lifetime explicitly experimental. Verify actual upstream public visibility independently of indexing: authenticated access can continue after a repository becomes private. Deny on expiry or failed revalidation, recheck both search and fetch, and test deletion during failed indexing, rate limits and stale restores. Detection lag is unavoidable; enforcement after detection must be prompt. Future workers should receive isolated workspaces and bounded privileges, but scheduling and execution remain outside this pilot.

The next review should resolve the release/client compatibility matrix, route-specific embedding dimensions and instructions, and the Langfuse retention option. Corpus size and disposable-fixture measurements should determine memory and latency targets. These are bounded validation tasks within the existing five milestones; the research does not justify another service, a broader orchestrator or immediate monorepo cleanup.
