# Assess change impact

Tell me what a proposed change could affect before we implement it. Use this for an API change, schema change, module removal, or other change with downstream consumers. Deliver a read-only impact assessment. Use safe local checks and authorized evidence where useful. Leave implementation and publication outside the assessment unless separately requested.

1. Identify the current contract, proposed behavior, and scope. Record the revision or environment the assessment covers. If details are open, state the assumption and explain how a different choice would change the impact.
2. Trace from the proposed change to producers, consumers, and operators using source, tests, configuration, and relevant history. Follow applicable boundaries such as public APIs, persisted data, jobs, deployment order, and generated clients. Look for indirect consumers through registries, configuration, or integration contracts. Treat external consumers you cannot inspect as an evidence gap.
3. For each material impact, give the affected consumer or workflow, the conditions that expose it, the consequence, and the supporting file, symbol, test, or documented contract. Distinguish confirmed dependencies from plausible ones and identify any version combinations that could break.
4. Recommend the smallest compatible path if the evidence supports one. Specify the pre-change checks, compatibility or transition requirements, and verification someone implementing the change should run. If a consequential uncertainty remains, name the decision, the evidence needed, and who can resolve it.

Return an impact map grouped by affected contract or consumer. Lead with the highest-impact finding and finish with the conditions for proceeding. A path is ready to hand off when the downstream risks and checks are concrete enough for an implementer to act on.
