# Documentation Conventions

Binding for everything in `docs/`: when a doc and this file disagree, the doc gets fixed. Rules marked (lint) are checked by `python tools/doclint.py`, whose messages name the fix. Changes need the design lead's approval.

## 1. Principles

1. **Specs describe the current design only.** How it got there lives in the decision history and git.
2. **Every fact has one owner.** Everywhere else links to it by ID.
3. **State once, generate the rest.** Status lives in front matter; the system map is generated from it.

## 2. Document types

| Type | Lives in | Contains | Never contains |
|---|---|---|---|
| `spec` | `docs/design/<domain>/` | One system: intent, interface, rules, parameters, open questions | History, rejected options, debate |
| `data` | `docs/design/<domain>/` | Tables keyed by stable row ID | Reviews, prose between rows |
| `decisions` | `docs/decisions/<same path>` | Immutable entries for one spec or data doc (lint) | Current state |
| `vision` | `docs/design/` | L0 and L1: pillars with IDs (`VIS-P1`), intent per system | Mechanics, numbers, rule IDs |
| `registry` | `docs/` | `GLOSSARY`, `SYSTEM_MAP` | Numbers or mechanics |
| `ideas` | `docs/design/` | `parking-lot`: one line per idea, by system and target layer, deleted when a spec absorbs it; *Out of scope* with reasons | Discussion |
| `playbook`, `runlog` | `docs/playbooks/`, `runs/` | One repeatable workflow; its dated runs | Run history; current procedure |
| research | `docs/research/` | Sourced outside knowledge | Project decisions |
| planning | `docs/planning/` | `OPEN_QUESTIONS` index, roadmaps | Design content |

Templates: `docs/templates/`. `docs/archive/` holds finished documents, nothing current. `docs/handoff/` holds review pages.

## 3. Layers and status

L0 Vision · L1 Intent · L2 Mechanics (*Rules*) · L3 Parameters · L4 Implementation. `layer` in front matter is the deepest layer a system has reached. Above L3, quantities are **orderings** or **tiers**. (lint)

| `status` | Meaning |
|---|---|
| `idea`, `drafting` | Forming. *Working notes* allowed, free of the writing rules (lint) |
| `settled` | L2 decided. Working notes are distilled and deleted; changes need a decision entry |
| `validated` | Confirmed by a probe, a prototype or the implementation |
| `locked` | Frozen on purpose. Reopening needs a decision entry that says so |
| `deferred` | Out of current scope |

## 4. IDs

Rule `ORD-R7` · question `ORD-Q2` · interface item `ORD-I1` · decision `D-ORD-006`. IDs are never reused. Reference across files by ID plus link. (lint)

A new system gets its code here before its file is created:

| Code | File |
|---|---|
| `VIS` | design/DESIGN_VISION.md |
| `PRK` | design/parking-lot.md |
| `GLO` | GLOSSARY.md |
| `MAP` | SYSTEM_MAP.md |
| `INV` | design/sales/inventory.md |
| `ORD` | design/sales/orders.md |
| `REP` | design/workshop/repairs.md |

## 5. Specs

Section order as in `docs/templates/spec.md`; omit empty sections except *Rules*. Split a system above about 1,500 words. (lint)

- **Interface:** what other systems may rely on. Other specs cite the system's code or an interface item, never a rule ID. `depends_on` stays free of cycles and within five systems; to change the limit, set `coupling.max_fan_out` and give the reason here. (lint)
- **Parameters:** one rule line per value, naming the rule it sets: `**ORD-R12** Express surcharge (ORD-R4): 15 %.` Below L3 it is tagged `placeholder`.
- **Example values** inside a rule go in backticks, which the quantity check skips.

One tag ends every rule and question. (lint)

| Rule tag | Meaning |
|---|---|
| `locked` | Decided |
| `leaning` | Preferred, not final. Only under *Provisional rules*, citing its open question: `(ORD-Q2)` |
| `placeholder` | A number that must be kept for now |
| `conflicting` | Contradicts another rule and is knowingly left open; cites the other's ID, and an open question tracks it |

| Question tag | Meaning |
|---|---|
| `blocking` | Gates the next status or layer. Listed in `planning/OPEN_QUESTIONS.md` |
| `needs-build` | Closable only by building or playing. Listed there under *Needs build* |
| `major` | Changes a rule here or in another system |
| `minor` | Tuning, L3 values |
| `deferred` | Waits on something else |

One question asks for one decision. A resolved question is deleted, also from the index; its answer becomes a rule.

## 6. Decision history

Only **pivotal** decisions get an entry: those that reverse a recorded rule, choose among real alternatives, have a reason the intent does not explain, or are hard to undo. Entries are immutable and run newest last; the only edit is appending `· superseded by D-…`. A cross-system decision lives with the spec that owns the resulting rule.

## 7. Names and retired facts

`GLOSSARY.md` is the naming authority: check it before naming anything, and update it in the same change. A renamed term is replaced everywhere outside `decisions/` and `archive/`, and its old name goes to *Retired names*. A retired fact goes to `tools/stale-terms.txt`. (lint)

## 8. Writing rules

1. Present tense, current state, impersonal. Replace superseded text. (lint)
2. Headings are plain labels; bold marks IDs and terms at first use; status lives in tags. (lint)
3. One claim per rule. Sentences stay under 30 words. (lint)
4. A new term is defined by what it does when it first appears.
5. Specs state what a system does, not when it ships. (lint)
