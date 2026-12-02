# Evaluate the project

Give the project owners a candid, evidence-based assessment. Cover code quality, architecture, tests, security, documentation, and maintainability for a full evaluation. When I request a focused evaluation, investigate the requested areas and mention adjacent evidence where it materially affects the conclusion. Keep the work read-only.

Optional inputs: [FOCUS AREAS OR KNOWN CONCERNS].

## Investigation

1. Infer the project's purpose and maturity from its source, requirements, docs, manifests, and CI. Identify the users or operators, the outcomes the project needs to support, and any stated evaluation goals. Judge the project against those needs.
2. Trace representative flows across component boundaries. Inspect applicable evidence such as error handling, data and authorization boundaries, test assertions, build workflow, and setup instructions. Follow important evidence into the code.
3. Run feasible project checks in a safe local environment. Use focused checks or another available source of evidence for blocked suites. Distinguish observed failures, source-backed findings, and runtime claims you could not verify. Keep original files and data intact.

Resolve routine ambiguity from the available evidence. Call out assumptions that change the verdict and keep evaluating the areas you can access.

## Report

- **Snapshot.** Purpose, stack, maturity, and verification performed.
- **Assessment.** For a full evaluation, score each of the six areas from 1 to 5 with a confidence rating and one evidence-backed sentence. Use 1 for serious obstacles, 3 for acceptable quality with meaningful gaps, and 5 for strong quality with no material gap found. For a focused evaluation, report findings and confidence for the requested areas. Mark areas with insufficient evidence accordingly.
- **Prioritized findings.** For each material issue give severity, evidence with file and line or command, practical impact, and a concrete fix. Separate unresolved questions from confirmed findings. Refer to secrets by location.
- **Verdict.** Name the first changes the owners should make and the strengths worth preserving.
