# Contributing

Each skill is a directory under `skills/` with a `SKILL.md` and, where needed, a `references/` directory that
`SKILL.md` links to. The `SKILL.md` front matter holds the skill's `name`, which matches its directory, and a
`description` that says what the skill does and when an agent should use it.

Skills describe the released Corfedo, its MCP tools, the released `corfedo` CLI and the installer, and link to
[docs.corfedo.ai](https://docs.corfedo.ai) for the complete reference instead of copying it. Corfedo's MCP server
tells connected agents which tools their connection offers and describes each tool. The `corfedo` skill covers what
that leaves out: choosing between MCP and the CLI, the order of a search, the query language and the CLI commands.

Before you open a pull request, install the skills into a test project and use them with at least one agent:

```sh
npx skills add ./ -a claude-code -p -y
```

Commit messages follow [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/) as described in the
[organization contributing guide](https://github.com/corfedo/.github/blob/main/CONTRIBUTING.md#commit-messages).

Pull requests and security reports follow the same guide. Contributions are licensed under Apache-2.0, the license of
this repository. No contributor license agreement is required.
