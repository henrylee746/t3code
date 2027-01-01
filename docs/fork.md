# This fork

An unofficial fork of [pingdotgg/t3code](https://github.com/pingdotgg/t3code). It is not affiliated with T3 Tools.

## What differs from upstream

Keep these through every sync.

- **Telemetry is off until someone turns it on.** `DEFAULT_TELEMETRY_TIER` is `off`, mobile crash reports and connection traces start off, and the welcome page discloses collection only when it is on.
- **CI is `.github/workflows/fork-ci.yml`**, on standard GitHub runners.
- **These upstream workflows are removed**, because they would run on a fork: `agent-context-budget.yml`, `ci.yml`, `issue-labels.yml`, `issue-vouch.yml`, `mobile-fingerprint-check.yml`, `pr-limits.yml`, `pr-size.yml`, `pr-vouch.yml` and `stale-needs-more-info.yml`.

The other upstream workflows stay. They are limited to `pingdotgg/t3code`, wait for a label or a manual start, or are read by tests.

## Sync with upstream

1. Get full history. In a shallow clone run `git fetch --unshallow origin main`.
2. Run `git fetch origin main`, then `git fetch --no-tags https://github.com/pingdotgg/t3code main`. If `origin/main` already contains `FETCH_HEAD`, stop: there is nothing to sync.
3. If a sync PR is still open, continue on its branch and merge `origin/main` into it. Otherwise branch `henrlee/sync-upstream-<date>` from `origin/main`.
4. Run `git merge --no-ff FETCH_HEAD`.
5. Resolve conflicts. Removed workflows stay removed (`git rm`). Keep the differences above. If you cannot keep both sides' intent, abort and ask.
6. Check new upstream workflows. Remove any that would run a job on a fork, and add it to the list above.
7. Check new upstream code for anything that sends data to T3 without an opt-in, and report it.
8. Run `vp i`, `vp run check:changed` and the tests for any file you resolved by hand. Upstream changes to `ci.yml` may need the same change in `fork-ci.yml`.
9. Push and open a PR into `henrylee746/t3code`, never into upstream. List the conflicts, the new upstream commits worth knowing about and anything that failed.

**Merge sync PRs with "Create a merge commit".** Squash or rebase drops the link to upstream, and the next sync would hit the same conflicts again.
