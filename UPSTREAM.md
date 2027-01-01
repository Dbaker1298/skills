# Upstream tracking

This repository was seeded from [mattpocock/skills](https://github.com/mattpocock/skills)
(MIT). It is **not** a fork: it has independent history, and upstream changes are
reviewed manually rather than merged.

## Last reviewed upstream commit

`558baad362af1352fb24c7998d758ba15ed8d581`, reviewed 2027-01-01. No new skills. Ported the
behaviour fixes to the promoted skills: `wizard` asks again for a saved value it
cannot decode instead of wiping it, `improve-codebase-architecture` drops
Mermaid's loose security level, `implement` calls `tdd` before changing
behaviour and reviews every commit of the session, and smaller edits to
`code-review`, `wayfinder`, `tdd`, `domain-modeling`, `grilling`, `teach`, and
the setup skill. The `code-review` docs page now recommends
`disableBundledSkills` for the name clash (#66). Review of that port changed one
passage away from upstream's text: `wayfinder` asks about the fog only once no
ticket is open, since an empty frontier can also mean the remaining tickets are
claimed or blocked. Declined: the rename of
`chief-of-staff` to `ea`, because the skill is promoted here and a rename would
break it for existing installs. Skipped: edits to skills this repository does
not carry, upstream's changesets and out-of-scope notes, its `AGENTS.md` and
marketplace version changes, and its site links.

Previous review: `3e16bfae7f8810fc16e49adce5e7fe0773c79762`, 2026-12-06. Ported the behaviour fixes to the promoted
skills: `code-review` now reviews uncommitted work, `implement` commits before
reviewing, `implement-spec` delegates debugging and finishes its PR,
`domain-modeling` replaces rather than supersedes ADRs, the setup skill decides
on bounded contexts rather than monorepo signals, `handoff` dates its document,
and smaller edits across the rest. Hand-merged the `chief-of-staff` rewrite
(delegate and remember) into the promoted copy. Added `perfect-docs` to
`in-progress/` (#57). Declined: the edit to the skill that ADR 0004 dropped, and upstream's frontmatter CI and
changesets. `software-factory`'s frontmatter fix was already made here.
Review of that port changed four passages away from upstream's text:
`chief-of-staff`'s retro step offers its picks instead of pursuing them,
matching its own after-friction rule, and `perfect-docs` takes its redirect
baseline from the default branch, keeps moved anchors with a stub on a page
that stays, and checks non-export Reference entries against their options.

Previous review: `5863806dd4e15c63174bee4e7515a4256792ecfa`, 2026-11-12. Upstream `main` had moved by one merged PR, a
wording fix to `software-factory` (#1416), which is ported. No new skills. The
`CONTEXT.md` to `GLOSSARY.md` rename, declined at both reviews below, is now
adopted, together with the setup skill's offer to migrate a legacy file (#52).

Previous review: `4ae2317ddb22b046e26455e4f9c9b3aaaf62212d`, 2026-11-08 (upstream 1.3.2). Ported the
behaviour fixes to the promoted skills and the wizard template, and promoted
`chief-of-staff` and `software-factory` straight into `engineering/`, although both are
still in-progress upstream (#45). Declined for now: the setup skill's offer to migrate
a legacy `CONTEXT.md` to `GLOSSARY.md` (the rename itself was declined at the previous
review), the rewrite of upstream's docs pages, and its repository housekeeping (issue
forms, triage workflows, `SCOPE.md`, `.out-of-scope/`).

Previous review: `d81f3a183412e71a5b1e84ca21bc1a35eea03a60`, 2026-10-01. Ported `pr`, and
graduated `implement-spec` and `retro` (#39). Declined: the `CONTEXT.md` to `GLOSSARY.md`
rename, and the removal of `resolving-merge-conflicts`.

## Reviewing what changed upstream

```sh
git fetch upstream
git diff 558baad362af1352fb24c7998d758ba15ed8d581..upstream/main -- skills/ docs/
```

Start from the SHA recorded above, not the seed. Read the diff, port anything worth having by hand, then update the SHA and date
above. Do not merge or rebase onto `upstream/main`: this repository is expected
to diverge, and merges would replay decisions that were made deliberately here.

Watch the upstream repository with **Watch → Custom → Releases** to know when
running the above is worthwhile.
