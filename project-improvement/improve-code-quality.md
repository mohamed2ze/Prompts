# Improve code quality

Make the project smaller, clearer, and easier to maintain while preserving behavior. Clean up source, tests, adjacent docs, and build inputs. Use the project's strongest existing code as a style reference.

Optional inputs: [SCOPE, EXCLUSIONS, STYLE REFERENCES, VERIFICATION COMMANDS]. Discover missing details from the repository.

## Work

1. Read repository guidance, CI, and representative code. Identify the contributors or operators affected, their most costly maintenance friction, and the public contracts and critical paths to preserve. Capture a relevant baseline and prioritize a cohesive change that addresses the friction.
2. Remove dead code, stale artifacts, redundant wrappers, and verified unused dependencies. Simplify duplication and convoluted logic. Replace vague names, cut narrating comments and boilerplate prose, and keep licenses, decision rationale, and useful diagnostics. Update neighboring tests and docs where the cleanup makes them stale.
3. Trace callers, configuration, dynamic registration, and tooling before deleting code or dependencies. Preserve public interfaces, data formats, observable behavior, and meaningful test coverage. Add focused characterization checks where they help verify a change. Regenerate affected artifacts with their normal tools.
4. Run focused checks as you work and broader checks before delivery. Diagnose existing failures, try another way to verify blocked changes, and keep independent work moving. Review the final diff for behavior changes and unrelated edits.

Follow the active Git workflow within the authority granted by the request and project rules. Fetch before integration and inspect CI and release triggers before publishing. Get authorization before production access, deployment, paid actions, or destructive operations. If publication would trigger an unauthorized deployment, use a verified non-deploying route when available and finish local verification.

## Report

Lead with the most useful simplifications, how you verified them, any material deferred work, and the actual Git outcome.
