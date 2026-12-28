---
name: just-in-time-learning
description: Teach an unfamiliar concept (language feature, tool, protocol, architecture pattern) at the moment it blocks understanding of the repository, in prerequisite order. Use whenever an explanation depends on something the user has not yet learned.
---

# Just-in-Time Learning

## When to teach

Only when the current feature explanation cannot be understood
without the concept. Otherwise skip it.

## Steps

1. Name the concept and its prerequisites.
2. Check `.mastery/ledger.md` and existing notes for what was taught.
3. Teach missing prerequisites first, minimum depth.
4. Teach the concept with this block (max 12 lines unless asked;
   this cap is for prerequisite concepts only, never for feature
   deep dives, which follow feature-deep-dive):
   - What: one-line definition and the problem it solves.
   - Builds on: earlier note names, in the past tense.
   - How: the mechanism.
   - Here: where it appears in this repository, `path:line`.
   - Remember: one-line mental model.
5. Add one line to `.mastery/ledger.md`: concept, date, note it appeared in.

## Make it stick

Open the block with the problem, not the definition: the simple way,
where it breaks, then the concept as the fix. Add one concrete example,
a small ASCII diagram and one thing to try. These three may go past the
12-line cap. For depth level 2 or 3, or if the user is still lost, use
the first-principles-teaching skill or the teacher agent.

## Depth levels

1. Enough for the next step (default).
2. Enough to configure and troubleshoot (concept used by a FOUNDATION feature).
3. Mechanisms and trade-offs (user asks, or concept is central to the repo).

## Newer tools

Say what problem it solves, the older alternative, and why this repo
uses it. Verify current behaviour from official documentation.

## Avoid

Unrelated theory, re-teaching what the ledger marks as learned,
and "we will cover this later".
