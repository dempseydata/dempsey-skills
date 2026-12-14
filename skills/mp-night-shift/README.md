# mp-night-shift

Takes a spec's agent-ready tickets and builds them while you're away. You answer every
hard-to-undo decision up front. Each ticket then gets a fresh implementer and a separate
reviewer, and is committed only on a green full suite. You come back to a handover report. If
the session dies, run the same command again and it resumes from its ledger.

## Prerequisites

This skill does not work on its own. It sits on top of
[Matt Pocock's skills](https://github.com/mattpocock/skills):

1. Install his plugin:

   ```bash
   claude plugin marketplace add mattpocock/skills
   claude plugin install mattpocock-skills@mattpocock
   ```

2. Run `/setup-matt-pocock-skills` in the project. The shift reads `docs/agents/issue-tracker.md`
   (GitHub Issues or `.scratch` files) for how tickets are read, claimed and closed, and stops
   if that file is missing.
3. Write the spec and tickets with his `/to-spec` and `/to-tickets`. The shift uses his
   `tdd` and `code-review` skills inside each ticket.

It also runs `security-preflight` from this plugin at handover, and
[ponytail](https://github.com/DietrichGebert/ponytail)'s over-engineering review if it's
installed.

## Run it

```text
/dempsey-skills:mp-night-shift 42
/dempsey-skills:mp-night-shift .scratch/<feature>/spec.md
```

## How it differs from `/implement-spec`

Both work from Matt's specs and tickets. They are built for different situations:

| | `implement-spec` | `mp-night-shift` |
| --- | --- | --- |
| Pace | Concurrent: tickets run in parallel worktrees | One ticket at a time |
| Review | One code review at the end | A reviewer per ticket, up to three fix rounds |
| Decisions | Made as they come up | Asked all at once before you leave, recorded as ADRs |
| Tickets that need a person | Not handled separately | Set aside, along with everything downstream of them |
| Interrupted session | Start again | Resumes from the ledger |
| End | Integration branch or PR | Handover report and security findings |

Use `implement-spec` when you're around and want speed. Use the night shift when you're not
around and want every commit to be trustworthy.

The full procedure is in [SKILL.md](SKILL.md). Install and other skills are in the
[repo README](../../README.md).
