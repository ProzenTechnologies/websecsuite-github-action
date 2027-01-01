# Web Security Suite Scan (GitHub Action)

Run Web Security Suite scans of your websites and APIs, and gate the build on the result, directly inside GitHub Actions CI/CD workflows.

---

## Usage in GitHub Workflows

### Option 1: Official GitHub Action (Standard)
When using the published action repository:
```yaml
name: Web Security Audit
on: [push, pull_request]

jobs:
  security:
    runs-on: ubuntu-latest
    permissions:
      security-events: write
      contents: read
    steps:
      - name: Checkout Code
        uses: actions/checkout@v4

      - name: Run Web Security Suite Scan
        uses: ProzenTechnologies/websecsuite-github-action@v1
        with:
          url: https://example.com
          api-url: https://websecsuite.com
          api-key: ${{ secrets.WSS_API_KEY }}
          fail-under: 80
          fail-on: critical
          sarif-file: wss.sarif
          sarif-target: index.html
          # repo-path: .   # optional: also analyse this checkout (needs actions/checkout first)

      - name: Upload to GitHub Code Scanning
        uses: github/codeql-action/upload-sarif@v3
        if: always()
        with:
          sarif_file: wss.sarif
```

### Analysing the repository too
Set `repo-path` to the checked-out folder to analyse its source in the same scan. The files are uploaded to your WSS workspace (dependency, build and tool folders, binaries and very large files are left out and logged; at most 3,000 files and about 7.5 MB, and hitting a limit makes the scan partial). The scan is metered like any other: one unit of the monthly allowance, whatever languages are found. There is no free or offline repository scan, and the API key's plan must include API access.

### Option 2: Extracted Action (no dependency on the public repository)
From the Action zip (`/api/developer/packages/github-action` on your workspace's developer page), extracted into your repository:
```yaml
      # Extracted into .github/actions/wss:
      - uses: ./.github/actions/wss
        with:
          url: https://example.com
          api-url: https://websecsuite.com
          api-key: ${{ secrets.WSS_API_KEY }}
          sarif-file: wss.sarif
```

### Option 3: Direct CLI Runner (Zero Action Dependencies)
Run scans with no custom GitHub Action installation required:
```yaml
      - name: Run security scan via CLI
        run: |
          npx @websecsuite/cli scan https://example.com \
            --api-url https://websecsuite.com \
            --api-key "${{ secrets.WSS_API_KEY }}" \
            --fail-under 80 \
            --fail-on critical \
            --format sarif \
            --output wss.sarif
        env:
          WSS_API_KEY: ${{ secrets.WSS_API_KEY }}

      - name: Upload SARIF
        uses: github/codeql-action/upload-sarif@v3
        if: always()
        with:
          sarif_file: wss.sarif
```

---

## Inputs

| Input | Description | Required | Default |
| :--- | :--- | :--- | :--- |
| `url` | Website URL to scan (a public address starting with `https://`) | **Yes** | — |
| `api-key` | WSS API Key (store securely in GitHub Secrets as `WSS_API_KEY`) | **Yes** | — |
| `api-url` | Base URL of your WSS backend (e.g. `https://websecsuite.com`) | **Yes** | — |
| `level` | Scan level: `quick`, `full`, or `custom` | No | `quick` |
| `frameworks` | Comma-separated list of framework IDs (owasp-top-10, owasp-api-top-10, owasp-llm-top-10) (used when `level: custom`) | No | `""` |
| `project-id` | Optional WSS project ID to associate scan results with | No | `""` |
| `repo-ref` | Analyse a repository from a GitHub connection instead of uploading files: `<connection id>:<owner>/<repository>[@<branch, tag or commit>]`. Not together with `repo-path` | No | `""` |
| `openapi` | File of the OpenAPI or Swagger description to test (JSON or YAML) | No | `""` |
| `cloud-config` | File with a cloud configuration export to review (JSON). Needs `cloud-provider` | No | `""` |
| `cloud-provider` | `aws`, `azure` or `gcp`: the provider of the `cloud-config` file | No | `""` |
| `iam-config` | File with an IAM export to review (JSON with `principals`, `roles` and `bindings` lists) | No | `""` |
| `iam-provider` | The provider named in the IAM export (default: the export's own `provider` field) | No | `""` |
| `authenticated` | `true` scans signed in with the login saved for the project (the project needs one) | No | `false` |
| `crawl-depth` | How many links deep to follow from the start page (1-10; your plan may lower it) | No | plan default |
| `crawl-limit` | Most pages to scan (1-500; your plan may lower it) | No | plan default |
| `repo-path` | Directory of the checked-out repository to analyse together with the site (run `actions/checkout` first). Source files are uploaded and the scan uses one unit of the allowance, like any other. Needs a plan with API access. | No | `""` |
| `fail-under` | Fail the job if the score is lower than this threshold (`0`–`100`) | No | `""` |
| `fail-on` | Fail the job if issues at or above this severity exist: `critical`, `high`, `medium`, `low`, `none` | No | `none` |
| `min-coverage` | Fail the job if less than this share (`0`–`100`) of the pages found was scanned. `100` also fails a scan that left any area unchecked | No | `""` |
| `scan-rest` | When a plan's page limit left pages unscanned, run up to this many more scans of them (`0`–`10`). Pro and above; each counts against your quota | No | `0` |
| `on-pages-left` | What to do when pages are still left after the scan and any follow-ups: `ignore`, `warn` or `fail` | No | `warn` |
| `sarif-file` | File path to write SARIF 2.1.0 output (for `upload-sarif@v3`) | No | `""` |
| `sarif-target` | Target repository file to anchor web findings to in Code Scanning | No | `index.html` |
| `junit-file` | File path to write JUnit XML results for CI test reporters | No | `""` |
| `codequality-file` | File path to write a GitLab Code Quality JSON report (an array of items with `check_name`, `fingerprint`, `severity` and `location`) | No | `""` |
| `annotations` | Print each finding as a workflow annotation (`::error`, `::warning`, `::notice`) so it shows on the run; `true` or `false` | No | `true` |
| `llm-json-detail` | `full` (default) or `compact`. `compact` keeps two examples and shorter code per finding and leaves out scanner details, for a smaller file | No | `full` |
| `llm-json-file` | File path to write a compact, LLM-ready JSON report for your own AI coding agent | No | `""` |
| `timeout` | Timeout in seconds to wait for scan completion | No | `900` |

---

## Outputs

| Output | Description |
| :--- | :--- |
| `scan-id` | Unique ID of the completed scan |
| `score` | Overall security score (`0`–`100`) |
| `coverage` | `complete`, `sampled` or `partial`: how much of the site the scan covered (of the last scan when `scan-rest` ran) |
| `pages-remaining` | Pages found but not scanned |
| `pages-left` | Pages still left after the scan and any follow-ups |
| `units` | Scans used against your plan, follow-ups included |
| `session-id` | The scan session, to continue it later |
| `passed` | Boolean (`true` or `false`) indicating if quality gates passed |
| `report-url` | Web link to the interactive HTML report in the WSS dashboard |

---

## Package Distribution

Authenticated developers can download the standalone pre-packaged GitHub Action directly:
- `GET https://websecsuite.com/api/developer/packages/github-action`

## License

Commercial software. Copyright (c) 2026 Prozen Technologies OPC Pvt Ltd. All rights reserved. Web Security Suite is a product of Prozen Technologies OPC Pvt Ltd. Use is governed by the LICENSE file included with this package and the [Terms of Service](https://websecsuite.com/terms-of-service).
