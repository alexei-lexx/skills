---
name: format-commit-and-pr
description: "Formats a git commit message, or a pull request or merge request title and description. Use this skill whenever the user is about to commit, create a PR or MR, or update a PR or MR, or asks to draft, improve, or rewrite a commit message, PR title, or PR description - even if they only say 'commit this', 'make a PR', 'open an MR', 'update the PR desc', or give a PR number or URL. Produces text ready to use; does not commit or create or update the PR itself."
---

# format-commit-and-pr

Format a git commit message, or a pull request title and description.

## Diff

For a **commit**:

- If there are **staged files**, use only the staged changes
- If there are **no staged files**, use all modified, added, and untracked files
- Also use other context from the user

For a **pull request**:

- If the user gives a PR number or URL, or the current branch has an open or draft PR, get the PR details and diff
- If there is no open or draft PR, get the diff between the given or current branch and the base branch
- Also use other context from the user

## Focus

Read the diff and find:

- The purpose of the diff
- Specification files in the diff, because they often state the purpose directly
- The type of the diff, such as bug fix, documentation, new feature, or refactor
- The audience of the diff: end users, developers, or both

## Title

The title is the subject line of a commit message, or the title of a pull request.
It describes the diff in one short sentence.

### Prefix

- Start the title with a type in the [Conventional Commits](https://www.conventionalcommits.org) format
- Common types:
  - `fix` for bug fixes
  - `feat` for new features
  - `docs` for documentation only
  - `refactor` for restructured code with the same behavior
- For other types, use the types from Conventional Commits

### Summary

The summary is the part of the title after the prefix.

- Describe what changes for end users, or for developers if end users see no change
- Describe the result, not how it was done

### Style

- Follow the `plain-prose` skill
- If a rule below conflicts with `plain-prose`, the rule below overrides it
- Up to 55 characters or 10 words, including the prefix
- Use imperative mood
- Lowercase except proper nouns and acronyms (API, URL, CDK, AWS, etc.)
- Do not use articles (a, an, the)
- No trailing period

### Examples

- Good: `fix: exclude pending transactions from account balance`
- Bad: `fix: add status filter to getBalance query` - describes how, not the result

- Good: `feat: filter transactions by date range`
- Bad: `Added the ability to filter transactions by date range.` - no prefix, past tense, article, capital letter, period

- Good: `refactor: move balance calculation to separate module`
- Bad: `refactor: clean up balance code` - vague, does not say what changes in the code

## Description

The description is the body of a commit message, or the description of a pull request.
It gives the details needed to understand the context and purpose of the diff.
It tells end users what behavior changes, and tells developers how it was done.

### When to skip

If the commit becomes part of a new or existing pull request:

- Skip the description
- Write only the title

### Style

- Follow the `plain-prose` skill
- If a rule below conflicts with `plain-prose`, the rule below overrides it
- Write each section in prose
- Use bullets only for related scannable items
- Lowercase headings
- Start headings at level 2 (`##`)

### Sections

- **context**
  - Name the part of the user experience that the diff affects
  - State the problem or need of the user
  - If the diff fixes a bug, state its cause
- **before**
  - Describe the current behavior or limitations
  - Give only the most important points
- **after**
  - Describe the new behavior or improvements
  - Give only the most important points
- **implementation**
  - Skip this section in a docs-only diff
  - Summarize the approach and the decisions made
  - Cover these topics if the diff affects them:
    - Architecture
    - API
    - Database
    - Security
    - Breaking changes
  - Give the reasons for the decisions and changes

### Issue

If the diff addresses an issue, put the reference at the end:

- Use the reference format of the issue tracker, for example `#42` or `PROJ-123`
- Use a closing reference, such as `Close #42`, only when the diff fully meets the issue requirements and the system supports it
- Use `Part of <reference>` when the diff meets only part of the issue
- If you are not sure, ask the user which one to use

### Forbidden

- MUST NOT list changed files or low-level implementation details
- MUST NOT mention AI authorship - write on behalf of a human developer

## Output

Return the title and the description in one `markdown` code block, with a blank line between them:

```markdown
<title>

<description>
```
