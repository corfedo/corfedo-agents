<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/images/corfedo-logo-dark.svg">
    <img src="docs/images/corfedo-logo-light.svg" alt="Corfedo" width="280">
  </picture>
</p>

<h1 align="center">Corfedo skills for coding agents</h1>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-Apache--2.0-blue.svg" alt="License: Apache-2.0"></a>
  <a href="https://docs.corfedo.ai/get-started/connect-a-coding-agent/"><img src="https://img.shields.io/badge/docs-docs.corfedo.ai-783B56.svg" alt="Documentation"></a>
</p>

<p align="center"><strong>Search and read code across every repository your Corfedo workspace indexes, ask Corfedo AI, and install Corfedo, from your coding agent.</strong></p>

[Corfedo](https://corfedo.ai) is a self-hosted code search and AI service. It indexes the repositories you choose
across your code hosts and answers searches and questions across them, for people and coding agents. These skills
teach Claude Code, Codex, Cursor and other agents that load `SKILL.md` skills to use it.

## Install

With Node.js 22.20 or later, run this in your project:

```sh
npx skills add corfedo/corfedo-agents
```

It installs the skills you pick, for the agents you pick, into the current project. Add `-g` to make them available
in every project. To install one skill for one agent in every project:

```sh
npx skills add corfedo/corfedo-agents --skill corfedo -a claude-code -g
```

`npx skills list` shows the installed skills and `npx skills update` updates them.

Without Node.js, copy a directory from `skills/` into your agent's skills directory: `.claude/skills/` in your
project or `~/.claude/skills/` for Claude Code, and `.agents/skills/` in your project for Codex and Cursor. The
[skills agent list](https://github.com/vercel-labs/skills/blob/main/docs/agents.md) gives the directory of each
agent.

## Usage

| Skill | What your agent does with it |
| --- | --- |
| [`corfedo`](skills/corfedo/SKILL.md) | Finds code in other repositories, finds where a name is used across repositories, checks which repositories use a package or are affected by an advisory, and hands broad questions to Corfedo AI |
| [`install-corfedo`](skills/install-corfedo/SKILL.md) | Checks your machine or server, installs Corfedo on one Docker host with the choices you make, and guides you through setting up the workspace, adding repositories and connecting your agent |

The `corfedo` skill needs your agent connected to your Corfedo workspace, through
[MCP](https://docs.corfedo.ai/get-started/connect-a-coding-agent/) or the
[CLI](https://docs.corfedo.ai/connect/cli/). Then ask, for example: "Use Corfedo to find which services call the
refund API."

To install Corfedo, ask your agent: "Install Corfedo on this machine." It asks you for the choices it cannot make for
you.

## Documentation

- [Add the Corfedo skill](https://docs.corfedo.ai/connect/mcp/skill/) and
  [Set up with a coding agent](https://docs.corfedo.ai/get-started/set-up-with-a-coding-agent/)
- [Connect a coding agent](https://docs.corfedo.ai/get-started/connect-a-coding-agent/) and
  [MCP tools](https://docs.corfedo.ai/connect/mcp/tools/)
- [The Corfedo CLI](https://docs.corfedo.ai/connect/cli/)
- [Search syntax](https://docs.corfedo.ai/reference/search-syntax/)
- [Install on a single host](https://docs.corfedo.ai/operate/single-host/)

## Related repositories

- [corfedo-cli](https://github.com/corfedo/corfedo-cli): the `corfedo` command for your terminal, scripts and agents
- [corfedo-install](https://github.com/corfedo/corfedo-install): installer for self-hosted Corfedo on Docker or
  Kubernetes
- [corfedo-dotnet-sdk](https://github.com/corfedo/corfedo-dotnet-sdk),
  [corfedo-python-sdk](https://github.com/corfedo/corfedo-python-sdk) and
  [corfedo-typescript-sdk](https://github.com/corfedo/corfedo-typescript-sdk): clients for Corfedo's public API and
  integrations for AI frameworks

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

Apache-2.0, see [LICENSE](LICENSE) and [NOTICE](NOTICE). Corfedo names, logos and brand assets are reserved.
