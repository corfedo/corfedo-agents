---
name: corfedo
description: Search, read and ask about code across the repositories a Corfedo workspace indexes, through Corfedo's MCP tools or the corfedo CLI. Use when a task needs code outside the current checkout, such as another service, a shared library, every caller of an API across repositories, which repositories use a package or are affected by an advisory, or when the user mentions Corfedo.
---

# Using Corfedo

Corfedo searches and reads the repositories a workspace has indexed, across code hosts, and answers questions about
them with Corfedo AI. You reach it in one of two ways:

- **MCP tools** such as `search_code`, `find_usages` and `read_file`, when the user has connected Corfedo to you as an
  MCP server. Their names may carry a prefix, such as `mcp__corfedo__search_code`.
- **The `corfedo` CLI**, when it is installed and signed in. [references/cli.md](references/cli.md) maps each task to
  a command.

The query language is the same in both. [references/query-syntax.md](references/query-syntax.md) has the parts you
need most and the mistakes to avoid.

## Choose the route

1. If Corfedo's MCP tools are available, use them. The server's instructions say which tools this connection offers
   and when to use each. Follow them.
2. Otherwise, if `corfedo` is on the `PATH`, run `corfedo connection show`.
   - Exit 0: the CLI is signed in to a workspace. Use it.
   - Exit 2 with `profile_required`: there is no default profile. Run `corfedo profile list`. If profiles exist, ask
     the user which one to use and pass it with `--profile NAME`.
   - Exit 3: the user must sign in again.
   - Exit 9 with `credential_store_unavailable`: the keyring that holds the sign-in is locked, for example over SSH.
     The user unlocks it by signing in to the desktop, or signs in again.
3. If neither works, tell the user. Do not sign in for them: sign-in opens their browser. Point them to
   [Connect a coding agent](https://docs.corfedo.ai/get-started/connect-a-coding-agent/) for MCP or
   [Install the CLI](https://docs.corfedo.ai/connect/cli/) and
   [Sign in](https://docs.corfedo.ai/connect/cli/sign-in-and-profiles/) for the CLI. To set up Corfedo itself, use
   the `install-corfedo` skill.

## When to use Corfedo

- For code in the current checkout, your own file search is faster and sees uncommitted changes. Use Corfedo for the
  repositories you do not have locally, and for questions across many of them.
- Corfedo answers from the commit it indexed, which can lag behind the remote branch and differs from local edits.
  Every result names its repository, path and revision.
- It answers only for the repositories this connection may read. A missing repository can be outside that set,
  rather than absent.

## Find and read code

1. **Search.** Start with a description of the behaviour or the identifiers you know:
   `where are webhook signatures verified`, `RefundPolicy`. Results come most relevant first.
2. **Narrow.** When the results spread too wide, add filters: `repo:payments`, `lang:go`, `file:^src/`,
   `-file:test`. Quote exact text: `"connection refused"`. Use a regular expression for a pattern: `/retry_\w+\(/`.
3. **Read before you rely on it.** Read the lines a result points to before you build on them or cite them. When you
   continue from a result, pass its revision, so every read refers to the same commit.
4. **Follow names.** To find callers and other uses of an identifier across repositories, use `find_usages` over MCP.
   The CLI has no equivalent: search for the name in double quotes, which also finds it in comments and strings, and
   use `corfedo symbols NAME` for its declarations. Two repositories can declare different symbols with the same name,
   so narrow to the repositories of the declaration you follow.
5. **Page.** When a result ends with a continuation, pass it to see more. Asking the same query again returns the
   same first page.

Run independent calls in parallel, for example a search in two repositories, or reads of several files.

## Dependencies and security findings

- Which repositories use a package, which versions and where: `find_package` over MCP, `corfedo packages uses` in
  the CLI. It covers every repository you can read, so do not repeat it with a search per repository.
- A package listed as direct is declared in a manifest. To find the code that imports it, search for the import
  text.
- Vulnerabilities: `list_security_findings` and `list_advisories` over MCP, `corfedo security findings` and
  `corfedo security advisory ID` in the CLI.
- To search only the repositories that use a package or are affected by an advisory, add `depends_on:npm/lodash` or
  `affected_by:CVE-2021-44228` to a code search.

These need the connection's **Dependencies** and **Security findings** permissions.

## Ask Corfedo AI

For a broad question, one that needs many searches and reads across repositories, hand it to Corfedo AI instead of
running the searches yourself: how a mechanism works across services, every place something is used, or a report over
many files. It works on the Corfedo server, so it does not use your context, and it answers with citations you can
read.

- Over MCP: call `ask` with the question, then `ask_output` with the `conversation_id` until it returns the answer.
  Pass the same `conversation_id` to `ask` for a follow-up. `ask_cancel` stops a question you no longer need.
- In the CLI: `corfedo ask 'QUESTION' --format json --no-stream`, with `--repo NAME` once per repository to limit
  the repositories and `--continue` for a follow-up.

Each question uses the workspace's AI budget and takes longer than a search. Use the search and read tools directly
for a single lookup. Read the lines an answer cites before you build on them. When the `ask` tools are not offered, or
the CLI reports that Corfedo AI is off, say so and do the investigation with the search and read tools.

## Report what you found

Cite each finding as repository, path and lines, with the revision when it matters, for example
`github.com/acme/payments src/Refunds/RefundPolicy.cs:40-58 @3f2a1c9`. Say when a search was cut short, ran out of
time or left out words, as its result says, rather than presenting a partial result as complete.

## When a call fails

| Result | What to do |
| --- | --- |
| `invalid_argument` over MCP, `invalid_request` (exit 2) in the CLI | The query or an argument is not valid. Check the query against [references/query-syntax.md](references/query-syntax.md) and fix it. Over MCP the message names the problem. |
| A tool you expected is not offered | The connection was authorized without that permission, or, for `ask`, `ask_output` and `ask_cancel`, the workspace does not offer Corfedo AI to MCP clients. The server's instructions say which. Tell the user. |
| `missing_scope` (CLI exit 4) | The connection lacks the permission the message names. Tell the user. |
| `unauthenticated` over MCP, `authentication_required` or `reauthorization_required` (exit 3) in the CLI | Ask the user to sign in again. In Claude Code they do it from `/mcp`. |
| `repository_not_found` (CLI exit 5) | The repository is not indexed or not readable by this connection. List the repositories to check the name. |
| `ambiguous_repository` (CLI exit 2) | More than one repository has that name. Use the full name from the candidates the error lists. |
| Outcome `not_found` from `read`, `tree` or `outline` (exit 5) | The path does not exist at that revision. |
| `stale_revision` over MCP, outcome `stale` (exit 5) in the CLI | The revision you passed is no longer served. Read again at the current revision, which an MCP error names as `currentRevision`. |
| The AI spending limit is reached | Tell the user when it resets, as the result says, and continue with the search and read tools. |
| Any other failure | Report it to the user with its `correlationId`, which their administrator needs. The CLI prints it only with `--format json`, so run the command again with it. |

[MCP troubleshooting](https://docs.corfedo.ai/connect/mcp/troubleshooting/) covers connection problems.
