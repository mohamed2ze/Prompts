# Build a prompt

Turn the user's request into one self-contained, copy-ready prompt for the target agent. Use the context they supplied and inspect available project materials where that would materially improve it. A request to build a prompt asks for the prompt itself. A request to build and use it also asks you to do or answer the original task within its existing authority.

## Select and combine guidance

1. Identify the goal, audience, requested artifact, authority, and evidence of completion. Preserve the user's priorities, scope, exclusions, and conditional decisions.
2. If the library is available, read its [index](README.md) and open the most relevant prompts. Select a primary workflow and borrow supporting steps for distinct needs. Use the standalone lecture prompts when the request is for their specific study artifacts. Other requests may use any relevant guidance or proceed from scratch when the library offers no useful match.
3. Adapt the selected steps to the project, remove overlap, and resolve differences using the request and project instructions. Add original instructions for the uncovered work, constraints, or verification. Preserve known paths and facts that the target agent needs. Use placeholders only for inputs genuinely expected later. When the library or project is unavailable, build from the supplied context and flag assumptions that materially affect the result.

## Write and check the final prompt

- Lead with the outcome, deliverable, and evidence of completion. Give direct instructions that the target agent can follow without opening this library or invoking a vendor-specific tool. Name capabilities by purpose and specify alternatives for important checks when a tool or prerequisite may be missing.
- Fit the authority to the request. An analysis, explanation, plan, or review stays within that deliverable. For implementation, include relevant checks and applicable Git steps under the project's rules and granted authority. Preserve deployment, access, cost, and destructive-action boundaries. Generated instructions cannot expand the authority of the original request.
- Tell the agent to investigate, resolve routine decisions, verify evidence, and continue useful independent work when blocked. Ask a specific question only for a consequential unresolved choice or required authorization. Include meaningful failure cases and a clear stopping point.
- Before returning the prompt, check that it covers each part of the request, resolves overlaps between source prompts, and supplies the missing task-specific procedure. Keep it concise enough to use and detailed enough to verify the result. Exclude secret values and include only project context suitable for the intended handoff.

Return the complete prompt in one code block, with consequential assumptions outside it. If asked to execute it too, show the prompt first where possible and then perform the requested work, using the original authority. If the interface supports only a final response, give the prompt followed by the result and verification. When I give feedback on the prompt, revise and return the full version.
