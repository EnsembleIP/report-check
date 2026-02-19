# Releasing `report-check`

GitHub Actions references use Git refs. For example, `uses: ensembleip/report-check@v1` requires a tag (or branch) named `v1` in this repository.

## Recommended approach (major tag + semver tags)

Create a semver tag for the release, and move the major tag to the same commit:

```bash
git checkout master
git pull

# Create an immutable semver tag for this release
git tag -a v1.0.0 -m "report-check v1.0.0"
git push origin v1.0.0

# Create (or move) the floating major tag
git tag -f v1
git push -f origin v1
```

Now downstream repos can use:

- `ensembleip/report-check@v1` (tracks latest v1)
- `ensembleip/report-check@v1.0.0` (fixed version)
- `ensembleip/report-check@<commit SHA>` (most secure pin)

## Testing before release

Before tagging a release, test the action in a real workflow:

1. Create a test repository or use an existing one.
2. Reference the action using a branch or commit SHA:
   ```yaml
   uses: ensembleip/report-check@master
   # or
   uses: ensembleip/report-check@abc123def456
   ```
3. Trigger a workflow that calls the action with both `in_progress` and `completed` statuses.
4. Verify that:
   - The check run appears under the **Checks** tab on the commit/PR.
   - `in_progress` creates (or updates) the check run correctly.
   - `completed` closes the check run with the correct conclusion (`success`, `failure`, `cancelled`, `skipped`, or `neutral`).
   - Custom `title` values are reflected in the checks list.

## Version conventions

- **v1.x.x**: Production-ready releases
- **v1**: Floating tag that always points to the latest v1.x.x release
- Use semantic versioning for all releases
