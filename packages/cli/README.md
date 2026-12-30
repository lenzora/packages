# `@lenzora/cli`

Official standalone CLI for [Lenzora](https://lenzora.app) — run deterministic cloud visual verification, authenticate across macOS / Linux / Windows, tunnel localhost previews safely, and serve the Lenzora MCP stdio bridge.

## Installation

### From GitHub Releases (available now — zero auth required)

```bash
npm install -g https://github.com/lenzora/packages/releases/download/cli-v1.0.0/lenzora-cli-1.0.0.tgz
# or run without global install
npx --yes --package=https://github.com/lenzora/packages/releases/download/cli-v1.0.0/lenzora-cli-1.0.0.tgz lenzora --help
```

### From npm (once published)

```bash
npx @lenzora/cli --help
# or
npm install -g @lenzora/cli
```

### From a local tarball or repository path

Before `@lenzora/cli` is published to npm (or when testing local changes), build and pack the package into a `.tgz` tarball from the Lenzora repository root:

```bash
pnpm --dir packages/cli build
pnpm --dir packages/cli pack
```

Then install or run from the generated tarball (or link the local directory):

```bash
# Install globally from packed tarball
npm install -g /path/to/lenzora/packages/cli/lenzora-cli-1.0.0.tgz
# or link locally from packages/cli
pnpm --dir packages/cli link --global
```

## Authentication

### Interactive Browser Login (macOS, Linux, Windows)

```bash
lenzora auth login
```

- Uses macOS Keychain (`security`), Linux `libsecret` (`secret-tool`) with an encrypted `0600` fallback (`$XDG_CONFIG_HOME/lenzora/credentials.json`), or Windows DPAPI (`%APPDATA%\lenzora\credentials.dat`).
- Always prints the authorization URL to stderr; pass `--no-browser` for SSH, WSL, or container environments.

### Inspect Session & Sign Out

```bash
lenzora auth whoami
lenzora auth sessions list
lenzora auth logout
```

### CI / Non-Interactive Auth

Set `LENZORA_API_KEY` (`lz_live_...`) in your CI environment.

## Project Initialization

```bash
lenzora init --org <orgId> --project <projectId> --url https://staging.example.com --with-github-action
```

Creates `lenzora.config.json` (and optionally `.github/workflows/lenzora.yml` referencing the early-access `alimuzzaman/lenzora@v1` Action, or you can invoke `POST /api/v1/orgs/{orgId}/projects/{projectId}/verify` directly). When signed in, `lenzora init` auto-detects organizations and projects via the API.

## Visual Verification (`lenzora verify`)

Verify a staging or preview URL against your project's baseline:

```bash
lenzora verify --url https://staging.example.com --org <orgId> --project <projectId>
```

Multi-page verification (`BASELINE_VS_URL`):

```bash
lenzora verify --multi-page --target-base-origin https://staging.example.com --org <orgId> --project <projectId>
```

Options:

- `--viewport <WIDTHxHEIGHT>` (default `1280x800`)
- `--baseline <snapshotId>` (explicit baseline override)
- `--wait` / `--no-wait` (default `--wait`)
- `--fail-on-regression` / `--no-fail-on-regression` (default fail on regression)
- `--timeout <seconds>` (default `300`)
- `--wp-cache-bypass` (appends `?nocache=1`)
- `--ua-preset <preset>` (e.g. `adsbot-google@1`)
- `--json`

## Localhost Tunnel Verification (`lenzora verify --local`)

Verify a local dev server using Lenzora's cloud Linux Chromium workers without disabling SSRF protections:

```bash
lenzora verify --local http://localhost:3000 --org <orgId> --project <projectId>
```

- Uses `cloudflared` (`trycloudflare.com`) by default and guarantees tunnel process teardown on completion or `SIGINT`/`SIGTERM`.
- Pass `--tunnel-cmd "ngrok http {url}"` (or any custom HTTPS tunnel command) to use an alternative tunnel provider.

## MCP Stdio Server

```bash
LENZORA_MCP_BASE_URL=https://lenzora.app \
LENZORA_MCP_ORGANIZATION_ID=<orgId> \
LENZORA_MCP_ACCESS_TOKEN=<token> \
lenzora mcp
```
