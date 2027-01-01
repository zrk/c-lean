# The subagents

| Path | What it is |
|---|---|
| `agents/sub-scout.md` | Read-only subagent: Read, Grep, Glob. |
| `agents/sub-coder.md` | Subagent for one bounded edit: Read, Edit, Write, Bash. |
| `agents/sub-runner.md` | Like `sub-coder`, for a check run from about 150 s up to about 50 minutes (run, fix, rerun): it waits on the run itself, and its prompt cache lives 1 hour (`experimental.cacheTtl: 1h`). |

- All three start without CLAUDE.md (`omitClaudeMd: true`), with their own short prompt in place of the Claude Code system prompt, and with a narrow tool list. Give them a self-contained brief: the paths, the question or the change, and the check to run.
- The caller names `model` and `effort` in each Agent call to `c-lean:sub-scout`, `c-lean:sub-coder` or `c-lean:sub-runner`, as with `-m` and `-e` of `c-lean`.
- All three agent files name the model `pass-model-and-effort-in-the-call`, on purpose. No such model exists, so an Agent call without `model` fails with a model-not-found error instead of running on another model (checked on Claude Code 2.1.319). `CLAUDE_CODE_SUBAGENT_MODEL_FORCE=1` pins every subagent to one model.
- The files cannot enforce effort: a call without `effort` runs at the session's effort.
- `sub-coder` and `sub-runner` hold the code they write to limits: a function has at most 20 lines, cyclomatic complexity 8, cognitive complexity 15 and CRAP 30. A function that already broke a limit only must not get worse. For Python they measure with `uvx radon` and `uvx complexipy`, which downloads those packages from PyPI when they are not cached. CRAP needs the test coverage of each function, so they measure it only when the brief names a coverage command. Name other limits in the brief to change them, or write `no code limits` in it to turn the limits and the measuring off.

The subagents work with whatever provider your session uses. They need Claude Code 2.1.271 or later, for `omitClaudeMd` in agent files.

## In `claude -p`

Nobody is there to approve an edit or a command, so allow what the subagent needs, and write the check in the prompt as the exact command you allow. These flags let it edit files, run `npm test` and measure the code limits:

```bash
claude -p 'Use c-lean:sub-runner with model haiku and effort low to run npm test and report what fails.' --permission-mode acceptEdits --allowedTools "Bash(npm test *)" "Bash(uvx *)"
```

By default Claude Code also stops background work there after about 10 minutes, and still exits with 0. For a check that may take longer, put two variables in front of the command; a command that hangs can then hold the run for an hour:

```bash
BASH_DEFAULT_TIMEOUT_MS=3600000 CLAUDE_CODE_PRINT_BG_WAIT_CEILING_MS=0 claude -p ...
```

## Known limits

- The subagents do not see your CLAUDE.md at start, so give the project rules in the brief. The CLAUDE.md of a subfolder can still arrive after the subagent reads a file in that folder ([anthropics/claude-code#100366](https://github.com/anthropics/claude-code/issues/100366)).
