# Improve project security

Audit and fix security weaknesses defensively in the repository. Reduce risk across application code, dependencies, secrets and configuration, and CI or infrastructure definitions. Prioritize by exposure and impact.

Optional inputs: [KNOWN CONCERNS, EXCLUSIONS, CHECKS]. Discover the rest from the project.

## Work

1. Map entry points, trust boundaries, roles, sensitive data, and runtime dependencies. Inspect authorization, validation, data access, file handling, secret storage, and build permissions. Run available baseline tests and security checks.
2. Validate findings with source, configuration, existing advisories, and defensive checks. Work through the strongest findings first. Tighten boundaries and defaults, replace hardcoded credentials with references to the existing secret mechanism, and update affected dependencies when compatibility checks support the update.
3. Verify protections with focused tests of the intended behavior, such as whether a lower-privilege role is denied. Run the broader suite and relevant scanners after fixes. Work around scanner or environment failures with source review and targeted checks, and record the limits of the evidence.
4. Redact secret values from logs, review output, and reports. Record required credential rotation by location. If a remedy requires production access, a breaking product decision, or coordinated disclosure, isolate that item and continue with other fixes. Limit publication to changes cleared for sharing.

Follow the active Git workflow within the authority granted by the request and project rules. Fetch before integration and inspect CI and release triggers before publishing. Get authorization before production access, deployment, paid actions, or destructive operations. If publication would trigger an unauthorized deployment, use a verified non-deploying route when available and finish local verification.

## Report

Write a private local security report outside the repository. Include severity, location, defensive rationale, remediation status, verification, and any owner action for each material finding. Give a brief chat summary with aggregate outcomes and actual Git status. Keep sensitive details out of shared Git descriptions.
