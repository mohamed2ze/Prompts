# Improve project documentation

Edit the project's documentation so readers can complete a meaningful task. By default, identify the audience and tackle a cohesive set of changes for its highest-impact task. Cover the full documentation surface when I request a broad overhaul.

Optional inputs: [AUDIENCE, PRIORITIES, SCOPE].

## Work

1. Map the documentation surface briefly, then identify where the audience gets stuck or misled while doing its task. Inspect nearby README sections, guides, docs site pages, interface references, runbooks, or comments as applicable. Trace the affected instructions through source, tests, manifests, and CI.
2. Fix incorrect or blocking instructions for the chosen task first. Update neighboring guidance where the change would otherwise leave a gap or contradiction. Merge duplicate guidance around one authoritative location, update incoming links, and remove obsolete material when you can verify it. Reorganize across files when it makes the docs easier to use.
3. Give readers executable commands and observable success criteria. For public interfaces, document purpose, inputs, outputs or effects, defaults, and meaningful errors. Add examples where they clarify actual use. Keep comments focused on decisions and surprising behavior.
4. Run representative instructions in an appropriate environment and use the project's link, example, and docs checks. Where a setup needs unavailable access, verify what you can against its implementation and identify the untested step. Distinguish observed behavior from a conflicting spec and continue with the rest.

Keep changes to documentation and its supporting materials. Resolve routine editorial choices yourself, including the size and layout of a cohesive update.

Follow the active Git workflow within the authority granted by the request and project rules. Fetch before integration and inspect CI and release triggers before publishing. Get authorization before production access, deployment, paid actions, or destructive operations. If publication would trigger an unauthorized deployment, use a verified non-deploying route when available and finish local verification.

## Report

Group changes by what readers can now do. Give verification results, meaningful discrepancies or remaining gaps, and the actual Git outcome.
