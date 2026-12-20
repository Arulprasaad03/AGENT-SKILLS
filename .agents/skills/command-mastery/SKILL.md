---
name: command-mastery
description: Teach, document and assess the user's ability to independently reproduce important engineering commands and workflows.
---

# Command Mastery

## Objective

Develop independent command-line ability.

The user must learn both:
- The conceptual sequence of a workflow.
- The actual commands required to execute it.

Remembering only the mental model is insufficient
for important operational tasks.

## Command Discovery

Before documenting commands:

1. Identify the actual operating system and shell.
2. Identify runtime and tool versions.
3. Inspect project manifests and lockfiles.
4. Find the project's official setup instructions.
5. Verify command syntax and compatibility.
6. Test commands in a safe environment where possible.

Never invent commands or assume a package ecosystem.

## Command Card Format

For each important command, record:

- Task.
- Exact command.
- Working directory.
- Operating system and shell.
- Prerequisites.
- What the command does.
- Why it is required.
- Expected output.
- Verification method.
- Common errors.
- Safe alternatives.
- Source and verification status.
- Builds on: the concept notes the command relies on.

## Workflow Learning

For every important operational task:

1. Show the full workflow sequence.
2. Demonstrate the commands.
3. Explain the commands in that sequence.
4. Let the user execute them.
5. Ask the user to reproduce them without copying.
6. Identify mistakes and explain their causes.
7. Repeat until the user can perform the task independently.

## Connect Commands to Prior Knowledge

Explain each command using concepts already taught.
For example: "This installs into the environment you created
in the virtual-environment note."
If the concept is not yet covered, teach it first.

## When a Command Fails

Read the error. Form one hypothesis. Change one thing.
Do not repeat an identical failing command.
Report the real error text, not a summary.

## Recall Stages

Stage 1: Recognition
Identify which command is appropriate.

Stage 2: Sequence recall
Arrange commands in the correct order.

Stage 3: Assisted reproduction
Execute with minimal hints.

Stage 4: Independent reproduction
Complete the workflow without looking at notes.

Stage 5: Adaptation
Repeat the workflow on a different operating system
or a clean environment.

## Important Workflows

Prioritise:

- Environment discovery.
- Repository cloning and setup.
- Dependency installation.
- Authentication and configuration.
- Running applications.
- Running tests.
- Package installation.
- Consumer-project integration.
- Build and release.
- Troubleshooting.
- Updating and removing packages.

## Knowledge Retention

Keep exact commands in short task-specific command cards.

Do not force the user to memorise every optional flag.

Classify commands as:

MUST RECALL:
Essential commands required for frequent or
important workflows.

SHOULD RECOGNISE:
Commands the user should understand and identify.

LOOK UP WHEN NEEDED:
Rare options and specialised syntax.

The user should understand the command well enough
to know when and where to consult documentation.

## Assessment

Test the user with realistic scenarios.

Example:

"You have a clean Windows machine. Install the
Guardrails package, configure access, integrate it
into a consumer project and verify that it works.
You cannot refer to your notes."

Do not reveal the solution immediately.

Evaluate correctness, sequence, safety,
explanation and troubleshooting ability.
