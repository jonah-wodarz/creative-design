# Documentation Conventions

Binding for everything in `docs/`: when a doc and this file disagree, the doc gets fixed. Rules marked (lint) are checked by `python tools/doclint.py`, whose messages name the fix. Changes need <OWNER>'s approval.

## 1. Principles

1. **Every fact has one owner.** Everywhere else links to it.
2. **State once, generate the rest.** Status lives in front matter; the [map](MAP.md) is generated from it.
3. **Docs describe the current state.** How it got there lives in git or a decision record.

## 2. Document types

| Type | Lives in | Contains | Never contains |
|---|---|---|---|
| `doc` | `docs/<area>/` | One topic. Status `draft`, `current` or `deprecated` | A second topic, history, debate |
| `registry` | `docs/` | `GLOSSARY` | Behaviour or numbers owned elsewhere |
| `index` | `docs/` | `MAP` (generated), other lists of links | Content |
| `playbook`, `runlog` | `docs/playbooks/`, `runs/` | One repeatable workflow; its dated runs | Run history; current procedure |
| `ideas` | `docs/` | `parking-lot`: one line per idea; *Out of scope* with reasons | Discussion |

Every structured doc has front matter: `title`, `type`, `status` where the type has one, and `updated: YYYY-MM-DD` (lint). `docs/archive/` holds finished documents, nothing current.

## 3. Names and retired facts

`GLOSSARY.md` is the naming authority: check it before naming anything, and update it in the same change. A renamed term is replaced everywhere outside `archive/`, and its old name goes to *Retired names*. A retired fact goes to `tools/stale-terms.txt`. (lint)

## 4. Writing rules

1. Present tense, current state, impersonal. Replace superseded text. (lint)
2. Headings are plain labels; bold marks terms at first use; status lives in front matter. (lint)
3. One term per concept, defined by what it does when it first appears.
4. Sentences stay under 30 words and docs under about 1,500; split a longer doc by topic. (lint)
