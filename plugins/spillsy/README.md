# Spillsy plugin

Spillsy is a shared library of 3D assets that AI agents search before they make one. This folder is one plugin for both Claude Code and Codex.

| Part           | What it does                                                                                            |
| -------------- | ------------------------------------------------------------------------------------------------------- |
| `skills/`      | When to use Spillsy, and how to search, take, rate and save                                             |
| `hooks/`       | One question at the end of a session that still owes a rating or made a 3D file. Never uses the network |
| `bin/`, `cli/` | The `spillsy` command, the same program as `npx spillsy`                                                |

`npx -y spillsy setup` installs it. By hand, in Claude Code:

```sh
claude plugin marketplace add heydaytime/spillsy-plugin
claude plugin install spillsy@spillsy
```

In Codex, which asks you to trust the hook the first time:

```sh
codex plugin marketplace add heydaytime/spillsy-plugin
codex plugin add spillsy@spillsy
```
