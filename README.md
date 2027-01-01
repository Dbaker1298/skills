# David Baker's Skills

Agent skills for the parts of building software that a coding agent gets wrong on its own: working out what to build, turning it into specs and tickets, driving tests, reviewing the diff, and keeping the design coherent as the codebase grows.

This repository was seeded from [mattpocock/skills](https://github.com/mattpocock/skills) and inherits its MIT licence, reproduced in [LICENSE](./LICENSE) with both copyright lines. It is not a fork: the history here is independent, and [UPSTREAM.md](./UPSTREAM.md) records the seed commit and how I review what has changed upstream since.

Each skill is a Markdown file telling an agent how to do one thing well. There is no framework and no runtime, so you can read one in a minute and change it in two.

## Installation

Pick one route; installing both leaves you with every skill twice. **The [Claude Code plugin](https://code.claude.com/docs/en/plugins)** is a managed, read-only bundle you subscribe to. **[skills.sh](https://skills.sh)** copies editable skill files into your project, on any agent, Claude Code included.

### 1. Get the skills

<details>
<summary><strong>Claude Code plugin</strong></summary>

```bash
claude plugin marketplace add Dbaker1298/skills
claude plugin install david-baker-skills@dbaker1298
```

Or, from inside a session:

```
/plugin marketplace add Dbaker1298/skills
/plugin install david-baker-skills@dbaker1298
```

The marketplace has to be added first, and it is added once. Updates are not automatic: see [Updating](#updating).

</details>

<details>
<summary><strong>skills.sh: Codex, other agents, or Claude Code with files you own</strong></summary>

```bash
npx skills@latest add Dbaker1298/skills
```

Pick the skills you want, and which coding agents to install them on. **The menu lists every skill in the repository, not just the promoted set, so the `in-progress/` bucket is in it too: take what you want from `engineering/` and `productivity/`, and make sure `setup-david-baker-skills` is one of them.** Run it with a terminal attached. With stdin piped, as in CI, it takes the whole `skills/` tree without asking.

Nothing updates behind your back: see [Updating](#updating). A native Codex plugin is on the roadmap (see [`.agents/adr/0002-ship-as-a-claude-code-plugin.md`](./.agents/adr/0002-ship-as-a-claude-code-plugin.md)).

</details>

### 2. Run `/setup-david-baker-skills`

Once per repo. It asks which issue tracker you use (GitHub, Linear, or local files), which labels `/triage` should apply, and where to save the docs the skills create.

### Updating

**Claude Code plugin.** Refresh the marketplace, then update the plugin, then restart Claude Code:

```bash
claude plugin marketplace update dbaker1298
claude plugin update david-baker-skills
```

An update arrives only with a new version number, so when `plugin update` reports the version you already have, there is nothing new to fetch. If you installed with `--scope project` or `--scope local`, pass the same `--scope` to `plugin update`.

**skills.sh.** From the project you installed into, update every skill, or name the ones you want:

```bash
npx skills@latest update -p
npx skills@latest update -p <name>
```

`-p` keeps it to this project's skills instead of asking which scope to update. It also lists any skills added here since you installed, without installing them: add the ones you want with `npx skills@latest add Dbaker1298/skills --skill <name> --agent universal claude-code -y`.

Or let a skill do all of that: with `update-my-skills` installed in the project, run `/update-my-skills`. It updates the skills, sums up what changed in each, keeps any edits you made to them, offers the new ones, and opens a PR with the result.

**Upgrading from 0.3.0 or earlier.** The domain glossary is now `GLOSSARY.md` (and a multi-context map is `GLOSSARY-MAP.md`), so a repo holding a `CONTEXT.md` needs it renamed: `git mv CONTEXT.md GLOSSARY.md`, the same for `CONTEXT-MAP.md` and the per-context files it points at, and the names updated in `docs/agents/domain.md`. Re-running `/setup-david-baker-skills` offers to do this for you.

## What the skills are for

Four problems recur when a coding agent does real work, and the set is organised around them.

**You and the agent are not aligned.** You describe a change, the agent builds something adjacent to it, and neither of you finds out until it is built. Get interrogated before anything is written: [grill-me](./skills/productivity/grill-me/SKILL.md) for any decision, [grill-with-docs](./skills/engineering/grill-with-docs/SKILL.md) when the project has a domain worth writing down as you go.

**The agent and the codebase do not share a language.** An agent in an unfamiliar project invents its own words, then spends tokens explaining them back to you. A `GLOSSARY.md` settles the vocabulary once, so the code and the conversation agree. [domain-modeling](./skills/engineering/domain-modeling/SKILL.md) builds and sharpens it.

**The code does not work.** An agent with no feedback is guessing, confidently. Types, tests, and something it can run turn that into iteration. [tdd](./skills/engineering/tdd/SKILL.md) holds a red-green-refactor loop and a position on what makes a test worth writing; [diagnosing-bugs](./skills/engineering/diagnosing-bugs/SKILL.md) is the loop for bugs that do not fall to a guess.

**The design rots.** Agents produce code faster than anyone reviews it, so complexity accumulates faster too. [codebase-design](./skills/engineering/codebase-design/SKILL.md) is the vocabulary for deep modules, [to-spec](./skills/engineering/to-spec/SKILL.md) makes you name the modules a change touches before it starts, and [improve-codebase-architecture](./skills/engineering/improve-codebase-architecture/SKILL.md) finds places a module could be deepened.

That framing, and most of the skills under it, came from upstream. I am keeping what I can vouch for and adapting the rest as I put it to use.

## Reference

**User-invoked** skills run only when you type them (e.g. `/grill-me`); their job is to orchestrate. **Model-invoked** skills can also be reached for by the agent when the task fits; they hold the reusable discipline. A user-invoked skill may invoke model-invoked skills, but never another user-invoked one.

### Engineering

Code work.

**User-invoked**

- **[grill-with-docs](./skills/engineering/grill-with-docs/SKILL.md)**: Grilling session that also builds your project's domain model, updating `GLOSSARY.md` and ADRs inline.
- **[triage](./skills/engineering/triage/SKILL.md)**: Move issues through a state machine of triage roles.
- **[improve-codebase-architecture](./skills/engineering/improve-codebase-architecture/SKILL.md)**: Scan a codebase for deepening opportunities, present them as an HTML report, then grill through whichever one you pick.
- **[setup-david-baker-skills](./skills/engineering/setup-david-baker-skills/SKILL.md)**: Configure a repo for the engineering skills (issue tracker, triage labels, domain doc layout). Run once per repo first.
- **[update-my-skills](./skills/engineering/update-my-skills/SKILL.md)**: Update a repo's skills.sh install to the latest version, review what changed, open a PR with it, and offer any new skills.
- **[to-spec](./skills/engineering/to-spec/SKILL.md)**: Turn the current conversation into a spec on the issue tracker. No interview, just a synthesis of what you've discussed.
- **[to-tickets](./skills/engineering/to-tickets/SKILL.md)**: Break a plan, spec, or conversation into tracer-bullet tickets with blocking edges, in a local file or as native links on a real tracker.
- **[implement](./skills/engineering/implement/SKILL.md)**: Build the work a spec or tickets describe, driving `/tdd` before any behaviour change, then committing and closing out with `/code-review`.
- **[implement-spec](./skills/engineering/implement-spec/SKILL.md)**: Implement a whole spec in one run: implementer subagents in their own worktrees across the ready tickets, merged onto one integration branch.
- **[retro](./skills/engineering/retro/SKILL.md)**: Look back over a session and suggest improvements to the agent's environment (navigation pointers, automated checks, coding standards, tooling).
- **[wayfinder](./skills/engineering/wayfinder/SKILL.md)**: Plan work too big for one session as a map of decision tickets on the issue tracker, resolved one at a time.
- **[chief-of-staff](./skills/engineering/chief-of-staff/SKILL.md)**: Delegate the work to fresh subagents and remember what it taught you in a dated wiki, so the next session picks up the thread.
- **[software-factory](./skills/engineering/software-factory/SKILL.md)**: Shared language for designing a system of agents that turns tickets, PRs and schedules into merged code. Call it alongside a grilling session.

**Model-invoked**

- **[prototype](./skills/engineering/prototype/SKILL.md)**: Build a throwaway prototype to answer a design question: one shareable HTML file for state or logic, or several UI variations toggleable from one route.
- **[diagnosing-bugs](./skills/engineering/diagnosing-bugs/SKILL.md)**: Diagnosis loop for hard bugs and performance regressions: a feedback loop that goes red on the bug, then minimise, hypothesise, instrument, fix, regression-test.
- **[research](./skills/engineering/research/SKILL.md)**: Investigate a question against high-trust primary sources and capture the findings as a cited Markdown file, run as a background agent.
- **[tdd](./skills/engineering/tdd/SKILL.md)**: Test-driven development with a red-green-refactor loop, one vertical slice at a time.
- **[domain-modeling](./skills/engineering/domain-modeling/SKILL.md)**: Build and sharpen a project's domain model: challenge terms against the glossary, stress-test with edge cases, and update `GLOSSARY.md` and ADRs inline.
- **[codebase-design](./skills/engineering/codebase-design/SKILL.md)**: Vocabulary for designing deep modules: a lot of behaviour behind a small interface, at a clean seam, testable through that interface.
- **[code-review](./skills/engineering/code-review/SKILL.md)**: Review the diff since a fixed point on two axes in parallel sub-agents: **Standards** (the repo's coding standards plus a Fowler smell baseline) and **Spec** (does it implement the originating issue?).
- **[resolving-merge-conflicts](./skills/engineering/resolving-merge-conflicts/SKILL.md)**: Work through a merge or rebase conflict hunk by hunk, resolving by each side's intent, then finish the operation (never `--abort`).
- **[wizard](./skills/engineering/wizard/SKILL.md)**: Generate an interactive bash wizard for steps only a human can perform: infrastructure, credentials or CI secrets, a third-party dashboard, a one-off migration.
- **[pr](./skills/engineering/pr/SKILL.md)**: Write a PR body that is fast to review: a visual Summary, before-and-after Evidence, and a Merge Danger call.
- **[git-guardrails-claude-code](./skills/engineering/git-guardrails-claude-code/SKILL.md)**: Install a Claude Code hook that blocks destructive git commands (`push`, `reset --hard`, `clean -f`, `branch -D`, `checkout .`) before they run.

### Productivity

Workflow tools that are not code-specific.

**User-invoked**

- **[grill-me](./skills/productivity/grill-me/SKILL.md)**: Get relentlessly interviewed about a plan or design until every branch of the design tree is resolved.
- **[handoff](./skills/productivity/handoff/SKILL.md)**: Compact the current conversation into a handoff document so another agent can continue the work.
- **[teach](./skills/productivity/teach/SKILL.md)**: Teach a new skill or concept over multiple sessions, using the current directory as a stateful workspace.
- **[to-questionnaire](./skills/productivity/to-questionnaire/SKILL.md)**: Turn a decision you can't answer alone into a Markdown questionnaire for the one person who can. It grills you about the send, not the subject.
- **[wait-what](./skills/productivity/wait-what/SKILL.md)**: Fire this when a message doesn't land: the agent re-pitches it in plain English with the context you're missing.

**Model-invoked**

- **[grilling](./skills/productivity/grilling/SKILL.md)**: Interview the user relentlessly about a plan, decision, or idea. The interview primitive behind `grill-me`, `grill-with-docs`, `triage`, `wayfinder` and `improve-codebase-architecture`.
- **[writing-for-agents](./skills/productivity/writing-for-agents/SKILL.md)**: Writing documents for agents: skills, AGENTS.md/CLAUDE.md, and any doc an agent reaches by a pointer.

## Skills from other repositories

Skills I use that live and are maintained elsewhere. Neither install route above includes them: install each one into the project that needs it, following its own README, and update it from its source.

- **[security-audit](https://github.com/cloudflare/security-audit-skill)** (Cloudflare): Finds vulnerabilities with a real attack path and impact, with every finding checked by a second, independent agent. Ask for a security review of a branch before a PR on code that handles untrusted input (one agent, minutes), a threat model draft once per repo, or a full audit before a release (1 to 2.5 hours, $17 to $51 for a medium repo). Install: copy `skills/security-audit` into the project's `.claude/skills/` with `cp -rL`, not a symlink. Needs Node 18+ and git.
- **[archify](https://github.com/tt-a1i/archify)** (tt-a1i): Turns a description, Mermaid, or a codebase into an interactive, offline HTML diagram (architecture, sequence, ERD, workflow, and six more), checked in a real browser before delivery. Also does one-page explainers, repository diagnosis (cycles, coupling, hotspots), and PR diagrams via its companion `archify-pr`. Reach for it to map an unfamiliar repo or explain a design to someone else. Install: per project with skills.sh, following its `llms.txt` (leave off `--global`). Add `[archify explainer: on-demand]` to `~/.claude/CLAUDE.md` to stop the page offers. Needs Node 18+ and Chrome or Chromium.
- **[hyperframes](https://github.com/heygen-com/hyperframes)** (HeyGen): Write a video as HTML, render it to MP4 the same way every time. Nine skills for demos, launch and changelog videos, captions, explainers, and decks, plus about 450 ready-made blocks. Reach for it when a demo or release needs a real video rather than a diagram. Install: per project with `npx skills add heygen-com/hyperframes`, picking "Core Skills". Before using HeyGen media generation, set a cap in `.hyperframes/credit-limit.json`, since the skill is told not to volunteer costs; `npx hyperframes telemetry disable` turns off CLI telemetry. Needs Node 22.19+ and FFmpeg.

The next four all keep an agent's frontend work from looking AI-generated, and each claims all UI work, so install one per project.

- **[impeccable](https://github.com/pbakaus/impeccable)** (Paul Bakaus): Reviews and improves existing UI through 24 named commands (`critique`, `audit`, `polish`, `bolder`, `quieter`, `harden`, ...), with a slop detector that also runs in CI and reports to PRs as SARIF. The default pick for UI work. Install: per project with `npx impeccable install`, then `/impeccable init` to write `PRODUCT.md`. Telemetry is on by default (`DO_NOT_TRACK=1` turns it off); it downloads its engine into `~/.impeccable/bin/`, and its edit hook runs even when you deny the model's commands.
- **[hallmark](https://github.com/Nutlope/hallmark)** (Together AI): Builds new pages from 50 themes and lints them in a browser at eight widths; leaves existing designs alone unless you name it (`/hallmark redesign <path>`). Reach for it for a new landing or marketing page. Install: per project with `npx skills add nutlope/hallmark --agent claude-code`. Needs Node 18+; browser checks also need `puppeteer-core` and Chrome.
- **[unslop](https://github.com/heydamir/unslop)** (Damir Sokolovsky): Audits one AI-looking screen, proposes a direction and waits for your answer, then fixes it in nine passes. Lighter than impeccable for a one-off cleanup. Install: per project with `claude plugin install unslop@heydamir --scope local` after adding the `heydamir/unslop` marketplace. CC BY 4.0, so keep its credit in any copy.
- **[ui-ux-pro-max](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill)** (NextLevelBuilder): An offline lookup of styles, palettes, font pairings and UX rules that returns a design system for a product type. Broadest trigger of the four, and its `design` skill calls paid image APIs. Install: `gh skill install nextlevelbuilder/ui-ux-pro-max-skill .claude/skills/ui-ux-pro-max` for the core skill only.
