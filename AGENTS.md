# AGENTS.md

Instructions for an AI agent that reads or edits this repository.

This repository is the source of truth for TASKS.md, an open Markdown format for the build ledger that a coding agent keeps. [SPEC.md](./SPEC.md) is the normative text, version 1.0 draft. Every other file explains the format or applies it.

To use the format in another repository, do not edit this one. Fetch https://raw.githubusercontent.com/taskade/tasks.md/main/SPEC.md, then follow [How an agent uses this](./README.md#how-an-agent-uses-this) in the README.

## Primary sources

- The format: `SPEC.md`. If another file disagrees with it, `SPEC.md` is right.
- The skill: `skills/tasks-md/SKILL.md`. A condensed copy of the spec is in `skills/tasks-md/references/spec.md`.
- The examples: `EXAMPLES/`, three complete ledgers.
- Facts about the reference implementation, in `REFERENCE.md` and in the README: https://www.taskade.com/llms.txt and https://www.taskade.com/docs/llms.txt. Take each fact from the live page on the day of the edit.

## Rules for an edit

- Read [CONTRIBUTING.md](./CONTRIBUTING.md) and [GOVERNANCE.md](./GOVERNANCE.md) before you edit a file.
- A change to the section list, the `States:` line or the stamp grammar is a new major version. Do not make one in a pull request that changes prose only.
- When you change `SPEC.md`, change `skills/tasks-md/` where the reader needs it, and keep each file in `EXAMPLES/` in format.
- Write plain, short sentences, with one rule per sentence where possible. Use "must" for a rule and "can" for an option. Do not use "should".
- Use hyphens, not dashes.
- Make no claim about efficacy. The spec describes a shape, not a measured effect.
- Keep vendor names out of the text, except in the parts of the README about the reference implementation and in the list "Who uses TASKS.md". `REFERENCE.md` describes one implementation and is not normative.
- Never put a credential value in a file.
- Write the commit subject in the form of the history, for example `README: Say what changed`.
