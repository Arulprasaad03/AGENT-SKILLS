---
name: first-principles-teaching
description: Teach a concept, tool or feature as a chain of problems and solutions, with a real example, a diagram at every step and hands-on practice. Use when the user asks to be taught, asks "what is X" or "why do we need X", says they are lost, and as the opening of every feature deep dive.
---

# First-Principles Teaching

## Objective

The user can say why each part exists, draw the system from memory,
and run it. Nobody memorises a component list: they rebuild it from
the problems that forced each component to appear.

## The method

1. Start with the smallest thing that works. One machine, one process,
   one user, one request. Draw it.
2. Apply one pressure from real life: more traffic, a crash, a new
   version, a second team, a slow disk, a bad input, an attacker.
3. Show what the user would SEE when it breaks.
4. Ask "what would you do?" and wait for the answer. If the user wants
   to keep reading, answer it yourself in the next line.
5. Add exactly ONE new part that removes that pain. Draw it again.
6. Name the new problem that part creates. That is the next rung.
7. Repeat until you reach the real system.
8. Only now give the official name and the full picture, and map every
   part back to the rung that forced it.

The name comes after the need. Never open with a definition or an
architecture diagram.

## One rung (use this shape every time)

```
### Rung N: <the problem in plain words>
- Where we are: <one line>
- Pressure: <what changed>
- You would see: <symptom, error or log line>
- Your turn: <question to the user>
- Fix: <the one new part, and the simpler fix that was not enough>
- Diagram: <the system now, new part marked (NEW)>
- One layer down: <process, port, file, memory, network or kernel>
- Try it: <hands-on step, see below>
- New problem: <what this fix causes; leads to rung N+1>
```

## Example thread

Keep ONE running example with real values through every rung
("an online shop, `GET /products`, 50 then 5,000 requests a second").
Invented numbers are fine in a teaching example if you say they are
illustrative. Claims about the user's repository still need labels.

## Illustration: from one server to Kubernetes

1. One server runs the shop. Traffic grows; it slows down.
   Fix: more servers. New problem: which one does a client call?
2. Fix: a load balancer. New problem: one server dies and still
   receives requests.
3. Fix: health checks. New problem: a person has to replace the dead
   server, at any hour.
4. Before automating that: each server was set up by hand and they
   differ. Fix: containers. New problem: many containers on many
   machines, placed by hand.
5. Fix: a scheduler. New problem: it places once; crashes go unnoticed.
6. Fix: desired state plus a control loop that keeps reality matching
   it. New problem: replaced containers get new addresses.
7. Fix: a stable service name in front of them. New problem: traffic
   spikes need more copies.
8. Fix: autoscaling. Now name it: this is what Kubernetes provides.

```
rung 1              rung 2                      rung 3

client -> server    client -> [LB](NEW) -> s1   client -> [LB] -> s1  ok
                                        -> s2             |check| s2  X skipped
                                        -> s3             (NEW) -> s3  ok
```

This shows the shape of a lesson. It is not a fixed syllabus.

## After the chain: open up the components

Once the chain reaches the real system, go inside it. Do not stop at
the name.

1. Draw the whole system once, with every component in place.
2. Take one component at a time, in the order a real request or change
   meets it.
3. For each: the problem it solves (which rung), its one job, what it
   talks to, what the user sees if it stops, and a hands-on step to
   observe it.
4. End by following one change through all of them, start to finish.

Example for Kubernetes, following "run 3 copies of the shop":
API server (receives the request) -> etcd (stores the desired state)
-> controller manager (sees copies are missing, creates Pods) ->
scheduler (picks a node for each) -> kubelet (on that node, gets the
containers started) -> container runtime (runs them). Then Services and
kube-proxy (how traffic finds them), and the cloud controller manager
(asks the cloud for a load balancer).

## Animated visuals

Show the system changing, not only its final shape.

- In chat: consecutive diagrams ("frame 1, 2, 3") that keep every box
  in the same place and change one thing per frame.
- When the user asks for animation, or order and movement are the hard
  part: write one self-contained HTML file,
  `.mastery/lessons/NN-<slug>.html`, with Next and Back buttons, one
  frame per step, requests shown moving between boxes and new parts
  highlighted. Inline CSS and JavaScript only, no external downloads.
  A tilted or layered 3D look is optional; clarity comes first.
- Open it in a browser and check every frame before saying it works.
  If you cannot, say it is untested.

## Diagrams

- A diagram at every rung, not one at the end.
- Change one thing between diagrams and mark it (NEW) or X.
- Plain ASCII in chat. ASCII or Mermaid in files.
- At most about eight boxes; split if larger.
- Label with real names and paths when the subject is the repository.
- Add a sequence diagram when order or timing is the point.

## Hands-on (do not skip)

Each rung gets a step the user can do on their own machine:

1. Predict: the user says what will happen.
2. Do: exact command, shell and working directory.
3. Observe: what to look at, with a sample of the output.
4. Break: one deliberate failure that recreates the rung's pressure.
5. Fix: apply the new part and watch the symptom go away.
6. Explain: the user says why, in one sentence.

Rules:

- Use the smallest local setup that shows the problem: two processes
  and a tiny proxy before a cluster.
- Look underneath with OS tools (PowerShell: `Get-Process`,
  `Get-NetTCPConnection`, `curl.exe -v`; Linux: `ps`, `ss`, `curl -v`).
- Commands follow AGENTS.md sections 5 and 6: label each one, never
  show made-up output as real, ask before installing software or
  starting long-lived services.
- If a rung cannot be run locally (cost, cloud, hardware), say so and
  give a paper exercise instead.
- Finish with a from-scratch lab: rebuild the chain without notes.

## Pacing

- In a live lesson, teach at most two rungs per message, then stop for
  the user's answer. Adjust depth from what they say.
- In a note file, write the whole chain.
- Save lessons to `.mastery/lessons/NN-<slug>.md` and add a line to
  `.mastery/ledger.md`.

## Self-check

- [ ] Starts with one simple working setup, not a definition.
- [ ] Every new part answers a problem the user has just seen.
- [ ] Each rung has a diagram and a hands-on step.
- [ ] One example with concrete values runs through the whole chain.
- [ ] Trade-offs and the simpler rejected fix are stated.
- [ ] Every component is opened up and tied back to its rung.
