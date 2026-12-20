---
name: knowledge-capture
description: Convert verified engineering discoveries into concise, task-oriented references, command cards, concept notes and learning assessments.
---

# Engineering Knowledge Capture

## Objective

Preserve useful knowledge so the user can retrieve it
quickly and reproduce important work independently.

Do not document everything.

Capture knowledge that is:
- Reusable.
- Important to future tasks.
- Difficult to rediscover.
- Operationally necessary.
- Important for understanding architecture.
- Useful for independent troubleshooting.

## Organise by User Problem

Prefer:

- How to install the package.
- How to configure authentication.
- How to run the application.
- How to integrate it into another project.
- How to investigate a failed pipeline.
- How to trace an execution path.

Avoid organising everything as disconnected
technical topics.

## Quick Answer First

Every task document should begin with:

1. What this document helps accomplish.
2. Prerequisites.
3. Exact verified steps.
4. Commands.
5. Expected successful result.
6. Verification.
7. Common failures.

Put explanations and additional references afterwards.

## Link Notes into a Chain

Each note states what it builds on and what it leads to.

- Builds on: earlier notes, linked by name.
- Leads to: later notes that depend on this one.
- Link only notes that exist. Update the earlier note's
  "Leads to" when a new note is added.

Write explanations in the past tense relative to earlier notes:
"As recorded in the package-manager note, ...".

## Show Knowledge Visually

Use a diagram for flows, a table for comparisons,
a tree for structure and a worked example for mechanisms.
Keep each one small and label it with real file paths.

## Evidence and Confidence

For every important finding, record:

- Source file or official reference.
- Relevant symbol or configuration.
- Verification method.
- Status: VERIFIED, PARTIAL, UNKNOWN.
- Date last checked when information can change.

Never turn an unverified hypothesis into
a permanent project fact.

## Separate Knowledge Types

Maintain separate references for:

1. Repository facts.
2. General engineering concepts.
3. Operational commands.
4. Troubleshooting.
5. User learning progress.

Do not mix company-specific information
with reusable general engineering knowledge.

## Avoid Documentation Bloat

Before creating a new document:

1. Search existing notes.
2. Update the appropriate document if possible.
3. Remove duplicated information.
4. Link related documents.
5. Keep the index short.

Prefer a concise index over a giant master document.

## Learning Ledger

After meaningful tasks, update:

- Concepts learned.
- Commands mastered.
- Skills practised.
- Remaining gaps.
- Important decisions.
- Common mistakes.
- Recall assessment results.
- Which earlier notes each new note built on.

Record demonstrated ability, not just topics
that were explained.

## Privacy

Never publish company code, credentials,
internal URLs, private architecture or
confidential documentation in a public repository.

Keep project-specific knowledge in an approved
private location.
