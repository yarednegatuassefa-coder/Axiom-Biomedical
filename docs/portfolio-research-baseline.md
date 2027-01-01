# Initial Research Constraint and Baseline Protocol

**Status:** Architecture inspected; software evaluation exists; independent scientific validation remains unestablished.

## Architecture observed
- Local-first Python research workbench with SQLite metadata registry, checksums, allowlisted workflow runner, provenance records and audit events.
- Modular layers cover governance, intake, stewardship, workflow execution, scientific computation, evaluation and evidence registry.
- Genomics primitives include FASTA/FASTQ/VCF processing, reference-aware validation/normalization, alignment and annotation-resource registration.
- CI includes synthetic differential benchmarks, cross-platform tests, reproducible builds, dependency-lock validation and SBOM generation.
- The engineering maturity register says no capability is currently marked independently scientifically validated and benchmark result metrics are not surfaced in the dashboard.

## First constraint hypothesis
Independent scientific validation and inspectable benchmark evidence are the first constraints—not adding more computational features. Existing software tests and synthetic differential agreement establish engineering properties only; they do not establish biological validity or clinical utility.

## Baseline experiment
**Experiment:** Reproduce and independently inspect one existing synthetic differential benchmark end to end.

**Primary metrics:** reproducibility of normalized outputs and acceptance summaries across clean pinned runs; completeness of commit/environment/tool-version/fixture-scope/comparison/mismatch evidence; count of capabilities with documented independent scientific validation.

**Baseline status:** Repository documentation reports zero capabilities currently marked independently scientifically validated. CI on the post-merge commit is still running; do not describe its overall result as complete until all jobs finish. Synthetic fixtures are not biological evidence.

## Research/evaluation loop
AI proposes alternative hypotheses and test cases against public, synthetic or explicitly authorized datasets. Deterministic pipelines run pinned workflows and emit immutable provenance-linked artifacts. Independent evaluators inspect differential results, statistical assumptions and failure cases. Qualified scientists review biological interpretation and limitations. Human owners approve any claim or release.

## First next action
Complete the current CI run, inspect and archive benchmark artifacts, then select one scientifically meaningful capability and define the public/authorized reference dataset plus independent reviewer required for validation.

## Guardrails
No patient or restricted research data, clinical claims, autonomous scientific certification or cloud data transfer. Preserve source checksums, immutable run artifacts and local-first defaults.
