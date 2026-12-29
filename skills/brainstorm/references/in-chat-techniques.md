# Choosing Techniques In Chat

Loaded in Facilitator and Creative Partner to pick the batch. **3–4 is the sweet spot.**

**Recommend first.** From the goal, `{favourites}` and the `categories` map, name 3–4 techniques, each with a few words on why it fits. Confirm exact names with `list --category` on only the categories you're drawing from. In the same message, ask whether to run the batch or change it, and name the ways to change it:

- **Swap**: they drop, add or replace techniques.
- **Browse**: show the `categories` map and ask which to open; `list --category` those and show names and gists; they pick, or open another category.
- **Random**: they name 1–n categories; `random --category` draws the batch. No listing needed.
- **Invent**: invent at least 3 techniques, announce the order before the first, touch no script. Log each one's name + description so you can offer to append a keeper to `{catalog}` at wrap-up.

The library is large — never pull it whole into context. The only way in is the helper, always passing `--file {catalog}`. Subcommands of `uv run {skill-dir}/scripts/brain.py --file {catalog}`:

- `categories` — names + counts; the cheap survey map.
- `list --category X [--category Y]` — the index (name + gist) for those categories. Bare `list` is refused by the script.
- `random --category X [...] -n 4` — draw a batch blind, listing nothing.
- `show "<name>"` — one technique's full method; call only the moment it is about to run.
- `html --out <path>` — write the composer page; only if the user asks for it.

`{catalog}` is the user's own file, so anything they have added — including whole new categories — is already first-class in every command; prefer `{favourites}` where they fit. The `list` gist usually suffices to propose and run a technique; reach for `show` for deeper mechanics.
