# The canonical install block

One install story, one wording. `README.md` must say **this** and nothing else. Change it here first, then propagate.

This repository is **not** in Claude Code's official marketplace (`claude-plugins-official`, source repo `anthropics/claude-plugins-official`). Getting into that registry is a submission to Anthropic rather than anything this repository can do to itself, so there is a marketplace to add first here and updates do not arrive on their own. Both of those are the opposite of what upstream's wording said, which is why this block was rewritten rather than find-and-replaced.

## Claude Code: the plugin

The repository is its own single-plugin marketplace, via `.claude-plugin/marketplace.json`. Adding it is the first step rather than a fallback: it is the only way to reach the plugin.

<canonical-block name="claude-code">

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

</canonical-block>

## Updating

Updating gets its own block, outside the collapsed install sections, because it is what a reader comes back for on a machine that is already set up. `README.md` renders it under a visible `### Updating` heading; the `#updating` anchor in the `claude-code` block depends on that heading.

<canonical-block name="updating">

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

</canonical-block>

## Codex, and other agents: skills.sh

The plugin is Claude Code only. Everywhere else, [skills.sh](https://skills.sh) copies editable skill files into the project. Link the service, not `skills.sh/Dbaker1298/skills`: that page 404s until the service has indexed this repository, and a 404 in the first paragraph of the README is worse than no link. Use the whole-set form on `README.md`:

<canonical-block name="skills-sh-whole-set">

```bash
npx skills@latest add Dbaker1298/skills
```

Pick the skills you want, and which coding agents to install them on. **The menu lists every skill in the repository, not just the promoted set, so the `in-progress/` bucket is in it too: take what you want from `engineering/` and `productivity/`, and make sure `setup-david-baker-skills` is one of them.** Run it with a terminal attached. With stdin piped, as in CI, it takes the whole `skills/` tree without asking.

</canonical-block>

…and the single-skill form wherever one skill is named on its own.

<canonical-block name="skills-sh-one-skill">

```bash
npx skills@latest add Dbaker1298/skills --skill <name> --agent universal claude-code -y
```

`universal` is the shared `.agents/skills` folder that Codex, Cursor, Amp and most other agents read; `claude-code` links it into `.claude/skills`. Name another agent alongside them if yours is not one of those. `--agent '*'` also writes a stray top-level `agent/` folder into the project.

</canonical-block>

`skills@latest` is the pinned spelling in all three.

**`docs/` pages are not a consumer of this block.** They describe one skill each and send the reader to `README.md` to install; none of them reproduces the commands above. Upstream's reason was that its published site rendered an install widget above every page. This repository has no site, so the reason is now simply that one install story in one place is the point of this file. See [writing-docs.md](./writing-docs.md).

## The two routes are exclusive

The plugin is a managed, read-only bundle you subscribe to. skills.sh writes files you own and edit. Installing both leaves the user with every skill twice: always say "pick one".

## What these commands assume

Both routes read the repository over the network, and both now resolve for someone who is not me. The repository went public on 2026-08-30, and the same day both were re-run from a sandbox with no credentials reachable: the plugin route's SSH clone fails and falls back to anonymous HTTPS, and skills.sh reads the public repository through the GitHub API. There is nothing left in either route that only works for the owner.

[install-verification.md](./install-verification.md) holds the recipe and both runs. The corrections above came out of them, which is the argument for running it again whenever a block changes.
