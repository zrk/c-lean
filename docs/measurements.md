# Measurements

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
