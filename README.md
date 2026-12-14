# renovate-config

The Renovate presets every pitolabs repository extends, as
[`base-repo-standard`](https://github.com/pitolabs/builder-skills/tree/main/skills/base-repo-standard) asks. Public
because a public repository cannot read a private preset.

| File | Extended as | Sets |
|---|---|---|
| [`default.json`](default.json) | `local>pitolabs/renovate-config` | Renovate's `config:best-practices`, plus the rules below |
| [`automerge.json`](automerge.json) | `local>pitolabs/renovate-config:automerge` | part of the standard: which updates go in without a person (minor, patch, pin, Docker digest, 0.x included); majors and re-pushed actions or release assets wait for one |
| [`security-only.json`](security-only.json) | `local>pitolabs/renovate-config:security-only`, last | part of the standard: the Mend-hosted app opens vulnerability fixes only; no routine update, no lockfile refresh |

## What the default sets, and why

- **`config:best-practices`**: actions and Docker images pinned by digest, config migration PRs, dev dependencies
  pinned, abandoned packages flagged, npm releases held three days, lockfiles refreshed weekly.
- **PyPI releases wait three days too**, like npm: time for a malicious or broken release to be found and pulled
  before Renovate proposes it.
  Everything else waits 12 hours, except the lockfile refresh: Renovate has no release dates for what a refresh
  pulls in, so any age gate kept it pending for ever (`renovate/stability-days`,
  [renovate#45236](https://github.com/renovatebot/renovate/issues/45236)). Its guards are CI, osv-scanner and the
  package manager's own age gate, which the language standard sets (javascript-repo-standard: Bun's
  `minimumReleaseAge`, three days, transitive versions included). Digest
  updates have the same missing date at the branch stage, so they get `minimumReleaseAgeBehaviour:
  timestamp-optional`; their age is still checked against the tag's push time when Renovate looks them up.
- **The hosted app opens vulnerability fixes only** (`:security-only`, last in every repository's `extends`): every
  package is disabled (`matchPackageNames: ["*"]`) and so is the lockfile refresh (`lockFileMaintenance.enabled:
  false`, needed on its own: the refresh has no package name, so the `*` rule never matches it, and Renovate's pruning
  never closes an open `renovate/lock-file-maintenance` PR). The rules Renovate appends for each vulnerability alert
  carry `vulnerabilityAlerts`, `enabled: true` included, and turn the affected package back on. Routine updates and
  lockfile refreshes are applied on request by an agent with builder-skills' `update-dependencies` skill: it runs
  Renovate locally (`--platform=local`, lookup only) under these presets minus `:security-only`, applies the result
  one group per commit, tests it and pushes, so CI runs once on the default branch. Why: every Renovate PR cost a CI
  run, and another each time it was brought up to date with `main`; in November 2026 that was over half the Actions
  minutes of the private repositories, past the plan's included amount, even after Renovate was held to Monday to
  Wednesday and the lockfile refresh to Mondays.
- **Automerge is part of the standard**, through `:automerge`: minor, patch, pin, digest-pin and Docker digest
  updates, 0.x dependencies like any other, go in without a person: a vulnerability fix merges once CI is green (so
  CI must run the repository's tests on pull requests; the base-repo-standard audit checks both), and
  `update-dependencies` applies the same set without asking. Majors, and re-pushed actions or release assets (below),
  wait for a human. A repository's own `groupName` rules (later in its `renovate.json`) win.
- **Monday to Wednesday only (UTC), the lockfile refresh only on Mondays**: `schedule` is `* * * * 1-3`,
  `updateNotScheduled: false` and `lockFileMaintenance.schedule` is `* * * * 1`. These matter only in a repository
  without `:security-only` (repositories outside pitolabs extend this preset too, so they stay): there Renovate leaves
  open PRs alone outside the window (no update with `main`, no merge) instead of re-running CI on every open automerge
  PR after each push to `main`, and opens one or two lockfile refreshes a week instead of a new one after each merge.
  A PR needs two runs inside the window (one opens or updates it, one merges it once CI is green), so the window is
  three days. Vulnerability fixes ignore it. In a repository with `:security-only` nothing is scheduled.
- **Majors** are labelled `major-update` and wait for a human.
- **Digest updates** (same tag, new content) of **Docker images** merge with the rest: official images are rebuilt
  under the same tag for base-image patches all the time. Of anything else (actions, release assets) they mean the
  upstream re-pushed a tag, as attackers did with `trivy-action`'s tags in March 2026: labelled `upstream-repush`,
  they never automerge.
- **Vulnerability alerts** (from Dependabot alerts, which must be on in the repository, and from OSV) open a PR
  labelled `security` at once, outside the hourly limit.
- `prHourlyLimit: 0` (the default of 2 held PRs back for hours), `platformAutomerge: false` and `ignoreTests: false`:
  Renovate itself merges, only after the checks pass. It merges one PR per branch per run; the Mend-hosted app runs
  every few hours, and only once a day in a repository where no Renovate PR has ever been merged
  ([Mend's job scheduling](https://docs.renovatebot.com/mend-hosted/job-scheduling/)). To run Renovate now, tick the
  checkbox at the bottom of the Dependency Dashboard issue.
- `mode: full` takes the repository out of Mend's Silent mode (the default when the app is installed for all
  repositories). If no Dependency Dashboard issue appears after two runs, turn it off by hand: developer.mend.io → the
  repository → Settings → Dependencies → Silent mode off, Automated PRs on.

Repository-specific managers, groups and labels stay in that repository's `renovate.json`.

## Adopt it

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["local>pitolabs/renovate-config", "local>pitolabs/renovate-config:automerge"]
}
```

## Change it

`main` takes changes only through a pull request whose `validate` (Renovate's config validator) and `base` checks
pass, and never a direct push, a force push or a deletion; there is no bypass. A change here reaches every repository
on its next Renovate run. This repository follows base-repo-standard and public-repo-standard (`sh scripts/setup.sh`
turns on the hooks and installs the pinned tools).

Merge a pull request locally once its checks pass: push its tested head to `main`, a fast-forward. GitHub records the
pull request as merged, and the commits keep the noreply identity of your git config:

```bash
git fetch origin && git push origin origin/<branch>:main   # the branch must be up to date with main
```

Do not merge on GitHub (merge, squash or rebase) until **Keep my email addresses private** is on
(github.com/settings/emails): GitHub makes that commit and records the merger with this setting, not with your git
config, so with it off your primary address becomes the merge's author or committer, in a public history, and the
`privacy` job refuses it from then on. Renovate's own merges carry its bot identity.
