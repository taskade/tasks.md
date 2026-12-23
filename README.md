<p align="center">
  <img src="./assets/social-preview.png" alt="TASKS.md" width="640">
</p>

<h1 align="center">TASKS.md</h1>

<p align="center">
  <a href="./SPEC.md">Spec</a> ·
  <a href="./EXAMPLES/">Examples</a> ·
  <a href="./skills/tasks-md/assets/TASKS.md.template">Template</a> ·
  <a href="./skills/tasks-md/">Skill</a> ·
  <a href="./PHILOSOPHY.md">Philosophy</a> ·
  <a href="./REFERENCE.md">Reference implementation</a>
</p>

<p align="center">
  <sub>Version 1.0 draft · <a href="https://raw.githubusercontent.com/taskade/tasks.md/main/SPEC.md">Raw spec for an agent to fetch</a> · <a href="#how-an-agent-uses-this">How an agent uses this</a></sub><br>
  <sub>From <a href="https://www.taskade.com">Taskade</a>, and the format does not need Taskade. To try Taskade, tell your agent: <code>Set up Taskade for me. Read and follow https://www.taskade.com/SKILL.md</code> · <a href="#taskade">MCP server, skills and docs</a></sub><br>
  <sub>A task queue with the same file name is a separate project, <a href="https://github.com/tasksmd/tasks.md">tasksmd/tasks.md</a> · <a href="#how-tasksmd-relates-to-other-agent-files">How the two relate</a></sub>
</p>

**TASKS.md is an open Markdown format for the build ledger that a coding agent keeps: what was asked, what was decided, and what was built, with evidence.**

```
npx skills add taskade/tasks.md
```

Start with that one command. It installs the skill, and your agent keeps the ledger from then on. To start without the skill, [copy the template](#add-it-to-your-repository). The rules are in [SPEC.md](./SPEC.md). A ledger looks like this:

```markdown
# TASKS.md

## Requirements [2/3]

  States: OPEN | BUILT(!evidence) DEFAULTED(@the default you chose) DECLARED(@what only the user can supply)
  - Contact form files an inquiry: BUILT - sent a test message from /contact, a new row appeared in Inquiries - closed 2026-08-20 14:09 UTC
  - Email me on each new inquiry: DEFAULTED - @alerts go to your account address for now - closed 2026-08-20 14:12 UTC
  - Monthly gallery refresh: OPEN

## Done

2026-08-20 14:12 UTC - Contact form and alert shipped
  - What changed: added pages/Contact.tsx, the Inquiries table and the job "New inquiry alert".
  - Where it lives: commit 3f2c1a9. The alert job reads the Email field of Inquiries.
  - Next: build the monthly gallery refresh.

## Knowledge

2026-08-20 14:09 UTC - Data decisions
  - Inquiries.email is an email field, so the alert job can read it as an address.
```

The agent filed three clauses before it built. Two are settled, each with its proof. One is still open, in plain sight. The next session, or the next agent, starts here.

## Add it to your repository

Install the skill. Your agent then creates the file and keeps it:

```
npx skills add taskade/tasks.md
```

Or copy the template to the root of your repository:

```
curl -fsSL https://raw.githubusercontent.com/taskade/tasks.md/main/skills/tasks-md/assets/TASKS.md.template -o TASKS.md
```

If your agent does not load skills, add one line to your `AGENTS.md`: `Keep the build ledger in TASKS.md. The format is at https://github.com/taskade/tasks.md`

## How an agent uses this

An agent needs no install. It fetches plain text. Each URL follows the `main` branch.

| What | URL |
|---|---|
| The spec, version 1.0 draft | `https://raw.githubusercontent.com/taskade/tasks.md/main/SPEC.md` |
| The skill, with the procedure step by step | `https://raw.githubusercontent.com/taskade/tasks.md/main/skills/tasks-md/SKILL.md` |
| The seed file | `https://raw.githubusercontent.com/taskade/tasks.md/main/skills/tasks-md/assets/TASKS.md.template` |

Then the agent keeps one `TASKS.md` at the root of the repository:

1. Open `TASKS.md` before you plan. If it does not exist, create it once from the seed file.
2. During planning, before you build, write one `OPEN` bullet under `Requirements` for each clause of the request. For a new build, that is after the first plan exists. A small edit changes only the log, so it skips this step.
3. Move a clause out of `OPEN` only when you hold the evidence. Mark it `BUILT`, `DEFAULTED` or `DECLARED`, write the evidence or the sentence on the bullet, add the closed stamp, and count `[n/N]` again from the bullets.
4. Add a `Done` entry after each milestone and each edit. Write each lasting fact as a `Knowledge` bullet.
5. When work resumes, read `Destination`, the `OPEN` clauses, `Open decisions`, the newest `Done` entry, and then only the `Knowledge` bullets that the work touches. Continue from the newest `Next` bullet, unless the latest message of the requester asks for something else.

[SPEC.md](./SPEC.md) is the normative text for each step: sections 2, 4, 5, 6, 7 and 9.

## How TASKS.md relates to other agent files

<a id="three-files-three-questions"></a>

| File | The question it answers | What it holds | Who writes it | When it changes |
|---|---|---|---|---|
| [AGENTS.md](https://github.com/agentsmd/agents.md) | How do I work in this repository? | Instructions for coding agents: setup, build and test commands, code style, pull request rules. | The maintainers of the repository. | When the setup, the commands or the conventions change. |
| [SKILL.md](https://agentskills.io) | How do I do this one kind of task? | One skill: a name, a description that says when to use it, and the steps. Scripts and reference files can come with it. | The author of the skill. | When the author changes the procedure. |
| A rules file of one agent tool | Which rules does this tool always apply? | Standing instructions that one tool loads for itself. | The person or team that uses the tool. | When a preference or a convention changes. |
| [DESIGN.md](https://github.com/google-labs-code/design.md) | How must the product look? | A visual identity for coding agents: design tokens, and prose that explains how to apply them. | The owners of the design. | When the design changes. |
| TASKS.md of [tasksmd/tasks.md](https://github.com/tasksmd/tasks.md), a task queue | What do I work on next? | The tasks that wait, under the priority headings `P0` to `P3`. | People and agents. | When a task is added, claimed or finished. A finished task leaves the file. |
| TASKS.md of this repository, a build ledger | What was asked, what was decided, what was built, and how do we know? | A ledger: each clause of the request, the decisions and exclusions, the evidence, and the lessons. | The agent that does the work. | During the work: when the agent files the clauses, when a clause settles, and after each milestone or edit. A settled clause stays, with its evidence. |

The first four files tell an agent how to do the work. A task queue tells it what to work on next. The build ledger records what the agent did, with the proof. Each file answers a different question.

Two formats use the file name `TASKS.md`. [tasksmd/tasks.md](https://github.com/tasksmd/tasks.md) is a separate project, with its own authors, spec and tools. It defines a task queue: the work that waits, in priority order. This repository, `taskade/tasks.md`, defines a build ledger: every clause of one request, with its state and its evidence. The two formats do different jobs, and neither replaces the other.

A project can use both: a queue for the work that comes next, and a ledger for the work that an agent builds. One limit applies. This format puts its file at the repository root with the name `TASKS.md`. The queue format uses the same name and, by default, the same place. It can also add `TASKS.md` files in subdirectories. So a repository keeps only one of the two at the root path. The queue format can also keep its queue in an issue tracker, and then its spec keeps no tasks in the root `TASKS.md` ([Task backends](https://github.com/tasksmd/tasks.md/blob/main/spec.md#task-backends)). The tools of the two projects are not tested together here.

## Why a ledger

- A context window resets. A file does not. What is written in TASKS.md survives a new session, a summary, or a change of agent.
- A person and an agent read the same file, and both can check it.
- A settled clause carries its evidence. "Done" becomes a fact that you can check, not a claim.
- Every clause stays in the list, so the final check compares the result with the whole request, not with what is left.
- A to-do queue drops an item when it is finished. A ledger keeps it, with its proof.

The full argument is in [PHILOSOPHY.md](./PHILOSOPHY.md).

## The shape

Up to six sections, in a fixed order. The first four are the map: current state, edited in place. The last two are the log: dated entries, newest first.

| Section | Kind | Holds |
|---|---|---|
| Destination | map | The finished result, in the words of the requester. One or two lines. |
| Open decisions | map | Questions that are still open, one line each. |
| Out of scope | map | What was left out on purpose, with the reason. |
| Requirements | map | One bullet per clause of the request, with its state. |
| Done | log | One dated entry per milestone or edit. |
| Knowledge | log | Lasting facts: identifiers, decisions, lessons. One fact per bullet. |

The rule that matters most: `BUILT` needs evidence. If a clause claims that something exists, the artifact proves it. If a clause claims that something happens, only the outcome that the agent saw proves it. Intent is never evidence. [SPEC.md](./SPEC.md) gives every rule, and starts with a ten-line summary.

## TASKS.md is an outline

A ledger is headings and nested list items, so it is already a tree. [SPEC.md](./SPEC.md) section 13 defines the tree:

```text
TASKS.md
├── Requirements [2/3]                    section  -> parent node
│   ├── States: OPEN | BUILT ...          legend   -> child node
│   ├── Contact form ...: BUILT - <proof> clause   -> child node, proof in its text
│   └── Monthly gallery refresh: OPEN     clause   -> child node, state as a field
├── Done                                  section  -> parent node
│   └── 2026-08-20 14:12 UTC - <title>    entry    -> child node
│       ├── What changed: ...             detail   -> child of the entry
│       ├── Where it lives: ...           detail   -> child of the entry
│       └── Next: ...                     detail   -> child of the entry
└── Knowledge                             section  -> parent node
    └── 2026-08-20 14:09 UTC - <title>    entry    -> child node
```

Because the state of a clause can become a field, "what is still OPEN" becomes a filter instead of a search.

To see this in [Taskade](https://www.taskade.com), paste a TASKS.md into a project as plain text. Taskade turns the Markdown into rows:

- `#` and `##` headings become heading rows, and the lines below them nest under them.
- `###` to `######` headings become bold rows. Nothing nests under them.
- Each list item becomes a row, and an indented list item nests under the item above it.
- Any other line, such as the `States:` line or the title of a dated entry, becomes a plain row.

The bullets of a dated entry land right after its title, at the same level, because the title is a plain line and not a list item. Leave out the `# TASKS.md` line when you paste, and each section becomes a top-level row. Then switch the project between views such as List, Board and Mind Map. To write Markdown that imports cleanly, use the [`taskade-markdown` skill](https://github.com/taskade/skills/tree/main/plugins/taskade/skills/taskade-markdown).

## Who uses TASKS.md

- [Taskade EVE](https://www.taskade.com/create) keeps a TASKS.md ledger in the workspace of each Taskade Genesis app. Taskade adds the file when Taskade Genesis creates the app workspace, and Taskade EVE updates it while it builds. [REFERENCE.md](./REFERENCE.md) describes this implementation.

Does your tool or project read or write TASKS.md? Open a pull request that adds one line to this list, with a link that shows where your tool uses the file.

## Files

| File | What it is |
|---|---|
| [SPEC.md](./SPEC.md) | The format: sections, entry grammar, the Requirements block, stamps, retention. |
| [EXAMPLES/](./EXAMPLES/) | Three complete ledgers: a new build, a resumed build, a small edit. |
| [skills/tasks-md/](./skills/tasks-md/) | The agent skill, with [the template](./skills/tasks-md/assets/TASKS.md.template) and the evidence reference. |
| [PHILOSOPHY.md](./PHILOSOPHY.md) | Why a ledger and not a queue. |
| [REFERENCE.md](./REFERENCE.md) | One implementation: a ledger as a tree, many views, live agent knowledge. |
| [CONTRIBUTING.md](./CONTRIBUTING.md) | How to propose a change. |
| [GOVERNANCE.md](./GOVERNANCE.md) | Who maintains the spec, and how a second maintainer joins. |
| [AGENTS.md](./AGENTS.md) | Instructions for an agent that edits this repository. |

## FAQ

**Does it need Taskade?**
No. The format is plain Markdown, and a `TASKS.md` in a repository is a complete ledger on its own. Taskade is one implementation.

**Which agents can use it?**
Any agent that can read and write a file in the repository. The skill uses the [Agent Skills](https://agentskills.io) format, and agentskills.io lists the agents that load it.

**Is it a TODO file?**
No. A TODO file is a queue, and an item leaves it when it is finished. TASKS.md keeps every clause for the whole build and writes the evidence beside it.

**Is it the same as `tasksmd/tasks.md`?**
No. That is a separate project with the same file name, and it defines a task queue. This one defines a build ledger. [How TASKS.md relates to other agent files](#how-tasksmd-relates-to-other-agent-files) compares the two.

**Is the git log not enough?**
The git log records what changed. It does not record what was asked, what was left out, or what the agent checked before it called a clause finished. Keep both.

## Related formats

- [AGENTS.md](https://agents.md): instructions for coding agents.
- [DESIGN.md](https://github.com/google-labs-code/design.md): a visual identity for coding agents.
- [llms.txt](https://llmstxt.org): what a website wants a language model to read.
- [Agent Skills](https://agentskills.io): the format that the TASKS.md skill uses.
- [tasksmd/tasks.md](https://github.com/tasksmd/tasks.md): a task queue for coding agents, in a file with the same name. A separate project.

## Link or cite this format

Use the name `taskade/tasks.md` and the URL `https://github.com/taskade/tasks.md`. The name tells this build ledger apart from other formats with the same file name. For a fixed copy of the text, link a [release](https://github.com/taskade/tasks.md/releases).

## License

Apache-2.0. See [LICENSE](./LICENSE).

## Taskade

TASKS.md comes from [Taskade](https://www.taskade.com). The format does not need Taskade.

To try Taskade, tell your agent: `Set up Taskade for me. Read and follow https://www.taskade.com/SKILL.md`. Or add the hosted MCP server `https://www.taskade.com/mcp` to your agent and sign in. It works on every Taskade plan, Free included. From a terminal, `npx @taskade/cli plug` ([taskade/cli](https://github.com/taskade/cli)) lists your AI clients and the command to connect each one. To install the Taskade skills, run `npx skills add taskade/skills`. The API references are [REST API v1](https://www.taskade.com/api/documentation/v1) and [Action API v2](https://www.taskade.com/api/documentation/v2).

[Build an app from a prompt](https://www.taskade.com/create) · [Taskade App Factory](https://www.taskade.com/apps) · [Agent skills](https://github.com/taskade/skills) · [MCP server](https://github.com/taskade/mcp) · [CLI](https://github.com/taskade/cli) · [App kit template](https://github.com/taskade/app-kit-template) · [Awesome Vibe Coding](https://github.com/taskade/awesome-vibe-coding) · [Docs](https://www.taskade.com/docs)

Documentation: [docs.taskade.com](https://docs.taskade.com) (open source at [taskade/docs](https://github.com/taskade/docs))
