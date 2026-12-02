# SWE prompt library

Describe what you want to do or know in your own words. With [agent setup](agent-setup.md), the [agent workflow](agent-workflow.md) automatically chooses relevant guidance and carries out the request. Ask for the [prompt builder](prompt-builder.md) when you want a tailored, reusable prompt, or ask it to build and then execute that prompt.

For manual selection, start with [Deliver a product change](product-engineering/deliver-product-change.md) for an idea to explore and build, a scoped implementation, or a change to carry through delivery. Use a focused prompt when you want a specific artifact or already know where the work stands.

Open a prompt and paste its contents with your request into an agent working in the relevant project. Include an issue, diff, release, or other evidence if you have it. You can also ask a local Codex agent with access to this vault to read a prompt by filename. Prompts with installed Codex skills can also be invoked by skill name.

| When you want… | Start here | Stop when… |
| --- | --- | --- |
| An idea or scoped feature taken as far as authorized | [Deliver a product change](product-engineering/deliver-product-change.md) | The requested outcome is verified and delivery is accounted for, or a specific blocker remains. |
| A decision about which problem is worth solving | [Discover and prioritize a product opportunity](product-engineering/discover-product-opportunity.md) | You have a recommendation, its evidence and tradeoffs, and the next decision or cheapest useful check. |
| An agreed outcome sequenced into verifiable work | [Plan a complex product change](product-engineering/plan-complex-product-change.md) | You have an implementation plan with checks, owners for open decisions, and a first slice or the condition blocking it. |
| A symptom diagnosed or a bug fixed | [Diagnose and repair a bug](product-engineering/repair-bug.md) | You have an evidenced diagnosis, plus a verified repair and delivery status when requested. |
| Feedback on an existing diff or PR | [Review a change](product-engineering/review-change.md) | You have actionable findings and a verdict for the inspected revision. |
| A release decision or confirmation after rollout | [Assess or verify a release](product-engineering/verify-release.md) | You have a readiness decision or a rollout verdict for a specific artifact and environment. |

Switch from discovery or planning to delivery when implementation is requested. Carry forward the chosen scope, open assumptions, and acceptance criteria. From a review, carry confirmed findings into an authorized fix. Use release verification when the open question is whether a particular revision can ship safely or what happened after it reached users.

## Project analysis

- [Evaluate the project](project-analysis/evaluate-project.md) for a broad or focused assessment with prioritized findings.
- [Explain the project](project-analysis/explain-project.md) for a tour of real code paths, architecture, and how to get started.
- [Assess change impact](project-analysis/assess-change-impact.md) for affected callers, contracts, and verification needs when a change is proposed.
- [Compare technical options](project-analysis/compare-technical-options.md) for an evidence-backed choice about how to meet a known goal.

## Project improvement

- Improve [code quality](project-improvement/improve-code-quality.md) for maintainability, [efficiency](project-improvement/improve-efficiency.md) for measured runtime or feedback-loop gains, [security](project-improvement/improve-security.md), [tests](project-improvement/improve-tests.md), or [documentation](project-improvement/improve-project-documentation.md).
- [Upgrade a dependency or runtime](project-improvement/upgrade-dependency-or-runtime.md) when version compatibility and reproducible builds are central to the work.
- [Implement a safe migration](project-improvement/implement-safe-migration.md) when existing data, mixed versions, or partial execution need verification. If the impact is unclear, assess it first. Once the migration is verified, use release assessment for the rollout decision.

## Learning

[Explain a software engineering concept](learning/swe-concept-explainer.md) for a lesson, project examples when available, and self-test questions.

## Shared guidance

[Deliver a product change](product-engineering/deliver-product-change.md) is the reference for shared decision, verification, and delivery guidance. Each prompt carries the essentials for its own job so it can be pasted on its own. The user's request and the active project's instructions define authority. Evidence determines what the agent can claim, and missing access or data belongs in the result.
