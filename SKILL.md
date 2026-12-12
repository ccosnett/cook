---
name: cook
description: Merge a pull request to main after a full local CI pass. Use for an authorized merge that skips waiting on PR CI, cancels its active runs, and verifies CI on main.
---

# Cook

1. Confirm the authorized PR is open and targets `main`. If it already merged, go straight to main CI verification. Fetch its head and the current remote `main` tip. Reuse a recorded full local pass for those inputs or run the repo's full local gate on the would-be merge. Rebase and fix conflicts or in-scope failures as needed, then rerun the gate. Push the tested head if it changed. For an authorized rewrite, pin `--force-with-lease` to the observed remote head.
2. Check merge eligibility before canceling runs. If a mandatory check or merge queue still needs PR CI, use an already-authorized, repo-supported per-PR CI exception if available. Otherwise keep the required runs active, stop the merge attempt, and report the blocking rule. Honor the repository's other merge requirements.
3. Recheck the tested PR head and `main` tip before canceling and before merging. If either moved, refresh local validation and repeat cancellation for the current PR runs. Cancel queued or running CI only when provider metadata ties the run to this PR, including superseded runs still linked to it. Confirm the cancellation requests were accepted or the runs already ended. Use the provider's UI or API as a fallback and report any unresolved cancellation error.
4. Merge through the provider using the repo's allowed strategy and the tested head as a precondition where supported. Use a merge message that allows the configured CI trigger on `main` to fire.
5. Confirm the merge and record the landed SHA. Follow the expected main CI runs for that SHA to completion. If main CI supersedes the run, verify the replacement ran on a main commit that includes the merge. If no run queues, inspect the trigger and report any blocker. Inspect failing jobs, retry transient failures, and fix in-scope code regressions in a follow-up PR from current `main`. Pass the local gate again and repeat the merge flow if authorized. Finish with the landed SHA and main CI result or exact blocker.

## Provider commands

- GitHub Actions. Identify the PR with `gh pr view` and confirm each run's PR association. Cancel with `gh run cancel RUN_ID` and pass `--match-head-commit TESTED_HEAD_SHA` to `gh pr merge`. For push-triggered CI, use `gh run list --branch main --event push --commit LANDED_SHA` and `gh run watch RUN_ID --exit-status`. [Cancel a run](https://cli.github.com/manual/gh_run_cancel), [merge a PR](https://cli.github.com/manual/gh_pr_merge), [list runs](https://cli.github.com/manual/gh_run_list), [watch a run](https://cli.github.com/manual/gh_run_watch).
- Bitbucket Cloud. Use the PR's Builds panel and pipeline target metadata to confirm run ownership. Stop the matching pipeline in the UI or with `POST /2.0/repositories/{workspace}/{repo_slug}/pipelines/{pipeline_uuid}/stopPipeline`. Merge the PR through the UI or API. Follow the main pipeline for the landed commit. [Stop a pipeline](https://developer.atlassian.com/cloud/bitbucket/rest/api-group-pipelines/#api-repositories-workspace-repo-slug-pipelines-pipeline-uuid-stoppipeline-post), [merge a PR](https://support.atlassian.com/bitbucket-cloud/docs/merge-a-pull-request/).
