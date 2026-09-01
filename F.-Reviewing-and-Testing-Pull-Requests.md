This page is the practical companion to [Contributing Code: Pull Request Template](B.-Contributing-Code%3A-Pull-Request-Template). That page covers what to write when you *open* a PR; this one covers how to get someone else's PR onto your machine, run it, and leave a review.

If you are new to the repo, read [Setup and Installation](01.-Setup-and-Installation) first — everything below assumes you already have the `ofs_dps` environment.

## Contents

- [Getting the PR onto your machine](#getting-the-pr-onto-your-machine)
- [Using worktrees to review several PRs at once](#using-worktrees-to-review-several-prs-at-once)
- [Running the tests](#running-the-tests)
- [Running the pipeline for real](#running-the-pipeline-for-real)
- [Checking CI](#checking-ci)
- [Linting and pylint](#linting-and-pylint)
- [Leaving the review](#leaving-the-review)
- [Cleaning up](#cleaning-up)
- [Gotchas](#gotchas)

---

## Getting the PR onto your machine

For a single PR, the `gh` CLI is the shortest path. It creates a local branch tracking the PR and switches to it:

```bash
gh pr checkout 293
```

To go back to where you were:

```bash
git switch -
```

If you would rather do it by hand, or the PR comes from a fork:

```bash
git fetch origin pull/293/head:pr-293
git switch pr-293
```

To see what actually changed before running anything:

```bash
gh pr diff 293                      # full diff
gh pr diff 293 --name-only          # just the file list
gh pr view 293                      # description, checks, reviewers
```

## Using worktrees to review several PRs at once

`gh pr checkout` switches your one working copy between branches, which means stashing whatever you had in progress. A **worktree** gives each branch its own directory instead, all sharing one `.git`. This is the recommended approach when you are reviewing more than one PR, or want to keep your own work untouched.

```bash
git fetch origin pull/293/head:pr-293
git worktree add ../wt-pr293 pr-293
cd ../wt-pr293
```

List and remove them:

```bash
git worktree list
git worktree remove ../wt-pr293
git worktree prune                  # tidy up entries whose directory is gone
```

### Important: point Python at the worktree

The package is normally installed in development mode (`pip install -e .`), and **that install is global to the environment** — it points at whichever directory it was last run in. If you `pip install -e .` inside a worktree, you silently repoint the `ofs_skill` package for every other checkout too, and you can end up testing the wrong code without any error.

Instead, set `PYTHONPATH` for the shell you are reviewing in:

```bash
cd ../wt-pr293
export PYTHONPATH=$PWD/src
```

This is inherited by the CLI scripts and their subprocesses, so `python ./bin/visualization/create_1dplot.py ...` picks up the worktree's code. It is scoped to your shell, so two terminals can run two different worktrees at once without interfering.

To confirm you are running what you think you are:

```bash
python -c "import ofs_skill, sys; print(ofs_skill.__file__)"
```

## Running the tests

```bash
conda activate ofs_dps
export PYTHONPATH=$PWD/src
python -m pytest tests/ -q
```

The full suite takes a few minutes.

To run one file or one test while investigating:

```bash
python -m pytest tests/dependency_consistency_test.py -q --no-cov
python -m pytest tests/some_test.py::test_name -q --no-cov
```

`--no-cov` matters for partial runs: the project enforces a minimum total coverage, and running a subset trips that gate and reports a failure even when every test passed. Look at the test counts, not just the exit code.

## Running the pipeline for real

Unit tests do not tell you whether the outputs are scientifically sensible. For anything touching data processing or plots, run the actual pipeline.

You need a config file first — copy the example and set `home=` to your checkout:

```bash
cp conf/ofs_dps.conf.example conf/ofs_dps.conf
```

A short 1D run:

```bash
python ./bin/visualization/create_1dplot.py \
  -o cbofs -p ./ \
  -s 2026-07-05T00:00:00Z -e 2026-07-06T00:00:00Z \
  -ws nowcast -t stations
```

Narrow the run while reviewing — `-so` limits to a single station and `-vs` to specific variables, which turns a long run into a quick one.

For a PR that claims outputs are unchanged, the strongest check is to run both sides and compare:

```bash
# on main
python ./bin/visualization/create_1dplot.py ...   # then stash the output dir

# on the PR branch, same command, then:
diff -r <main_output_dir> <pr_output_dir>
```

Delete generated `.prd` files between runs. Several stages skip work when output already exists, so a second run can "match" simply because it never regenerated anything.

## Checking CI

```bash
gh pr checks 293
gh pr view 293 --json statusCheckRollup
```

Two things worth knowing:

**CI tests the PR merged with `main`; your local run does not.** A PR branched before a change on `main` can pass locally and still fail in CI, because the conflicting code is not in your checkout at all. Trust `gh pr checks`, not a local run, for the merge result.

**A red X is not always a real failure.** During a GitHub Actions incident, jobs can be created but never scheduled, and the run is marked failed after a minute or so with every job still `queued`. If the checks look wrong, confirm the service is healthy before concluding the PR is broken:

```bash
curl -s https://www.githubstatus.com/api/v2/summary.json
```

Also check whether the branch is behind `main`:

```bash
gh pr view 293 --json mergeable,mergeStateStatus
```

`BEHIND` means it needs `main` merged in before it can merge — it does not block you from reviewing. `BLOCKED` usually just means it is waiting on an approving review.

## Linting and pylint

Pre-commit hooks run automatically on commit, but you can run them directly:

```bash
pre-commit run --from-ref origin/main --to-ref HEAD
```

See [Code Development Tips](A.-Code-Development-Tips) for the other ways to invoke it.

The PR checklist asks the author to quote a pylint score above 8. To verify:

```bash
pylint src/ofs_skill/path/to/changed_file.py
```

Compare against `main` for the same file rather than reading the number in isolation — a 7.9 on a file that scored 7.2 before is an improvement, and some long-standing files carry pre-existing structural warnings that a focused PR should not be expected to fix.

## Leaving the review

You can review in the GitHub web UI, or from the terminal:

```bash
gh pr review 293 --comment --body "..."
gh pr review 293 --approve --body "..."
gh pr review 293 --request-changes --body "..."
```

For inline comments on specific lines, the web UI is easier.

Per the reviewer checklist on [the PR template page](B.-Contributing-Code%3A-Pull-Request-Template), **include the commands you actually ran** in your review. That is what makes a review reproducible later, and it is the part most often skipped. Something like:

> Ran `python -m pytest tests/ -q` (1314 passed) and a 1-day cbofs nowcast with `-t stations`; water level plots match main. pylint on the changed file is 8.79 vs 8.60 on main.

If you are unsure about something, say so plainly and ask — "I do not know this area well enough to judge the datum logic, but the tests and the plots look right to me" is a genuinely useful review. It tells the author exactly which parts still need another pair of eyes, which is far more helpful than a silent approval.

## Cleaning up

```bash
cd <back to your main checkout>
git worktree remove ../wt-pr293
git branch -D pr-293
git worktree prune
```

## Gotchas

| Symptom | Cause |
|---|---|
| Changes have no effect | The editable install points at a different directory. Set `PYTHONPATH=$PWD/src`. |
| Coverage failure on a passing subset | The global coverage gate. Add `--no-cov` for partial runs. |
| Pre-commit fails, then passes on retry | `ruff` rewrote files and aborted the commit. Re-stage and commit again. |
| CI red, everything green locally | CI tests the merge with `main`. Check `gh pr checks`, and check for an Actions incident. |
| Second run "matches" suspiciously | Cached outputs were reused. Delete generated `.prd` files between runs. |
| A new test file is not collected | Test files must be named `*_test.py`. |
