---
name: handoff
description: "Build an HTML page from a tested template: the agent writes a small data file and a script builds the page. Templates: an overview of a finished task (the outcome, what changed, what the reader must do or decide), a decision brief with options to pick and copy back, a visual explainer with diagrams, charts and self-checks. Use for 'handoff page', 'overview page', 'checkpoint page', 'visual summary', 'one-page brief', 'show me what changed', 'show me this visually', 'put the open decisions on a page', 'explain this visually', and whenever a result, a set of decisions or an explanation is easier to judge on a page than in chat. Load this skill first, before writing HTML by hand or publishing an Artifact. Short answers stay in chat."
---

# Handoff

A page is a view of results; the project's files stay the source of truth. Write only the data JSON. `scripts/build.py` validates it and fills a fixed template.

| Template | Use when | Schema |
|---|---|---|
| `overview` | A large task is finished and the reader has to judge it | `references/overview.md` |
| `decision-brief` | Decisions with trade-offs are open | `references/decision-brief.md` |
| `explainer` | A topic or method needs explaining | `references/explainer.md` |

A map of a docs project's systems comes from **doc-kit** (`--system-map`) instead.

1. Pick the template by what the reader does next, and read its schema.
2. Write the JSON from the files, and name them in `source`. Say there if a recommendation is yours and not from the files.
3. Build: `python3 scripts/build.py <template> <data.json> -o <out.html>`, with `--artifact` for an Artifact. Errors name the JSON path; cut content before raising a limit.
4. Save the page where the project's conventions say, otherwise as `docs/handoff/<date>-<name>.html`. Publish it too where Artifacts are available. Reply with the path or link and what the reader has to do, not the content again.
5. When the reader pastes the answer block back, apply it to the files, not to the page.

`ask` and `bottom_line` carry the message in two sentences. Prefer a table, chart or diff to prose, and cut any section the reader does not need.

After editing `assets/shared/`, run `python3 scripts/sync_shared.py`.
