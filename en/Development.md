# Development

## Repositories

| Repository | Purpose |
|------------|---------|
| [ha_City-Visitor-Parking](https://github.com/sir-Unknown/ha_City-Visitor-Parking) | Home Assistant custom integration |
| [pyCityVisitorParking](https://github.com/sir-Unknown/pyCityVisitorParking) | Async Python library for Dutch municipal parking providers |
| [dev_CityVisitorParking](https://github.com/sir-Unknown/dev_CityVisitorParking) | Dev workspace — VS Code workspace file and helper scripts |

## Dev container

Open `CityVisitorParking.code-workspace` in VS Code to get all three repositories in a single workspace with shared editor settings.

The dev container runs `uv sync --group dev` for `pyCityVisitorParking` automatically on start. If the environment is out of sync, re-run it manually:

```bash
cd /workspaces/pyCityVisitorParking
uv sync --group dev
```

If `gh` is not authenticated (e.g. after a fresh container), run the **"GitHub: Login"** task (Ctrl+Shift+P → "Run Task") to authenticate via the browser.

## Demo providers

The integration ships with three demo municipalities (Den Haag Demo, Eindhoven Demo, Groningen Demo) that return fixed data and require no real credentials. Enable them by adding the following to `configuration.yaml` before starting Home Assistant:

```yaml
city_visitor_parking:
  demo: true
```

See [Configuration — Demo mode](Configuration#demo-mode) for full details.

## Running Home Assistant locally

Two modes are available, each as a **VS Code task** (Ctrl+Shift+P → "Run Task") and a **launch configuration** (Ctrl+Shift+D, then F5 to attach the debugger).

| Mode | Library source | When to use |
|------|---------------|-------------|
| **PyPI latest** | Published version from PyPI (auto-upgraded on start) | Test against the released library |
| **local dev** | `/workspaces/pyCityVisitorParking/src` via `PYTHONPATH` | Test unpublished library changes alongside HA |

Both tasks kill any running HA instance (SIGTERM, then SIGKILL after 2 s), clear the lock file and log, and stream output to a dedicated terminal panel.

**Tasks** are the quickest way to (re)start HA without a debugger. **Launch configurations** start HA under debugpy so breakpoints work in both the integration and the library.

## Running tests locally

From the `ha_City-Visitor-Parking` repository root, sync the test environment and run the integration test suite with:

```bash
uv sync --python 3.14.2 --group test --no-install-project
PYTHONPATH=. uv run pytest tests/components/city_visitor_parking
```

The `PYTHONPATH=.` prefix is required so `custom_components` can be imported directly from the repository checkout.

## Releasing ha_City-Visitor-Parking

### 1) Prepare the change

1. Update the version in `custom_components/city_visitor_parking/manifest.json`.
2. Commit the change (for example: `Bump version to 1.2.3`).
3. Open a pull request and set:
   - a clear title that matches the change
   - a short description (summary + testing)
   - relevant labels (for example: `backend`, `python`, `tests`, `documentation`,
     `translations`, `config-flow`, `diagnostics`, `chore`)
4. Merge the pull request after required checks pass.

### 2) Publish a GitHub release

1. Go to **Releases** on GitHub.
2. Click **Draft a new release**.
3. Use a tag that exactly matches the version (for example `1.2.3`).
4. Fill in the title and release notes.
5. Click **Publish release**.

### 2a) Automatic release notes (Release Drafter)

This repository uses Release Drafter to automatically collect release notes in a draft release.

1. Make sure pull requests have labels such as `bug`, `feature`, or `documentation`.
2. Go to **Releases** on GitHub and open the draft release created by Release Drafter.
3. Review and refine the release notes.
4. Publish the release with a tag that exactly matches the version.

### 2b) Publish a GitHub release via CLI

Prerequisite: you are logged in with GitHub CLI (`gh auth login`).

1. Create a tag that exactly matches the version:
   ```bash
   git tag 1.2.3
   git push origin 1.2.3
   ```
2. Publish the release with automatically generated notes:
   ```bash
   gh release create 1.2.3 --title "1.2.3" --generate-notes
   ```

### 3) Verify release asset

After publishing, the `.github/workflows/release.yaml` workflow starts automatically and uploads `city_visitor_parking.zip` as a release asset.
Check on the release page that the file is present.

## pyCityVisitorParking — library development

### Checks

Run these from the `pyCityVisitorParking` repository root before opening a PR or cutting a release:

```bash
uv run --group lint ruff check .
uv run --group lint ruff format --check .
uv run --group typecheck pyright
uv run --group test pytest
uv run --group schema python -m pytest -o addopts=-q tests/test_manifest_schema.py
uv build
uvx twine check dist/*
```

### Provider layout

Providers live under `src/pycityvisitorparking/provider/<provider_id>/`:

```text
src/pycityvisitorparking/provider/<provider_id>/
  manifest.json
  __init__.py
  api.py
  const.py
  README.md
  CHANGELOG.md
```

Each `manifest.json` must include `id`, `name`, `capabilities.favorite_update_fields`, and `capabilities.reservation_update_fields`. Providers are discovered by reading manifests without importing provider modules.

Related docs (in the pyCityVisitorParking repository):
- Provider framework: `src/pycityvisitorparking/provider/README.md`
- Provider template: `docs/provider-template/`
- Provider development guide: `docs/provider-development/README.md`

### Running live checks

`scripts/provider_live_check.py` runs end-to-end checks against a live provider (login, permit, reservations, favorites).

```bash
PYTHONPATH=src PROVIDER_ID=dvsportal BASE_URL=https://parkeren.rijswijk.nl \
USERNAME=... PASSWORD=... \
python scripts/provider_live_check.py

# Full create/update/end flows with a license plate
PYTHONPATH=src PROVIDER_ID=dvsportal BASE_URL=https://parkeren.rijswijk.nl \
USERNAME=... PASSWORD=... LICENSE_PLATE=AB12CD \
python scripts/provider_live_check.py --run-all --post-create-wait 5

# Dump sanitized HTTP traces for sharing in issues
PYTHONPATH=src PROVIDER_ID=dvsportal BASE_URL=https://parkeren.rijswijk.nl \
USERNAME=... PASSWORD=... LICENSE_PLATE=AB12CD \
python scripts/provider_live_check.py --run-all --dump-json --dump-dir .tmp/http-trace --sanitize-output
```

Useful flags:

| Flag | Purpose |
|------|---------|
| `--run-all` | Include reservation and favorite create/update/end flows |
| `--debug-http` | Print request/response summaries (method, URL, status) |
| `--dump-json` | Print sanitized request/response JSON to the terminal |
| `--dump-dir <path>` | Write sanitized JSON to a run file for sharing |
| `--sanitize-output` | Redact IDs, names, license plates, and secrets from stdout |
| `--traceback` | Print full Python tracebacks on error |

Sanitize an existing dump file before sharing:

```bash
python scripts/sanitize.py .tmp/http-trace/<run-file>.json \
  --output .tmp/http-trace/<run-file>.sanitized.json
```

**Safety reminders:**
- Never share raw credentials or full license plates.
- Always review sanitized output before posting it in an issue or chat.

### Releasing pyCityVisitorParking

The package version comes from the git tag via `hatch-vcs`. Do not edit a version string manually.

1. Update `CHANGELOG.md` (root and affected provider) with the release entries.
2. Run all local checks (see above).
3. Commit the release changes.
4. Create an annotated tag and push:
   ```bash
   git tag -a vX.Y.Z -m "Release vX.Y.Z"
   git push
   git push origin vX.Y.Z
   ```
5. Confirm the `CI` workflow passes for the tag.
6. Publish the GitHub release for tag `vX.Y.Z`.
7. The `Release` workflow builds and publishes to PyPI automatically via OIDC.

Versioning rules:
- Bump **MINOR** for provider additions.
- Bump **PATCH** for bug fixes.

For full details see `docs/RELEASING.md` in the pyCityVisitorParking repository.
