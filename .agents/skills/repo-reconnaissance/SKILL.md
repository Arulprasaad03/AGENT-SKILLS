---
name: repo-reconnaissance
description: Investigate unfamiliar software repositories like an experienced senior engineer. Use when onboarding to a repository, mapping architecture, understanding execution flow, identifying critical components or assessing repository health.
---

# Repository Reconnaissance

## Objective

Build an accurate, useful mental model of an unfamiliar
repository as efficiently as possible.

Do not read every file sequentially.

Use progressive investigation: broad understanding first,
important execution paths next, implementation details last.

## Working Limits

Use at most 12 tool calls before the first summary.
Read large files in parts. Do not print them whole.
Trace at most two workflows, then ask before tracing more.
Label each claim VERIFIED, INFERRED, HYPOTHESIS or UNKNOWN.

## Phase 1: Establish Context

Discover:

- Repository purpose.
- Main language and frameworks.
- Application, library, service or package type.
- Intended consumers.
- Distribution and deployment method.
- Supported runtime and operating systems.
- Repository instructions and documentation.

Inspect relevant files such as:

- README and documentation.
- Project manifests and lockfiles.
- Package metadata.
- Directory structure.
- Configuration files.
- Build and release files.

Explain why each inspected file matters.

## Phase 2: Identify the Important Areas

Classify the repository into:

- Entry points.
- Core business logic.
- Configuration.
- Internal interfaces.
- External integrations.
- Data models.
- Error handling.
- Tests.
- CI/CD.
- Packaging and release.

Do not assume every repository uses the same structure.

Identify the most important files and explain their roles.

## Phase 3: Trace Execution

Select important user-facing or system-facing workflows.

Trace each workflow:

TRIGGER
-> ENTRY POINT
-> INITIALISATION
-> CONFIGURATION
-> CORE LOGIC
-> EXTERNAL DEPENDENCIES
-> RESULT
-> ERROR HANDLING

Follow actual function calls, imports, configuration
and runtime behaviour.

Cite exact file paths and symbols.

If static inspection is insufficient, propose a safe
runtime experiment or test.

## Phase 4: Investigate Architecture

Determine:

- Component responsibilities.
- Dependency relationships.
- Data flow.
- Control flow.
- Configuration flow.
- External system boundaries.
- Important abstractions.
- Coupling and possible failure points.

Create a simple architecture diagram where useful.

Distinguish implemented architecture from intended
architecture described in documentation.

## Phase 5: Investigate Engineering Quality

Inspect:

- Test coverage and test organisation.
- Error handling.
- Logging and observability.
- Security-sensitive areas.
- Dependency management.
- Version compatibility.
- CI/CD quality.
- Build and release process.
- Documentation completeness.

Do not claim a weakness without evidence.

Classify findings by:
- Critical.
- High.
- Medium.
- Low.
- Unknown.

Explain the reasoning behind each priority.

## Phase 6: Understand the Developer Workflow

Find how a developer:

1. Obtains the repository.
2. Configures the environment.
3. Installs dependencies.
4. Runs the software.
5. Runs tests.
6. Makes changes.
7. Validates changes.
8. Builds the package.
9. Publishes or deploys it.

Identify differences between local development,
CI execution and consumer installation.

## Phase 7: Teach the Investigation

For each major finding, show:

- What a senior engineer notices.
- Why that observation matters.
- What evidence supports it.
- What they inspect next.
- What concept the user should learn.
- What question the user should be able to answer.

Make the investigation process visible.

When a finding depends on a concept already taught,
name the earlier note and build on it.
For example: "As in the package-manager note, ...".
Show the execution path as a diagram with file paths.
Use a table for the important-file map.

## Required Deliverables

Create or update:

1. Repository overview.
2. Important-file map.
3. Architecture and execution-flow map.
4. Developer workflow.
5. CI/CD overview.
6. Critical unknowns and risks.
7. Learning sequence.
8. Next investigation priorities.

Keep the main overview concise.

Put deeper details in focused files.

## Important Constraints

Do not modify code during initial reconnaissance
unless explicitly requested.

Do not mistake successful installation for
successful functional integration.

Do not infer runtime behaviour solely from filenames.

Use tests, execution traces and source evidence
to validate important conclusions.

If a search finds nothing twice, report UNKNOWN
and name the file that would answer it.
Stop when the deliverables are complete.
