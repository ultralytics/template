# AGENTS.md

New Ultralytics Python repos are created from this template.

## Core Principles (CRITICAL)

**Less is more. The simplest solution is the best solution.** The action hierarchy for every change: **Delete > Replace > Add**.

1. **Solve at the owner**: Put behavior in the code path that owns or observes it. For fixes, never guard a symptom with a staleness check, initialization flag, skip-first-call branch, or `try/except` around broken logic; relocate the trigger and delete the wrong path. For features, extend the existing owner rather than creating a parallel abstraction.
2. **Search and reuse first**: Search the whole repository before creating a feature, component, helper, workflow, or utility. Reuse or adapt what exists, consolidate in-scope duplication in the shared owner, and delete duplicate paths. Three similar lines beat a helper nobody else calls.
3. **Delete and modify existing code before creating new code**: Bugfixes are net-negative by default unless deletion and relocation are demonstrably impossible. A new file must first prove it cannot fit cleanly in an existing owner.
4. **Keep scope minimal**: Implement only the simplest complete solution. Avoid impossible-state handling, speculative flags, compatibility shims, policy scaffolding, and unrelated cleanup. Tests are out of scope by default — rely on existing coverage and focused validation; only an uncovered, high-risk regression path justifies minimal new test code.
5. **Ship zero-regression, production-ready changes**: Understand what you remove instead of retaining broken code as insurance. Remove unused imports, functions, types, files, and comments; run relevant cleanup checks; and thoroughly debug and validate the changed owner. Do not break existing features or workflows unless the PR intentionally removes them with evidence.

**Review gate:** for every addition, the reviewer decides whether deleting or changing existing code would have fixed the problem instead — if it would, that is a blocking finding. A missing or thin PR description is never itself a finding.

NEVER push to `main`. NEVER force push. Always start work in a new git worktree (`git worktree add`) on a feature branch and open a PR — never edit the primary checkout directly, it may hold in-flight work.

## PR Workflow

After opening a PR:

1. Wait for the automated PR review and auto-format commit from Ultralytics Actions (`format.yml`), then pull and address every finding.
2. Review the full diff in-session against the Core Principles, performance, and the review gate above, then batch the fixes into one commit and push. After each round of bot or human commits, pull and resume the same reviewer on `<last-reviewed-sha>..HEAD` plus anything that delta could have invalidated. Repeat until the local head matches the live head.
3. Hand off or merge only on a clean final pass: one cold full-diff review returning LGTM with no findings, on a head that is still live at merge time.
4. Never fight other commits: Ultralytics Actions pushes auto-format and header commits, and multiple users may work on the same PR. `git pull --rebase` before pushing; never reset or revert commits you did not author.
5. After the PR merges, clean up: remove local worktrees and branches for it, then `git checkout main && git pull`.

## Commands

```bash
uv pip install -e ".[dev]"
python -m pytest tests -v
python -m pytest tests/test_with_pytest.py::test_add_numbers -v # one test
python -m unittest discover tests -v
example-cli-command                                              # CLI entry point
uv pip install ultralytics-actions && ultralytics-actions-format # the bot's Ruff, docstring, Prettier and codespell pass
```

CI (`ci.yml`): Python 3.9/3.13/3.15 on Ubuntu, macOS and Windows; pytest and unittest each run with and without coverage, so tests must pass under both runners. `requires-python = ">=3.9"`: `X | Y` hints need `from __future__ import annotations`.

## Where to look

- `template/__init__.py` → `__version__` (setuptools dynamic version); `template/module1.py` → example code and `main()`, the `example-cli-command` script.
- `tests/` → the same cases in pytest and unittest style.
- `.github/workflows/` → `ci.yml` tests and Codecov; `format.yml` Ultralytics Actions; `publish.yml` tag, release and optional PyPI.

## Conventions

- `__version__` is `MAJOR.MINOR.PATCH`, no suffixes; changing it on `main` makes `publish.yml` tag and release.
- License headers are added by Ultralytics Actions; don't add or revert them by hand.
- Google-style docstrings, line length 120; `format.yml` commits formatting fixes to PRs.
- The package name `template` recurs in `pyproject.toml` (name, scripts, setuptools, coverage `source`), `publish.yml`, the `ci.yml` Codecov flag and test imports; rename all together.

## Pitfalls

- `publish.yml` releases when `__version__` changes in the pushed diff, not by checking PyPI (`template` there is an unrelated package), and its PyPI upload is commented out. Its `check` job deliberately omits the `github.actor` maintainer gate of product repos. Don't flag either.
- pytest `addopts` has `--doctest-modules`: docstring examples in `tests/` run in CI; those in `template/` run only under a bare `pytest`.
