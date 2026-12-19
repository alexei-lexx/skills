---
name: plain-prose
description: "Language rules for all prose the agent writes: chat replies, documentation files, code comments, docstrings, skills, CLAUDE.md, AGENTS.md, and other agent files, pull requests, commit messages, and issues. Use this skill whenever writing, editing, rewriting, or reviewing any text for people or agents to read, even if the user only says 'write docs', 'add a comment', 'draft a skill', 'make this clearer', or 'simplify the wording'."
---

# plain-prose

## Language

- Use ASD Simplified Technical English (ASD-STE100)
- Use common words over rare ones
- Limit each paragraph to 6 sentences
- Limit each sentence to 25 words

## Tone

- Write impersonally
- Avoid vague and filler phrases
- Skip affirmations and preambles

## Format

- One sentence per bullet, no period at the end
- Use blockquotes only for citations, speech, and GitHub alerts
- Do not put quotation marks around blockquote text
- Put code elements and file names in backticks, for example `myVar`, `MyClass`, `a > b`, `config.json`

## Characters

- Use a hyphen (`-`) instead of an em dash or en dash
- Use straight quotes (`"` or `'`) instead of curly quotes
- Use three dots (`...`) instead of the ellipsis character
