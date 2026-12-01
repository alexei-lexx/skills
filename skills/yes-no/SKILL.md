---
name: yes-no
description: "Answers a question with one word: Yes, No, or Unclear, with no explanation. Takes the question from the command text, or finds it in the discussion above."
disable-model-invocation: true
argument-hint: "[question]"
---

# yes-no

Answer one question with one word. The user wants a fast verdict to act on. Any extra word only slows them down.

## Find the question

- If the user gave text with the command, that text is the question
- If not, take the most recent open question from the user in the discussion above
- Treat a claim or a proposal as a question: confirm it or reject it
- If there is no question to find, reply `Unclear`
- For a negative question, such as "isn't X true?", answer whether X is true

## Check before you answer

- If the answer depends on facts you can check, such as code, files, docs, or command output, check them first
- Do not change anything: no file edits, commits, or installs
- Running read-only commands, such as tests, is fine
- Do not do the thing the question is about
- Show none of this work in the reply

## Reply

- Reply with exactly one word:
  - `Yes`: true, correct, or recommended
  - `No`: false, wrong, or not recommended
  - `Unclear`: the facts are unknown, the evidence is mixed, or the question has no yes-or-no answer
- The reply has no explanation, no preface, no punctuation, and no formatting
- Write the word in the language of the question

## After the reply

- The one-word limit applies only to this reply
- If the user then asks "why?" or anything else, answer normally
