## What it does

`chief-of-staff` does two things: it **delegates** the work to fresh background subagents, and it **remembers** what each one taught it in a dated **wiki** that the next session can read.

It hands the work out and keeps the conversation. Subagents do the exploration and the code; the questions, interviews and check-ins with you stay in this session, and so do the decisions. That keeps its own context free for you and for the wiki, which is what lets one session carry a goal for days and a later session pick up the thread.

## When to reach for it

You invoke this by typing `/chief-of-staff`, and the agent won't reach for it on its own.

| Your situation | Reach for |
| --- | --- |
| A goal that will take many tasks and many days, and that you want one session to own | `/chief-of-staff` |
| One spec, already split into tickets, to land in one run | [implement-spec](./implement-spec.md) |
| A big piece of work whose route is still unclear | [wayfinder](./wayfinder.md) to chart it first |
| One ticket | [implement](./implement.md) |

## Prerequisites

- **A place for the wiki.** The skill looks for a wiki the user or other agents already keep and writes into it. If there is none, it agrees a location with you before the first write.
- **A harness that runs subagents in the background.** Without one the coordinator does the work itself and loses the point.
- **The sibling skills it borrows procedures from**: [retro](./retro.md), [to-spec](./to-spec.md), [to-tickets](./to-tickets.md) and [implement-spec](./implement-spec.md), installed beside it. The plugin ships all of them together.

## The wiki is history, not a snapshot

The wiki is the coordinator's long-term memory: an `index.md` plus one page per decision, recurring problem, subsystem or preference, kept alive by three operations:

- **Ingest**: something durable was learned, so update every page it touches.
- **Query**: read the index before a decision, and before briefing a subagent.
- **Lint**: hunt periodically for contradictions, orphans and stale claims.

Every claim is dated, and every claim about code cites the commit it was true at. The wiki never says how the code *is*, because it cannot keep up with the code; it says what was true and when. When something changes, a new dated claim supersedes the old one rather than overwriting it.

## After friction

When a task hits **friction** (a workaround, a retry, a blocked step), the coordinator asks, once it has relayed the result, what would have made that easier. If the answer is a change to the environment the agents work in, it offers it to you, and delegates it once you accept. It never changes its own setup unasked. The offers that pay off most:

- **Constrained interfaces**: narrow APIs, lint rules that force correctness, coding standards a reviewer can enforce.
- **Data sources**: logs from running processes, a test database, a browser.
- **Causes, not workarounds**: when a subagent had to route around a broken convention, an offer to fix the convention before the next feature.

## Common questions

**How does a user-invoked skill run `retro` and `implement-spec`, which are user-invoked too?**

It doesn't invoke them. It reads their `SKILL.md` files from the sibling folders and follows them as procedures. This is the one place in the set that reaches across folders like this, because no harness lets one user-invoked skill fire another. One change applies: where `retro` would hand you every candidate, the coordinator picks the ones worth pursuing and offers you those. It delegates only the ones you accept, the same as any other change to your setup.

**Does it set up recurring jobs on its own?**

No. When a task plainly recurs it offers you a recurring job for it, where the harness supports schedules. Whether one runs is your call.

**Will it change my repo's conventions or tooling without asking?**

No. Fixes to the environment, such as a lint rule, a test database, or a repaired convention, only come up after a task hit friction, and each one starts as an offer. It delegates the change once you accept.

**What survives when the session compacts or ends?**

Whatever reached the wiki. Anything that lived only in the coordinator's context window is gone, which is why ingest happens at the moment something is learned rather than at the end.

## It's working if

- The coordinator's own turns are short: dispatches, decisions and replies to you, not file dumps.
- Its reports lead with the outcome and anything you must decide.
- The wiki grows dated, linked pages, and a fresh session can pick up the goal from `index.md`.
- A task that hit friction ends with an offer to fix its cause, not a silent change.

## Where it fits

`chief-of-staff` is a long-running orchestrator that sits above the main flow and drives it, not a step in it.

- [implement-spec](./implement-spec.md) is how it lands a large chunk of work, after [to-spec](./to-spec.md) and [to-tickets](./to-tickets.md).
- [retro](./retro.md) is how it learns from its subagents: it runs one on about one in five of their sessions, the troubled ones first.
