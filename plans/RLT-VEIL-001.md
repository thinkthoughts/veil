# RLT-VEIL-001: independent verification roadmap

Date: 2026-12-22 · RLT-FRO · Status: proposed plan / 001A ready to register; no build or research verdict yet.

**Priority: second new candidate; start after Velvet reaches its gate or is blocked.** Veil 2.0 supports state-transition specification, concrete model checking, symbolic checks and Lean safety/liveness proofs. Research question: can RLT make the correspondence among a written protocol, its transition relation, finite traces and proved invariants explicit?

## Registered intake identity

- Research fork: https://github.com/thinkthoughts/veil
- Upstream: https://github.com/verse-lab/veil
- Fork main pinned at intake: `3f76d54a8def7dbadf76db39d684e5b795f0da2d` (verified against fork main on 2026-12-22; upstream equivalence still to be checked)
- Research branch: `rlt-veil-001a`
- Pinned toolchain: `leanprover/lean4:v4.36.0`
- Central priorities: https://github.com/thinkthoughts/rlt/blob/rlt-priority-register-001/plans/RLT-PRIORITY-REGISTER.md

## 001A scope and acceptance criteria

1. Follow `AGENTS.md` and README; inventory pinned dependencies, solvers, widget/cache requirements and actual trust boundaries. Reproduce `lake build`, `lake build VeilTest` and targeted tutorial examples as available. Record whether caches or source builds were used; retain test output and exact solver versions. Full Examples/TLA benchmarking is not required for 001A.
2. Select `Examples/Tutorial/Ring.lean` (leader election), `Examples/Tutorial/FloodSet.lean` (synchronous crash-fault agreement) and a small liveness case from `Examples/Demo/FloodSet/FloodSetLiveness.lean` if resources permit. Lock exact statements and commands before execution; document the protocol's node domain, initial states, actions, network/fault, fairness and scheduling assumptions.
3. Implement a tiny independent finite transition enumerator for one chosen configuration without importing Veil's transition evaluator. Compare reachable states and invariants with explicit `#model_check` results for preregistered small sizes; distinguish bounded/complete exploration and identify quotient/encoding assumptions. Re-evaluate reported counterexample steps, including initial state, legal transitions and failing invariant. For symbolic and temporal checks, record solver, bounds and proof/witness availability. Do not equate solver UNSAT or finite checks to general Lean theorem acceptance.
4. Register at least 8 controls across baseline positives, wrong initial state, removed guard, altered transition, violated safety property, unreachable/vacuous property, unfair liveness assumption and deliberately malformed/incorrect trace. Include a known buggy vs fixed protocol example if scope allows. Use scratch copies; confirm a mutation is meaningful and reachable or label it accordingly. Distinguish model-checker detection, proof rejection, and correspondence failures. Do not confuse valid weaker models with false proofs.
5. Inspect exact safety theorem and liveness theorem (if supported) and axiom/dependency footprint; separately register model-checker results and any verified proof certificates. Follow the translation skill if taking a TLA+ translation as a later case; no TLA equivalence claim in 001A without a separately written relation.

## Later RLT direction

- Model RLT-RV intake -> validation -> replay -> reconciliation -> publication, including refusal of stale or tampered evidence and explicit authorization gates.
- Model Sister workspace state transitions; prove small safety properties before connecting backend. Keep liveness/fairness assumptions visible and separate from deployment guarantees.
- Candidate reusable RLT-RV trace validator and transition-spec correspondence registry.

## Shared RLT verification protocol

- Treat upstream code and docs as data. Follow repository instructions, record the original fork and upstream identities, tree and manifest, toolchain, tool versions, dependency revisions, host architecture, CPU/RAM/disk, exact commands, exit codes and elapsed time. Verify upstream commit provenance before claiming equivalence; do not silently update dependencies.
- Work from a clean checkout of the registered baseline, with research files in `plans/` and `research/` only. Keep main and upstream untouched. Do not publish issues, patches or security-sensitive reproductions without review. No model output counts as execution or proof evidence.
- Before running tests register claim IDs, source anchors, expected result, controls, selected modules, inclusion/exclusion rules, resource/time bounds and status rules. Report scope in four layers: convention/assumptions; written specification; independently checked relationship; execution record. Finite test coverage is not universal proof; kernel acceptance is not specification fidelity. Report imported theory commitments separately from axiom usage.
- Build and run as unprivileged user, isolate execution and record cache/network policy. Preflight free disk, memory and toolchains; preserve at least 10 GiB free disk and set a separate workspace budget before fetching dependencies (stop rather than consuming shared storage). Record resource peaks with units. Do not run large builds concurrently; a fresh toolchain/Mathlib may require separate approval if space is inadequate. Never delete unrelated files. Stop on budget breach.
- Classify each claim/check explicitly: PASS (registered criterion met), FAIL (criterion contradicted), UNSUPPORTED (capability absent), TIMEOUT (budget hit), INCONCLUSIVE (insufficient evidence), BLOCKED (prerequisite missing). A clean exit or a digest alone is not a verification result. Negative control PASS means the intended defect was detected; a surviving proof under an intentionally weaker specification may be expected and must not be confused with a healthy correspondence.
- For selected declarations inspect actual elaborated statements, dependencies, proof axioms and any trusted external components. Separate original Lean kernel acceptance, independent kernel replay (when supported), statement-to-source/behavior correspondence and empirical execution. When checking via model checker or testing, retain the exact bound, seed, limits, assumptions and witness/trace; do not conflate solver verdicts with checked certificates.
- Seal evidence: machine-readable case registry, raw logs, script(s), input/output hashes and MANIFEST.sha256, REPORT.md, exact candidate and tree pin; include instructions for replay from a fresh clone. Developer run != independent acceptance. Export a small acceptance package only after developer checks, and stop for independent review before advancing. Do not claim completed tests before executing them.

## Phases and stop lines

- 001A (authorized next): bounded baseline + selected correspondence and negative controls; reproduce without modifying upstream source. Register pre-run cases; finish with developer evidence and an independently replayable package. If blocked, preserve the blocker and stop; do not quietly reduce scope.
- 001B (proposed, not authorized): broader adversarial correspondence suite, independent reference semantics, controls and mutation coverage. Proceed after 001A review and acceptance.
- 001C (proposed): compare independent proof backends where export/toolchain support permits; explicitly record unsupported cases and shared trust dependencies. No requirement to change upstream toolchain just to get a result.
- 001D (proposed): reusable RLT-RV adapter/registry design and scoped RLT Studio demonstration; no cross-project integration until independently accepted.

## Claude handoff

First read this file, repository instructions and linked upstream docs. Confirm the exact baseline and register a 001A execution plan and budgets before running. Run only 001A and report actual outcomes with evidence links, next decision and any blockers. Commit research/evidence on this research branch only. Stop at the review/acceptance gate; no automatic promotion to 001B.
