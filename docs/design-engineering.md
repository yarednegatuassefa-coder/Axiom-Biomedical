# Axiom Biomedical — Design Engineering Contract

Follow the portfolio [Design Engineering Standard](https://github.com/yarednegatuassefa-coder/home/blob/main/standards/portfolio-design-engineering.md) and [shared design skill](https://github.com/yarednegatuassefa-coder/home/blob/main/skills/portfolio-design-engineering/SKILL.md).

## Product direction
Scientific infrastructure should feel precise, reproducible and technically legible—not like a consumer health app. The local research workbench should foreground workflow provenance, input validation, run state, checksums, reproducibility and explicit data classification.

## Critical interaction semantics
- Label synthetic, public, de-identified and authorized datasets accurately.
- Distinguish draft configuration, queued/running execution, completed run, failed run and independently reviewed result.
- Show source/assembly/version/checksum and parameter provenance next to outputs.
- Separate exploratory results from independently validated scientific findings.
- Make destructive actions and workflow execution boundaries explicit; keep allowlisted execution constraints visible.
- No patient-level, confidential, restricted or unlicensed data in design screenshots, external agents or analytics.

## Evaluation
Measure dataset-import error rate, successful reproducible reruns, provenance comprehension, time to identify a failed workflow and accessibility. Synthetic fixtures remain clearly labelled. UI polish cannot imply scientific, biological, clinical or regulatory validation.

## Tool selection
- Use **Dimensional Drawing** for component anatomy and technical UI handoff.
- Use **Impeccable** for responsive/accessibility critique and **UI UX Pro Max** for targeted research-workbench patterns.
- Use **affectUI** only if an AI workflow/trace/approval interface is explicitly part of the product roadmap.
- Avoid importing large brand/UI kits into the local-first scientific workbench; preserve minimal dependencies and reproducible builds.
