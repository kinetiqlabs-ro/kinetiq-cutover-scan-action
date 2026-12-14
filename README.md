# Kinetiq Cutover Scan (GitHub Action)

Runs [kinetiq-cutover-scan](https://github.com/kinetiqlabs-ro/kinetiq-cutover-scan) in your workflow: a free, zero-dependency static scanner that looks through a Shopify app repo for code affected by Shopify's 2026–2027 deadlines:

- **2027-01-01:** public apps still on non-expiring offline access tokens are delisted and blocked from new installs
- **2027-03-01:** Shopify stops injecting script tags into storefronts
- **2027-04-01:** Admin API requests made with a non-expiring token return `403`
- since **2026-12-08:** storefront apps without `allowed_sources` in `[network_access]` can't deploy

It checks the `expiringOfflineAccessTokens` flag, template and session-storage versions, refresh-token columns, hand-written OAuth, ScriptTag writes and scopes, and `[network_access]` declarations. It also reports Shopify libraries without the December 2026 ID token security patch. The full list of checks, the severity policy and the limits are in the [scanner's README](https://github.com/kinetiqlabs-ro/kinetiq-cutover-scan#readme).

## Usage

```yaml
name: Shopify cutover scan
on: [push, pull_request]

jobs:
  scan:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 22
      - uses: kinetiqlabs-ro/kinetiq-cutover-scan-action@v1
```

The step fails when the scan reports a HIGH finding (structural problems only: a missing or `false` flag, a library version that's too old, an `allowed_sources` entry Shopify CLI would reject). Findings that depend on code flow are MEDIUM and don't fail the step. The scanner's output is shown in the log and in the job summary.

## Inputs

| Input | Default | Description |
| --- | --- | --- |
| `path` | `.` | Folder to scan, relative to the workspace. In a monorepo, scan one app folder at a time. |
| `include-tests` | `false` | Also scan test folders and `*.test.*` files. |
| `fail-on-high` | `true` | Set to `false` to report HIGH findings without failing the step. |
| `scanner-version` | `0.12.0` | Exact version of the `kinetiq-cutover-scan` npm package to run. |

## Outputs

| Output | Description |
| --- | --- |
| `exit-code` | `0` no HIGH finding, `1` at least one HIGH finding, `2` runtime error or nothing to scan, `64` usage error. |

## Notes

- Needs Node.js 22 or newer on the runner (the step stops with a clear error otherwise). `actions/setup-node` in the example takes care of it.
- The action downloads the pinned version of the scanner from the npm registry with `npx`. The scanner itself reads files only and makes no network calls.
- Findings quote file names, line numbers and a few configuration values from your files (cut to 80 characters). On a public repository the job log is public too, so read the scanner's README section on output before enabling it there.

## License

MIT, Copyright (c) 2026 KINETIQ LABS S.R.L.
