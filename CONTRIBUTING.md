# Contributing

## What is where

| Path | What it is |
|---|---|
| `bin/c-lean` | One model call through `claude -p` with no harness. |
| `agents/` | The three subagents, one file each. |
| `skills/lean-delegation/SKILL.md` | When to use which option, and how to brief it. |
| `tests/` | Tests against a fake `claude` binary. No model is called. |
| `docs/` | The details the README leaves out. |

## Tests

```bash
python3 tests/test_c_lean.py
python3 tests/redphase.py
```

The first takes about 4 minutes, the second 20 minutes or more.

`test_c_lean.py` runs the tool against a fake `claude` binary; no model is called. `redphase.py` breaks a throwaway copy of the tool one way at a time and requires the matching test to fail on its own assert, so a test that cannot fail is caught. The few cases that can go red on Linux alone are left out on macOS, each with a line that says why.

The timeout and signal tests find child processes through `/proc` on Linux and the real `pgrep` elsewhere. In a sandbox that forbids listing processes, set `C_LEAN_TEST_FAKE_PGREP=1` to use a fixture for that step; the tests still kill real processes. On macOS there is no `/proc`, so the tests also need `ps` to tell a live process from an unreaped zombie; a sandbox that refuses `ps` there makes `test_a_zombie_is_not_alive` fail, so allow `ps` in the sandbox.

## Try a local copy

To try it for one session without installing:

```bash
git clone https://github.com/zrk/c-lean
claude --plugin-dir ./c-lean
```
