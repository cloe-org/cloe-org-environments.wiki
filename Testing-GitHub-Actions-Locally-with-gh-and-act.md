# Testing GitHub Actions Locally with `gh` and `act`

## Why Use Them?

[`gh`](https://cli.github.com/) is GitHub’s command-line interface. It lets us inspect pull requests, workflow runs, logs, and check results without leaving the terminal.

[`act`](https://github.com/nektos/act) runs GitHub Actions workflows locally using Docker. This helps detect workflow, dependency, compiler, and test failures before pushing changes and waiting for GitHub CI.

Local `act` runs approximate GitHub-hosted runners but are not an exact replacement for the official CI environment. Final validation must still happen on GitHub.

## Installation

[Install](https://cli.github.com/manual/) and authenticate the GitHub CLI:

```bash
gh auth login
gh auth status
```

Install `act` as a `gh` extension:

```bash
gh extension install https://github.com/nektos/gh-act
gh act --version
```

Docker must be installed and running.

## Main Commands

List the jobs detected in the workflows:

```bash
gh act -l
```

Validate workflow parsing and job dependencies without executing them:

```bash
gh act push -n \
  -P ubuntu-latest=ghcr.io/catthehacker/ubuntu:act-latest
```

Run only the style job:

```bash
gh act push -j style \
  -P ubuntu-latest=ghcr.io/catthehacker/ubuntu:act-latest \
  --rm
```

Run the tests job:

```bash
gh act push -j tests \
  -P ubuntu-latest=ghcr.io/catthehacker/ubuntu:act-latest \
  --rm
```

If `tests` declares `needs: style`, `act` will run the style job first.

## Safe Disposable Checkout

Some pre-commit hooks modify files. To protect the working repository, run `act` from a disposable clone:

```bash
SOURCE=/path/to/repository
ACT_WORK=$(mktemp -d /tmp/project-act.XXXXXX)

git clone "$SOURCE" "$ACT_WORK"
cd "$ACT_WORK"

gh act push -j tests \
  --bind \
  -P ubuntu-latest=ghcr.io/catthehacker/ubuntu:act-latest \
  --rm
```

The disposable clone provides valid Git metadata while isolating any changes made by workflow steps.

## Inspecting GitHub CI

List recent workflow runs:

```bash
gh run list
```

Inspect a run:

```bash
gh run view RUN_ID
```

Show logs from failed steps:

```bash
gh run view RUN_ID --log-failed
```

Inspect the checks associated with a pull request:

```bash
gh pr checks PR_NUMBER
```