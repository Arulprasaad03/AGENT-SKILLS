# Copilot version (VS Code)

Same skills, agents and templates as the OpenCode setup, laid out for
VS Code Copilot.

## Layout

- .github/skills/: the six skills (read by the Copilot harness).
- .github/agents/: mentor, teacher and three subagents as *.agent.md.
- AGENTS.md: main instructions (root file).
- templates/: repository-map, feature-note, learning-assessment.

## Use

1. Copy .github/, AGENTS.md and templates/ into the root of the workspace
   you open in VS Code (or open this folder and add the target repo).
2. Local sessions only: enable chat.useAgentsMdFile in settings.
3. In Copilot Chat, choose the agent "mentor" in agent picker.
   Choose "teacher" when you want a lesson instead.
4. Ask: "Investigate the repository, list every feature, deep dive each
   as a story, and give me verified run commands."

## Differences from OpenCode

- No `mode: subagent`. Subagents use `user-invocable: false`.
- The mentor delegates through the `agent` tool and `agents:` list.
- Whether subagents run in parallel is not confirmed in the VS Code docs.
- Keep these files in sync with ../.agents when you change either.
