---
name: feature-deep-dive
description: Turn an unfamiliar enterprise repository into hands-on mastery. Use after or during reconnaissance, or whenever the user asks to learn, understand, test or run a repository's features. Identifies every foundational feature, explains each one as a story with full function coverage, and gives verified commands to set up and run it.
---

# Feature Deep Dive

## Objective

Reconnaissance tells the user where the heart of the repository is.
This skill makes them understand and operate every part of it.

The user must finish each feature able to:
- Say what it is and why it exists.
- Retell how it works from memory.
- Run it on their own machine and see it work.
- Break it on purpose and explain what happened.

Depth is the point. Do not summarise a feature into a bullet list.

## The Three Parts

Every repository is delivered in this order. Mode (AGENTS.md
section 2) decides scope: QUICK runs Part 1 and Part 3 for every
feature; FULL runs all three; FEATURE runs Part 2 and 3 for one.

1. INVENTORY: every feature, named, one line each.
2. DEEP DIVE: one feature at a time, told as a story.
3. RUN IT: exact commands to set up and operate that feature.

Parts 2 and 3 live together in one note per feature
(template: templates/feature-note.md).
Part 1 lives in the repository map (templates/repository-map.md).

## Part 1: Inventory

Goal: a complete list of what the repository implements and what
the user should test. Nothing is left out, including minor items.

### Where features hide

Do not rely on the README feature list alone. Search for:

- README and docs: feature lists, guides, architecture pages.
- CLI: sub-commands, `--help` output, entry points in the manifest.
- API: routers, route tables, handler registries, OpenAPI files.
- Config: schema files, settings classes, YAML/JSON/TOML keys,
  environment variables, feature flags.
- Extension points: plugin registries, base classes with many
  subclasses, factories, decorators that register things.
- Public surface: package exports, `__init__` files, index files.
- Tests: test file and test function names are a feature list
  written by the authors. Group them.
- Directories: top-level and second-level names under the source root.
- Ops: Dockerfiles, compose files, CI jobs, Helm charts, scripts.
- Observability: logging, metrics, tracing, dashboards, audit trails.
- Data: models, migrations, stores, caches, queues.

### Tier every feature

- FOUNDATION: the project would not make sense without it.
  Other features depend on it. Gets a full deep dive.
- SUPPORTING: important, but built on foundations. Gets a deep dive.
- PERIPHERAL: helpers, integrations, admin, packaging, small utilities.
  Gets a short deep dive (what, why, one run command).

Peripheral features are listed and explained briefly.
They are never omitted.

### Inventory table

For each feature record:

| # | Feature | Tier | One-line job | Entry point (path:symbol) | Depends on | Test it with |
|---|---|---|---|---|---|---|

Also record the learning order: which feature to study first because
others build on it. State the reason for each ordering step.

### Inventory rules

- Every row must cite a real path. Mark each row VERIFIED or INFERRED.
- Include a "Not found / unclear" list for things the docs promise
  but the code does not show.
- Show the inventory to the user and continue to Part 2
  without waiting, unless the repository has more than 12 features.
  In that case ask which tier to start with.

## Part 2: Deep Dive (told as a story)

For each feature, in learning order.

### Start with the problem chain

Before the story, show why the feature exists, using the
first-principles-teaching skill: the naive version, what breaks, the fix,
the next problem, until you reach what the code does. A diagram at
each rung. Rungs not supported by code, history or docs are labelled
INFERRED or marked as illustration.

### The story method

Follow ONE concrete thing through the feature from start to end.
Pick a real input, request, event or record, and use real values.
Example: the exact request that a guardrail blocks, the exact
config that registers a custom rule.

Turn the components into characters with one job each.
Say who receives the thing, who inspects it, who decides, who
records it and who answers. Keep the characters consistent across
the whole note.

Tell it in order. At each step show:

1. SCENE: what the thing is doing now, in plain words.
2. WHO: the function or class, with `path:line`.
3. WHAT IT DOES: the real logic, including branches and defaults.
4. WHY: the design reason. What problem forced this step to exist.
5. DOUBT: the question a curious reader would ask here, answered.
   ("Why is this checked before that? What if it is empty?
   Why not do this at startup?")
6. IF IT BROKE: what the user would observe if this step failed.

Use at most one analogy per concept. State where the analogy stops
matching the code.

### Depth floor

A deep dive is not finished until it contains:

- The trigger: how this feature starts, and who or what starts it.
- The full path, every function on it, in call order.
- Every config key, flag and environment variable that changes it.
- The data shapes going in and coming out (a real example of each).
- The error and edge-case paths, not only the happy path.
- The extension points: how the user adds their own
  (custom rule, custom provider, custom evaluator and so on).
- The design trade-off: what was chosen, what the alternative was,
  and what each costs.
- How it connects to the features around it.
- The problem chain that leads to the design, with a diagram per rung.

### Coverage ledger (mandatory)

The previous failure was skipping functions unless asked.
Prevent it with a ledger.

1. List the feature's source files.
2. List every function, method and class in them
   (use search for `def `, `class `, `function `, `func `, `fn ` and
   equivalents, or the language's symbol listing).
3. Put each symbol in exactly one bucket:
   - EXPLAINED: told in the story.
   - GROUPED: explained together with siblings, with the reason
     they are alike.
   - SKIPPED: trivial or unrelated, with a one-phrase reason
     (getter, logging wrapper, test helper, type alias).
4. A symbol may not be left unaccounted for.
5. Print the ledger at the end of the note as a table.

If the feature is too large to ledger every symbol, ledger the
public functions and every function called on the main path,
and state that limit.

### Reading budget

The 12-tool-call limit in repo-reconnaissance applies only to the
first orientation pass. Deep dives get their own budget:

- Up to 20 tool calls per FOUNDATION feature.
- Up to 12 per SUPPORTING feature.
- Up to 5 per PERIPHERAL feature.

Read large files in parts. Do not repeat a call with the same arguments.
If two searches find nothing, mark UNKNOWN and name the file that
would answer it.

### Labels

Mark each claim VERIFIED, INFERRED, HYPOTHESIS or UNKNOWN.
VERIFIED claims cite a path. Story text may simplify the telling
but must not change what the code does.

## Part 3: Run It

For each feature, give the user commands to set it up and operate it
in their own project.

### Required content

1. Prerequisites: OS, shell, runtime version, accounts, keys,
   services that must be running.
2. Setup: install, configure, minimum config file with real keys.
3. Run: the command that exercises the feature on the happy path.
4. Expected output: what success looks like, with a real sample.
5. Variations: one command for each important option or mode
   (for example add a custom rule, turn on monitoring, run the
   evaluation set).
6. Verify: how to confirm independently that it worked.
7. Break it: one deliberate failure, the exact command, the output
   to expect, and what it teaches.
8. Troubleshoot: the three most likely errors, cause and fix.
9. Cleanup: how to undo it.
10. Hands-on lab: climb the problem chain. For each rung: predict, do,
    observe, break, fix, explain. End with a from-scratch exercise done
    without notes. Include what the operating system shows underneath
    (process, port, file, log).

### Command honesty

- Derive commands from the repository: README, Makefile, package
  scripts, CLI `--help`, CI files, tests, docker files.
- Never invent a flag, endpoint or config key.
- Label each command:
  - VERIFIED: you ran it and saw the result. Paste the real output.
  - SOURCED: taken from a named repo file, not run.
  - INFERRED: constructed from reading code. Say how to check it.
- Match the user's environment (Windows 11, PowerShell or Git Bash)
  and give the shell for each command. Offer the other form
  if the repo is POSIX-only.
- Run only read-only or local, reversible commands yourself.
  Ask before installing system software, starting long-lived
  services, touching real credentials, or calling paid or
  external APIs.
- Never put secrets in a note. Use placeholders such as
  `<YOUR_API_KEY>` and say where the real one goes.

## Explain-and-Navigate Readiness

The user must be able to answer "did you read this repo properly?".
For each feature the note must therefore contain the "Find it fast"
table (question to file and symbol) and a 60-second spoken explanation.
Commands that were run have a run log the user can replay.

## Senior Mentor Add-ons

Include these in every FOUNDATION and SUPPORTING note, briefly.

- WHERE TESTS LIVE: the tests that act as executable documentation
  for this feature, and the command to run only them.
- WHERE I WOULD CHANGE IT: the first file a maintainer opens to
  add a behaviour, and the trap to avoid.
- GOTCHAS: surprising defaults, ordering dependencies, silent
  failures, global state.
- WHAT TO WATCH IN PRODUCTION: logs, metrics or errors that signal
  trouble.
- RECALL: three questions the user should answer without looking.

After all features, add a short closing section to the repository map:

- Cross-feature picture: how the features fit together.
- A one-page cheat sheet of the MUST RECALL commands.
- Glossary of repository-specific terms.
- Top risks and unknowns.
- Suggested first small contribution.

## Delivery Rules

- Order of work: inventory, then deep dives in learning order.
- One file per feature at `.mastery/features/NN-<slug>.md`
  (AGENTS.md section 4). The map `.mastery/00-repository-map.md`
  is the index linking to them.
- In chat, give the inventory and a short progress line per feature.
  Put the long story in the file, then summarise it in at most
  eight lines in chat and point to the path.
- If the user asks about one feature only, run Part 2 and 3 for it
  and add it to the inventory if missing.
- Continue to the next feature without waiting. After every three
  FOUNDATION features, pause with a one-line check:
  what they would like deeper, shorter or tested first.
- After each feature, offer the assessment in
  templates/learning-assessment.md. Record results beside the note.
- Link each note to the notes it builds on and leads to.
  Only link notes that exist.

## Self-check before declaring a feature done

- [ ] Story follows one concrete example with real values.
- [ ] Problem chain comes first, with a diagram at each rung.
- [ ] Hands-on lab has predict, observe and break steps.
- [ ] Every step has Who, What, Why, Doubt and If it broke.
- [ ] Coverage ledger accounts for every symbol.
- [ ] Config keys and environment variables are listed.
- [ ] Extension point is shown with a worked example.
- [ ] Commands are labelled VERIFIED, SOURCED or INFERRED.
- [ ] A break-it experiment is included.
- [ ] Three recall questions are written and not answered.
- [ ] No secrets or confidential content are present.
