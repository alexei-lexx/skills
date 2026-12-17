---
name: finish-up
description: "Run final checks, then land the branch, commit, push, and open a pull request after finishing a change. Use whenever the user says they're done, wants to wrap up, finish up, or ship a change, or asks for final checks before committing. Also trigger on phrases like 'I'm done', 'ready to commit', 'wrap this up', or 'finish this off' after code changes."
---

# finish-up

Close out a finished change: check it, branch it right, commit it, push it, open a pull request

## Workflow

### Step 1 - Run final checks

- Search the project for its lint and test commands, then run them
- If any check fails, fix it before moving on
- If you can't fix it, tell the user

### Step 2 - Get on the right branch

- Get the current branch
- **If on main or master**, create and switch to a new branch with a name based on the changes
- **If on any other branch**:
  - Compare the branch name to the actual changes
  - If the branch name no longer fits the changes, ask the user whether to branch off
  - If yes, create the new branch and switch; otherwise stay on the current branch

### Step 3 - Commit

- Stage the relevant changes
- Draft the commit message (use the `format-git-commit` skill if available)
- Commit

### Step 4 - Push

- Push the branch to the remote
- If the branch has no upstream, set it on push

### Step 5 - Open a pull request

- Check whether the branch already has an open pull request
- If it has one, give the user its URL and stop
- **If the branch has one commit**, use its subject as the PR title and its body as the PR description
- **If it has more commits**, draft the title and description (use the `format-github-pr` skill if available)
- Create the pull request
- Give the user the PR URL

## Rules

- MUST NOT mention AI authorship - write on behalf of a human developer
