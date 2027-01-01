# Changelog

The version is the one in `.claude-plugin/plugin.json`; `c-lean --version` prints it. Dates are those of the commits.

## 0.2.2 (2027-01-02)

- Fixed: `sub-runner` lost the result of a check longer than about 4.5 minutes when Claude waited for the subagent in the foreground, in a workflow and in `claude -p`. It ended its turn to be woken later, and nobody wakes it there. It now stays in its turn there until the check ends.
- Fixed: in `claude -p`, a background `sub-coder` or `sub-runner` gave up when its check was denied because of something it had added to the call, such as a log file outside the project or an `echo` of the exit code. It now runs the check once more with nothing added, and reports the denial only if that is denied too.
- The README says how to update and remove the plugin, and that `claude -p` must allow the `c-lean` command, which is denied there otherwise.
- The docs say that `c-lean` is found inside a session only, and how to link the plugin's copy for your own terminal. No clone is needed.
- The docs say what the subagents need in `claude -p`: permissions, and two variables for a check that may take longer than 10 minutes.
- The skill tells Claude to say so when a `c-lean` call is denied or fails, and not to answer in its place.

## 0.2.1 (2026-12-31)

- The README fits on one screen. The details moved to `docs/`: the `c-lean` command, the subagents, the measurements and the worker recipe. How to run the tests is in `CONTRIBUTING.md`.
- The docs say when the document of `--json` is not whole, and that a function which already broke a code limit only must not get worse.
- The cleanup commands in the docs work with `XDG_STATE_HOME` set, and before the first text is saved to `partial/`.

## 0.2.0 (2026-12-23)

- New: `c-lean --version` prints the version of the plugin.
- New: `sub-coder` and `sub-runner` drop their code limits when the brief says `no code limits`. The README names the limits and the packages that `uvx` downloads to measure them.
- Fixed: `c-lean` prints the answer when the path of the usage log cannot be told (an unknown `~user`, a relative path in a directory that is gone). It ended in a traceback.
- Fixed: the indent of the first line of an answer is kept. Blank lines before the answer and whitespace after it are still cut off.
- The README is shorter and has a first run, examples that can be pasted, and what the plugin writes on the disk. The details of stdin, signals and process trees are in `c-lean -h`.
- `-h` says that a second stop does not free a line that stderr will not take, and that stdout gets plain text (with `--json`, the document) when `--schema` was not filled in.
- The README says that the CLAUDE.md of a subfolder can still reach a subagent after it reads a file there.

## 0.1.5 (2026-12-10)

- `sub-coder` and `sub-runner` hold the functions they add or change to limits (20 lines, cyclomatic complexity 8, cognitive complexity 15, CRAP 30) and report the measured numbers.
- The start-up sizes of the subagents are measured again, with the first figure for `sub-runner`.

## 0.1.4 (2026-12-04)

- New subagent `sub-runner`: like `sub-coder`, for a check run from about 150 s up to about 50 minutes. Its prompt cache lives 1 hour.

## 0.1.3 (2026-11-28)

- `sub-coder` hands back a command that may run past about 150 s instead of starting it, because the harness moves a command to the background at 180 s.

## 0.1.2 (2026-11-07)

- An Agent call without `model` fails with a model-not-found error instead of running on another model: the agent files name a model that does not exist.

## 0.1.1 (2026-11-07)

- Only the version changed, so that installs pick up the agent files without a default model (see 0.1.0).

## 0.1.0 (2026-10-27 to 2026-11-04)

The first version. The number did not change while the fixes below went in, so an install from those days can lack some of them.

- 2026-10-27: the `c-lean` command, two subagents and the `lean-delegation` skill.
- 2026-10-28: the subagents are renamed from `lean-scout` and `lean-worker` to `sub-scout` and `sub-coder`.
- 2026-10-29:
  - The prompt goes to the CLI on stdin and the system prompt in a private file, so neither is in the process list or bound by the length of a command line.
  - A malformed usage report no longer costs the answer, and the trailer and the usage log give the exit code of the process.
  - A CLI that does not exit after its result, or leaves its pipes open, is stopped after 5 seconds and its answer is kept.
  - A stop signal ends the call with its process tree and exits 128+N.
  - Error paths get exit codes of their own: 64 for bad input, 71 for a local resource that could not be made, 120 for a stream that can no longer be written.
  - Files, stdin and the answer are UTF-8 whatever the locale.
- 2026-11-01:
  - The subagents have no default model or effort: each call names them.
  - The telemetry opt-outs reach the CLI, and a refused name in `C_LEAN_PASS_ENV` costs a warning.
  - `--json` prints the CLI's document whatever the outcome.
  - A usage log or probe file that is a FIFO no longer hangs the call.
  - Words of the prompt may stand between options, and data on stdin that is not read costs a warning.
  - The whole answer is written to a slow or unbuffered stdout, and a stop after the call ends the run even when nobody reads.
  - `-h` works under `python -OO`.
