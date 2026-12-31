# AGENTS.md — CSBAD research workflow

## Purpose and routing

ComputationalSpacetimeResearch is the dedicated public CSBAD source-of-record for publicly authorized research. The private ComputationalSpacetimeResearch-backup mirrors the public archive. Route related spacetime gravity and geometry work to SpacetimeGeometryLab, reusable eligible mathematical lemmas to LemmaPilot and LemmaLib, provenance to LemmaPilot-evidence, public papers to ilak-conjectures, manuscripts to book_writing, and mirrors to the applicable backups. Respect every repository's access restrictions. FractalDynamicsAtlas and CCChallenge are unrelated unless the work genuinely concerns their scope.

## Paper-first and atomic publication units

Every new research paper must include ID/title/author/date/version, background, references, numbered research questions, definitions, assumptions, small atomic reductions, one or more hypotheses per reduction, mathematical lemmas and proof status, proofs and Lean files where eligible, counterexamples, tests, exact toolchain and checksums, results, limitations and AI-assistance disclosure. Produce PDF plus editable manuscript. The mathematical lemma is the unit of publication; its reductions, hypotheses, supporting formal verification, paper and evidence must be traceable. Group genuinely related atoms into **one non-draft review-ready batch PR per paper** in each applicable repository, checking for existing PRs first. Historical imports preserve their original evidence and PRs rather than duplicating them.

## Verification and integrity

Run the compiler, kernel/axiom audit and regression checks on exact files. Do not use sorry, admit, or unexplained axioms in verified claims. Record actual outputs, dated evidence, commit SHA, dependency revision, CI conclusion, checksums and reproducibility steps. Distinguish conditional theorems, finite verification, numerical experiments, physical validation, and unresolved conjectures. Never claim a full physical theory from a supporting algebraic theorem. Preserve failed attempts as historical evidence without presenting them as successful checks. Maintain original versions and receipts and append dated updates rather than altering audited artifacts. Do not incur Actions overage or change billing/security settings; respect the existing $0 overage rule and record quota blockers.

## External venues and receipts

Check eligibility, scope, author rights/attestations, originality, existing records and duplicate DOI before publishing or sending. Prefer SciLayer and route eligible results to Zenodo, alphaXiv AI Track, ORCID, Google Scholar, arXiv and Figshare; CC BY 4.0 where applicable and approved. Check exact targets and submission rules for LeftToSolve, Mathlib, CSLib, Formal Conjectures, Formal Papers, TauCeti. Do not claim submission, indexing, acceptance or a new DOI without verified receipts. Preserve private-only work, publication rights and AI disclosures. Ensure no duplicate PRs. Keep the publication and PR ledger up to date and mark blockers explicitly.

## Definition of done

Complete the manuscript and verification, update applicable repositories and backups, confirm exact PR and publication/verification receipts, monitor status, and record open hypotheses and the next decisive research objective. Backup sync is a mandatory part of completion; verify the tree/commit comparison without paying for CI. Keep all canonical file paths and stage-level checksum manifests intact.

## Theory, research areas and roadmap maintenance

Maintain [THEORY.md](THEORY.md), [ROADMAP.md](ROADMAP.md), the eight research-area roadmaps, the named lemma register and open-hypothesis index. Organize theory → one or more research areas → research questions/focal mathematical lemmas → atomic reductions → numbered hypotheses → Lean proofs where possible. Keep one standalone paper and one non-draft review-ready batch PR per newly established focal lemma per applicable repository; multiple hypotheses supporting the same focal lemma remain modular parts of that batch. Historical imports are not duplicated as new submissions. Record unresolved hypotheses and exact dependencies, not fabricated proof status.

For eligible SciLayer publication, use direct GitHub publication followed by verified production deployment and article/PDF receipt. Preserve draft/peer review/DOI status accurately and proceed with other eligible venues when one is blocked. Record specific blockers and next actions. For upstream parent/child submissions, use official batching only, confirm target assignment and exact eligibility, avoid duplicates, and preserve verified downstream work immediately in stacked owner-fork PRs (draft only where the pending-parent review workflow requires it); when eligible, rerun verification and submit using the upstream rules. Record precise verification timestamp, source commit, paper/DOI where assigned and dependency links. No private provenance should be newly exposed to the public archive.

Maintain zero-overage policy: use eligible free public runners or authorized local/self-hosted verification, do not duplicate expensive verification in backups, use toolchain/dependency caches, and prefer proof-source-change triggers; do not change credentials, billing, permissions or CI configuration without authorization.


<!-- lemmapilot-workflow-rollout-20261229:start -->
## Unified research workflow — owner directive, 2026-12-29
Follow [Rulebook](research/workflow/RULEBOOK.md), [Specification](research/workflow/SPECIFICATION.md), [Flowchart](research/workflow/FLOWCHART.md), and [implementation guide](research/workflow/README.md). These supersede earlier one-paper-only interpretations for new meaningful atoms: parent lemma paper and one integration PR plus meaningful atomic companion papers and stacked component PRs. Preserve existing history, exact check evidence, eligibility and privacy. Role: topic-specific consumer. The central hourly cloud PR Watch is the sole official submission writer; no new paid API/Actions jobs, duplicated proofs, or private disclosures. Use [active topic catalog](research/CSBAD/CATALOG.md), preserve historical roadmap and exact evidence.
<!-- lemmapilot-workflow-rollout-20261229:end -->

<!-- lemmapilot-two-level-batch-v2:start -->
## Permanent two-level lemma batching and publication routing — 2026-12-29

Read [two-level batch protocol](research/workflow/BATCH_PROTOCOL.md) and [venue routing](research/workflow/VENUE_ROUTING.md). A focal lemma is the parent paper/integration PR; each substantive numbered reduction, hypothesis, and separately reviewable proof has a companion paper and its own stacked component PR. The parent non-draft batch PR integrates the exact component commits once; GitHub PRs do not nest. Preserve open/conditional hypotheses as such and use official upstream batch submission only when permitted; otherwise submit distinct eligible exact targets immediately. Check real receipts, exact Lean evidence, current heads and dependencies. Topic-appropriate and authorized content only; do not disclose private material. Central hourly PR Watch remains the sole official writer; backups passive, no competing workers, no paid overage, and no private disclosure. Existing history remains valid. 
<!-- lemmapilot-two-level-batch-v2:end -->


<!-- lemmapilot-ops-v1.1:start -->
## Executable shared operations and delivery gate — 2026-12-29

Read [OPERATIONS.md](research/workflow/OPERATIONS.md) and [repo-operations.json](research/workflow/repo-operations.json). Role: **research**. Run the offline gate and tests for new reviewed manifests; pin exact Lean source and toolchain and obtain genuine checker/axiom evidence before verified status. Follow the established two-level batch and venue-routing protocol, immediate eligible official delivery, review/merge and immutable original evidence. The hourly central PR Watch is the sole official proof submission writer; Expressway discovers and hands off distinct work, and backups are passive. Do not create additional independent workers or increase the zero paid-overage budget. Reconcile approved source-to-private-backup refs or exact packet/snapshot inventories with read-back; no deletion, force updates or private disclosure. Distinguish blocked, planned, checked, submitted, accepted, published and merged. Preserve all previous rules and history; current platform-specific policies retain precedence.
<!-- lemmapilot-ops-v1.1:end -->


<!-- federated-research-ownership-v1:start -->
## Federated topic ownership — 2026-12-30
Owner-directed architecture: explicit problem/concept-specific repositories own their new prompt intake, task queue, research orchestration, provenance and research results. LemmaPilot is the cross-project mathematical knowledge graph, reusable lemma discovery and proof-composition engine, not default domain intake. **Role: topic.** This public topic receives authorized public-safe objectives and research artifacts only. Original prompts, responses and private task evidence belong in the separately designated private topic intake repository; never copy private metadata here. Shared bounded compute and credit admission stay central; existing sole PR Watch writer handles official target eligibility, exact verification, batch submissions and receipt reconciliation. Do not create new paid workers, duplicate claims, raw private disclosures or assume a composed proof is kernel-verified. Keep existing atomic reduction/hypothesis/proof batching, separate substantive component papers and non-draft integration PRs, exact statement/Lean/axiom gates, reviewer/venue scope and backup rules. Legacy state retains its actual authority until single-writer, non-force, tested migration/readback and cutover receipt; staged task rows are not duplicate dispatch jobs. New topic intake may proceed via an authorized verified topic-private route and the existing bounded cloud worker; unverified routes fail closed. No independent official writer.
<!-- federated-research-ownership-v1:end -->


<!-- concept-archive-execution-v1:start -->
## Concept archive / execution lab separation — owner directive, 2026-12-30
Read [repository role design](designs/REPOSITORY_ROLE.md) and [machine-readable role](designs/repository-role.json). **Role: combined.** Topic-owned research with two logical namespaces: concept catalog and lab execution. The existing repository remains canonical; do not create a new repo just for the design. Preserve old paths and role-based navigation. Use the existing verified private intake route; public main holds sanitized outputs only. This role-specific organization supersedes previous mirror/duplicate-topic ownership descriptions; it does not transfer legacy task leases or change existing upstream eligibility, atomic batching, exact Lean/axiom verification, private-release, or zero-overage gates. Preserve paths, history and real receipts. Use only the authorized existing official submission writer. Do not create a second scheduler. Migration must be read-back verified before cutover.
<!-- concept-archive-execution-v1:end -->

## Concept-family contract (2026-12-30)

Maintain a concept-first book, not an everyday task queue. Publish only approved public evidence, exact statements, scoped status, citations, versions, proofs and venue receipts. Do not store raw prompts, credentials, private links or internal logs.

Follow [repository role](designs/REPOSITORY_ROLE.md). Use immutable evidence, exact-conjecture identity gate, numbered objectives/reductions/hypotheses, actual Lean check, atomic batch and actual receipts. Never infer publication or proof status. Do not take leases or activate new paid workers until verified cutover.

## Research project observability v1

Follow [project observability](designs/RESEARCH_PROJECT_OBSERVABILITY.md) and [checkpoint](research/observability/STATUS.md). Read-only publication-facing projection. Do not create or lease execution tasks; private content remains private. Use stable IDs, objective milestone, nested reduction/hypothesis issues, exact Lean evidence and explicit blockers. Do not infer a completed proof from PR status or copied artifacts. Keep existing task ownership; do not acquire an independent execution lease.

## X1–X5 post-authorship delivery and independent assurance (2026-12-31)

Owner: Ilakkuvaselvi Manoharan. Apply the shared LemmaPilot post-authorship contract to new and historical research, within this repository's existing role. Do not acquire an additional research lease or change publication authority.

- **X1:** Immediately preserve the exact authored PR/head, provenance and approved public-safe artifacts in every applicable owner route; record actual readback or a specific blocker. Passive backups replicate through the designated route only.
- **X2:** Every substantive PR has a focused full-scope manuscript and reviewed PDF, reciprocal links, and versioned Lean sources, exact statement/source hashes, pinned tools, axiom/checker evidence and scope. Open or failed proof obligations must be explicitly labeled; technical-only PRs require technical notes and tests, not fabricated proofs.
- **X3:** Distribute eligible distinct versions under accurate authorship and AI disclosure through official venue mechanisms; prioritize owner repositories, then eligible LeftToSolve, CSLib, Mathlib, formal conjectures/papers and other qualified venues. Record real receipts; never duplicate, bypass eligibility, expose private data or count forks as external submissions.
- **X4:** Reconcile unique authored/internal/external PRs, merged/waiting/closed-unmerged, documented rejection, paper and verification receipts, missing coverage and timing. Existing authorized roles handle hourly evidence reporting, five-hour owner email and daily public-safe X aggregate; draft if no authorized integration.
- **X5:** Review closures or checker rejections at the next hourly check, distinguish reasons, repair evidence and paper as needed, and prepare constructive, evidence-based outreach only where appropriate. No unsolicited automated mentions, repeated pressure, or policy bypass. An independent checker flags gaps; repairs and submissions remain with the existing authorized writer.

~~~mermaid
flowchart TD
    A[Authored PR at exact head] --> B[X1 Preserve and read back]
    B --> C[X2 Check paper and verification attachment]
    C --> D[X3 Eligible distribution and receipts]
    D --> E[X4 Reconciled metrics and reporting]
    E --> F{New closure or rejection?}
    F -->|Yes| G[X5 Diagnose repair and review outreach]
    G --> E
    F -->|No| H[Next authorized research objective]
    I[Independent checker] --> J{Evidence complete?}
    E --> J
    G --> J
    J -->|Gap| K[Alert owner and existing writer]
    J -->|Pass| H
~~~

Preserve the immediate exact eligible official-proof path: it must not wait on unrelated parent, mirror or reporting work. Preserve zero-paid-compute, private-release, repository-role and current single-writer gates. This policy is not authorization for another worker.

## Latest owner integrated objective batch directive (v4, 2026-12-31)

For new work, theory → research objective → scoped conjecture → numbered reductions → numbered hypotheses → exact Lean-verified proofs → **one integrated non-draft atomic batch PR per objective and eligible destination**, with one focused full-scope paper (editable source, reviewed PDF, exact formalization/axiom/verification supplement, explicit open obligations, reciprocal PR/paper links). Do not fragment reductions/hypotheses/proofs into separate PRs for the same objective. This supersedes older separate-component PR/paper mandates for new work only; retain old PRs, papers and receipts as historical evidence. Official target-specific formats remain subject to actual eligibility. Follow X1–X5, immediately email the owner through the existing authorized workflow upon detection of a closure or checker rejection with the actual reason and next action. The existing cloud writer continues on its hourly schedule without requiring a desktop or new prompt; independent monitor remains read-only. Preserve exact proof, role, privacy, receipt, cost and venue gates. No separate writer, automated unsolicited outreach, fabricated proof or unsupported submissions.
