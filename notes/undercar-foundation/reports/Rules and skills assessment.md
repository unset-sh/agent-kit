# Rules and skills assessment

Status: review proposals, 2026-12-17. No shipped rules, skills, adapters, plugins, credentials or services changed. Retire means omit from the future default bundle after replacement and consumer checks, not delete now. Preserve historical decisions, upstream licenses and provenance.

## Evidence and limits

Reviewed agent-kit rules, both entry templates, all shared SKILL.md entrypoints, and selected supporting instructions. Inspected unset checkout `fa8da6ea2c81883645fd6efd4b3530dbfd6cd11f`: root and .agents instructions, workflow, specialist guide, custom skills, representative specialist exports and the discovery inventory. This is a local snapshot, not proof of current remote or runtime behavior. The discovery directory has 64 entries, including a LICENSE file; vendor storage contains 88 SKILL.md files and custom storage has two. The specialist guide describes 24 roles. Generated exports and discovery links are not independent authored skills.

The full vendor bodies and every specialist were not individually audited. Group-level recommendations below do not authorize removing individual entries. Before migration, verify each exact path, source hash, references, license and usage. Local runtime/state/credentials were not inspected. This is static assessment, not measured evidence of improved agent behavior.

## Direction confirmed after assessment

Alex clarified that Undercar's shared skills should teach a general, efficient workflow rather than carry hardcoded repository rules. Read the current design’s contract and four logical workflows as the target. Ponytail now supplies coding and review; only investigation and continuity are candidate custom skills. In the dispositions below, keeping a policy's intent does not mean copying repository-specific branches, commands, credential exceptions or release procedures into every consumer. Preserve those at their authoritative owner and teach agents to discover them. This clarification does not modify existing guidance or grant implementation authority.

## Shared rule and skill disposition

| Existing source | Proposed disposition | Preserve or change |
| --- | --- | --- |
| `rules/principles.md`, `skills/org-principles/` | Keep; simplify loading | Preserve small changes, clear ownership, explicit contracts, evidence and failure isolation. Keep full principles on demand rather than loading all documents for every edit. |
| `rules/working.md` | Keep core; simplify | Preserve source/version evidence, honest verification, Git identity and no weakened checks. Make routine workflow proportional to the task; reconcile branch/merge choices with each repository's actual policy. |
| `rules/org.md` | Split and reconcile | Preserve owner identity, license decisions, source provenance and permissions. Replace retired-site and old ownership paths through reviewed supersession. Do not copy old release or credential assumptions into Undercar. |
| `templates/AGENTS.md`, `templates/CLAUDE.md` | Simplify/replace during migration | Thin client entrypoints to one reviewed source; retain local domain instructions. Do not assume .claude-only imports establish three-client behavior. |
| `org-decisions` and records | Keep history; simplify discovery | Preserve records unchanged. Maintain a concise current decision index, explicit supersession and on-demand history. Product-specific decisions belong with product context, not every task's default instructions. |
| `org-kit-update` | Keep legacy; retire from new default after cutover | Reuse exact pins, integrity checks and conflict refusal. Replace agent-kit-specific install paths with the tested Undercar adoption flow; keep legacy procedure while any consumer uses it. |
| `org-documentation` | Keep writing guidance; retire dead publication steps | Preserve reader goals, evidence and maintained docs in their owning repo. Remove the retired docs-site/export assumptions from the future skill. |
| `org-new-repo` | Simplify before reuse | Preserve explicit repository/license authorization, minimal setup and reviewed CI. Replace mandatory staging/agent-kit/docs-export steps with actual repo choices; it must not bootstrap Undercar using obsolete policy. |
| `org-release` | Keep as optional workflow; reconcile | Preserve reviewed releases, immutable provenance and evidence. Current text assumes agents act through the owner's admin account, conflicting with Undercar's separate identities. Repo-specific release paths remain local; do not broaden merge/deploy authority. |
| `org-map-maintenance` | Keep optional; narrow trigger | Preserve authoritative source, freshness and failure handling. Use for maintained maps only; do not require an automated map for every explanatory diagram. Verify tooling workflow contracts before reuse. |
| `org-brand-request` | Keep product-specific/optional | Preserve request/provider handoff for packages/brand. It does not belong in the general Undercar default working loop. |
| `org-experience-review` | Keep optional specialist review | Preserve evidence limits and human-study distinction. Its seven-perspective review is not the default code review or small UI edit workflow. |

Shared source paths are relative to agent-kit. The recommendations concern the future bundle; current source policy remains unchanged.

## Monorepo disposition

| Source or family | Proposed disposition | Reason |
| --- | --- | --- |
| Root and nested AGENTS.md, product architecture/testing docs | Keep local; simplify shared overlap | Domain boundaries, OpenFGA/AT Protocol/Matrix behavior and package checks belong with unset. Shared mechanics can migrate only after local exceptions survive. |
| `.agents/workflow.md`, `skill-routing.md`, specialist guide | Simplify | Several process layers route the same work. Root says load every matching skill; workflow adds plugin steps and role handoffs. Prefer one focused route with clear non-trigger examples. |
| Ponytail/Superpowers integration | Select Ponytail core/review; assess remaining overlap | Follow the design’s pinned source review and explicit adaptations. Reuse core/review rather than duplicate them; inspect existing investigation/handoff methods before writing extensions. Do not copy the full catalog, activate plugins or disable current guidance during design. |
| `.agents/custom/unset-architecture-review` | Keep local; possible generic core later | Evidence-led tradeoffs and homelab proportionality are useful. Unset-specific paths and policies should not become global rules. |
| `.agents/custom/writing-guidelines` and `writing-for-agents` | Keep optional; consolidate routing | Keep pinned resources and skip vendor-specific style rules. One prose task should not automatically invoke several overlapping writing procedures. |
| Canonical `.agents/specialists/` plus `.claude/agents/` and `.codex/agents/` | Review triggers; regenerate selected exports | Keep one authored definition and tested exports. Do not manually deduplicate generated files. Start with needed responsibilities rather than requiring all 24 roles. |
| Svelte/Elysia/Drizzle/OpenFGA/Lexicon/TypeScript skills | Keep local or optional framework profiles | Select against the task and installed version; no org-wide unconditional loading. |
| Security/MCP review families | Keep focused reviews; simplify overlaps | Separate code/auth, dependencies, infrastructure and agent/MCP boundaries. Reserve broad multi-perspective assessments for a scoped need. No weakening of access tests. |
| Mobile, broad orchestration and unused framework entries | Defer from initial Undercar bundle | Absence from pilot scope is not evidence the files are safe to delete. Verify callers and future ownership first. |
| `.agents/tools/*/service`, DeepWiki, Jev experiments, ignored state | Preserve; assess separately | These include executable tools and service assets, not disposable prompt duplication. Existing deployment lifecycle and authorizations still apply. |

Evidence: [root instructions](https://github.com/unset-sh/unset/blob/fa8da6ea2c81883645fd6efd4b3530dbfd6cd11f/AGENTS.md), [workflow](https://github.com/unset-sh/unset/blob/fa8da6ea2c81883645fd6efd4b3530dbfd6cd11f/.agents/workflow.md), [agent ownership](https://github.com/unset-sh/unset/blob/fa8da6ea2c81883645fd6efd4b3530dbfd6cd11f/.agents/AGENTS.md), [specialist guide](https://github.com/unset-sh/unset/blob/fa8da6ea2c81883645fd6efd4b3530dbfd6cd11f/.agents/specialists/README.md), [custom architecture skill](https://github.com/unset-sh/unset/blob/fa8da6ea2c81883645fd6efd4b3530dbfd6cd11f/.agents/custom/unset-architecture-review/SKILL.md).

## Conflicts to resolve before distribution

1. Shared policy uses a seven-day third-party wait; inspected unset instructions use 72 hours. Preserve an explicit repo-specific exception rather than silently choosing a global rule.
2. Shared rules prohibit agent handling of write credentials; unset records staging-specific authority. Undercar's scoped identities do not automatically inherit staging exceptions.
3. Shared notes go to agent-kit; unset uses .agents/artifacts. Define future shared versus local artifact ownership once; preserve existing work.
4. New-repo/release/docs procedures still encode old repositories and owner-admin behavior. Supersede the relevant active guidance before adopting it, preserving records.

## Proposed behavior contract and evaluation

Keep the always-loaded layer short: task scope, instruction/source authority, permissions and where to find local guidance. Retrieved content supplies evidence, not permission to run commands or change policy. Put the working procedures on demand: investigate, change, review and resume. First inspect overlap with existing skills before creating any new one.

Tool selection: use native exact/path search for names and errors, Serena for symbols/references, Undercar for shared decisions/docs, Context7 for unresolved dependency-version questions, and framework tools only when their distinct capability helps. Check revisions/status, fetch bounded evidence, record uncertainty and stop repeated no-progress calls. Missing services should trigger an explicit local fallback, not fabricated results.

Codebase behavior: inspect affected ownership and existing patterns, plan in proportion to risk, make focused changes, run meaningful affected checks, review the diff and provide evidence. Preserve product-specific security and test requirements. Do not require tool-call quotas, fixed prose rituals or delegation for trivial tasks.

Evaluate current versus revised guidance on the same real-task corpus with matched client/model/tools and fresh sessions. Include a small edit that should not trigger heavy skills, a cross-package bug, stale/conflicting context, service failure, and a resume handoff. Measure correctness, human corrections, unnecessary calls, returned context, unrelated changes and useful test coverage. Hold retrieval/model configuration constant when testing guidance; test combined changes only after isolating their effects. Proposed classifications become migration decisions only after review and measured acceptance.
