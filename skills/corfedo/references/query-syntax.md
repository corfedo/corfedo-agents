# Query syntax

One query language serves `search_code` over MCP and `corfedo search` in the CLI. It follows Sourcegraph's keyword
syntax. The complete reference, with every filter, value and limit, is
[Search syntax](https://docs.corfedo.ai/reference/search-syntax/).

## Terms

| Query | Finds |
| --- | --- |
| `where are webhook signatures verified` | Files about that behaviour, the most relevant first |
| `RefundPolicy` | Files that declare or use the name, with its declaration ranked high |
| `"connection refused"` | Files that contain the phrase, in any letter case |
| `/retry_\w+\(/` | Files where the RE2 regular expression matches |
| `retry AND backoff` | Files that contain both words |
| `"RetryPolicy" OR "BackoffPolicy"` | Files that contain either name |
| `retry -file:test` | Files about retries whose path does not match `test` |

## Filters

| Filter | Example | Narrows to |
| --- | --- | --- |
| `repo:` | `repo:payments`, `repo:^github\.com/acme/` | Repositories whose full name matches the regular expression |
| `org:` | `org:acme` | Repositories of that owner, compared exactly |
| `context:` | `context:"Backend services"` | Repositories of a saved context |
| `file:` | `file:\.go$`, `file:^src/` | Files whose path matches the regular expression |
| `lang:` | `lang:go`, `lang:ts` | Files in that language |
| `sym:` | `sym:^Test` | Files that declare a symbol whose name matches |
| `kind:` | `kind:method` | Files that declare a symbol of that kind |
| `depends_on:` | `depends_on:npm/lodash@<4.17.21` | Repositories that use the package, optionally at matching versions |
| `affected_by:` | `affected_by:CVE-2021-44228` | Repositories with an open finding for the advisory |

Prefix a filter with `-` to exclude what it matches: `-repo:legacy`, `-lang:markdown`.

## Options

| Option | Effect |
| --- | --- |
| `type:symbol` | Returns declarations instead of files. `discount policy type:symbol` finds `DiscountPolicy` and `discount_policy`. |
| `type:path` | Matches the words against file paths instead of content |
| `type:repo` | Returns repositories whose names match |
| `select:repo` | Returns the repositories that contain matching files |
| `case:yes` | Phrases, regular expressions, `file:` and `sym:` match letter case |
| `timeout:30s` | Lets a search run longer than the default 5 seconds, up to 15 seconds |

## Mistakes to avoid

- **Bare words are ranked, not required.** A file needs only one of the words. Join words with uppercase `AND`, or
  quote the phrase, when each must appear.
- **Lowercase `or` and `and` between bare words are words.** `retry or backoff` is not an
  alternative. Write `retry OR backoff`. Between phrases, regular expressions, filters and groups, lowercase works
  too: `"retry" or "backoff"`, `lang:go or lang:rust`.
- **Short and common words are dropped.** Words under three characters and words such as `how`, `where` and `find`
  are not searched. Quote them to search them: `"fn"`, `"io"`, `"--force"`.
- **A name with capitals matches that letter case.** `RefundPolicy` does not find `refundPolicy`. A lowercase word
  such as `refund` matches any case, at the start of an identifier or a part of one.
- **A negated term needs a positive one beside it.** `retry -file:test` works. `-file:test` alone is rejected.
- **`-file:test` matches paths, not tests.** Test folders with other names, such as `spec/`, need their own filter.
- **Repository filters apply to the whole query.** They cannot share a group with search terms. Write
  `repo:payments (timeout OR deadline)`, not `(repo:payments timeout) OR deadline`. Several repositories go in one
  group joined by lowercase `or`: `(repo:payments or repo:billing) refund`.
- **Only double quotes make a phrase.** Single quotes are ordinary characters.
- **Quote text that looks like syntax.** `"AND"`, `"repo:x"`, `"/a/"`.
- **Regular expressions are RE2.** No backreferences or lookaround.
- **No history.** Corfedo searches the indexed commit of each repository. `rev:`, `branch:`, `author:`, `before:`,
  `type:diff` and `type:commit` are rejected.

A query that does not parse is not searched. Over MCP it fails with `invalid_argument` and a message that names the
problem. `corfedo search` exits 2 with `invalid_request` and no explanation, so check the query against the rules on
this page.
