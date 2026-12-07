# mysql-axi

Two [AXI](https://axi.md) MySQL CLIs for agents, built from one shared core:

| Package | Can write? | Hosts | Use for |
|---|---|---|---|
| [`mysql-axi`](packages/mysql-axi) | **No.** Client-side guard plus read-only session | any | reading any database |
| [`mysql-rw-axi`](packages/mysql-rw-axi) | **Yes.** `exec`, `import`, `db` | loopback and unix sockets only | changing a local dev database |

These are two separate packages, so installing or allowing only `mysql-axi` means an agent has no write command available.

## Documentation

**[mysql-axi](packages/mysql-axi)** (read-only)
- [Safe to auto-approve](packages/mysql-axi#safe-to-auto-approve): what the same agent statements do through the plain `mysql` client, a read-only MCP server and `mysql-axi`, verified in CI
- [How writes are blocked](packages/mysql-axi#how-writes-are-blocked) and [Limitations](packages/mysql-axi#limitations): what the guard does **not** cover
- [Recipes](packages/mysql-axi#recipes): slow queries, orphan rows, collation drift, checking a migration
- [Live overview](packages/mysql-axi#live-overview) and [Agent integration](packages/mysql-axi#agent-integration): a session hook that starts every agent session knowing the tool (`setup hooks`, `--project`, `--local`), or the skill instead
- Benchmarks against the `mysql` client and an MCP server: [Token usage](packages/mysql-axi#token-usage), [Accuracy](packages/mysql-axi#accuracy), [Large tables](packages/mysql-axi#large-tables)
- [Connections](packages/mysql-axi#connections): profiles, keychain, `MYSQL_AXI_URL`

**[mysql-rw-axi](packages/mysql-rw-axi)** (writes, loopback only)
- [What it does](packages/mysql-rw-axi#what-it-does): `exec`, `import`, `db`, and which statements need `--confirm`
- [Recipes](packages/mysql-rw-axi#recipes): restore and compare a dump, dedupe before a unique index, upsert, rerunnable fixes
- [Live overview](packages/mysql-rw-axi#live-overview) and [Agent integration](packages/mysql-rw-axi#agent-integration): a session hook only where writing is wanted (`--local`), or the skill instead
- [Connections](packages/mysql-rw-axi#connections): separate profiles and keychain entries from `mysql-axi`

## Layout

```
packages/core          shared code (private, bundled into both CLIs)
packages/mysql-axi     read-only CLI
packages/mysql-rw-axi  write CLI: exec, import, db, loopback rule
test/                  guard, unit, whole-CLI (mocked mysql2) and integration tests
```

## Development

```sh
pnpm install
pnpm run check              # typecheck, tests, bundle, skill freshness
pnpm run test:integration   # needs Docker: starts a throwaway MySQL 8 on a random loopback port
TOKENS_SUITE=accuracy TOKENS_MODEL=haiku pnpm run test:tokens   # local only, spends model tokens: efficiency|accuracy|large suites
pnpm run tokens:readme      # publish test/tokens/results/<suite>/<model>.json as the README tables
pnpm run safety:readme      # render the safety matrix that test/integration/safety.test.ts verifies
```

Both packages are released together: `npm version patch && git push --follow-tags` bumps the root and both packages, and the Release workflow publishes both on npm (only from a `v*` tag, through the `npm` environment).

MIT licensed.

<!-- axi-tools:start -->
## Other AXI tools

- [`atl-axi`](https://github.com/cmosgh/atl-axi): Atlassian Jira Cloud CLI for agents
- [`bb-axi`](https://github.com/cmosgh/bb-axi): Bitbucket Cloud CLI for agents
- [`hetzner-axi`](https://github.com/cmosgh/hetzner-axi): Hetzner Cloud CLI for agents
- [`mongo-axi`](https://github.com/cmosgh/mongo-axi): Read-only MongoDB CLI for agents, plus `mongo-rw-axi` (write-capable MongoDB CLI for agents, loopback hosts only)
- [`secrets-axi`](https://github.com/cmosgh/secrets-axi): Secrets guard CLI for agents
- [`ts-axi`](https://github.com/cmosgh/ts-axi): TypeScript symbol CLI for agents
<!-- axi-tools:end -->
