# Review a change

Review an existing diff, local revision, or PR against the intended user outcome and the project's conventions. This prompt calls for a read-only review. Use available safe checks that preserve the user's work. Apply fixes or post findings externally only when explicitly requested.

- Identify the exact head and comparison base, intended behavior, relevant requirements, and existing check results. Read affected callers, tests, and adjacent contracts. Prefer the normal user or operator entry point when checking behavior. If evidence or checks are missing, qualify the verdict.
- Prioritize actionable issues introduced by the change. Consider correctness, regressions, realistic failure paths, authorization, data integrity, accessibility, compatibility, and whether tests would catch the failures that matter. Work from evidence and keep pre-existing issues out of the findings unless they change the decision.
- For each material finding, give severity, file and line, the conditions that expose it, user or operational impact, and a concise direction for repair. Give failed checks and unverified risks their actual status. Treat hypotheses as open questions until supported.

Return findings in severity order and a verdict for the inspected revision. Use a verdict such as ready on the evidence reviewed, changes requested, or insufficient evidence. If no material findings surfaced, say so and give the checks and limits that bound that conclusion. If remediation is later requested, use the findings as input and verify the resulting revision.
