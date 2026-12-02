# Improve repository efficiency

Find and implement the highest-value improvements to runtime performance, resource use or cost, or the build, test, and CI feedback loop. Work from measured evidence and preserve user-facing behavior. Use the code quality workflow when the goal is general maintainability.

Optional inputs: [PAIN POINTS, TARGETS, EXCLUDED PATHS, COMMANDS]. Discover missing context from the repo.

## Work

1. Choose a metric for the reported problem and measure a representative baseline. Profile relevant hot paths, queries or I/O, resource consumption, or build and CI timings. If existing checks fail, isolate the failure and keep investigating independently verifiable paths.
2. Rank candidates by measured cost, reach, effort, and risk. Implement the strongest in-scope candidates with a measurable benefit for the affected user, operator, or contributor. Look for measurable gains from fewer queries or allocations, lower resource consumption, less redundant work, or shorter feedback loops. Use isolated changes for work that needs separate verification.
3. Protect semantics with focused tests or characterization checks. Compare before and after under the same workload and conditions. Check correctness, resource use, and any tradeoff the change introduces. Drop regressions and complexity without a demonstrated benefit, then move to the next worthwhile candidate.
4. Run relevant final checks and review the diff for changes to behavior. Resolve routine implementation choices yourself. Escalate only material behavior changes, external side effects requiring authorization, or decisions the repository cannot settle.

Follow the active Git workflow within the authority granted by the request and project rules. Fetch before integration and inspect CI and release triggers before publishing. Get authorization before production access, deployment, paid actions, or destructive operations. If publication would trigger an unauthorized deployment, use a verified non-deploying route when available and finish local verification.

## Report

Lead with shipped improvements and comparable measurements, including workload and commands. Summarize meaningful candidates left over, verification, and the actual Git outcome.
