# The `c-lean` command

One model call through `claude -p` with no harness.

`--system`, `--system-file` and `--check` need a CLI that supports `--system-prompt-file`; update Claude Code if it reports that option as unknown.

## In your own terminal

The plugin makes `c-lean` known inside Claude Code only: to the commands Claude runs, and to those you type after `!`. Your own terminal does not find it until you link the plugin's copy:

```bash
mkdir -p ~/.local/bin
ln -s ~/.claude/plugins/marketplaces/c-lean/bin/c-lean ~/.local/bin/c-lean
export PATH="$HOME/.local/bin:$PATH"
c-lean -h
```

The `export` line holds for this terminal only. If a new one says `command not found`, add the line to your shell's start-up file, such as `~/.zshrc` or `~/.bashrc`. An update of the plugin updates this copy too.

In a session, `! c-lean -h` works without the link, but the help is about 400 lines long and all of it enters the session's context.

Without the plugin, clone this repository and link `bin/c-lean` of the clone in the same way; `git pull` updates it.

## If another `c-lean` runs

Claude Code puts the plugin's `bin/` at the end of `PATH` (checked on 2.1.358), so a `c-lean` earlier on `PATH`, such as the link above, wins. Ask Claude to run `type -a c-lean`: the first line is the one that runs.

## In `claude -p`

Nobody is there to approve a command, so Claude Code denies `c-lean`, and Claude may then answer by itself without saying so. Allow the command:

```bash
claude -p 'Run `c-lean -m haiku "Classify this commit message as feat, fix or chore: Add a --version flag"`' --allowedTools "Bash(c-lean *)"
```

This rule also covers a pipe into `c-lean`, `-f brief.md` and `-f - < brief.md`. It does not cover a loop over a variable, `"$(cat brief.md)"` or a redirect into a file. A script sees a denied call in the `permission_denials` list of `--output-format json`; `is_error` stays `false`.

## Examples

Try these in your own terminal, once `c-lean` [is linked there](#in-your-own-terminal), and in an empty folder, because they write `brief.md` and `rubric.md`:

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

## In short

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

## Exit codes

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

## Files on disk

Everything is under `~/.local/state/c-lean`, or `$XDG_STATE_HOME/c-lean` when that is set. Nothing is ever pruned.

- `usage.jsonl` gets one line of counters per call (`C_LEAN_USAGE_LOG` overrides the path). It holds a sha256 hash of the prompt, not the prompt. That is not anonymization: anyone who holds a candidate prompt can confirm it against the hash.
- `partial/` gets one file for each call whose text could not be printed as an answer (`C_LEAN_PARTIAL_DIR` overrides the directory). It exists only after the first such call. It holds model text, so treat it like the answers themselves.

To delete saved texts older than 30 days, and to keep the last 1000 lines of the log (when no `c-lean` call is running; with `C_LEAN_PARTIAL_DIR` or `C_LEAN_USAGE_LOG` set, those paths are meant, so put them in):

```bash
dir="${XDG_STATE_HOME:-$HOME/.local/state}/c-lean"
if [ -d "$dir/partial" ]; then find "$dir/partial" -type f -mtime +30 -delete; fi
(umask 077; cd "$dir" && tail -n 1000 usage.jsonl > usage.new && mv usage.new usage.jsonl)
```

To delete all of it, and the link from [your own terminal](#in-your-own-terminal) (if you set `C_LEAN_PARTIAL_DIR` or `C_LEAN_USAGE_LOG`, delete those paths too):

```bash
rm -rf "${XDG_STATE_HOME:-$HOME/.local/state}/c-lean"
[ -L ~/.local/bin/c-lean ] && rm ~/.local/bin/c-lean
```

After you remove the plugin, Claude Code keeps its downloaded copy in `~/.claude/plugins/cache/c-lean`. You can delete that folder.

## Known limits

- `c-lean` is built for a Claude subscription login: it gives the CLI an allow-listed environment and configuration, so API keys and cloud-provider settings (Amazon Bedrock, Google Cloud, Microsoft Foundry) from your session are not forwarded. That is a guarantee about what the call is given, not about how the CLI authenticates or bills on your machine.
- The Claude Code documentation says that `--bare` "will become the default for `-p` in a future release", and bare mode never reads a subscription login. When that happens, `c-lean` and [the worker recipe](worker.md) stop authenticating until an opt-out exists. API keys and cloud providers keep working in bare mode. The subagents run inside an authenticated session and are not affected.
