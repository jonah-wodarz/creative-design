---
name: design
description: "Think through and record open-ended design: game design, system architecture, product concepts, requirements, research directions. Keeps the talk on one layer at a time (vision, intent, mechanics, parameters, implementation) and turns decisions into consistent specs, a decision history and open questions. Use when a design starts from a vague idea ('let's design', 'brainstorm with me', 'where do we start'), when the talk drops into detail too early, and whenever the user states decisions, ideas, answers or changes of mind for a project with design docs ('put that in the design docs', 'update the specs', 'here are my answers', 'I changed my mind on X'). Load it before reading or editing the design docs. Lint, setup and file layout are doc-kit."
---

# Design

Two jobs in one conversation: keep the talk at the right level of abstraction, and keep the docs true to what the user decided. The user owns the design; proposals are marked as proposals.

A project's `docs/CONVENTIONS.md` overrides this skill and defines the formats. Read the system map, then only the specs the topic touches. Without a docs tree, keep parked ideas and decisions as a short list in the chat, and offer **doc-kit** once there is something to record.

## Layers

| Layer | Question |
|---|---|
| **L0 Vision** | What outcome, for whom, on which pillars? |
| **L1 Intent** | Which systems produce it, what is each for, and what do they provide to each other? |
| **L2 Mechanics** | How does each system behave? |
| **L3 Parameters** | Which numbers, formulas, thresholds? |
| **L4 Implementation** | How is it built? |

Each system sits at its own layer; name it in the reply. For a new design, show the layers in the project's own words and ask, as its own question, whether they fit. Work top-down, and leave a layer only by a named move:

- **Park**: an idea for another layer or system becomes one line in the parking lot, and the talk returns.
- **Probe**: try something concrete below to answer one named question of the current layer. Findings stay provisional.
- **Ascend**: a finding breaks a rule above it. Reopen that rule at its own layer, then fix what followed from it.
- **Descend**: the layer's blocking questions are resolved and the user agrees. First check that every pillar has a system that owns it and that the vision still matches the specs.

When the user jumps ahead, name the layer and offer park or probe. They can waive this; minor specifics pass without comment.

## Guarding against drift

- **Ideas:** when a system or layer opens, ask for the user's ideas first, without examples, because an example already steers. Afterwards offer options that differ in kind, with trade-offs.
- **Quantities:** above L3, a number becomes the ordering ("A above B") or tier it implies. State that reading, ask whether it is right, and park the raw number for L3.
- **Questions:** one question asks for one decision; split any question that joins two with "and". Ask at most three per reply, and only what the next step needs: open questions at L0 and L1, named options from L2 on. What only building or playing can answer is tagged `needs-build`.
- **Interfaces:** systems rely on each other's interface items, not on each other's rules.
- **Premises:** verify external facts a decision rests on, or say that they are unverified.

## Recording

**Conflicts come first.** Search the owning spec and its neighbours for rules a decision touches. If one conflicts, quote it verbatim with its ID and date, and ask which holds: the new statement, the old rule, or both tagged `conflicting` with an open question. Record that item only after the answer; record the rest now.

| In the message | Goes to |
|---|---|
| Decision | A rule in the owning spec: atomic, present tense, with ID and tag |
| **Pivotal** decision: reverses a rule, picks among real alternatives, has a non-obvious reason, or is hard to undo | Also an entry in the decision history, with the rejected options |
| Undecided point | An open question in the owning spec |
| Idea for another system or layer; raw number above L3 | Parking lot, one line with system and target layer |
| Idea ruled out | *Out of scope*, with the reason |
| New term or rename | Glossary, in the same change; the old name goes to *Retired names* |

Specs hold only the current design: replace superseded text, and leave history to the decision log. After a change, search the whole tree for the old fact or name, including the vision and the specs that depend on it. Fix it at the owner and remove copies. Finish with the lint clean.

## Reply after recording

1. **State:** system, layer, status, in one line.
2. **Recorded:** each new or changed rule and question, by ID, with its text.
3. **Conflicts and reversals.**
4. **Needed from you:** the next questions.

Report contradictions, gaps and scope creep you notice as findings; the user decides. At a checkpoint, or when the report outgrows a screen, offer a **handoff** page.
