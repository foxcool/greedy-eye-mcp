<p align="center"><img src="docs/logo.svg" width="128" alt="Greedy Eye logo"></p>

# greedy-eye-mcp

> **This repository is archived.** The MCP server is now part of the backend:
> run `eyectl mcp` from the [releases of greedy-eye](https://github.com/foxcool/greedy-eye/releases),
> v0.38.0 or later. In a client's configuration set the command to `eyectl` with
> the argument `mcp`; the environment variables stay. See
> [docs/eyectl.md](https://github.com/foxcool/greedy-eye/blob/main/docs/eyectl.md).

An [MCP](https://modelcontextprotocol.io) server that exposes the greedy-eye
backend to MCP clients (Claude and others) over **stdio**. The client launches
the binary directly and talks to it over stdin/stdout. Each tool is a thin, typed
proxy onto a backend **Connect-RPC** call.

## Quickstart

```bash
# 1. Resolve deps and build
make bootstrap            # -> bin/server

# 2. Run it manually (normally the MCP client launches it for you)
GREEDY_EYE_BACKEND_URL=http://localhost:8080 ./bin/server
```

This module depends on the backend Go module `github.com/foxcool/greedy-eye`
for the API contract, at the published tag `go.mod` requires.

The process speaks JSON-RPC over stdout; all logs go to stderr.

## Connecting a client

Point claude desktop/code at the built (or released) binary:

```json
{
  "mcpServers": {
    "greedy-eye": {
      "command": "/absolute/path/to/greedy-eye-mcp",
      "env": {
        "GREEDY_EYE_BACKEND_URL": "https://your-eye-host",
        "GREEDY_EYE_AUTH_TOKEN": "psn_..."
      }
    }
  }
}
```

Prebuilt binaries per OS/arch are published as archives via
[GoReleaser](https://goreleaser.com) (`make release`); `make snapshot` builds
them locally into `dist/`.

## Checking which build is running

A local `bin/server` is an untracked build that no release updates, so it can
drift from the released binary. The server states its build three ways:

- **stderr at startup** — the `starting MCP stdio server` log line has a `build`
  field (client MCP logs usually capture it).
- **MCP server info** — the `version` the server returns on connect.
- **Tool** — `eye_get_server_version` returns the same string.

The string looks like `v0.3.0 (commit 0123456789ab, built 2026-03-04T05:06:07Z)`.
`make build` and the release build inject the version, commit and time. A plain
`go build` has none, so it reports `dev` plus the embedded VCS revision, with
`-dirty` appended for a modified tree.

The backend's version is not reported alongside: the pinned backend API has no
version or build RPC to ask for it.

## Configuration

All configuration is via environment variables:

| Variable                  | Default                  | Description                                            |
| ------------------------- | ------------------------ | ------------------------------------------------------ |
| `GREEDY_EYE_BACKEND_URL`  | `http://localhost:8080`  | Base URL of the greedy-eye Connect-RPC backend.        |
| `GREEDY_EYE_AUTH_TOKEN`   | _(empty)_                | psina personal access token, sent as `Authorization: Bearer`. Required behind psina ForwardAuth; empty for direct-to-eye dev. |
| `BACKEND_PROTOCOL`        | `connect`                | `connect` or `grpc`.                                   |
| `REQUEST_TIMEOUT`         | `30s`                    | Per-call timeout to the backend, for every call but an account sync. |
| `SYNC_TIMEOUT`            | `4m`                     | Timeout of `eye_sync_account`, which can read a wallet's whole transfer history. The backend stops a sync by itself after 3 minutes. The MCP client may have a shorter tool timeout of its own. |
| `ENABLE_MUTATIONS`        | `false`                  | Gate for write tools (manual accounts, batch import, asset triage, spending). |

### Minting an auth token

The backend sits behind Traefik with a psina ForwardAuth middleware. Mint a
long-lived **personal access token** and put the returned `psn_...` secret in
`GREEDY_EYE_AUTH_TOKEN`. Two ways:

- **Frontend** — the `/settings` page (Access tokens) creates, lists, and revokes
  tokens; the secret is shown once.
- **API** — `auth.v1.AuthService/CreatePersonalAccessToken` (authenticated with a
  normal access token); revoke via `RevokePersonalAccessToken`.

## Tools

Read-only by default. Names are namespaced with `eye_`.

- `eye_list_assets` (filter by `identity_verdict` to review the scam-filter quarantine), `eye_get_asset`
  (names the canonical asset of a linked row and the members of a canonical one in
  `underlying`, `members` and `link_note`)
- `eye_list_asset_candidates` (pairs of same-symbol assets that may be the same
  real thing, with the signals for choosing between a merge and a link; paged,
  admin-only, recommends nothing)
- `eye_get_latest_price` (adds a human-readable price), `eye_list_price_history`
- `eye_get_yield_rates` (what DeFi pools, US Treasuries, RUONIA, OFZ and
  corporate bonds pay per year, each with its premium over the risk-free rate of
  its own currency or the reason it has none; the first 10 of each kind unless
  `limit` says otherwise. A high rate is shown as a sign of risk, and the tool
  gives no investment advice)
- `eye_get_yield_alerts` (rate jumps and money leaving a DeFi pool; open events,
  or everything raised since a given time, with a count of the pools that could
  not be measured)
- `eye_list_portfolios`, `eye_get_portfolio`, `eye_list_accounts`, `eye_list_holdings`
- `eye_calculate_portfolio_value` (adds a human-readable total and a `coverage_note`)
- `eye_list_rules`, `eye_get_rule`, `eye_simulate_rule` (dry-run only)
- `eye_get_heatmap` (portfolio treemap: value-sized, change-%-colored nodes;
  linked assets share one leaf that lists them in `members`, `split_rows=true`
  draws them apart)
- `eye_get_account_health` (per account and price source: whether it produces
  anything and if not, why; restated in a `health_note`)
- `eye_list_ledger` (an account's ledger events with their legs, oldest first;
  filter by asset and `executed_at` range; adds leg amounts in asset units; an
  outflow carries its `expense_kind`, `category_id` and `counterparty`)
- `eye_list_unclassified_outflows` (transfers out nobody has classified yet, with
  account, asset, amount, counterparty and transaction hash; filter by account
  and `executed_at` range)
- `eye_list_expense_categories` (the two-level category tree)
- `eye_spending_report` (spending by month and category, with the unclassified
  part and the outflows no price covers named)
- `eye_get_burn` (what a month costs: the observed average and the figure set by
  hand, with the covered months, the unclassified share and the accounts whose
  spending is not seen; `UNKNOWN` when too few months are covered)
- `eye_list_planned_expenses` (the one-off expenses the user expects, with the
  overdue ones marked)
- `eye_get_expense_forecast` (money needed for the next N months: burn times N
  plus the planned expenses; names the overdue plans and the plans with no rate,
  which no total includes, and gives no total when the burn is unknown)
- `eye_get_runway` (how many months the liquid money lasts: with the income,
  without it, and on the stable part alone; a length that cannot be stated has a
  status and a reason and no number)

Both valuation tools cover **priced holdings only**: a position with no usable
quote stays out of the total and draws no tile. They report what is missing in
`coverage` (counts plus a capped list, with a reason per holding) and restate it
in plain words in `coverage_note`, so an assistant summarising the result
qualifies the number instead of presenting a partial total as the whole
portfolio.

With `ENABLE_MUTATIONS=true`, write tools for manual portfolio import are added:

- `eye_create_manual_account` — account without a connector; positions enter by hand or import.
  `dry_run` defaults to **true** and warns when the name is taken
- `eye_find_or_create_asset` — find-first asset resolution by (symbol, market, type); `dry_run` defaults to **true**, commit with `dry_run=false`
- `eye_fetch_external_prices` — refresh prices from external sources (spends provider quota)
- `eye_sync_account` — re-read one account from its source (calls the provider, upserts holdings).
  This one and `eye_fetch_external_prices` move no funds but spend provider quota, so `dry_run`
  defaults to **true** here too and asks no provider. The backend has no dry run for either: the
  plan says what would be asked, and `cannot_say` names what it cannot foretell
- `eye_import_positions`, `eye_import_transactions` — batch import with a
  simulation-first contract: `dry_run` defaults to **true** and returns a
  per-item plan (create/update/skip); commit only after the user confirms,
  by repeating the call with `dry_run=false`. Re-importing the same export
  is safe (dedup by `external_id` / `external_ref` or a heuristic). Committed
  positions carry `source=llm_import` and every committed row a shared
  `import_id`. Transactions land in the account's ledger as events with legs.

The full workflow for LLM clients — parsing an export, the dry-run/confirm
contract, verification, failure modes — is in
[docs/importing.md](docs/importing.md).

The same gate adds the **asset triage** tools, for acting on an identity error
rather than only reading one. All four plan under `dry_run=true` by default:

- `eye_unbind_asset_ref` — detach a contract bound to an asset it is not. The
  repair for a counterfeit that merged into a real ticker and inherited its
  price. Frees the contract; the total only changes after `eye_sync_account`.
  A coin id (`coingecko`, `cmc`) is marked released instead of erased, and the
  backend's seed does not assign that asset an id from that source again.
- `eye_set_asset_verdict` — set the identity verdict by hand. Terminal against
  rescoring; `scam` and `impersonation` take every holding of the asset out of
  every total, and `legit` or `suspect` returns them at once.
- `eye_delete_holding` — drop one row. Says so when the row came from sync and
  the next sync will write it back.
- `eye_merge_assets` — fold a duplicate catalogue row into the asset it
  duplicates: holdings, ledger legs, prices, refs, flags, rules and asset links
  move (`members_repointed`, `links_dropped`), the duplicate is deleted.
  Irreversible once committed; the backend refuses when the two are different
  instruments, their positions collide, or the merge would chain asset links or
  put linked assets under a scam or impersonation verdict.

Unbinding and a verdict are deliberately separate actions. A verdict subtracts
the whole asset everywhere; unbinding says one contract is not that asset and
leaves the genuine one alone. Offering them as one control would either hide
real money or leave counterfeit money counted.

Two more tools relate rows without folding them, also under `dry_run=true` by
default:

- `eye_link_asset` — say that an asset is the same real thing as a canonical
  asset, 1:1: a bridged or pegged copy, a listing on another venue. The backend
  refuses a chain of links and a row under a scam or impersonation verdict.
- `eye_unlink_asset` — remove that link.

A link never moves holdings, prices or verdicts and can be undone; a merge
deletes the source row. Derivatives with their own rate or risk (staked or
wrapped coins, LP tokens) must not be linked.

The gate also adds the **spending** tools, which record what the owner says a
transfer out of their accounts was, what they spend and what they expect to
spend. All of them plan under `dry_run=true` by default; the flow is in
[docs/expenses.md](docs/expenses.md):

- `eye_classify_outflows` — mark outflows as spending under a category, a
  one-off spend, a transfer to an own account, or a duplicate.
- `eye_create_expense_category` — add a category or a subcategory.
- `eye_import_outflow` — record by hand, on a manual account, a withdrawal no
  sync can see.
- `eye_set_manual_burn` — set or clear the monthly spending figure chosen by
  hand. It writes that one setting only; there is no general settings writer.
- `eye_create_planned_expense`, `eye_update_planned_expense`,
  `eye_delete_planned_expense` — keep the one-off expenses the forecast counts.

Money-moving operations (`ExecuteRule`, trading, withdrawals) are intentionally
not exposed. See `AGENTS.md`.

## Why a proxy, and why Go

The backend already owns all state and logic. This server only translates MCP
tool calls into Connect-RPC calls, so it is stateless per request. Go fits: a
single static binary, fast startup, goroutines for concurrent outbound calls,
and first-class gRPC/Connect tooling — no runtime to ship.

## Decimals

greedy-eye stores balances and prices as raw integers scaled by a `decimals`
field (uint256 on-chain values overflow int64). Tools return the raw value and,
where useful, a `*_human` field with the decimal point applied.

## Distribution

`make release` runs GoReleaser to build per-OS/arch archives
(`linux`/`darwin` × `amd64`/`arm64`) and publish them to GitHub Releases. No
container image is shipped — the server runs as a local stdio binary launched by
the client. `make snapshot` produces the same archives locally without
publishing.

Tag-triggered releases run in CI with GoReleaser. `make snapshot` builds the
same archives locally.

## API contract

No protos or codegen live here. The contract is imported directly from the
backend Go module (`github.com/foxcool/greedy-eye/api/v1` and its
`apiv1connect` subpackage). See `AGENTS.md` for the dependency setup.
