---
name: doc-kit
description: "Set up, organize and check a multi-file Markdown docs project. Scaffolds a docs tree from templates (basic or design preset), decides where things go and how files are named, splits large or mixed-topic files, cleans up messy notes, docs folders and wikis, and runs the config-driven lint doclint with its pre-commit hook and the generated system map. Use for 'set up the docs for my new project', 'reorganize my notes', 'split this doc up', 'where should X go', 'how should I lay out this folder', 'lint my docs', 'add a docs pre-commit hook', 'show me the system map', and whenever a Markdown file grows past one topic. Recording design decisions is the design skill."
---

# doc-kit

A docs project is a tree of small single-topic files. **Each fact has one owner; everything else links to it or is generated.** What must always hold is checked by the lint (`doclint`), so prose rules stay few.

A project's `docs/CONVENTIONS.md` overrides this skill. Propose a tree, a split or a convention change with the reason, and get a yes before creating or moving files. If the user has said to go ahead, state the plan and continue.

## Kit (paths relative to this folder)

| Path | What it is |
|---|---|
| `kit/templates/basic/`, `kit/templates/design/` | Starting trees. `design` is for systems with specs, decision history and layers L0 to L4 |
| `kit/presets/<preset>.json` | The matching lint config |
| `kit/tools/` | `doclint.py`, plugins, pre-commit hook. Standard library only, Python 3.7+ |
| `CONFIG.md` | Every config key and plugin hook |
| `examples/bike-shop/` | A small complete design project |

## New project

1. Pick the preset and trim its tree to what the project needs. A folder exists once it holds content.
2. Copy `kit/templates/<preset>/` to the root, `kit/tools/` to `tools/`, and the preset to `tools/doclint.json`.
3. Fill the project name, `<OWNER>` and every `YYYY-MM-DD`. In a design project, register each system in the code table in `CONVENTIONS.md` before creating its spec.
4. Paste the output of `python tools/doclint.py --map` into the map file, then lint until 0 errors.
5. In a git project: `git config core.hooksPath tools/hooks`.

For a handful of files, `README.md` plus `docs/` is enough. Offer the lint when the tree grows.

## Existing docs

1. Inventory the topics and list the contradictions between files. The newer ruling wins; the rest go to the user.
2. Split by topic, not by length: one concern per file, `kebab-case` names, relative links. `README.md` gets a *Start here* list, and `PROJECT_STRUCTURE.md` gets the tree and a *Where does X go?* list.
3. Fix every link and every file that restated a moved fact.
4. To add the lint, start from the closer preset and fit the config to the project, not the reverse. Files without front matter get only link and stale-term checks, so migration can go file by file. Backfill only decisions that still explain a current rule.
5. Report what moved where.

Done when every file has one topic, every link resolves and the lint is clean.

## Lint

- Run `python tools/doclint.py` after every docs change. Errors block; report the warnings.
- `--map` prints the index table. `--system-map` writes `docs/system-map.html`, an interactive dependency page, and `--coupling` prints the same as text; both need `coupling` in the config. Generated content is never edited by hand.
- A retired name goes to the glossary's *Retired names* table, a retired fact to `tools/stale-terms.txt`.
- A new rule is config first (`prose.patterns`), a project plugin second.
- Changing `CONVENTIONS.md` or `doclint.json` needs the user's approval, because it changes what "correct" means.
