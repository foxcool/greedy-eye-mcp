# Agent Instructions — greedy-eye-mcp

MCP server that exposes the greedy-eye backend to MCP clients (Claude and others)
over stdio. Each tool is a thin, typed proxy onto a backend Connect-RPC call.

## Architecture

- Transport to clients: **stdio** (mark3labs/mcp-go `ServeStdio`). The client
  launches the binary; JSON-RPC flows over stdin/stdout. **stdout is the
  protocol — all logging must go to stderr.**
- Transport to backend: **Connect-RPC** (`connectrpc.com/connect`). The greedy-eye
  backend speaks Connect/gRPC/gRPC-Web; we default to the Connect protocol over
  HTTP/1.1. `BACKEND_PROTOCOL=grpc` switches to gRPC (HTTP/2; h2c for plaintext).
- This is a pure proxy: tool call -> Connect-RPC call -> response. It holds no
  state of its own. BEAM-style concurrency advantages do not apply here; Go's
  goroutines + a connection pool are the right fit.
- Auth: when `GREEDY_EYE_AUTH_TOKEN` is set, a Connect interceptor
  (`internal/backend/client.go authInterceptor`) attaches `Authorization: Bearer
  <token>` to every backend call. The backend is fronted by psina ForwardAuth,
  which verifies the token (an opaque psina personal access token, `psn_...`) and
  injects `X-User-Id`. We never send `X-User-Id` ourselves — Traefik overwrites
  it from psina's response.

## Protobuf contract

There are no protos or codegen in this repo. The API contract comes from the
backend Go module: we import `github.com/foxcool/greedy-eye/api/v1` (messages)
and `.../api/v1/apiv1connect` (clients) directly. The backend owns the protos
and the generated code; we depend on it.

`go.mod` requires a published backend tag (`require github.com/foxcool/greedy-eye
vX.Y.Z`); there is no `replace`. That requirement is the compatibility contract,
so a build uses the released types, not the sibling checkout. A backend field
added after the pinned tag is invisible here — proto3 drops it as unknown — until
the `require` is bumped: `go get github.com/foxcool/greedy-eye@vX.Y.Z`.

## First-run setup

```bash
make bootstrap   # tidy + build
```

## Layout

- `internal/config/` — env-based configuration.
- `internal/backend/` — Connect-RPC client construction (typed clients from the
  backend `apiv1connect` package).
- `internal/mcpserver/` — MCP server, tool registration, formatting helpers.
- `cmd/server/` — entrypoint (stdio serve loop, logs to stderr).

## Safety: mutating tools are gated

Only read-only / non-mutating tools are registered by default.
`ENABLE_MUTATIONS=true` adds the manual-import write tools
(`eye_create_manual_account`, `eye_find_or_create_asset`,
`eye_import_positions`, `eye_import_transactions` — see
`internal/mcpserver/mutating.go`), the asset triage tools (`triage.go`), the
asset link tools (`links.go`) and the spending tools (`expense.go`,
`spending.go`, `planned.go`). Their contract is simulation-first: import tools default to `dry_run=true`, and the plan must be confirmed by the
user before a commit call with `dry_run=false`.

`ExecuteRule` and anything else that can trigger real trades or withdrawals is
NOT exposed regardless of the flag. Do not expose money-moving operations to an
LLM surface without explicit confirmation semantics.

## Distribution

GoReleaser builds per-OS/arch archives (no Docker image); the binary runs locally
as a stdio server launched by the client. `make snapshot` builds locally,
`make release` publishes to GitHub Releases; a pushed tag runs the same release
in CI.

## Conventions

- Code, comments, and commit messages in English.
- Vendor-specific assistant configs stay in `.gitignore`, never committed.
- Ship working over polished; iterate.
