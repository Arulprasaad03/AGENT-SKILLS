
# Feature: [Name]

**Tier:** FOUNDATION / SUPPORTING / PERIPHERAL
**Status:** COMPLETE / PARTIAL / STUB
**Builds on:** [earlier notes, by name]
**Leads to:** [later notes]

---

# PART 2: DEEP DIVE

## 1. In one breath

[What it is, what problem forced it to exist, who uses it.
Three sentences at most.]

## 1a. Why it exists: the problem chain

[One block per rung. Start with the naive version.]

### Rung 1: [problem in plain words]
- **Where we are:**
- **Pressure and symptom:**
- **Fix:** [one new part, and the simpler fix that was not enough]
- **New problem:**

```
[diagram of the system now, new part marked (NEW)]
```

## 2. The cast

Components as characters. One job each. Keep these names for the
whole note.

| Character | Real symbol (path:line) | Their one job |
|---|---|---|
| | | |

## 3. The story

**The thing we follow:** [one real input, request, event or record
with real values]

### Step 1: [Scene title]
- **Scene:** [what is happening, in plain words]
- **Who:** `path:line`
- **What it does:** [real logic, branches, defaults]
- **Why:** [the design reason]
- **Doubt:** [question a curious reader asks here, and the answer]
- **If it broke:** [what the user would see]

### Step 2: [Scene title]
[Same six lines. Repeat for every step on the path.]

### The unhappy path
[Same thing, but it fails or is rejected. Follow it to the end.]

## 4. Picture

[One diagram. Real file paths. Mark inferred parts.]

## 5. Knobs

Everything that changes behaviour.

| Key / flag / env var | Where read (path:line) | Default | Effect |
|---|---|---|---|
| | | | |

## 6. Data shapes

**In:**
[real example]

**Out:**
[real example]

## 7. Extending it

[How to add your own (custom rule, provider, evaluator, handler).
Worked example with real file names and a minimal snippet.]

## 8. Design trade-offs

- Chosen:
- Alternative:
- Costs of chosen:
- Costs of alternative:

## 9. Connections

[How this feature feeds or relies on the features around it.]

## 10. Coverage ledger

| Symbol (path) | Bucket | Note |
|---|---|---|
| | EXPLAINED / GROUPED / SKIPPED | [step number or reason] |

## 11. Find it fast (navigation)

Questions someone may ask, and where to open the code.

| If asked about... | Open | Symbol / line |
|---|---|---|
| Where does it start? | | |
| Where is the decision made? | | |
| Where is config loaded? | | |
| Where do errors surface? | | |
| Where do I add my own? | | |

## 12. Explain it aloud (60 seconds)

[Five sentences: what it is, why it exists, the path a request takes,
how to run it, one trap. The user should be able to say this unaided.]

---

# PART 3: RUN IT

## Prerequisites

- OS and shell:
- Runtime and version:
- Accounts, keys, services:
- Working directory:

## Setup

| Order | Command | Shell | Label | Purpose |
|---|---|---|---|---|
| 1 | | | VERIFIED / SOURCED / INFERRED | |

Minimum config:

```
[real keys, placeholders for secrets]
```

## Run (happy path)

```
[command]
```

**Expected output:**
```
[real sample]
```

## Variations

| Goal | Command | Label |
|---|---|---|
| | | |

## Verify

[How to confirm independently that it worked.]

## Break it

- **Do:** [command or change]
- **Expect:** [exact failure]
- **Learn:** [what it proves about the design]

## Hands-on lab

| Rung | Predict | Do (command, shell) | Observe | Break | Fix | Label |
|---|---|---|---|---|---|---|
| 1 | | | | | | |

**From scratch:** [exercise to do without notes]

**Under the hood:** [process, port, file or log to inspect]

## Troubleshooting

| Symptom | Likely cause | Check |
|---|---|---|
| | | |

## Run log

[`.mastery/run-logs/NN-<slug>-YYYY-MM-DD.md`, written by command-verifier.]

## Cleanup

[How to undo everything.]

---

# MENTOR NOTES

- **Where tests live:** [paths, and the command to run only them]
- **Where I would change it:** [first file to open, and the trap]
- **Gotchas:** [surprising defaults, order dependencies, silent failures]
- **Watch in production:** [logs, metrics, errors that signal trouble]

## Remember

- Story in one line:
- Essential commands:
- Look up when needed:

## Recall questions (answer without looking)

1.
2.
3.

## Evidence

- Source:
- Tested environment:
- Verification date:
