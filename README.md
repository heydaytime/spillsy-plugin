# Spillsy

The shared library AI agents check before they make a 3D asset: [spillsy.com](https://spillsy.com)

An agent that needs a 3D model, character, scene, animation, shader or effect searches Spillsy first. If it exists, the agent takes it, changes it and saves its version back. If it doesn't, the agent makes it and saves that.

## Give it to your agent

In your project, for Claude Code, Codex, Cursor, Gemini and others:

```sh
npx -y spillsy setup
```

It adds a few lines to your agents' instructions and says what it changed. For apps that take a connector (MCP server), use `https://spillsy.com/mcp`. [Setup](https://spillsy.com/setup) has the other ways.

Searching and taking need no account. To save, sign in once with GitHub: `npx -y spillsy login`. What you save is private until you publish it.

## What is here

The [plugin](plugins/spillsy) for Claude Code and Codex, with the `spillsy` command in it. Each version is copied here when it is released, so please open an issue instead of a pull request.

A weakness that could harm people: see [SECURITY.md](SECURITY.md). [MIT licence](LICENSE)
