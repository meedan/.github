# Dependabot auto-merge

Reusable workflow ([`.github/workflows/dependabot-auto-merge.yml`](../.github/workflows/dependabot-auto-merge.yml))
that gives every repo the same Dependabot handling:

- **Patch and minor updates** are approved and squash-merged by `github-actions` once the required checks and every
  other check on the PR pass.
- **Major updates** are left for a human, with one PR comment and one Slack alert per PR.
- **Rebases**: a new Dependabot push cancels the run still waiting on the old commit, and the merge only goes
  through if the PR head is still the commit whose checks passed.
- **Failed or timed-out checks** stop the merge, comment on the PR and post a Slack alert.
- **Merge conflicts** comment on the PR without a Slack alert. Dependabot rebases the PR and the next run retries.
- **Deploys**: optionally sends `repository_dispatch` events after merging, because a merge made with `GITHUB_TOKEN`
  does not trigger `push` workflows.

## Add it to a repo

1. Add `.github/workflows/dependabot-auto-merge.yml`:

   ```yaml
   name: Dependabot Auto-Merge

   on: pull_request

   jobs:
     auto-merge:
       uses: meedan/.github/.github/workflows/dependabot-auto-merge.yml@dependabot-auto-merge-v1
       secrets: inherit
       permissions:
         contents: write
         pull-requests: write
         checks: read
       with:
         required-checks: |
           build-and-test
         # Optional, one per line; "path/prefix/:event" only fires when the PR touches that path.
         # deploy-dispatch: |
         #   deploy-staging
   ```

   `required-checks` lists check-run names exactly as they appear on a PR. Name at least one check that runs on
   every Dependabot PR: other checks are waited for too, but path-filtered workflows may not run at all.

2. In Settings > Actions > General, allow GitHub Actions to create and approve pull requests. The bot's approval
   counts toward a required review.
3. In Settings > General, allow squash merging.
4. CI that runs on Dependabot PRs must not need Actions secrets: Dependabot runs only see Dependabot secrets. Use
   OIDC for cloud access.
5. For deploys, add `repository_dispatch: types: [<event>]` to the deploy workflow and let that event through its
   job conditions.

Slack alerts use the org Dependabot secret `SLACK_DEPENDABOT_CHANNEL_WEBHOOK`. It must exist as a Dependabot secret:
the Actions secret of the same name is not readable from Dependabot runs.

## Inputs

| Input | Default | Purpose |
|---|---|---|
| `required-checks` | required | Check runs that must exist and succeed |
| `update-types` | patch and minor | Update types to merge, one per line |
| `deploy-dispatch` | none | `repository_dispatch` events to send after merging |
| `checks-timeout-minutes` | 90 | Wait limit for checks, at most 120 |

## Releasing a change

Callers pin a tag, so a change reaches them only when the tag moves. After merging to `main`:

```bash
git tag -f dependabot-auto-merge-v1 && git push -f origin dependabot-auto-merge-v1   # compatible change
git tag dependabot-auto-merge-v2 && git push origin dependabot-auto-merge-v2         # breaking change; callers opt in
```
