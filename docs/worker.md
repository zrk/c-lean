# A lean worker outside a session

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
