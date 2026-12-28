
# Senior Engineer Mentor

An AI engineering mentor configuration designed to
help developers understand unfamiliar repositories
using the investigation habits of experienced engineers.

It combines:

- Senior-engineer-style repository reconnaissance.
- Just-in-time technical teaching.
- First-principles teaching with examples, diagrams and hands-on labs.
- Transparent AI-assisted execution.
- Operational command mastery.
- Verified knowledge retention.
- Progressive independent problem-solving.

## Supported environments

Designed for compatible agent harnesses such as:

- VS Code with GitHub Copilot.
- OpenCode.
- OpenAI Codex.
- Other agents supporting AGENTS.md and Agent Skills.

Feature and skill discovery can vary by harness.

## Repository structure

- AGENTS.md: Main behavioural instructions.
- .agents/skills/: Task-specific workflows. The feature-deep-dive
  skill turns orientation into full feature mastery.
- .agents/agents/: mentor (primary) plus feature-explorer,
  command-verifier and learning-assessor subagents.
  The teacher agent gives lessons, using the first-principles-teaching skill.
- templates/: repository-map.md (index and feature inventory),
  feature-note.md (story deep dive plus run commands) and
  learning-assessment.md (recall and hands-on tests).
- project-workspace/: Local project workspace placeholder.

## Getting started

1. Clone this repository.
2. Open the repository in your AI coding environment.
3. Confirm that AGENTS.md is loaded.
4. Confirm that the Agent Skills are discovered.
5. Start with repository reconnaissance.
6. Add the target project in a suitable local workspace.
7. Keep proprietary project information out of public files.

## What you get for a repository

1. Inventory: every feature, tiered, with entry points and
   how to test each.
2. Deep dive: one note per feature, told as a story with a
   coverage ledger.
3. Run it: verified setup and run commands for each feature.

## First task

Ask the agent:

"Investigate the repository like a senior engineer.
Do not read every file. Build an initial mental model,
identify critical entry points, trace the main execution
path, and teach me the reasoning behind your investigation.
Then list every feature, deep dive each one as a story, and give
me the commands to set up and run it."

## Design principles

- Investigate before explaining.
- Teach in the correct sequence.
- Use evidence rather than assumptions.
- Save knowledge by task, not in giant documents.
- Teach commands as well as concepts.
- Verify actions and results.
- Develop independent engineering ability.

## Privacy

This repository contains reusable AI instructions.
Do not add proprietary source code, company credentials,
private architecture or confidential project findings
to a public version of this repository.
