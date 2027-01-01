# c-lean

Cheap delegation for Claude Code. A general-purpose subagent starts at tens of thousands of tokens: the full Claude Code system prompt, the definition of every tool the session has, and your CLAUDE.md files. For a quick lookup or a small judgement most of that is never used, and every call pays for it again. This plugin gives Claude four lighter ways to hand work to a model, and a skill, `lean-delegation`, that tells it which one to pick.

| | For | [Context at start](docs/measurements.md) |
|---|---|---|
| `c-lean` | a command: one model call with no tools, to classify, judge or summarize | about 0.6K tokens |
| `c-lean:sub-scout` | a subagent: one lookup in the code, read-only | about 3.7K tokens |
| `c-lean:sub-coder` | a subagent: one small edit and a quick check of it | about 5.3K tokens |
| `c-lean:sub-runner` | a subagent: the same, when the check takes up to about 50 minutes | about 5.4K tokens |

## Install

```bash
claude plugin marketplace add zrk/c-lean
claude plugin install c-lean@c-lean
```

It needs Linux or macOS, and Claude Code 2.1.271 or later. The `c-lean` command also needs Python 3.10 or later, and Claude Code signed in with a Claude subscription.

- **Update:** `claude plugin update c-lean@c-lean`, then restart Claude Code.
- **Remove:** `claude plugin marketplace remove c-lean`. It uninstalls the plugin too. [What `c-lean` wrote on your disk](docs/command.md#files-on-disk) stays.

Inside a session, type `/plugin` in place of `claude plugin`. Only the update differs there: `/plugin marketplace update c-lean`, and it needs no restart.

## First run

Start a new `claude` session in a project and type one of these. The first answers with a word or a short sentence, the second with paths.

> Run `c-lean -m haiku "Classify this commit message as feat, fix or chore: Add a --version flag"`

> Use c-lean:sub-scout with model haiku and effort low to find where the tests of this project are.

## Before you rely on it

- **Not for** work that needs MCP servers, skills or your CLAUDE.md. With an API key or a cloud provider instead of a subscription only the subagents work.
- **No default model.** Name a model in every call; effort is optional. A subagent call without a model fails [on purpose](docs/subagents.md).
- **In `claude -p`** nobody can approve the `c-lean` command, so it is denied, and Claude may answer by itself without saying so. [Allow it](docs/command.md#in-claude--p) with `--allowedTools "Bash(c-lean *)"`. The subagents need [permissions of their own](docs/subagents.md#in-claude--p) there, and two variables for a check longer than 10 minutes.
- **What it touches.** `sub-coder` and `sub-runner` edit files and run shell commands in your project. They hold new code to size and complexity limits, and may download the tools that measure it; write [`no code limits`](docs/subagents.md) in the task to turn that off. `c-lean` has no tools, but it keeps a usage log, and the text of answers it could not print, [on your disk](docs/command.md#files-on-disk).

## Documentation

- [The `c-lean` command](docs/command.md): examples, environment, exit codes, files on disk. `c-lean -h` lists every flag; your own terminal finds the command once you [link it](docs/command.md#in-your-own-terminal).
- [The subagents](docs/subagents.md): how to brief them, models, code limits.
- [A lean worker outside a session](docs/worker.md): the same idea for a script or a scheduled job.
- [Contributing](CONTRIBUTING.md), [changelog](CHANGELOG.md), [MIT license](LICENSE).
