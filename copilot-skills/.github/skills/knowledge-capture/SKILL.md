---
name: knowledge-capture
description: Rules for writing and updating the .mastery/ notes (repository map, feature notes, run logs, assessments, ledger). Use whenever saving or updating repository knowledge.
---

# Knowledge Capture

## Layout

Fixed by AGENTS.md section 4. Three templates only:

- templates/repository-map.md -> `.mastery/00-repository-map.md` (index)
- templates/feature-note.md -> `.mastery/features/NN-<slug>.md`
- templates/learning-assessment.md -> `.mastery/assessments/NN-<slug>.md`

Run logs follow the format in the command-verifier agent.
Lessons (`.mastery/lessons/NN-<slug>.md`) follow the rung shape in the
first-principles-teaching skill.
No other note types.

## Rules

1. Before writing, check whether the file exists. Update, do not duplicate.
2. Fill every template section. If a section does not apply, write
   "N/A: <reason>". Never delete a section.
3. Depth goes in feature notes. The map stays an index: one row per
   feature, linking its note.
4. Each note states "Builds on" and "Leads to". Link only existing notes.
   When adding a note, update the "Leads to" of the notes it builds on.
5. Every claim and command carries a label (AGENTS.md section 5).
   Never upgrade HYPOTHESIS to VERIFIED without evidence.
6. Record "Verification date" on anything that can change
   (versions, commands, external services).

## Ledger

`.mastery/ledger.md`, one line per entry, newest last:

`YYYY-MM-DD | concept/command/feature | taught/practised/passed/failed | note`

Record demonstrated ability (passed, failed), not only what was explained.

## Privacy

Notes stay in the target repository's `.mastery/`, excluded from git.
No secrets, credentials or internal URLs in notes; use placeholders.
