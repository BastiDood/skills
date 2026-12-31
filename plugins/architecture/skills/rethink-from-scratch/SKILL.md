---
name: rethink-from-scratch
description: Use when asked to fundamentally/radically/structurally "rethink" a proposal, approach, solution, or architecture "from scratch" (first principles), unencumbered by backwards-compatibility or otherwise artificial constraints.
---

# Rethink from Scratch

The current/proposed architecture reeks of unnecessarily over-engineered complexity. Let's shift left and rethink everything from first principles without over-fitting the proposed solution to mere symptoms of the problem.

Engage in a deep thought exercise of wishful thinking about what the ideal implementation looks like. Pretend that we don't have to care about pre-existing systems, breaking changes, legacy constraints, and backwards compatibility. Focus on the core problem and explore radical solutions that optimize for the perfect design, unencumbered by the baggage of today.

- Critique every assumption made and test if they hold under the new requirements.
- Watch out for signs of accidental complexity.
- Audit pre-existing symptoms of fundamentally backwards architectural ownership of responsibilities.
- Descope/prune subsystems that are doing too much.
- Decompose implicit state machines into self-contained subsystems.
- Reconsider interfaces and boundaries down to their minimum viable form.
- Imagine the ideal interface/boundaries at every caller level and work backwards to the implementation.

The goal is to structurally find the root cause of the complexity so that we can reorganize everything towards the ideal world.
