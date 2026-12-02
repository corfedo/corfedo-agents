# The corfedo CLI

Use these commands when Corfedo's MCP tools are not connected and `corfedo connection show` succeeds. Every command
uses the default profile. Pass `--profile NAME` when the user names another one. `corfedo COMMAND --help` lists a
command's options, and [CLI commands](https://docs.corfedo.ai/reference/cli/) lists them all.

## Read the output

The default text output is the shortest to read. Each result starts with a `repo path @revision` header, a search
names the words it did not search, and a result with more pages ends with a `Continuation:` line.

Add `--format json` when you parse fields. It prints one envelope:

```json
{ "outcome": "complete", "data": { }, "pagination": { "continuation": null, "exhausted": true }, "error": null, "warnings": [] }
```

`outcome` is `complete`, `partial`, `not_found`, `stale`, `unavailable` or `error`. On failure, `error.code` names the
reason and `error.correlationId` identifies the request for the administrator.

## Commands by task

| Task | Command |
| --- | --- |
| List the repositories you can read | `corfedo repositories list` |
| Search code | `corfedo search --query 'QUERY'` |
| Find where a name is declared | `corfedo symbols NAME [--match contains] [--kind method] [--repo 'GLOB']`. `--match` also takes `regex`. |
| Find where a name is used | `corfedo search --query '"NAME"'`, which also finds it in comments and strings |
| Read a file or some of its lines | `corfedo read REPO PATH [--lines 40:80] [--rev SHA]` |
| List a directory | `corfedo tree REPO [DIR] [--rev SHA]` |
| List the declarations in a file | `corfedo outline REPO PATH [--rev SHA]` |
| Packages of a repository | `corfedo dependencies REPO [--vulnerable]` |
| Repositories that use a package | `corfedo packages uses ECOSYSTEM/NAME [--origin installed --version V]` |
| Vulnerability findings | `corfedo security findings [--repo NAME] [--severity critical]` |
| One advisory | `corfedo security advisory ID` |
| Ask Corfedo AI | `corfedo ask 'QUESTION' --format json --no-stream [--repo NAME]`, with `--repo` once per repository |
| Follow up on the last answer | `corfedo ask 'QUESTION' --continue --format json --no-stream` |

`REPO` is the full name, such as `github.com/acme/payments`, or `acme/payments` when only one repository you can read
has that name. Put queries, questions and globs in single quotes, so the shell does not expand backticks, `$` or
`*` in them. Write a single quote inside them as `'\''`.

To read the same commit as an earlier result, pass its revision with `--rev`.

## More results

A command prints one page and, when there are more, the value that continues it. How you pass that value depends on
the command:

- `repositories list`, `dependencies`, `packages uses`, `security findings` and `security advisories` take
  `--cursor VALUE`.
- `search`, `tree` and `outline` take it as `continuation` in the request, which `--request -` reads from standard
  input. See the example below.
- `symbols` returns one page. Narrow the name, `--kind` or `--repo` instead.

To read every page at once, add `--all --format jsonl` to a command that offers `--all` (`corfedo COMMAND --help`).
It stops after 20 pages or 8 MiB, with the outcome `partial`. Raise the limits with `--max-pages` and
`--max-output-bytes` only when the task needs every result. `corfedo schema --command NAME` lists the fields a request
takes.

Continue a search:

```sh
printf '%s\n' '{"query": "\"RetryPolicy\"", "continuation": "VALUE"}' | corfedo search --request - --format json
```

## Corfedo AI

`ask` needs the **Ask Corfedo AI** permission, and an administrator must turn on **Corfedo AI** under **SDK and API** in
the workspace's client access settings. Without them it exits 4 with `missing_scope` or `permission_denied`. Without `--no-stream` it streams
progress, which you do not need. `--timeout` does not cut off a long answer.

## Exit codes

| Code | Meaning |
| --- | --- |
| 0 | Complete result |
| 2 | Usage error, such as an invalid query or a repository name that matches more than one repository |
| 3 | The user must sign in again |
| 4 | A permission is missing (`missing_scope`, named in the message), or Corfedo AI is off for the API (`permission_denied`) |
| 5 | Not found, or a revision that is no longer served |
| 6 | Unavailable, timed out, or the AI spending limit is reached |
| 7 | Partial result, or an answer limited by its budget |
| 8 | The CLI is older than the workspace. Ask the user to run `corfedo update`. |
| 11 | Corfedo AI failed to answer |
