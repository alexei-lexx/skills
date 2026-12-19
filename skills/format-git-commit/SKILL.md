---
name: format-git-commit
description: "Formats a git commit message based on current changes. Use this skill whenever the user is about to commit or asks to draft or suggest a commit message. Produces a well-formatted commit message ready to use; does not run git commit itself."
---

# format-git-commit

Format a git commit message for the current working tree.

## Workflow

### Step 1: Inspect the current state

Run `git status` to understand what's staged vs unstaged.

- If there are **staged files**, focus only on staged changes
- If there are **no staged files**, treat all modified, added, and untracked files as the relevant changes

### Step 2: Gather the diff

- **Staged only**: `git diff --cached`
- **All changes (nothing staged)**: `git diff HEAD` for tracked files; for untracked files, read each one directly to understand its content

### Step 3: Understand the diff

Read the diff and focus on:

- The purpose of the diff
- Specification files in the diff, because they often state the purpose directly
- Whether the diff forms one logical unit or many separate concerns
- The type of the diff, such as bug fix, documentation, new feature, or refactor
- The audience that is affected by the diff: end users or developers

### Step 4: Write the commit message

**Prefix:**

- Start the subject line with a type in the [Conventional Commits](https://www.conventionalcommits.org) format
- Common types:
  - `fix` for bug fixes
  - `feat` for new features
  - `docs` for documentation only
  - `refactor` for restructured code with the same behavior
- For other types, use the options from Conventional Commits

**Subject line:**

- Describe what changes for end users, or for developers if end users see no change
- Describe the result, not how it was done
- Avoid vague verbs like "update" or "change" without saying what changes
- Use imperative mood
- Do not use articles (a, an, the)
- Length: up to 55 characters or 10 words, including the prefix
- Lowercase except proper nouns and acronyms (API, URL, CDK, AWS, etc.)
- No trailing period
- Put code elements and file names in backticks, for example `myVar`, `MyClass`, `a > b`, `config.json`

**Body (optional):**

- Add a body when the subject line cannot name all the changes within 55 characters
- List the effect for end users first, then for developers
- Separate subject from body with a blank line
- Use bullet points; no blank lines between them
- Use normal text casing for bullet items (capitalize sentences, proper nouns, etc.)
- Use active voice
- Put code elements and file names in backticks, for example `myVar`, `MyClass`, `a > b`, `config.json`

- MUST NOT list changed files or low-level implementation details
- MUST NOT mention AI authorship - write on behalf of a human developer

**Examples:**

```
feat: add account creation modal
```

```
feat: add delete account feature

- Add delete button to account list
- Confirm deletion with modal
- Add `deleteAccount` GraphQL mutation
- Soft-delete accounts to keep transaction history
```

```
fix: exclude pending transactions from account balance

- Show pending transactions in separate list
- Add `status` filter to `getBalance` query
```

### Step 5: Present the result

- Output the formatted commit message in a code block
