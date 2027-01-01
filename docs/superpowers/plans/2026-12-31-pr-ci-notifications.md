# PR CI notifications

**Goal** — Run contributor CI under GitHub’s least restrictive public-fork approval policy and notify PR authors when BreakLab checks fail or the PR conflicts with its base.

**Behavior**

- Keep the existing read-only contributor checks and production promotion workflow. The repository approval policy is configured separately. GitHub can still require approval for contributors who are both new to GitHub and new to BreakLab.
- Post `@author CI checks are failing, please fix them!` after a current PR Checks run fails or times out. Ignore cancellations, non-PR runs, closed PRs and superseded runs. For fork runs with no PR association, require an unambiguous match on the head repository, branch and commit.
- Post `@author Please resolve the merge conflicts!` when GitHub confirms the PR cannot merge. Check PR opening, updates and base changes, and recheck open PRs when main advances. Retry briefly when GitHub is still computing mergeability.
- Deduplicate CI comments per head commit and conflict comments per head/base pair using markers on comments written by the Actions bot.

**Trust boundary** — A separate notification workflow runs only the script from the repository’s default branch. It reads GitHub metadata and comments and writes comments through the GitHub API. It never checks out contributor code, reads artifacts, or restores caches. Use narrowly scoped Actions read, contents read and pull requests write permissions.

## Plan

- [x] Inspect the existing workflow, fork policy and supported policy values.
- [x] Add offline tests for failure, stale and fork runs, conflict detection, deduplication and the workflow's permissions and checkout.
- [x] Confirm the tests fail before implementing the notification script and workflow.
- [x] Run the targeted tests, lint and type checking.
- [ ] Verify comments on live GitHub PR events after the maintainer merges.
