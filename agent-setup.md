# Use the library with a coding agent

Add the following short instruction to your agent's user instructions for automatic routing. Replace `<library path>` with the absolute path to this `Prompts` directory on the machine running the agent.

```text
For substantive software engineering requests and requests to build a prompt, read and follow <library path>/agent-workflow.md. Route plain requests automatically. Keep explicit workflow choices, project rules, and scope or authorization limits. If the library is inaccessible, continue with the supplied context and project guidance.
```

| Agent | User instructions |
| --- | --- |
| Codex | `~/.codex/AGENTS.md` by default. [Codex instruction discovery](https://developers.openai.com/codex/guides/agents-md/) |
| OpenCode | `~/.config/opencode/AGENTS.md` by default. [OpenCode instructions](https://opencode.ai/docs/instructions/) |
| Google Antigravity | `~/.gemini/GEMINI.md`. [Antigravity rules](https://antigravity.google/docs/rules/) |
| Claude Code | `~/.claude/CLAUDE.md`. [Claude Code user instructions](https://code.claude.com/docs/en/memory) |

Keep existing instructions and start a fresh session after adding the rule. The agent must be able to read the library from the environment where it runs. For a hosted agent, make the library available in its workspace or attach the relevant text. On agents without filesystem access, provide the [agent workflow](agent-workflow.md), the [library index](README.md), and the applicable prompt contents, or paste a self-contained prompt from the builder. The built prompt can be used without the library.

## Example requests

- **Direct.** “What depends on this API field, and what should we test if it changes?”
- **Build only.** “Build me a prompt for an agent to assess the impact and propose a transition.”
- **Build and execute.** “Use the prompt builder first, show me the final prompt, then run it here. Implement and verify the transition locally.”
