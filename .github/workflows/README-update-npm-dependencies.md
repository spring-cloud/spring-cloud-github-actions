# Update npm Dependencies

Opens (or refreshes) a single pull request that bumps the npm dependencies of every JavaScript action under `.github/actions/` and of `.github/scripts/`, and rebuilds each action's committed `dist/`.

## Why this is a workflow and not Dependabot

GitHub rejects Dependabot pull requests for any non-`github-actions` manifest under `.github/` with `400 invalid or unauthorized changes` ([dependabot-core #17252](https://github.com/dependabot/dependabot-core/issues/17252)), and every JavaScript action here lives there. [dependabot.yml](../dependabot.yml) therefore only covers the `github-actions` ecosystem. Moving the actions out of `.github/` would break every consumer reference.

## What it does

Runs every Monday at ~8:00am Eastern. For each directory containing a `package.json`:

1. `npm ci --ignore-scripts`, then `npm outdated` to find newer versions.
2. Keeps only **minor and patch** bumps. A new major version is skipped and needs a human, in particular for `@actions/*`, whose majors change how a bundled action loads. Skipped majors go to the tracking issue (below).
3. Installs them pinned exactly, with install scripts disabled.
4. Runs `npm run build` (when the action has one) and `npm test` (when it has `__tests__/`).
5. If the build or tests fail, **that directory is reverted** and listed in the PR body; the others still go through.

The result is one commit on `automation/update-npm-dependencies`, force-pushed from the default branch each run, and one PR. If a PR is already open it is refreshed rather than duplicated. The PR is opened with `GH_ACTIONS_REPO_TOKEN`, not `GITHUB_TOKEN`, so [verify-dist](verify-dist.yml) and the test workflows run on it.

## Major updates tracking issue

Every run collects the major updates it skipped into one standing issue, **Major npm dependency updates available**, grouped by action directory. It is a to-do list, not a weekly stream: the issue is edited in place only when the list changes, and closed with a comment once nothing is outstanding. It is updated even in a week with no minor or patch bumps to open a PR for. Manual dry runs leave it alone and list the majors in the job summary instead.

## Inputs

| Name | Default | Description |
|------|---------|-------------|
| `dry_run` | `true` | When true, nothing is pushed, no PR is opened and the tracking issue is untouched; the job summary lists what would change. A scheduled run always acts. |

## Notes

- Major updates are never applied. To upgrade one, do it by hand in the action directory, rebuild `dist/`, run the tests, and the issue drops the entry on the next run.
- A new JavaScript action is picked up automatically; no config lists the directories.
