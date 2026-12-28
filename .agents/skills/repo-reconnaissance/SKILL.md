---
name: repo-reconnaissance
description: First pass on an unfamiliar repository. Use at the start of any repository onboarding, mastery, overview or "how does this repo work" request. Produces the repository map in at most 12 tool calls, then hands off to feature-deep-dive.
---

# Repository Reconnaissance

## Objective

Find what the repository is, where it starts, and where its heart is,
in at most 12 tool calls. Then hand off. Orientation is never the
final answer.

## Steps (in order)

1. Detect environment: OS, shell, runtime versions available.
2. Read: README, top-level directory listing, project manifest
   (package.json, pyproject.toml, pom.xml, go.mod, Cargo.toml, *.csproj,
   or equivalent), lockfile name only, CI config listing.
3. Identify: purpose, language, framework, type (service, library, CLI,
   app), consumers, entry points (manifest scripts, main files,
   CLI definitions, server start).
4. Trace ONE main execution path:
   TRIGGER -> ENTRY -> INIT -> CONFIG -> CORE -> EXTERNAL -> RESULT -> ERROR.
   Cite `path:symbol` at each arrow.
5. Find the developer loop: install, configure, run, test, build.
   Record each command with its source file (label SOURCED).
6. Note engineering quality from what you already read: tests, error
   handling, logging, security-sensitive areas, CI. Rate each risk
   CRITICAL, HIGH, MEDIUM, LOW or UNKNOWN, with evidence.

## Teach the investigation (this is what makes it senior)

For each important finding, show in 2 to 4 lines:

- Noticed: what a senior engineer looks at here.
- Why it matters: what it reveals about the system.
- Evidence: `path:line` or command output.
- Next: what they inspect next, and why that one.

The user should learn the investigation habit, not only the result.

When reporting the main path, say what problem each stage solves and
draw it as a diagram.

## Output

Fill `.mastery/00-repository-map.md` from templates/repository-map.md,
sections 1, 2, 5, 6, 7, 8, 9. Leave inventory sections to
feature-deep-dive.

In chat: purpose in two lines, entry points, the main path diagram,
and the developer-loop commands. Show briefly what you inspected and why.

## Rules

- Do not read every file. Choose files by information value.
- Do not infer behaviour from file or folder names alone.
- Distinguish documented architecture from implemented architecture.
- Labels and hard rules: AGENTS.md sections 5 and 6.
- Do not modify code.

## Hand-off

Immediately continue with feature-deep-dive Part 1 (inventory).
Do not stop at "the main scripts and main functions".
