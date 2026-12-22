---
name: ship-env
description: Finish a dgg environment's work — commit it, open a labelled PR in each repo it changed, wait for CI, merge, and remove the environment (dgg ship). Only the user starts this, by typing /ship-env.
disable-model-invocation: true
argument-hint: "[environment] [dgg ship options]"
---

# Ship a dgg environment

Typing `/ship-env` is the user's request, for this one run, to commit, push, open pull requests, merge them once CI passes, and remove the environment. It covers nothing after this run.

`dgg ship` does the pushing, waiting, merging and teardown. Your part is what needs judgement: the commits and the PR text.

## 1. Find the environment

Use the name in the arguments if there is one, otherwise the environment the session is in (`envs/<name>/`, or a worktree inside it). If neither tells you, run `dgg ls` and ask. Then:

```bash
dgg status <name> --json
```

The `worktrees` list gives each service's path and branch. A worktree with no branch (detached `website`) isn't being changed, so leave it alone.

## 2. Commit

For each worktree on a branch, look at `git status` and `git diff`, and at `git log origin/HEAD..HEAD` for what is already committed.

- Commit uncommitted work in focused commits. Follow the repo's message style (`git log` shows it). Never add Claude or Anthropic attribution: no `Co-Authored-By` trailer, no "Generated with" line.
- Stop and ask if something looks unfinished or unrelated to the feature: debug output, stray files, TODOs the change depends on, half-done edits. Don't commit around it and don't stash it away.
- Don't amend or rebase existing commits.
- If website PHP changed, run `dgg test <name>` (CI only lints) and stop if it fails.

## 3. Open the pull requests

For each repo whose branch has commits that `origin/HEAD` lacks, push it and open a PR, unless one is already open (`gh pr list --head <branch> --state open`):

```bash
git -C <worktree> push -u origin <branch>
cd <worktree> && gh pr create --base <default branch> --head <branch> --label <label> --title "…" --body-file <file>
```

The label comes from the branch prefix: `feat/` → `enhancement`, `fix/` → `bug`, `chore/` → `chore`, `refactor/` → `refactor`, `docs/` → `documentation`, `ci/` → `ci`. Use no other labels.

The title says what changed, in the repo's PR style. The body says what changed and why, how it was checked, and links the sibling PRs when the feature spans several repos. Write each body to a file in the scratchpad rather than inline.

## 4. Run dgg ship

```bash
dgg ship <name> --yes [options the user passed]
```

It can wait up to an hour for CI, so run it with `run_in_background` and wait for the notification instead of polling. It merges nothing unless every PR is green and mergeable, and a rerun resumes where it stopped.

If it refuses because **chat-gui and website both have changes**, don't add `--independent` yourself. Tell the user what it said and ask whether the website change needs the new chat-gui. If it does, the order is `--only chat-gui`, then a chat-gui release, then a `dgg-chat-gui` bump committed in website, then `/ship-env` again.

If CI fails, read the failing check (`gh pr checks <pr> --repo <owner/repo>`, `gh run view <id> --log-failed`) and tell the user what broke. Fix it only if they ask, and then run `dgg ship` again.

## 5. Report

List each PR's URL and whether it merged, and whether the environment was removed or kept, and why. If something stopped it, say where and what's left. Don't merge or delete anything by hand to get around a refusal.
