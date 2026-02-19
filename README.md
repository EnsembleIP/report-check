# Report Check Status GitHub Action

This repo provides a reusable **GitHub Action** that creates or updates a GitHub check run for an individual CI check. It allows workflows to report granular check statuses — both `in_progress` and `completed` — with full control over the conclusion and display title.

The action is implemented as a composite action using `actions/github-script@v7`.

## Usage

Use this action in a workflow to report the status of a specific check:

```yaml
name: CI
on: [push, pull_request]

permissions:
  contents: read
  checks: write

jobs:
  my-check:
    runs-on: ubuntu-latest
    steps:
      - name: Report check as in_progress
        uses: ensembleip/report-check@v1
        with:
          name: "my-check"
          status: in_progress

      - name: Run your check
        id: run-check
        run: echo "doing work..."

      - name: Report check result
        if: always()
        uses: ensembleip/report-check@v1
        with:
          name: "my-check"
          status: completed
          outcome: ${{ steps.run-check.outcome }}
```

## Versioning / pinning

`uses: ensembleip/report-check@vx` requires that this repository has a **Git tag** named `vx` (or a branch named `vx`).

- For initial testing you can use `@main`.
- For production usage, prefer pinning to a commit SHA, or use a major tag like `@v1` that you keep updated to the latest `v1.x.y`.

## Inputs

| Input | Description | Required | Default |
|-------|-------------|----------|---------|
| `name` | Name of the check (e.g., `'format'`, `'lint'`) | Yes | — |
| `status` | Status of the check: `'in_progress'` or `'completed'` | Yes | — |
| `outcome` | Outcome of the check: `'success'`, `'failure'`, `'cancelled'`, `'skipped'`, or empty for neutral | No | `""` |
| `title` | Optional custom title for the check (shown in checks list) | No | `""` |

## How It Works

The action performs one of two operations depending on `status`:

### `status: in_progress`

- Looks for an existing check run with the same `name` created by GitHub Actions on the current commit SHA.
- If found, updates it to `in_progress`.
- If not found, creates a new check run set to `in_progress`.

### `status: completed`

- Maps the `outcome` input to a GitHub check conclusion:
  - `success` → `success`
  - `failure` → `failure`
  - `cancelled` → `cancelled`
  - `skipped` → `skipped`
  - empty / other → `neutral`
- Looks for an existing check run with the same `name` and upserts it to `completed` with the resolved conclusion.
- If a custom `title` is provided, it is included in the check run output.

## Example: reporting multiple checks

```yaml
permissions:
  contents: read
  checks: write

jobs:
  ci:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Start format check
        uses: ensembleip/report-check@v1
        with:
          name: format
          status: in_progress

      - name: Run format
        id: format
        run: make format-check

      - name: Complete format check
        if: always()
        uses: ensembleip/report-check@v1
        with:
          name: format
          status: completed
          outcome: ${{ steps.format.outcome }}

      - name: Start lint check
        uses: ensembleip/report-check@v1
        with:
          name: lint
          status: in_progress

      - name: Run lint
        id: lint
        run: make lint

      - name: Complete lint check
        if: always()
        uses: ensembleip/report-check@v1
        with:
          name: lint
          status: completed
          outcome: ${{ steps.lint.outcome }}
```

## Permissions

The workflow using this action requires the following permissions:

- `contents: read` — to read repository contents
- `checks: write` — to create and update check runs

The action automatically uses `github.token` provided by GitHub Actions, so no token input is required.

## Notes

- The action identifies existing check runs by matching the `name` field and the `github-actions` app slug, so it will only update check runs that were created by GitHub Actions.
- If no matching check run exists when completing, a new one is created directly in the `completed` state.
- An empty or unrecognised `outcome` maps to the `neutral` conclusion.
