## What it does

`update-my-skills` brings a repo's skills.sh install of these skills up to the latest version, and lands the result as a pull request. It reads `skills-lock.json`, runs the update, writes one line per skill on what changed in its behaviour, then offers any skills this repository has that the repo doesn't, before it commits and opens the PR.

The update replaces each skill's files wholesale, so the skill treats the diff as something to **review**, not just commit. An edit your repo made to a skill on purpose shows up in that diff as a revert. The skill snapshots the installed skills before updating, finds your edits in the skill folder's git history (or asks you, when the install isn't tracked), restores them from the snapshot on top of the new version, and lists them in the PR.

## When to reach for it

You invoke this by typing `/update-my-skills`, and the agent won't reach for it on its own.

Reach for it in a repo that installed the skills through skills.sh, whenever this repository ships a new version. For a Claude Code plugin install, the update is two commands with nothing to commit: follow the Updating section of [README.md](../../README.md) instead.

## Prerequisites

- **A skills.sh install**: a `skills-lock.json` at the repo root with entries whose source is `Dbaker1298/skills`.
- **A clean working tree.** It stops and lists anything uncommitted rather than mixing it into the PR. An install git doesn't track yet is the one exception: see the last question below.
- **Somewhere to open a PR**: a remote and a CLI that can open one. The [pr](./pr.md) skill shapes the body if the repo has it installed.

## Common questions

**What version does it update to?**

The `version` in this repository's `.claude-plugin/plugin.json` on `main`, the same number the plugin route uses. skills.sh itself tracks content hashes rather than versions, so the version names the branch, the commit and the PR, and the update fetches whatever `main` holds.

**I pinned some skills to a tag or branch. What happens to them?**

The update keeps a pinned skill on its ref, so the skill lists any pins first and asks whether to move each one to `main`. The ones you keep pinned stay out of the update.

**Will it install the beta skills?**

Only the ones you pick. It lists every skill the repo doesn't have, with the **promoted** skills first and the `in-progress/` ones marked beta, and installs your picks at project level.

**What happens to a skill this repository removed or renamed?**

It offers to remove it. A rename shows up as one skill gone and one new skill offered, so accepting both completes the rename.

**My install isn't committed. Does it commit it now?**

It asks first. If you decline, it still updates the files in place and skips the PR.

## It's working if

- The PR touches only `skills-lock.json` and skill folders.
- Every updated skill has a line in the PR body saying what changed in its behaviour.
- A deliberate local edit to a skill survives the update and is named in the PR.
- A newly installed skill lands beside the existing ones, in `.agents/skills` and `.claude/skills`, with no stray top-level `agent/` folder.
- On a repo that is already current, it opens no PR and says so.

## Where it fits

It runs in the repos that consume these skills, not in this one. It is the consumer-side partner of [setup-david-baker-skills](./setup-david-baker-skills.md): setup configures a repo for the skills once, and `update-my-skills` keeps that repo's copies current afterwards.
