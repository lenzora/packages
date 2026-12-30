# @lenzora/playwright

Zero-bloat Playwright and Storybook visual snapshot upload SDK for [Lenzora](https://lenzora.app).

Instead of spinning up extra server-side Chromium instances for authenticated modals, multi-step checkouts, or private Storybooks, `@lenzora/playwright` captures PNG screenshots directly in your existing Playwright runner and uploads them to Lenzora's comparison pipeline.

## Installation

### From GitHub Releases (available now — zero auth required)

```bash
npm install --save-dev https://github.com/lenzora/packages/releases/download/playwright-sdk-v1.0.0/lenzora-playwright-1.0.0.tgz
# or with pnpm
pnpm add -D https://github.com/lenzora/packages/releases/download/playwright-sdk-v1.0.0/lenzora-playwright-1.0.0.tgz
```

### From npm (once published)

```bash
npm install --save-dev @lenzora/playwright
# or
pnpm add -D @lenzora/playwright
```

### From a local tarball or repository path

Before `@lenzora/playwright` is published to npm (or when testing local changes), build and pack the package into a `.tgz` tarball from the Lenzora repository root:

```bash
pnpm --dir packages/playwright-sdk build
pnpm --dir packages/playwright-sdk pack
```

Then install the generated tarball (or reference the local directory directly) in your consumer project:

```bash
# Install from packed tarball
npm install --save-dev /path/to/lenzora/packages/playwright-sdk/lenzora-playwright-1.0.0.tgz
# or with pnpm
pnpm add -D /path/to/lenzora/packages/playwright-sdk/lenzora-playwright-1.0.0.tgz

# Or install directly from a local checkout path
npm install --save-dev /path/to/lenzora/packages/playwright-sdk
```

Requires **Node.js >= 20** and `@playwright/test >= 1.40` (peer dependency).

## Environment Variables & CI Auto-Detection

```bash
export LENZORA_API_URL="https://lenzora.app"
export LENZORA_API_TOKEN="lz_live_..."
export LENZORA_ORG_ID="org_..."
export LENZORA_PROJECT_ID="proj_..."
```

When `branch`, `baseBranch`, `commitSha`, or `gitContext` fields are omitted, `lenzoraSnapshot` automatically detects CI context via `resolveSdkCiContext(process.env)` across:

- **Explicit overrides:** `LENZORA_BRANCH`, `LENZORA_BASE_BRANCH`, `LENZORA_COMMIT_SHA`
- **GitHub Actions:** `GITHUB_HEAD_REF` / `GITHUB_REF_NAME`, `GITHUB_BASE_REF`, `GITHUB_SHA`, `GITHUB_REF` (`refs/pull/<n>/merge`)
- **GitLab CI:** `CI_COMMIT_REF_NAME`, `CI_MERGE_REQUEST_TARGET_BRANCH_NAME`, `CI_COMMIT_SHA`, `CI_MERGE_REQUEST_IID`
- **Bitbucket Pipelines:** `BITBUCKET_BRANCH`, `BITBUCKET_PR_DESTINATION_BRANCH`, `BITBUCKET_COMMIT`, `BITBUCKET_PR_ID`
- **CircleCI:** `CIRCLE_BRANCH`, `CIRCLE_SHA1`, `CIRCLE_PR_NUMBER`
- **Vercel:** `VERCEL_GIT_COMMIT_REF`, `VERCEL_GIT_COMMIT_SHA`
- **Netlify:** `HEAD`, `COMMIT_REF`, `REVIEW_ID`

Non-loopback `apiUrl` endpoints must use `https://` (`http://` is permitted only for `localhost`, `127.0.0.1`, and `[::1]`), and upload requests disallow HTTP redirects (`redirect: 'error'`).

## Playwright Quickstart

```ts
import { test, expect } from '@playwright/test';
import {
  lenzoraSnapshot,
  captureResponsiveSnapshots,
} from '@lenzora/playwright';

test('checkout modal visual check', async ({ page }) => {
  await page.goto('https://app.example.com/checkout');
  await page.getByRole('button', { name: 'Open summary' }).click();

  // Full-page capture with cookie-banner & sticky-header stabilization
  const result = await lenzoraSnapshot(page, 'checkout-modal', {
    fullPage: true,
    hideCookieBanners: true,
    stabilizeStickyElements: true,
    mask: ['[data-testid="timestamp"]'],
  });
  expect(['PASS', 'BASELINE_CREATED']).toContain(result.verdict);

  // Or capture across curated and custom responsive viewports sequentially
  // (automatically restores original viewport size in finally)
  const responsiveResults = await captureResponsiveSnapshots(page, 'checkout-page', {
    viewports: ['iphone-16-pro', 'ipad-air', 'desktop', { width: 1024, height: 768, label: 'tablet-landscape' }],
    hideCookieBanners: true,
  });
  expect(
    responsiveResults.every(
      (item) => item.verdict === 'PASS' || item.verdict === 'BASELINE_CREATED',
    ),
  ).toBe(true);

  // Or capture a specific locator/component
  await lenzoraSnapshot(page, 'checkout-summary-card', {
    locator: page.locator('[data-testid="summary-card"]'),
  });
});
```

### Curated Viewport Presets (`SDK_VIEWPORT_PRESETS`)

| Preset ID | Label | Width × Height |
| --- | --- | --- |
| `iphone-16-pro` | iPhone 16 Pro | `393 × 852` |
| `ipad-air` | iPad Air | `820 × 1180` |
| `laptop` | Laptop | `1280 × 800` |
| `desktop` | Desktop | `1440 × 900` |
| `wide-desktop` | Wide Desktop | `1920 × 1080` |

## Cross-Environment Route Normalization & CI Release Gate

Use `normalizeSnapshotRouteKey` to derive deterministic snapshot names across staging and production URLs, and `evaluatePlaywrightVisualGate` to evaluate Playwright build totals against a preset (`strict-release`, `balanced-pr`, `observe-only`) or custom policy:

```ts
import {
  evaluatePlaywrightVisualGate,
  normalizeSnapshotRouteKey,
} from '@lenzora/playwright';

// Returns "/pricing?plan=agency" across both staging and production URLs
const routeKey = normalizeSnapshotRouteKey(
  'https://staging.example.com/pricing/?utm_source=ads&plan=agency&fbclid=123#faq',
);

const gate = evaluatePlaywrightVisualGate('balanced-pr', {
  totalPages: 12,
  regressionsCount: 0,
  newRegressionsCount: 0,
  failedCaptures: 0,
  maxDiffPercent: 0.25,
});

if (gate.exitCode === 1) {
  console.error(gate.summary, gate.reasons);
  process.exit(gate.exitCode);
}
```

- **`normalizeSnapshotRouteKey(urlOrPath, options?)`**: strips `#fragment`, `utm_*` parameters, `DEFAULT_PLAYWRIGHT_STRIPPED_TRACKING_PARAMS`, and optional `extraStripParams` (case-insensitive); sorts remaining query params deterministically by `[key, value]`; normalizes trailing slashes (preserving `/`); and rejects control characters, credentials, non-HTTP(S) schemes, protocol-relative paths (`//...`), and encoded traversal (`%2e%2e`, `%5c`, `\`).
- **`evaluatePlaywrightVisualGate(policyOrPreset, summary)`**: supports `PLAYWRIGHT_VISUAL_GATE_PRESETS` (`strict-release`, `balanced-pr`, `observe-only`) or partial custom policy overrides; rejects `NaN`/`Infinity`/negative inputs; and fails closed whenever `failedCaptures > 0` (`FAIL` / `exitCode: 1`, or `WARN` / `exitCode: 2` when `warnOnly: true`).

## Storybook Quickstart

Supports both Storybook v7/v8 (`index.json`) and Storybook v6 (`stories.json`):

```ts
import { chromium } from '@playwright/test';
import { createLenzoraStorybookRunner } from '@lenzora/playwright/storybook';

const browser = await chromium.launch();
const context = await browser.newContext({ viewport: { width: 1280, height: 800 } });

const runner = createLenzoraStorybookRunner({
  storybookUrl: 'http://127.0.0.1:6006',
  concurrency: 4,
  selector: '#storybook-root',
  hideCookieBanners: true,
  stabilizeStickyElements: true,
  include: ['button--', /^forms-/],
  exclude: ['--docs'],
});

const summary = await runner.run(context);
console.log(summary);
await browser.close();

if (summary.regressions > 0 || summary.failed > 0) {
  process.exit(1);
}
```

## Migrating from Lost Pixel

Lost Pixel sunset in April 2026. Replace `lost-pixel` Storybook or Playwright page checks with `@lenzora/playwright`:

```ts
// Before (lost-pixel)
// export const config = {
//   storybookShots: { storybookUrl: './storybook-static' },
//   lostPixelProjectId: '...',
//   apiKey: process.env.LOST_PIXEL_API_KEY,
// };

// After (@lenzora/playwright)
import { chromium } from '@playwright/test';
import { createLenzoraStorybookRunner } from '@lenzora/playwright/storybook';

const browser = await chromium.launch();
const runner = createLenzoraStorybookRunner({
  storybookUrl: 'http://127.0.0.1:6006',
  orgId: process.env.LENZORA_ORG_ID,
  projectId: process.env.LENZORA_PROJECT_ID,
  apiToken: process.env.LENZORA_API_TOKEN,
});
const summary = await runner.run(await browser.newContext());
await browser.close();
```
