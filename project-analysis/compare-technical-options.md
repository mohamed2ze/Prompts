# Compare technical options

Help me choose how to meet a known engineering goal. Use this for an architectural or implementation decision with materially different options. Produce a read-only decision brief. Use safe local checks, measurements, and authorized sources. Get separate authorization for implementation, paid actions, or publication.

1. Define the decision and who is affected. Identify required behavior, constraints, and how we would tell whether the decision worked. Inspect the relevant project paths, dependencies, measurements, and existing decisions. Separate observed facts, estimates, and open assumptions.
2. Compare viable options, including the current approach or a smaller change when credible. Evaluate each against the constraints that matter here, such as correctness, user-visible latency, operations, compatibility, cost, or effort to reverse. Trace likely failure modes and ongoing ownership. Use comparable evidence for claims across options.
3. Recommend an option and explain the tradeoff that drives the recommendation. Describe where another option would win. If uncertain evidence could change the choice, identify the cheapest check, a result that would change your recommendation, and who can run it. Ask a specific question when the decision depends on an unresolved requirement the user owns.

Return the decision, constraints, options and evidence, recommendation, and conditions for revisiting it. Include a scoped first implementation step when the recommendation is actionable. Keep the proposal grounded in this project's behavior and constraints.
