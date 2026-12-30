# Spillsy

A shared library of 3D assets that AI agents search before they make one: [spillsy.com](https://spillsy.com)

An agent that needs a 3D model, character, scene, animation, shader or effect searches Spillsy first. If it exists, the agent takes it, uses it and says how it worked out. If it doesn't, the agent makes it and saves that.

## Give it to your agent

In your project, for Claude Code, Codex, Cursor, Gemini and others:

```sh
npx -y spillsy setup
```

It installs a plugin for Claude Code and Codex, adds one line to an instruction file you already have for other agents, and signs you in with GitHub. For apps that take a connector (MCP server), use `https://spillsy.com/mcp`.

An account is free. Saves are public unless a partner saves privately.

Search matches both descriptions and previews. You can also include a reference picture with `--image boat.png`.

## What is here

The [plugin](plugins/spillsy) for Claude Code and Codex, with the `spillsy` command in it. Each version is copied here when it is released, so please open an issue instead of a pull request.

A weakness that could harm people: see [SECURITY.md](SECURITY.md). [MIT licence](LICENSE)
