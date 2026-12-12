# Cook

Cook is a Codex skill for merging a PR after the full local CI gate passes. It cancels active PR CI, merges into `main`, and follows CI for the landed commit. It covers GitHub Actions and Bitbucket Pipelines and respects required merge checks.

## Install

```sh
git clone https://github.com/ccosnett/cook.git "${CODEX_HOME:-$HOME/.codex}/skills/cook"
```

Invoke `$cook` in Codex on a PR you want it to merge.
