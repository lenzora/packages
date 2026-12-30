# Lenzora Packages

Official public CLI and SDK distribution repository for [Lenzora](https://lenzora.app) visual regression testing.

Packages are published here as zero-auth GitHub Release tarballs (`.tgz`) with SHA-256 checksums. Future npm registry releases will use the exact same package names (`@lenzora/cli`, `@lenzora/playwright`, `@lenzora/cypress`), exports, and CLI commands.

## Packages

| Package | Version | Direct GitHub Release Install | Docs |
| --- | --- | --- | --- |
| [`@lenzora/cli`](packages/cli/README.md) | `1.0.0` | `npm install -g https://github.com/lenzora/packages/releases/download/cli-v1.0.0/lenzora-cli-1.0.0.tgz` | [CLI docs](https://lenzora.app/docs/integrations/cli) |
| [`@lenzora/playwright`](packages/playwright-sdk/README.md) | `1.0.0` | `npm install --save-dev https://github.com/lenzora/packages/releases/download/playwright-sdk-v1.0.0/lenzora-playwright-1.0.0.tgz` | [Playwright SDK docs](https://lenzora.app/docs/integrations/playwright-sdk) |
| [`@lenzora/cypress`](packages/cypress-sdk/README.md) | `1.0.0` | `npm install --save-dev https://github.com/lenzora/packages/releases/download/cypress-sdk-v1.0.0/lenzora-cypress-1.0.0.tgz` | [Docs](https://lenzora.app/docs) |

## Quick Install (Zero Auth Required)

### `@lenzora/cli`

```bash
npm install -g https://github.com/lenzora/packages/releases/download/cli-v1.0.0/lenzora-cli-1.0.0.tgz
# or run without global install
npx --yes --package=https://github.com/lenzora/packages/releases/download/cli-v1.0.0/lenzora-cli-1.0.0.tgz lenzora --help
```

### `@lenzora/playwright`

```bash
npm install --save-dev https://github.com/lenzora/packages/releases/download/playwright-sdk-v1.0.0/lenzora-playwright-1.0.0.tgz
# or with pnpm
pnpm add -D https://github.com/lenzora/packages/releases/download/playwright-sdk-v1.0.0/lenzora-playwright-1.0.0.tgz
```

### `@lenzora/cypress`

```bash
npm install --save-dev https://github.com/lenzora/packages/releases/download/cypress-sdk-v1.0.0/lenzora-cypress-1.0.0.tgz
# or with pnpm
pnpm add -D https://github.com/lenzora/packages/releases/download/cypress-sdk-v1.0.0/lenzora-cypress-1.0.0.tgz
```

## Verify SHA-256 Checksums

Each release attaches a matching `.sha256` file alongside its `.tgz` tarball. Example:

```bash
curl -fsSL -O https://github.com/lenzora/packages/releases/download/cli-v1.0.0/lenzora-cli-1.0.0.tgz
curl -fsSL -O https://github.com/lenzora/packages/releases/download/cli-v1.0.0/lenzora-cli-1.0.0.tgz.sha256
sha256sum -c lenzora-cli-1.0.0.tgz.sha256
```

## Links

- Website: https://lenzora.app
- Documentation: https://lenzora.app/docs
- Security: https://lenzora.app/security
- License: MIT (see [LICENSE](LICENSE))
