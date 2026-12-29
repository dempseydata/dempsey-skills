# brainstorm

Runs a brainstorming session on an idea, a product premise or an open question. It aims past 100
ideas, changing technique whenever one runs dry, and helps you narrow them down only when you're
ready. Every idea is logged to disk as it lands, so a session survives being interrupted.

It isn't meant for working out features inside an existing product.

## Prerequisites

[`uv`](https://docs.astral.sh/uv/) and Python 3.10+. Nothing else to set up: the technique
catalog is created on first run.

## Run it

```text
/dempsey-skills:brainstorm
/dempsey-skills:brainstorm ways to get my first ten users, to learn what makes people try it
```

Setup happens in chat, one question per message, skipping anything you've already said:

1. **Topic, goal and inputs.** The goal matters, because it shapes which techniques are chosen.
2. **Stance.** How involved Claude is (see below).
3. **Techniques.** Claude recommends three or four. Accept them, swap some, browse by category,
   draw at random, or have it invent new ones.

If an earlier session in the project is unfinished, it first offers to resume that one.

## The three stances

| | Facilitator | Creative Partner | Ideate for me |
| --- | --- | --- | --- |
| Whose ideas | Yours; Claude gives one only if you ask | Mostly yours, with Claude adding its own | Claude's |
| Who picks techniques | You, from a recommendation | You, from a recommendation | Claude |
| The log records who had each idea | Not needed | Yes | Yes |
| HTML keepsake at the end | If you want it | If you want it | Always |

## What you get

A session folder, `ideation/brainstorm-<topic>-<date>/` if the project has an `ideation/` folder,
otherwise `brainstorms/<topic>-<date>/`:

- `.memlog.md`: the full log, which everything else is built from.
- `brainstorm.html`: a one-off visual keepsake of the session.
- `brainstorm-intent.md`: a short document of the chosen ideas, to carry into the next step.

## Your technique catalog

The first run copies a starter catalog of 108 techniques to `~/.claude/brainstorm/techniques.csv`.
From then on it's yours to edit, and plugin updates never overwrite it. Each row needs a
`category`, a `technique_name` and a `description`; a new category name creates a new category.

To have some techniques preferred, list their names, one per line, in
`~/.claude/brainstorm/favourites.txt`.

If you'd rather choose from a page than in chat, ask for the composer page. It opens in your
browser, and you paste the result back.

## Credit

A fork of `bmad-brainstorming` from BMad Code's
[Creative Intelligence Suite](https://github.com/bmad-code-org/bmad-module-creative-intelligence-suite),
under the [MIT licence](LICENSE). Not affiliated with BMad Code, LLC.

The full procedure is in [SKILL.md](SKILL.md). Install and other skills are in the
[repo README](../../README.md).
