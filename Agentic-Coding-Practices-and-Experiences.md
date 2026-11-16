# Agentic Coding: Practices and Experiences

This page collects practices, experiences and tools for developing cloe-org software with AI coding assistants (Claude Code, OpenCode, Codex, Copilot, Cursor, Gemini CLI, ...). It is a **collaborative, living page**: please add your own experiences, tools that worked (or did not), and disagreements. Short, concrete additions are the most useful.

The page started from the discussion in [cloelib#682 "Include AGENTS.md in the repository"](https://github.com/cloe-org/cloelib/issues/682) and the resulting [cloelib PR #707](https://github.com/cloe-org/cloelib/pull/707).

> Status: the cloelib `AGENTS.md`, PR-template items and `PR Description` check described below are **proposed in PR #707** and not yet merged. Update this note once they are.

## Contents

- [Why this matters for us](#why-this-matters-for-us)
- [Summary of the discussion in cloelib#682](#summary-of-the-discussion-in-cloelib682)
- [Principles](#principles)
- [AGENTS.md in cloe-org repositories](#agentsmd-in-cloe-org-repositories)
- [The PR template and the PR Description check](#the-pr-template-and-the-pr-description-check)
- [A practical workflow](#a-practical-workflow)
- [Reviewing AI-assisted pull requests](#reviewing-ai-assisted-pull-requests)
- [Optional tools and personal setups](#optional-tools-and-personal-setups)
- [Further reading](#further-reading)
- [Experiences (add yours)](#experiences-add-yours)

## Why this matters for us

CLOE code is research software: it is maintained by a small group, used by downstream packages (`cosmolib`, `cloelike`, `cloerun`) and by science analyses, and it has to stay understandable for years. AI assistants can make us much faster, but they also make it easy to submit large changes that nobody fully understands. The goal is to keep the speed while keeping the code **readable, reviewable and owned by humans**.

## Summary of the discussion in cloelib#682

The issue (opened by @gcanasherrera) asked for a root `AGENTS.md` in cloelib with project overview, setup, checks, conventions and workflow rules, and for it to be mentioned in `CONTRIBUTING.md` and the PR template.

Concerns raised by @raphkou:

- Generated code can be efficient but **hard to follow**: niche functions and Python tricks produce compact code that is difficult to understand line by line, file by file and across files. A few extra lines are often worth it if they make the code clearer without hurting performance. Otherwise the code risks becoming a black box.
- Agents tend to **rewrite large parts of the code** when a minimal change would suffice. This makes reviews much harder and makes the code evolve so fast that even maintainers lose a deep understanding of it.
- Agents tend to write **very long docstrings**, where the actually useful comments get lost.
- Question: how do we make sure contributors **review, understand and agree** with the LLM-generated code they push? Suggestions: require the PR description to explain the changes in the author's own words, and add an "I have reviewed and understand every line in this PR" checkbox.

Replies and additions by @santiagocasas:

- Skills such as [Desloppify](https://github.com/peteromallet/desloppify) target exactly these problems (duplication, reinventing the wheel, unusual patterns, verbose docstrings). Skills are just context, so we can take inspiration from them for `AGENTS.md` instructions instead of requiring the tool.
- Add the ownership statement to the PR checklist **and** to `AGENTS.md`, so the agent itself reminds the human.
- Avoid automated pushes by bots/agents. Commits and pushes should be done by the human.
- Personal traceability tools such as [ARA](https://github.com/ARA-Labs/Agent-Native-Research-Artifact) (research manager) can record every decision of human and agent; this is a personal choice and cannot be enforced.
- Best practices on agentic coding belong in a wiki (this page) that everybody can complement, rather than in `AGENTS.md`.

## Principles

1. **The human is responsible.** Whoever opens the PR must understand every changed line, be able to explain it, and answer review questions without asking the agent.
2. **Explain in your own words.** The PR summary is written (or at least rewritten) by the human, describing what changes and why.
3. **Be transparent.** Say whether and how AI was used. Using AI is fine; hiding it is not.
4. **Readable over clever.** Prefer clear code that a maintainer can follow over compact or niche constructs.
5. **Minimal diffs.** Change only what the task needs. No unrequested refactors, renames, reformatting or file reorganisations. One issue, one branch, one focused PR.
6. **Concise docstrings and comments.** Parameters, returns, units; comments only where they add information.
7. **Honest verification.** Report which tests and checks were actually run, and which were not (e.g. heavy backends not installed). Never present unrun checks as passing. GitHub CI is the final authority.
8. **Humans commit and push.** Agents may propose commands, but the human stages, commits and pushes.
9. **No stray files.** No `NOTES.md`, `PLAN.md`, `SUMMARY.md`, scratch scripts, data files or binaries in commits.
10. **Discuss design first.** API or design changes beyond the issue go to the maintainers (@cloe-org/cloe-maintainers) before code is written.

## AGENTS.md in cloe-org repositories

[`AGENTS.md`](https://agents.md/) is an open, tool-independent format: a Markdown file at the repository root that coding agents read automatically (Codex, OpenCode, Cursor, Copilot, Gemini CLI, Aider, ...). Some tools use their own file name (e.g. `CLAUDE.md`); a pointer or symlink to `AGENTS.md` can be added if needed.

What we learnt from the [references](#further-reading) and applied in cloelib:

- **Keep it short** (cloelib's is about 60 lines). Only include what changes the agent's behaviour; agents follow what is written, and long files cost tokens and attention.
- **Link instead of duplicating** `README.md`, `CONTRIBUTING.md`, `docs/installation.md`, `docs/code_structure/`. Avoid directory listings and generic codebase overviews; point to where to look first.
- **Exact commands**, e.g. `pre-commit run --all-files`, `ty check` (and what it covers), targeted `python -m pytest tests/test_<file>.py`.
- **Validation that scales with the change**: run targeted tests, and **ask before running slow or heavy-backend tests** (CAMB, CLASS, emulators) or the full suite.
- **Boundaries** that linters cannot enforce: JAX compatibility (no side effects or in-place mutation in traced code), units and defaults never changed silently, minimal diffs, no stray files, never commit/push unless asked, never tick the PR-template attestation boxes for the human.
- **Do not restate code style** that `ruff` and `prettier` already enforce. Rules that can be enforced mechanically belong in tooling (pre-commit, CI), not in `AGENTS.md`.
- **Maintainers own the file.** Agents are told not to edit it; if it looks outdated, contributors report it in the PR or an issue.
- It is **advisory, not a security boundary**: an agent (or human) can ignore it. Real enforcement comes from CI, required checks and review.

Evidence on how much these files help is mixed: some studies report efficiency gains, others (e.g. [Gloaguen et al., arXiv:2602.11988](https://arxiv.org/abs/2602.11988)) find no significant gain in task success and extra cost, with human-written files doing better than LLM-generated ones. A short, human-curated file seems to be the safe choice.

## The PR template and the PR Description check

Proposed for cloelib in PR #707 (can be reused in other repositories):

- A new **AI Assistance** section in the PR template: was AI used, and if yes, briefly how (e.g. "first draft of the function and tests written with Claude Code, reviewed and simplified by me"). If not, write "None.".
- Two new developer checkboxes:
  - _I have reviewed and understand every change in this PR, take responsibility for it, and have explained in my own words in the Summary above what it does._
  - _I have filled in the AI Assistance section above._
- A **`PR Description`** GitHub Actions check (`.github/workflows/pr-description.yml` + `.github/scripts/check_pr_description.py`) that fails if the Summary or AI Assistance sections are empty or the two boxes are not ticked, and lists what is missing. Bot PRs (All Contributors, dependabot) are skipped.

Practical notes:

- The check reruns when the PR description is edited. It reads the **live** description through the GitHub API (not the event payload), so "Re-run jobs" always checks the current text.
- A check only blocks merging if maintainers add **`Check PR description`** as a required status check in the `main` branch ruleset (Settings → Rules → Rulesets). This is a maintainer decision.
- The check verifies that the items are present, not that the author genuinely understands the code. That part is the reviewer's job.

## A practical workflow

What has worked well so far (adapt to your tools):

1. **Start from an issue.** Read the issue, related PRs and docs; let the agent summarise what it found before it writes code.
2. **Work in a separate worktree per issue/PR**, next to the main clone, so several tasks do not interfere:

   ```bash
   git -C cloelib fetch origin
   git -C cloelib worktree add -b 123-short-name ../cloelib-issue-123 origin/main
   ```

3. **Ask for a plan first** (many tools have a read-only "plan" mode), agree on it, then let the agent implement.
4. **Validate locally** in the shared environment (`cloe-org-env`): `pre-commit run --all-files --show-diff-on-failure` and the affected tests. Note what could not be validated.
5. **Read the full diff yourself** (`git diff`, `git diff origin/main...HEAD`). Ask the agent to explain anything you do not understand, and simplify what you cannot explain.
6. **Commit and push yourself**, staging named files only (no `git add .`). PR title `gh-<issue>: <description>`.
7. **Fill in the PR template yourself**, including the AI Assistance section and the ownership checkbox.
8. **Watch CI** (`gh pr checks <N> --watch`) and treat it as the final authority.
9. **After merge**, delete the branch and remove the worktree (`git worktree remove ../cloelib-issue-123`).

Useful instructions to give your agent (in your personal configuration, not in the repository):

- "Never run `git push`. Only stage or commit when I explicitly ask, and show me what will be committed."
- "Make the minimal change needed; do not refactor or reformat unrelated code."
- "Tell me exactly which tests you ran and which you did not."
- "If you are not sure, say so and investigate instead of guessing."

## Reviewing AI-assisted pull requests

- Check that the summary is specific and matches the diff. A generic, verbose summary is a warning sign.
- Look at the **size of the diff** relative to the task. Ask for unrelated changes to be split out or reverted.
- Ask questions about non-obvious lines ("why is this needed?"). The author should be able to answer without the agent.
- Watch for typical agent patterns: duplicated helpers instead of existing utilities, defensive code for impossible cases, broad `try/except`, over-long docstrings, silently changed defaults or units, tests that only test mocks.
- Verify that tests actually exercise the new behaviour and use explicit tolerances.
- Follow the reviewer checklist in the PR template; phrase comments as questions and use suggested changes for small fixes.

## Optional tools and personal setups

These are personal choices, not requirements:

- **[Desloppify](https://github.com/peteromallet/desloppify)**: codebase health scanner / agent skill targeting duplication, dead code and "AI slop"; also has a GitHub Action. Useful as inspiration for instructions.
- **[ARA, Agent-Native Research Artifact](https://github.com/ARA-Labs/Agent-Native-Research-Artifact)**: its research manager records decisions of the human and the agent, experiments and code changes into YAML files (e.g. tracked on a separate branch), for research traceability.
- **Agent skills / custom instructions**: reusable instructions for recurring tasks (e.g. a PR-review workflow: worktree per PR, rebase onto main, local validation, CI check, squash-merge message, cleanup). Keep personal paths and preferences in your own configuration, not in the repository.
- **[`gh` CLI](https://cli.github.com/)**: lets the agent (and you) read issues, PRs, CI runs and logs from the terminal. See also [Testing GitHub Actions Locally with gh and act](https://github.com/cloe-org/cloe-org-environments/wiki/Testing-GitHub-Actions-Locally-with-gh-and-act).

## Further reading

- [AGENTS.md: the open format](https://agents.md/) (now stewarded by the Agentic AI Foundation).
- [Writing an effective AGENTS.md](https://aaif.io/blog/writing-an-effective-agents-md) (AAIF): include only repository knowledge that changes agent behaviour, precise commands, validation that scales with the change, boundaries, link instead of duplicating, move enforceable rules into tooling; summarises the mixed evidence.
- [Writing a Good AGENTS.md](https://www.philschmid.de/writing-good-agents) (Philipp Schmid): less is more, no directory listings or style rules a linter enforces, progressive disclosure, pointers over copies.
- [How to write a great AGENTS.md: lessons from over 2,500 repositories](https://github.blog/ai-and-ml/github-copilot/how-to-write-a-great-agents-md-lessons-from-over-2500-repositories/) (GitHub blog): put commands early, give concrete examples, define always / ask-first / never boundaries, be specific about the stack.
- [Gloaguen et al., arXiv:2602.11988](https://arxiv.org/abs/2602.11988): empirical study of context files for coding agents.

## Experiences (add yours)

Add a short entry: who, which tool, what worked, what did not.

- **@santiagocasas** (OpenCode / Claude): agents forbidden to push; commits and pushes done manually. One worktree per issue/PR works well with agents. Asking the agent to report what it did _not_ verify catches overconfident claims; agents sometimes state guesses as facts, so ask for evidence (file and line, command output). Used ARA's research manager for personal traceability on a side project.
- _Your entry here._
