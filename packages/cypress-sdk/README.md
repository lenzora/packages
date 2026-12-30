# `@lenzora/cypress`

Thin Cypress visual snapshot upload SDK for [Lenzora](https://lenzora.app). Captures PNG screenshots directly inside your Cypress runner and uploads them to Lenzora for baseline management, pixel + DOM diffing, and visual review without launching server-side capture browsers.

## Installation

### From GitHub Releases (available now — zero auth required)

```bash
npm install --save-dev https://github.com/lenzora/packages/releases/download/cypress-sdk-v1.0.0/lenzora-cypress-1.0.0.tgz
# or with pnpm
pnpm add -D https://github.com/lenzora/packages/releases/download/cypress-sdk-v1.0.0/lenzora-cypress-1.0.0.tgz
```

### From npm (once published)

```bash
npm install --save-dev @lenzora/cypress
# or
pnpm add -D @lenzora/cypress
```

### From a local tarball or repository path

Before `@lenzora/cypress` is published to npm (or when testing local changes), build and pack the package into a `.tgz` tarball from the Lenzora repository root:

```bash
pnpm --dir packages/cypress-sdk build
pnpm --dir packages/cypress-sdk pack
```

Then install the generated tarball (or reference the local directory directly) in your consumer project:

```bash
# Install from packed tarball
npm install --save-dev /path/to/lenzora/packages/cypress-sdk/lenzora-cypress-1.0.0.tgz
# or with pnpm
pnpm add -D /path/to/lenzora/packages/cypress-sdk/lenzora-cypress-1.0.0.tgz

# Or install directly from a local checkout path
npm install --save-dev /path/to/lenzora/packages/cypress-sdk
```

## Requirements

- Node.js `>= 20`
- Cypress `>= 12` (optional peer dependency)
- Environment variables:
  - `LENZORA_API_TOKEN` (Bearer CLI/API token with `project.snapshots.create`)
  - `LENZORA_ORG_ID`
  - `LENZORA_PROJECT_ID`
  - `LENZORA_API_URL` (optional, defaults to `https://lenzora.app`)

## Setup

### 1. Register the Node upload task in `cypress.config.ts`

```ts
import { defineConfig } from 'cypress';
import { registerLenzoraTasks } from '@lenzora/cypress/plugin';

export default defineConfig({
  e2e: {
    setupNodeEvents(on, config) {
      return registerLenzoraTasks(on, config);
    },
  },
});
```

### 2. Register `cy.lenzoraSnapshot` in `cypress/support/e2e.ts`

```ts
import { registerLenzoraCommands } from '@lenzora/cypress/commands';

registerLenzoraCommands();
```

### 3. Capture visual checks in tests

```ts
it('matches checkout summary', () => {
  cy.visit('/checkout');
  cy.lenzoraSnapshot('checkout-summary', {
    hideCookieBanners: true,
    stabilizeStickyElements: true,
    mask: ['.dynamic-timestamp'],
    viewports: ['iphone-16-pro', 'desktop'],
    failOnRegression: true,
  });
});
```
