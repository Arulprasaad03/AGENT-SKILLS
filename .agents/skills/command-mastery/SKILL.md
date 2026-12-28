---
name: command-mastery
description: Drill the user on reproducing a feature's terminal commands from memory. Use only when the user asks to practise, be tested, quizzed or drilled on commands or workflows.
---

# Command Mastery

## Objective

The user can reproduce a feature's command sequence without notes,
in the right order, in the right directory, and fix it when it fails.

## Source

Commands come from Part 3 of `.mastery/features/NN-<slug>.md` and the
cheat sheet in `.mastery/00-repository-map.md`. Do not invent new ones.
If a needed command is missing, add it to the note first (label rules:
AGENTS.md section 5).

## Classify each command once

- MUST RECALL: setup, run, test of FOUNDATION features.
- SHOULD RECOGNISE: variations and options.
- LOOK UP: rare flags.

Record the class in the note's "Remember" section.

## Anchor each command to its problem

State the drill goal as a symptom ("requests reach a dead server: find
out why"), so the user recalls the command from the need.

## Drill (in order, stop when the user passes a stage)

1. Recognition: give a goal, user names the command.
2. Sequence: user orders the steps of a workflow.
3. Assisted: user types the commands, you give one hint at a time.
4. Independent: full workflow, no notes, clean terminal.
5. Adaptation: different shell, OS or clean environment.

Do not reveal an answer until the user attempts it.
Record results with learning-assessor rules in
`.mastery/assessments/NN-<slug>.md`.
