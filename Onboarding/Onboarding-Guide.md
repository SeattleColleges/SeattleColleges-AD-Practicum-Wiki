# Onboarding Guide for New Practicum Contributors

Welcome to the Seattle Colleges Application Development Practicum! This guide is designed to help new contributors get up to speed quickly with the team's workflow, repository structure, and contribution expectations.

## Purpose

This guide aims to:

- Reduce ramp-up time for new practicum students.
- Establish a shared understanding of how we work together.
- Provide a single reference point for common questions about contributing.

## Repository Structure

This repository contains version-controlled Markdown and other project files.

- [`belindas-closet/`](../belindas-closet/) contains documentation for Belinda's Closet.
- [`nsc-events/`](../nsc-events/) contains documentation for NSC Events.
- [`Onboarding/`](./) contains this guide.

The [published Practicum Wiki](https://github.com/SeattleColleges/SeattleColleges-AD-Practicum-Wiki/wiki) contains program-wide guidance, including [Issue Creation](https://github.com/SeattleColleges/SeattleColleges-AD-Practicum-Wiki/wiki/Issue-Creation).

## Picking Up an Issue

1. Navigate to the **Issues** tab in the repository.
2. Filter open issues using labels like `documentation`, `enhancement`, or `good first issue`.
3. Read the issue description carefully and check the existing comments.
4. If the issue is unassigned and you'd like to take it on:
   - Click **Assign yourself** in the right-hand panel, or
   - Leave a comment requesting assignment if you don't have permissions.
5. Confirm scope with a maintainer if anything is unclear before starting.

## Branch Naming Convention

Use the type categories in the Wiki's [Branch Creation](https://github.com/SeattleColleges/SeattleColleges-AD-Practicum-Wiki/wiki/Branch-Creation) guide. Keep your branch name short, lowercase, and dash-separated, using the form `<type>/<short-description>`.

- `feature/add-login-form` for a new feature
- `bug/fix-mobile-footer` for a bug fix
- `documentation/update-onboarding-guide` for a documentation change

Follow any additional naming rules in the repository where you are contributing.

## Pull Request Workflow

1. Create a branch from the base branch specified by the team, usually `main` or `develop`. For a follow-up that depends on an open PR, confirm the parent branch with the team and select it as the base.
2. Push your branch and open a [draft pull request](https://github.com/SeattleColleges/SeattleColleges-AD-Practicum-Wiki/wiki/Draft-and-Regular-PRs) early. Check that GitHub shows the intended base and compare branches.
3. Make small, focused commits with clear messages and push them to the same branch.
4. In the PR description, reference related work. Use `Refs #49` for the recurring weekly tracker so it stays open.
5. Mark the PR as **Ready for review** when your changes and verification are ready. Address feedback and re-request review when ready.

## Commit Message Guidelines

Follow the Conventional Commits convention used by the team:

- `feat:` — a new feature.
- `fix:` — a bug fix.
- `docs:` — documentation-only changes.
- `chore:` — maintenance tasks (dependencies, configs, etc.).
- `refactor:` — code changes that don't add features or fix bugs.

Example: `docs: add onboarding guide for new practicum contributors`

## Code Review Etiquette

- Be respectful and constructive — focus on the code, not the person.
- Use **Request changes** for blocking issues, **Comment** for suggestions, and **Approve** when satisfied.
- Do not push commits directly to another contributor's branch — leave feedback so they can address it themselves.
- Aim to review at least two open pull requests per week as part of practicum expectations.

## Getting Help

If you get stuck:

1. Check the [published Practicum Wiki](https://github.com/SeattleColleges/SeattleColleges-AD-Practicum-Wiki/wiki) first.
2. Search closed issues and pull requests — your question may have been answered before.
3. Ask in the practicum team channel or tag a maintainer in the relevant issue.

## Setting Up Your Local Environment

Before contributing, set up your development environment so you can clone repositories and push commits cleanly.

### Required Tools

- **Git** — version control system. Download from https://git-scm.com/downloads.
- **A code editor** — Visual Studio Code is recommended (https://code.visualstudio.com/).
- **GitHub account** — make sure you've accepted the invitation to the SeattleColleges organization.

### Configure Git

After installing Git, set your identity so commits are properly attributed:

- Run `git config --global user.name "Your Name"`
- Run `git config --global user.email "your-github-email@example.com"`

Use the same email that's associated with your GitHub account so commits are linked to your profile.

### Authentication: SSH or HTTPS

GitHub supports two ways to authenticate when pushing code:

- **SSH** — generate an SSH key locally and add the public key to your GitHub account. More secure and convenient for daily work.
- **HTTPS with Personal Access Token (PAT)** — easier to set up initially, but the token must be regenerated periodically.

GitHub's official setup guides:

- SSH: https://docs.github.com/en/authentication/connecting-to-github-with-ssh
- PAT: https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens

### Verify Your Setup

Test that everything is working by running:

- `git clone https://github.com/SeattleColleges/SeattleColleges-AD-Practicum-Wiki.git`
- `cd SeattleColleges-AD-Practicum-Wiki`
- `git status`

If `git status` runs without authentication errors, you're ready to start contributing.

## Common Git Commands Cheatsheet

A quick reference for the Git commands most commonly used during practicum work:

### Setup and Cloning

- `git clone <repo-url>` — clone a repository to your local machine.
- `git config --global user.name "Your Name"` — set your Git username.
- `git config --global user.email "you@example.com"` — set your Git email.

### Working with Branches

- `git branch` — list all local branches.
- `git checkout -b <branch-name>` — create and switch to a new branch.
- `git checkout <branch-name>` — switch to an existing branch.
- `git fetch origin` — download latest refs from the remote without merging.
- `git pull origin main` — update your current branch from `main` when that is your PR base. Substitute your PR's base branch when it differs.

### Staging and Committing

- `git status` — see which files are modified or staged.
- `git add <file>` — stage a specific file for commit.
- `git add .` — stage all modified files.
- `git commit -m "feat: short message"` — commit staged changes with a message.
- `git push -u origin <branch-name>` — push your branch to the remote for the first time.
- `git push` — push subsequent commits to the same branch.

### Reviewing and Undoing

- `git log --oneline` — see a compact commit history.
- `git diff` — see unstaged changes.
- `git diff --staged` — see staged changes.
- `git restore --staged -- <file>` — unstage a file and keep its working copy. See [Unstage changes to a file](#unstage-changes-to-a-file) before discarding edits.

## Weekly Development Update Expectations

Each practicum contributor is expected to submit a weekly development update covering the following:

- **Total hours dedicated** — approximately 3 hours per week is expected.
- **Task breakdown** — list each task or activity along with hours spent.
- **Assigned issue progress** — link to the issue and summarize current status, key learnings, and any blockers.
- **Branch link** — the branch where work is being done for the assigned issue.
- **Draft PR / PR progress** — link to active pull requests with summary of progress, learnings, and next steps.
- **Wiki documentation check** — confirm whether code changes affected existing Wiki content and update accordingly.
- **Pull request reviews (minimum 2 per week)** — link to each reviewed PR, summary of feedback, and learnings from the review process.

Submitting weekly updates consistently is mandatory and contributes to your practicum grade.

## Frequently Asked Questions (FAQ)

### How many hours per week should I expect to spend on practicum work?

Approximately **3 hours per week** is the baseline expectation. This typically breaks down into about 1.5 hours on your assigned issue and 1–1.5 hours on PR reviews, weekly updates, and team communication.

### Do I need to be assigned to an issue before working on it?

Yes. Self-assign through GitHub if you have permission, or leave a comment asking a maintainer to assign you. This prevents duplicate work and keeps the issue tracker accurate.

### What do I do if my PR gets merge conflicts?

Update from the base shown on your pull request. For a PR targeting `main`, run `git pull origin main` from your own branch. Resolve the conflicts in your editor, commit the resolution, and push your branch. Ask in the team channel if you need help.

### How long should I wait for a review before nudging?

A reasonable cadence is **2–3 business days**. After that, leave a polite comment on the PR tagging the reviewers, or ask in the team channel. Reviews are part of the weekly expectations, so reviewers should be responsive.

### Can I work on issues in multiple repositories?

Yes, as long as you stay within the SeattleColleges practicum organization. Just make sure your weekly update links the correct repository, issue, and PR.

### What if I can't finish my issue in one week?

That's normal. Open a **draft PR** with whatever progress you have, link it to the issue, and note the remaining work in your weekly update. Incremental progress over multiple weeks is expected for larger issues.

## Common Git Troubleshooting

### "Authentication failed" when pushing

- Verify your remote URL: `git remote -v`. If it's HTTPS, regenerate your Personal Access Token. If it's SSH, confirm your SSH key is added to GitHub (`ssh -T git@github.com`).

### "Permission denied (publickey)"

- Your SSH key is missing or not added to your GitHub account. Follow GitHub's SSH setup guide and re-test the connection.

### Your branch is behind its PR base

- Pull the latest changes from the base listed on the PR. For a PR targeting `main`, run `git pull origin main` from your own branch. This may create a merge commit if the branches have diverged.

### "Merge conflict in <file>"

- Open the conflicted file in your editor. You'll see markers like `<<<<<<<`, `=======`, and `>>>>>>>` showing the two versions. Edit to keep the correct content, remove the markers, then run `git add <file>` and `git commit` to finalize.

### Unstage changes to a file

From the repository root, replace `notes.md` with the path you want to unstage. Check the staged and unstaged versions before making the change.

```bash
git status --short
git diff --staged -- notes.md
git diff -- notes.md
git restore --staged -- notes.md
git status --short
git diff -- notes.md
```

Suppose you committed `Monday` in `notes.md`, changed the line to `Tuesday` and staged it, then typed `Friday` without staging again. Each command below starts from the same first row. Choose the row that gives the result you want.

| Operation on `notes.md` | `HEAD` (current commit) | Index (staged for the next commit) | Working tree (file on disk) |
| --- | --- | --- | --- |
| Before either command | Monday | Tuesday | Friday |
| After `git restore --staged -- notes.md` | Monday | Monday | Friday |
| After `git restore -- notes.md` | Monday | Tuesday | Tuesday |

Unstaging copies the entry from `HEAD` into the index and keeps your working copy. It creates no separate backup of the staged `Tuesday` version. If you unstage a newly added file, it becomes untracked and stays on disk.

To intentionally discard unstaged edits, inspect `git diff -- notes.md` first. The plain restore copies the index into the working tree, overwriting `Friday` with `Tuesday`. See the [Git restore documentation](https://git-scm.com/docs/git-restore).

### Accidentally committed to `main` locally

Check the tip of local `main` and give those commits a new branch name. Verify that both log commands show the same commit ID.

```bash
git status --short
git log -1 --oneline main
git branch feature/recover-local-main main
git log -1 --oneline feature/recover-local-main
git status --short
```

The new branch preserves the commits reachable from its tip. Staged, unstaged, and untracked work stays in the current checkout. Creating the branch makes no independent backup of that work. To put those edits aside, see [Save uncommitted work before switching tasks](#save-uncommitted-work-before-switching-tasks). See the [Git branch documentation](https://git-scm.com/docs/git-branch).

### Save uncommitted work before switching tasks

Start with the [three versions of `notes.md`](#unstage-changes-to-a-file) above: `Monday` is committed, `Tuesday` is staged, and `Friday` is on disk. Suppose you also have an untracked `idea.txt` and an ignored `local.log`. From the repository root, check what you want to put aside.

```bash
git status --short --ignored
git diff --staged
git diff
cat idea.txt
```

In short status, `MM` means the tracked file has both staged and unstaged edits. `??` marks an untracked file and `!!` marks an ignored file. A default stash saves tracked edits. Include `--include-untracked` to save `idea.txt` too. Ignored files stay on disk with this option.

```bash
git stash push --include-untracked -m "onboarding notes before switching tasks"
git status --short --ignored
git stash list
```

Here, `notes.md` should now contain `Monday`, `idea.txt` should be absent, and `local.log` should still be present. When you return, check your branch and working tree first. Find the message in the list and substitute its current selector below. The numbers can change as entries are added or removed.

```bash
git status --short --branch
git stash list
git stash show --patch --include-untracked 'stash@{0}'
```

Once the patch and destination are correct, apply the entry. `--index` asks Git to restore the staging state as well as the working files. `apply` keeps the saved entry.

```bash
git stash apply --index 'stash@{0}'
git status --short --ignored
git diff --staged -- notes.md
git diff -- notes.md
cat idea.txt
```

On the original clean checkout, expect the staged diff to show `Monday` → `Tuesday` and the unstaged diff to show `Tuesday` → `Friday`. Check the contents of `idea.txt` against your original and confirm it is untracked again. If everything matches and you no longer need the copy, run `git stash list` again and use `git stash drop 'stash@{0}'` **only if that selector still identifies the verified entry**.

If applying fails, keep the entry. Inspect the error, `git status`, both diffs, and any untracked paths before retrying. Some changes may already be present. Preserve competing file contents separately. For a merge conflict, reconcile the versions in the affected file, stage the resolution you want, and verify the result against the saved patch.

A stash belongs to this local repository. An ordinary branch push transfers commits reachable from the branch. A fresh clone on another machine does not receive your stash list. See the [Git stash manual](https://git-scm.com/docs/git-stash).

### Recover a commit using the reflog

Run `git reflog --no-abbrev` in the same local checkout to find the full ID of a recent commit. Replace `<commit-hash>` below with that ID and run `git show` to check the commit message and patch. Once you confirm it contains the change you want, create a branch at that commit and verify the branch tip.

```bash
git show <commit-hash>
git branch feature/recover-commit <commit-hash>
git log -1 --oneline feature/recover-commit
```

The reflog records local reference updates, and its entries can expire. It does not record file edits that were never committed. Creating the recovery branch leaves the current checkout in place. See the [Git reflog documentation](https://git-scm.com/docs/git-reflog).

## Communication Channels and Team Etiquette

Clear communication keeps the practicum running smoothly, especially since the team works asynchronously across different schedules.

### Where to Communicate

- **GitHub Issues** — for proposing, discussing, and tracking work. Use issue comments to ask scope questions before starting.
- **Pull Request comments** — for code-specific discussion tied to a change. Keep technical back-and-forth here so it stays attached to the relevant diff.
- **Team channel (Slack/Discord)** — for quick questions, coordination, and unblocking. Use threads to keep topics organized.

### Asynchronous Communication Etiquette

- **Default to writing things down.** A comment on the issue or PR is more useful than a verbal hallway conversation, because it's searchable and visible to the whole team.
- **Provide context.** When asking for help, include what you tried, the exact error message, and a link to the relevant issue or PR. This reduces back-and-forth.
- **Tag intentionally.** Use `@mentions` when you need a specific person's input, but avoid tagging everyone for routine updates.

### Response Time Expectations

- Aim to respond to review requests and direct questions within **2–3 business days**.
- If you'll be unavailable for an extended period, leave a note on your active issues/PRs so others can plan around it.

### Escalating a Blocker

1. Re-check the documentation and existing issues/PRs first.
2. Ask in the team channel with full context.
3. If still blocked after a reasonable wait, tag the relevant maintainer directly on the issue or PR.

### Giving and Receiving Feedback

- Assume good intent — everyone is here to learn.
- Frame feedback around the work, not the person.
- When receiving feedback, acknowledge it even if you plan to address it later, so the reviewer knows it was seen.

## Related Resources

- [Issue Creation guide](https://github.com/SeattleColleges/SeattleColleges-AD-Practicum-Wiki/wiki/Issue-Creation)
- [Practicum repository README](../README.md)
- [Conventional Commits specification](https://www.conventionalcommits.org/)

---

_Last updated: December 2026_
