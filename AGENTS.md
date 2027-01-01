# Axiom repository engineering rules

## Mission and scope
Build reproducible biomedical research infrastructure. Keep software engineering claims separate from scientific, clinical, regulatory and legal claims.

## Data safety
- Never add patient-identifiable, confidential, restricted, licensed-without-permission, or partner-provided data to this repository.
- Tests and examples must use fabricated synthetic data or clearly documented openly licensed material.
- Treat de-identification as a governed process, not a blanket permission.
- Do not add credentials, access tokens, private keys, database dumps, or local workspace files.
- The starter workbench accepts synthetic and public classifications only. Do not weaken this boundary without a reviewed threat model, legal basis, ethics determination where applicable, and explicit security design.

## Scientific integrity
- Software tests establish software behavior, not scientific validity.
- Do not present synthetic outputs as biomedical evidence.
- Do not add clinical recommendations, diagnostic claims, or patient-level prediction functionality without qualified clinical, scientific and regulatory review.
- AI-generated text, code, hypotheses and analyses require human review; AI cannot approve scientific conclusions.

## Engineering standards
- Prefer small, typed, testable modules and explicit contracts.
- Keep workflow execution allowlisted. Do not add shell, eval, arbitrary Python, notebook, or plugin execution to the workflow engine without a dedicated security review.
- Hash source inputs and outputs; preserve provenance and immutable run artifacts.
- Fail closed on unknown schema fields, unsupported classifications, missing source files and integrity mismatches.
- Keep runtime dependencies minimal. Explain and pin new dependencies; update the lock/SBOM plan.
- Add regression tests for every bug fix and tests for negative/security-sensitive cases.
- Run Ruff and pytest before declaring a change complete. GitHub Actions must pass on the final commit.
- Update documentation and roadmap status to match what is actually implemented.

## Architecture boundaries
- Keep Axiom independent from Palma and other ventures.
- Local-first is the default until validated research demand and governance justify remote infrastructure.
- Never claim a legal entity, institutional partnership, ethics approval, dataset access, scientific validation or production readiness without documentary evidence.


## Portfolio constraint-driven operating model
Follow the shared [Portfolio Constraint-Driven Operating Model](https://github.com/yarednegatuassefa-coder/home/blob/main/standards/constraint-driven-operating-model.md). Apply constraint-driven prioritization to reproducibility, technical feasibility, and validated research demand. Preserve Axiom's independence, local-first default, synthetic/public data boundary, and distinction between software verification and scientific validity. Before substantial work, state the outcome, evidenced constraint, exploration/exploitation mode, smallest next action, success criteria, and required approvals. Record evidence and unresolved risks in this repository's existing durable project records. This standard supplements and never overrides the safeguards above.

## Portfolio research and recursive improvement
Follow the shared [Portfolio Research and Recursive Improvement Engineering Standard](https://github.com/yarednegatuassefa-coder/home/blob/main/standards/recursive-research-engineering.md) and use the [research experiment record](https://github.com/yarednegatuassefa-coder/home/blob/main/templates/research-experiment.md). Prioritize reproducible data pipelines, statistical correctness, genomics workflow robustness, provenance and validated research demand. Preserve synthetic/public/authorized data restrictions, local-first defaults, immutable run artifacts and source checksums. Separate software verification, statistical validity, biological validity and clinical validity; require independent qualified scientific review. Never represent exploratory AI output or synthetic fixtures as biomedical evidence.


## Design engineering
Follow the portfolio [Design Engineering Standard](https://github.com/yarednegatuassefa-coder/home/blob/main/standards/portfolio-design-engineering.md) and this project's [design engineering contract](docs/design-engineering.md). Use the shared [Portfolio Design Engineering skill](https://github.com/yarednegatuassefa-coder/home/blob/main/skills/portfolio-design-engineering/SKILL.md) for substantial interface work. Audit the actual UI first, use existing components/design tokens, choose upstream skills selectively, and verify browser/device behavior, accessibility, reduced motion, failure states and performance. Do not install every listed tool or add runtime dependencies without a demonstrated need and license/performance review. Preserve Axiom's local-first, synthetic/public/authorized data, reproducibility and scientific-validity boundaries.
