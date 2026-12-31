# Lenzora Packages

Official public distribution repository for [Lenzora](https://lenzora.app) visual regression testing companions — CLI, Playwright & Cypress SDKs, WordPress Companion Plugin, and Chrome/Firefox MV3 Browser Extensions.

Packages are published both as **zero-auth GitHub Release archives** (recommended for local dev and CI without extra registry config) and to **GitHub Packages** (`https://npm.pkg.github.com`, for teams already authenticating with `GITHUB_TOKEN`). Future npmjs registry releases for `@lenzora/cli`, `@lenzora/playwright`, and `@lenzora/cypress` will use the exact same package names, exports, and CLI commands.

For CI workflows, use the public GitHub Action: **[`lenzora/action@v1`](https://github.com/lenzora/action)**.

## Packages & Downloads

| Artifact | Version | Direct Zero-Auth Download / Install | Docs |
| --- | --- | --- | --- |
| [`@lenzora/cli`](packages/cli/README.md) | `1.0.1` | `npm install -g https://github.com/lenzora/packages/releases/download/cli-v1.0.1/lenzora-cli-1.0.1.tgz` | [CLI docs](https://lenzora.app/docs/integrations/cli) |
| [`@lenzora/playwright`](packages/playwright-sdk/README.md) | `1.0.0` | `npm install --save-dev https://github.com/lenzora/packages/releases/download/playwright-sdk-v1.0.0/lenzora-playwright-1.0.0.tgz` | [Playwright SDK docs](https://lenzora.app/docs/integrations/playwright-sdk) |
| [`@lenzora/cypress`](packages/cypress-sdk/README.md) | `1.0.0` | `npm install --save-dev https://github.com/lenzora/packages/releases/download/cypress-sdk-v1.0.0/lenzora-cypress-1.0.0.tgz` | [Docs](https://lenzora.app/docs) |
| `lenzora-companion` (WordPress) | `1.0.0` | [`lenzora-companion-1.0.0.zip`](https://github.com/lenzora/packages/releases/download/wp-plugin-v1.0.0/lenzora-companion-1.0.0.zip) | [WordPress docs](https://lenzora.app/docs/integrations/wordpress-plugin) |
| Browser Extensions (Chrome & Firefox MV3) | `1.0.0` | [`lenzora-chrome-1.0.0.zip`](https://github.com/lenzora/packages/releases/download/browser-extension-v1.0.0/lenzora-chrome-1.0.0.zip) · [`lenzora-firefox-1.0.0.zip`](https://github.com/lenzora/packages/releases/download/browser-extension-v1.0.0/lenzora-firefox-1.0.0.zip) | [Extension docs](https://lenzora.app/docs/integrations/browser-extension) |
| GitHub Action | `v1` (`1.0.0`) | `uses: lenzora/action@v1` ([repo](https://github.com/lenzora/action)) | [GitHub docs](https://lenzora.app/docs/integrations/github-app) |

## Quick Install (Zero Auth Required)

### `@lenzora/cli`

```bash
npm install -g https://github.com/lenzora/packages/releases/download/cli-v1.0.1/lenzora-cli-1.0.1.tgz
# or run without global install
npx --yes --package=https://github.com/lenzora/packages/releases/download/cli-v1.0.1/lenzora-cli-1.0.1.tgz lenzora --help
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

## Install from GitHub Packages (requires GitHub token)

GitHub Packages requires authentication with a GitHub token carrying `read:packages` (even for public packages). Add this to `.npmrc`:

```ini
@lenzora:registry=https://npm.pkg.github.com
//npm.pkg.github.com/:_authToken=${GITHUB_TOKEN}
```

Then install using the scoped package names:

```bash
npm install -g @lenzora/cli@1.0.1
npm install --save-dev @lenzora/playwright@1.0.0
npm install --save-dev @lenzora/cypress@1.0.0
```

## Verify SHA-256 Checksums

Each release attaches a matching `.sha256` file alongside its archive. Example:

```bash
curl -fsSL -O https://github.com/lenzora/packages/releases/download/wp-plugin-v1.0.0/lenzora-companion-1.0.0.zip
curl -fsSL -O https://github.com/lenzora/packages/releases/download/wp-plugin-v1.0.0/lenzora-companion-1.0.0.zip.sha256
sha256sum -c lenzora-companion-1.0.0.zip.sha256
```

## Links

- Website: https://lenzora.app
- Documentation: https://lenzora.app/docs
- GitHub Action: https://github.com/lenzora/action
- Security: https://lenzora.app/security
- License: MIT (see [LICENSE](LICENSE))
