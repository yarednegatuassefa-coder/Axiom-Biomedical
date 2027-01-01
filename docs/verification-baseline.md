# Axiom Biomedical Verification Baseline

**Baseline date:** 2027-01-01  
**Status:** Initial documentation baseline. README records a 291-test cross-platform CI run; this change did not independently rerun that result.  
**Authority:** Axiom AGENTS.md, scientific governance, data classification, provenance contracts and qualified scientific review remain controlling.

Shared method: [Portfolio Agent Verification Loop](https://github.com/yarednegatuassefa-coder/home/blob/agent-verification-loop-2027/standards/agent-verification-loop.md), proposed in Home PR #73 and not yet merged.

## Critical assurance properties

| Priority | Workflow | Required invariant | Evidence |
|---|---|---|---|
| P0 | Dataset provenance | Source identity/checksum, classification, metadata and derived artifacts remain traceable | Integrity/tamper tests and immutable run-artifact checks |
| P0 | Workflow execution | Only allowlisted operations execute; unknown operations/schema fields fail closed | Negative security tests and sandbox/permission review |
| P0 | Scientific data boundary | Synthetic/public/authorized data only; restricted data never enters fixtures/logs/external tools | Fixture audit, classification tests and repository scanning |
| P1 | Sequence parsing | FASTA/FASTQ record boundaries, alphabet, quality encoding and paired-read integrity are preserved | Property/fuzz tests and differential fixtures |
| P1 | VCF/reference operations | REF alleles match selected checksum-bound assembly; normalization preserves allele semantics within documented scope | Differential tests, generated edge cases and round-trip checks |
| P1 | Numerical/statistical computation | Numerical stability, assumptions, determinism and missing-data behavior are explicit | Property tests, independent calculations and scientific review |
| P1 | Reproducibility | Pinned inputs/toolchain produce documented artifacts within stated constraints | Repeated-build comparison and artifact hashes |

Software verification does not establish biological, statistical, clinical or regulatory validity.

## Existing verification surface

README and pyproject describe Python 3.12 pinned development setup, pytest, Ruff, pip check, GitHub Actions on Linux/Windows/macOS, synthetic differential benchmarks, reproducible wheel builds and CycloneDX SBOM generation. README records a 291-test CI run and a candidate_for_human_release_approval engineering outcome. These are repository-reported results, not produced by this PR.

## Test strategy

Use fabricated synthetic fixtures or clearly licensed public data only. Fuzz parser boundaries: empty/truncated records, malformed headers, invalid alphabet/quality symbols, line endings, gzip truncation, paired-read mismatch and large declared lengths. Use independent parser/reference oracles. Test VCF normalization with repeats, multi-allelic records, left-shiftable indels, symbolic alleles, reference mismatch and assembly confusion.

Test checksum/provenance enforcement under file mutation, path substitution, missing artifacts, stale registry entries and interrupted runs. For numerical methods, test extreme values, precision/overflow, deterministic ordering, missingness and known analytical examples. Preserve minimized counterexamples as deterministic regression tests.

## QA and local workbench

Use isolated temporary directories and fabricated datasets. Browser QA should bind only to loopback (127.0.0.1) and verify allowlisted operations, upload limits, temporary-file cleanup, persistent reference-registration boundaries and error handling. Do not expose the local server to the network or upload restricted data. UI presence does not imply CLI-only capabilities are browser-enabled.

## Performance, evidence and initial status

Measure pytest, Ruff, wheel build, SBOM, differential benchmarks and full CI duration separately on fixed runner classes. Record Python/toolchain versions and cold/warm state. Preserve exact locks and reproducible-build checks; do not trade reproducibility for marginal speed.

Report exact commit, Python version, lock hash, commands/exit codes, synthetic fixture provenance, fuzz seed/run bounds, differential oracle/version, benchmark sizes, artifact hashes, OS matrix, SBOM, skipped checks and independent scientific/engineering review. Separate software correctness from scientific conclusions.

- Existing CI evidence: README reports 291 tests across Linux/Windows/macOS; not rerun by this PR.
- Current timings and flake rate: not measured.
- Property/fuzz coverage: targets identified; actual coverage not audited.
- Browser QA: not performed.
- Formal methods: prioritize parser/provenance invariants and fuzzing before model checking.
- Human approval remains mandatory for scientific conclusions, data access/classification changes, publication, merge and release.


## Recursive failure learning and factory governance

Every confirmed defect found in review, CI, QA, staging or production must improve the detector as well as the code. Follow the shared [Portfolio Agent Verification Loop](https://github.com/yarednegatuassefa-coder/home/blob/agent-verification-loop-2027/standards/agent-verification-loop.md), especially its recursive verification and software-factory sections. Record material escaped defects using the [Verification Incident Record](https://github.com/yarednegatuassefa-coder/home/blob/agent-verification-loop-2027/templates/verification-incident.md).

For each defect: reproduce safely; fix it; ask exactly why the agent's checks missed it; classify the failed detection layer; add the cheapest durable control (regression test, property/fuzz case, independent oracle, database/E2E test, model invariant, lint/architecture rule, runner fix or explicit agent-skill/blueprint gate); demonstrate that the new control catches the old failure where feasible; test adjacent cases; and obtain human review of the verifier itself. Preserve a sanitized, replayable case in the project evaluation corpus. Do not treat a passing test written from the same faulty assumption as independent proof.

Agents must state whether they executed the actual application/built artifact for user-visible changes. If not, they must explain the environment limitation and supply compensating evidence. The reviewer must challenge the verification claims, not merely read the implementation. No agent may approve its own fix or its own verification-policy change.

Keep factory workflow configuration versioned with the project: stages and transitions, human gates, worker roles, isolated runners, skills, allowlisted triggers, evaluation criteria and pinned benchmark tasks. Factory changes require PR review, security/permission review and a controlled baseline-versus-candidate evaluation. Scorers remain advisory until validated against human-labeled cases. A self-improvement agent may propose a PR but cannot merge it, weaken gates, grant itself permissions or change its own grader/holdout. No new vendor, paid service or external agent runtime is implied by this documentation.

Track correctness, escaped-defect recurrence, verification completeness, human corrections, cost per accepted change, latency and security/privacy violations separately. Speed or cost gains never compensate for weaker business invariants or safety controls.


## Project benchmark seeds (proposed; not yet executable)

Use the shared [benchmark catalog](https://github.com/yarednegatuassefa-coder/home/blob/agent-verification-loop-2027/factory/benchmarks/README.md). Initial Axiom case:
- `AXIOM-DATA-001`: biomedical data provenance, units, precision and transformations must remain traceable and correct.

Define domain-approved units, reference fixtures and tolerance rules before writing tests. Use synthetic data and independent domain review; never infer clinical validity from a passing software test.
