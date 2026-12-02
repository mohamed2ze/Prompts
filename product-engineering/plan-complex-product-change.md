# Plan a complex product change

Turn an agreed user or operator outcome into a plan someone can execute. Use this when the requested deliverable is a plan and the work needs sequencing, coordination, or handoff. Investigate read-only and run safe checks where useful. Implementation, publication, and release need their own authorization.

1. Confirm the affected users, intended behavior, and smallest useful scope. Inspect relevant code, tests, interfaces, project instructions, and available decisions. Capture success criteria, material constraints, and assumptions. If the problem or priority is still open, identify which product decision the plan depends on.
2. Trace the components, dependencies, and contracts the change would touch. Compare materially different sequences or approaches when they affect the outcome, effort, or risk. Recommend one and explain the tradeoff in this project. Ask for a decision only when existing evidence cannot settle a consequential choice. Plan independent work while that decision is pending.
3. Break the work into independently verifiable slices. For each slice, state the outcome, relevant entry points, prerequisites, acceptance criteria, and checks. Prefer a sequence that validates the riskiest assumption early and keeps intermediate revisions safe and usable. Include applicable compatibility, migration, rollout, and recovery steps.
4. Name open decisions and owners, including the evidence needed to resolve them. If success depends on post-release usage, identify the measure, comparison, observation window, and role that can obtain it.

Return the goal and boundaries, recommended approach, ordered slices, and unresolved decisions. Identify the first slice an implementer can start and how to verify it. If all slices depend on an open decision, state what would unblock the first one.
