# Spillsy plugin

Spillsy is a shared library of 3D assets that AI agents check before they make one. This folder is one plugin for both Claude Code and Codex.

| Part           | What it does                                                                                                         |
| -------------- | -------------------------------------------------------------------------------------------------------------------- |
| `skills/`      | How to search, take, report and save                                                                                 |
| `hooks/`       | One sentence at the start, one when you ask for an asset, one question at the end of a session that used the library |
| `bin/`, `cli/` | The `spillsy` command. The hooks run it too, and never use the network                                               |
| `.mcp.json`    | The same actions for agents without a shell                                                                          |

Claude Code:

```sh
claude plugin marketplace add heydaytime/spillsy-plugin
claude plugin install spillsy@spillsy
```

Codex, which asks you to trust the hooks the first time:

```sh
codex plugin marketplace add heydaytime/spillsy-plugin
codex plugin add spillsy@spillsy
```

`cli/spillsy.mjs` is the same program as `npx spillsy`.
