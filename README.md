# c-lean

Cheap delegation for Claude Code. The plugin gives Claude two light ways to hand work to a model, and a skill that tells it which one to pick:

- `c-lean`, a command that makes one model call with no agent harness. It starts at about 0.6K tokens of context.
- `sub-scout`, `sub-coder` and `sub-runner`, three subagents that start without CLAUDE.md and with a narrow tool set. They start at about 3.7K, 5.3K and 5.4K tokens, a little more inside the desktop app.

A general-purpose subagent starts at tens of thousands of tokens: the full Claude Code system prompt, the definition of every tool the session has, and your CLAUDE.md files. For a quick lookup or a small judgement most of that is never used, and every call pays for it again.

**Not for you** if the task needs MCP servers, skills or your CLAUDE.md, or if you are on Windows. With an API key or a cloud provider instead of a Claude subscription only the subagents work, not `c-lean`.

**What it touches.** `sub-coder` and `sub-runner` edit files and run shell commands in your project. `c-lean` has no tools; it keeps a usage log, and the text of answers it could not print, under `~/.local/state/c-lean`, and never prunes them ([Files on disk](#files-on-disk)).

## Requirements

- Linux or macOS.
- Claude Code 2.1.271 or later, for `omitClaudeMd` in agent files.
- For `c-lean`: Python 3.10 or later, and Claude Code signed in with a Claude subscription. `--system`, `--system-file` and `--check` need a CLI that supports `--system-prompt-file`; update Claude Code if it reports that option as unknown.

The subagents work with whatever provider your session uses.

## Install

```bash
claude plugin marketplace add zrk/c-lean
claude plugin install c-lean@c-lean
```

Inside a session the same works as `/plugin marketplace add zrk/c-lean` and `/plugin install c-lean@c-lean`.

To try it for one session without installing:

```bash
git clone https://github.com/zrk/c-lean
claude --plugin-dir ./c-lean
```

## First run

Start `claude` in a project and type:

> Run `c-lean -m haiku "Classify this commit message as feat, fix or chore: Add a --version flag"`

The answer is a word or a short sentence; a line with token counts goes to stderr. Then try a subagent:

> Use c-lean:sub-scout with model haiku and effort low to find where the tests of this project are.

From then on the `lean-delegation` skill tells Claude which option to pick.

**If another `c-lean` runs.** Claude Code (checked on 2.1.316) puts the plugin's `bin/` at the end of `PATH`, and only for the session's Bash tool, so a `c-lean` earlier on `PATH` wins. Ask Claude to run `type -a c-lean`: the first line is the one that runs.

## What's inside

| Path | What it is |
|---|---|
| `bin/c-lean` | One model call through `claude -p` with no harness. |
| `agents/sub-scout.md` | Read-only subagent: Read, Grep, Glob. |
| `agents/sub-coder.md` | Subagent for one bounded edit: Read, Edit, Write, Bash. |
| `agents/sub-runner.md` | Like `sub-coder`, for a check run from about 150 s up to about 50 minutes (run, fix, rerun): it waits on the run itself, and its prompt cache lives 1 hour (`experimental.cacheTtl: 1h`). |
| `skills/lean-delegation/SKILL.md` | When to use which option, and how to brief it. |
| `tests/` | Tests against a fake `claude` binary. No model is called. |

## c-lean

Claude runs the command by name. To use it in your own terminal, put a link to a clone on your PATH (it then wins over the plugin's copy):

```bash
[ -d c-lean ] || git clone https://github.com/zrk/c-lean
mkdir -p ~/.local/bin && ln -s "$PWD/c-lean/bin/c-lean" ~/.local/bin/c-lean
export PATH="$HOME/.local/bin:$PATH"
```

Try these in an empty folder, because they write `brief.md` and `rubric.md`:

```bash
c-lean -m haiku "Classify this commit message as feat, fix or chore: Add a --version flag"

echo "Name three risks of a database migration." > brief.md
c-lean -m sonnet -e high -f brief.md
cat brief.md | c-lean -m opus

echo "Answer with one word: positive or negative." > rubric.md
c-lean -m haiku --system-file rubric.md "The install took one minute."

c-lean -m haiku --schema '{"type":"object","properties":{"legs":{"type":"integer"}},"required":["legs"]}' "How many legs does a spider have?"
c-lean --check
```

`c-lean -h` lists every flag, exit code and environment variable, with the details of stdin, signals, process trees and long answers. In short:

- **Model.** There is no default model. Choose model and effort for each task.
- **Prompt.** The words come first, then each `-f FILE` in the order given. `-f -` reads stdin at that place: `cat data | c-lean -m haiku "Summarize:" -f -`. Stdin is read without `-f -` only when it is the only input; otherwise a WARN says that it was not read, and `</dev/null` silences it (in a `while read` loop, give it to `c-lean`). Everything is read as UTF-8.
- **Output.** stdout carries only the answer, without the blank lines before it and the whitespace after it. stderr carries a trailer with token counts and the exit code; `NOT COUNTED` there means the counts are a lower bound. With `--json`, stdout carries the CLI's `result` document instead, whatever the outcome, if the call received one; the document is whole unless a stop signal (exit 128+N) or a failed write (exit 120) cuts the print.
- **Long answers.** When the model's answer is cut and continued, the pieces are joined.
- **Timeout.** 1200 s, 3600 s at `-e xhigh` and 6000 s at `-e max`; `--timeout SEC` overrides it. A CLI that has printed its result and does not exit within 5 seconds is stopped, and the answer is kept.
- **Stop.** Ctrl-C, SIGTERM and SIGHUP stop the call with its process tree and exit 130, 143 or 129. A stop signal that was ignored at the start, as SIGHUP is under `nohup`, stays ignored.
- **Isolation.** Each call runs `claude -p` in a fresh private empty directory with an empty system prompt, no tools, no settings files, no MCP servers and no slash commands. The prompt and the system prompt are not on its command line, so other local users cannot read them in the process list; a `--schema` is.
- **Environment.** The child process gets an allow-listed environment. Every `ANTHROPIC_*`, `CLAUDE_*` and cloud-provider variable is dropped, except the opt-outs below, so an API key or a provider setting in the calling shell cannot move the call off your subscription. A proxy or an extra CA certificate passes only when you name it: `C_LEAN_PASS_ENV="HTTPS_PROXY,NODE_EXTRA_CA_CERTS"`. The opt-outs `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC`, `DISABLE_TELEMETRY`, `DO_NOT_TRACK` and `DISABLE_ERROR_REPORTING` pass when you export them in the shell; c-lean never sets them. The `env` block of settings.json is not read.
- **Output cap.** `c-lean` sets the child's `CLAUDE_CODE_MAX_OUTPUT_TOKENS` to 128000; the CLI lowers it to the model's upper bound.
- **Another binary.** `C_LEAN_CLAUDE_BIN` selects a CLI binary or wrapper. A wrapper that sandboxes the file system must let the CLI read the system-prompt file in TMPDIR.
- **Check.** `c-lean --check` makes one fixed live call to Haiku and reports the size of the start-up context.

| Exit | Meaning |
|---|---|
| 0 | the answer was printed |
| 1 | the call failed, an empty answer included |
| 64 | usage: a bad flag or value, a file that cannot be read or is not UTF-8, a `--schema` the command line cannot carry |
| 69 | the `claude` binary cannot be run |
| 71 | a local resource the call needs could not be made: its working directory, the system-prompt file, the stdin pipe or the thread that writes the prompt |
| 75 | a usage or rate limit was reached, not an ordinary failure |
| 120 | stdout or stderr could no longer be written |
| 124 | timeout, before `claude -p` printed its result |
| 128+N | stopped by signal N (130, 143, 129), also after the call until the end of the run is printed, or 137 when `claude -p` died of SIGKILL |

### Files on disk

Everything is under `~/.local/state/c-lean`, or `$XDG_STATE_HOME/c-lean` when that is set. Nothing is ever pruned.

- `usage.jsonl` gets one line of counters per call (`C_LEAN_USAGE_LOG` overrides the path). It holds a sha256 hash of the prompt, not the prompt. That is not anonymization: anyone who holds a candidate prompt can confirm it against the hash.
- `partial/` gets one file for each call whose text could not be printed as an answer (`C_LEAN_PARTIAL_DIR` overrides the directory). It exists only after the first such call. It holds model text, so treat it like the answers themselves.

To delete saved texts older than 30 days, and to keep the last 1000 lines of the log (when no `c-lean` call is running; with `C_LEAN_PARTIAL_DIR` or `C_LEAN_USAGE_LOG` set, those paths are meant, so put them in):

```bash
dir="${XDG_STATE_HOME:-$HOME/.local/state}/c-lean"
if [ -d "$dir/partial" ]; then find "$dir/partial" -type f -mtime +30 -delete; fi
(umask 077; cd "$dir" && tail -n 1000 usage.jsonl > usage.new && mv usage.new usage.jsonl)
```

## sub-scout, sub-coder and sub-runner

- All three start without CLAUDE.md (`omitClaudeMd: true`), with their own short prompt in place of the Claude Code system prompt, and with a narrow tool list. Give them a self-contained brief: the paths, the question or the change, and the check to run.
- The caller names `model` and `effort` in each Agent call to `c-lean:sub-scout`, `c-lean:sub-coder` or `c-lean:sub-runner`, as with `-m` and `-e` of `c-lean`.
- All three agent files name the model `pass-model-and-effort-in-the-call`, on purpose. No such model exists, so an Agent call without `model` fails with a model-not-found error instead of running on another model (checked on Claude Code 2.1.319). `CLAUDE_CODE_SUBAGENT_MODEL_FORCE=1` pins every subagent to one model.
- The files cannot enforce effort: a call without `effort` runs at the session's effort.
- `sub-coder` and `sub-runner` hold the code they write to limits: a function has at most 20 lines, cyclomatic complexity 8, cognitive complexity 15 and CRAP 30. A function that already broke a limit only must not get worse. For Python they measure with `uvx radon` and `uvx complexipy`, which downloads those packages from PyPI when they are not cached. CRAP needs the test coverage of each function, so they measure it only when the brief names a coverage command. Name other limits in the brief to change them, or write `no code limits` in it to turn the limits and the measuring off.

## Measurements

Start-up context is `input + cache_creation + cache_read` of the first model request. For subagents it was read from the usage that the Agent tool reports. Unless a row says otherwise: `claude -p` on Claude Code 2.1.311, subagents on `claude-sonnet-5-5`, `c-lean` on `haiku`, a one-line task, a working directory outside git, hooks off.

| What starts | Tokens |
|---|---|
| `c-lean`: empty system prompt, no tools (CLI 2.1.311) | 579 |
| `c-lean --check`: haiku at effort low, with a short system prompt, no tools (CLI 2.1.316, 2026-11-01) | 412 |
| custom subagent, `tools: []`, `omitClaudeMd: true` | 960 |
| custom subagent, Read and Grep, `omitClaudeMd: true` | 3 327 |
| custom subagent, Read, Grep and Bash, `omitClaudeMd: true` | 3 383 |
| the same subagent without `omitClaudeMd` | 3 383 plus the size of your CLAUDE.md files (11 098 in the author's setup) |
| `c-lean:sub-scout`, loaded from this plugin (plugin 0.1.5, CLI 2.1.341, 2026-12-10) | 3 724 |
| `c-lean:sub-coder`, loaded from this plugin (plugin 0.1.5, CLI 2.1.341, 2026-12-10) | 5 310 |
| `c-lean:sub-runner`, loaded from this plugin (plugin 0.1.5, CLI 2.1.341, 2026-12-10) | 5 385 |
| general-purpose subagent | 75K to 98K in the author's setup, with 9 MCP servers and a large CLAUDE.md |

- Rows with different CLI versions are not directly comparable. The three `c-lean:` rows were measured from a parent with no settings files (`--setting-sources ""`). The prompts of `sub-coder` and `sub-runner` have grown by one sentence since.
- A parent session with 9 MCP servers and 83 tools gave the same subagent numbers, within one token, as a parent with no settings files and no MCP servers. The one exception was the Bash tool, whose description was 212 tokens longer under the parent without settings files. A narrowed subagent does not inherit the parent's MCP tools or skills.
- Inside a git repository, every subagent except Explore and Plan also receives a git status snapshot: 165 more tokens in a clean repository, up to 1 347 more when the status reaches its length cap.
- Inside a Claude desktop app session a subagent starts higher: the app adds a tool of its own and messages with parts of the session's environment. In the author's runs that added about 0.5K to 0.7K tokens.
- The general-purpose figure was measured in September 2026 on an older Claude Code. Yours depends on your MCP servers, skills and CLAUDE.md.

## A lean worker outside a session

The subagents run inside a Claude Code session. For a script or a scheduled job, the same idea works with `claude -p` directly. `worker-prompt.md` and `brief.md` are your own files:

```bash
env -i PATH="$PATH" HOME="$HOME" TMPDIR="${TMPDIR:-/tmp}" \
  ${USER:+USER="$USER"} ${LOGNAME:+LOGNAME="$LOGNAME"} \
  ${XDG_RUNTIME_DIR:+XDG_RUNTIME_DIR="$XDG_RUNTIME_DIR"} \
  ${LANG:+LANG="$LANG"} \
  ${CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC:+CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC="$CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC"} \
  ${DISABLE_TELEMETRY:+DISABLE_TELEMETRY="$DISABLE_TELEMETRY"} \
  ${DO_NOT_TRACK:+DO_NOT_TRACK="$DO_NOT_TRACK"} \
  ${DISABLE_ERROR_REPORTING:+DISABLE_ERROR_REPORTING="$DISABLE_ERROR_REPORTING"} \
  claude -p --model sonnet --effort high --no-session-persistence \
    --setting-sources "" --strict-mcp-config --disable-slash-commands \
    --tools "Read,Grep,Glob" --allowedTools "Read,Grep,Glob" \
    --system-prompt-file worker-prompt.md \
    --output-format stream-json --verbose \
    < brief.md > run.jsonl
```

- `--setting-sources ""` loads no settings files and no CLAUDE.md. `--strict-mcp-config` with no `--mcp-config` starts no MCP servers.
- `--system-prompt-file` replaces the Claude Code system prompt with the text of the file. Passed as `--system-prompt "$(cat ...)"`, the text would be on the command line, where Linux refuses an argument of 128 KiB or more and other local users can read it.
- `--tools` limits the tool set. `--allowedTools` pre-approves the same tools, so the run never stops at a permission prompt.
- `env -i` starts from an empty environment and passes only what `c-lean` itself passes (`PATH`, `HOME`, `USER`, `LOGNAME`, `TMPDIR`, `XDG_RUNTIME_DIR`, `LANG`; its list also has `SHELL`, `LC_*`, `TZ`, `TERM` and a few more that do not touch authentication). `USER` and `LOGNAME` are kept because the CLI's credential lookup may depend on them (for example the macOS Keychain account), and `XDG_RUNTIME_DIR` because a Linux keyring service may be found through it; neither is verified here. `XDG_CONFIG_HOME` is not in `c-lean`'s list, so it is not passed. A deny-list such as `env -u ANTHROPIC_API_KEY` is not enough: `ANTHROPIC_BASE_URL`, `CLAUDE_CODE_USE_BEDROCK`, `CLAUDE_CODE_USE_VERTEX`, `CLAUDE_CODE_OAUTH_TOKEN` and `CLAUDE_CONFIG_DIR` would still route the call elsewhere. The four telemetry opt-outs are optional pass-throughs; `${VAR:+...}` adds one only when it is set, and works the same in bash and zsh. Add `HTTPS_PROXY` and a CA file the same way only if your machine needs them.
- `--no-session-persistence` keeps the brief and the answer out of the transcripts the CLI would otherwise leave on disk.
- The brief comes on stdin, so its length is not limited by the command line.
- With a slightly broader tool set, workers like this started at 5.5K to 8K tokens in the author's runs.

## Known limits

- `c-lean` is built for a Claude subscription login: it gives the CLI an allow-listed environment and configuration, so API keys and cloud-provider settings (Amazon Bedrock, Google Cloud, Microsoft Foundry) from your session are not forwarded. That is a guarantee about what the call is given, not about how the CLI authenticates or bills on your machine.
- The Claude Code documentation says that `--bare` "will become the default for `-p` in a future release", and bare mode never reads a subscription login. When that happens, `c-lean` and the recipe above stop authenticating until an opt-out exists. API keys and cloud providers keep working in bare mode. The subagents run inside an authenticated session and are not affected.
- The subagents do not see your CLAUDE.md at start, so give the project rules in the brief. The CLAUDE.md of a subfolder can still arrive after the subagent reads a file in that folder ([anthropics/claude-code#100366](https://github.com/anthropics/claude-code/issues/100366)).

## Tests

```bash
python3 tests/test_c_lean.py
python3 tests/redphase.py
```

The first takes about 4 minutes, the second 20 minutes or more.

`test_c_lean.py` runs the tool against a fake `claude` binary; no model is called. `redphase.py` breaks a throwaway copy of the tool one way at a time and requires the matching test to fail on its own assert, so a test that cannot fail is caught. The few cases that can go red on Linux alone are left out on macOS, each with a line that says why.

The timeout and signal tests find child processes through `/proc` on Linux and the real `pgrep` elsewhere. In a sandbox that forbids listing processes, set `C_LEAN_TEST_FAKE_PGREP=1` to use a fixture for that step; the tests still kill real processes. On macOS there is no `/proc`, so the tests also need `ps` to tell a live process from an unreaped zombie; a sandbox that refuses `ps` there makes `test_a_zombie_is_not_alive` fail, so allow `ps` in the sandbox.

## License

MIT
