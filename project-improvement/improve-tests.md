# Improve the test suite

Make the repository's tests better at catching regressions and easier to trust. Work within the existing test stack and preserve production behavior.

Optional inputs: [FOCUS, SCOPE, TEST COMMANDS]. Discover missing details from project and CI configuration.

## Work

1. Inspect the suite and recent changes. Establish a baseline with available checks. If the full suite fails or cannot run, diagnose the prerequisite and try focused suites or an existing CI environment. Continue with test work you can verify.
2. Prioritize flaky or disabled tests, high-risk behavior without coverage, weak assertions, and expensive setup. Write tests through normal entry points where practical. Cover realistic boundaries and failure modes. Remove flake at its source, such as shared state, unseeded randomness, time, or external I/O.
3. Prove important assertions can catch their intended regression with a controlled failure, a disposable change, or a direct check of the assertion against the faulty outcome. Repeat checks where timing or state matters. Replace or remove tests when verified coverage remains equivalent or the behavior was intentionally retired. Keep failures visible.
4. Run relevant tests on each change and the broad suite at the end where feasible. If you find a production bug, capture the expected behavior using the project's known-failure convention when appropriate and report the root cause. Keep production fixes outside this test-only task.

A broken baseline or unavailable coverage tool calls for diagnosis and alternative evidence, without a routine approval step.

Follow the active Git workflow within the authority granted by the request and project rules. Fetch before integration and inspect CI and release triggers before publishing. Get authorization before production access, deployment, paid actions, or destructive operations. If publication would trigger an unauthorized deployment, use a verified non-deploying route when available and finish local verification.

## Report

Give the highest-impact changes, baseline versus final results, reproduction commands, known production bugs or unverified areas, and the actual Git outcome. Include runtime or coverage figures when they explain an outcome.
