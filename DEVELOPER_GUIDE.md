# WIA Developer Guide

Practical, copy-pasteable workflow for developing and releasing WIA.

> **Golden rules**
> - Use `uv` for everything — never raw `pip`/`venv`/`poetry`.
> - **Never hand-edit `version.json`.** The git tag is the single source of
>   truth; `release.yml` stamps the version at build time.
> - **A release tag `vX.Y.Z` will NOT build assets unless
>   `docs/releases/vX.Y.Z.md` exists on the tagged commit.** This is a hard
>   gate — the workflow fails fast and produces no installer.

---

# Sprint Start Phase

Create the sprint's release branch off `main` if it doesn't exist yet.

```pwsh
git checkout main
git pull
git checkout -b release/0.5      # sprint working branch (minor version)
git push -u origin release/0.5
```

Notes:
- One release branch per sprint/minor (e.g. `release/0.5`), which can ship
  multiple patch tags (`v0.5.0`, `v0.5.1`, …).
- Do **not** bump `version.json` here — it stays `0.0.0-dev` in the repo.

---

# Local Dev Workflow

Check out the sprint branch (or a feature branch off it) and work there.

```pwsh
git checkout release/0.5

# Install / refresh all dependencies (workspace-wide)
uv sync --all-extras

# Run the desktop app
uv run wia-desktop

# Run the MCP server (stdio)
uv run wia-mcp
```

Quality gates (must pass before you push — CI runs these on `windows-latest`,
Python 3.12):

```pwsh
uv run ruff format .        # auto-format (use --check in CI)
uv run ruff check .         # lint
uv run pytest -q            # tests (asyncio auto mode)
```

Reminder: if you change `core/`, `api/`, or `storage/`, add/update tests in
`apps/wia-desktop/tests/`. If you change a user-visible surface, update the
matching docs or `test_docs_drift.py` will fail CI.

---

# Release Dev Workflow

Example: current release is `v0.5.0`, you're shipping `v0.5.1`.

## Pre-flight checklist (do these BEFORE tagging)

1. All code for the release is merged to `main` via PR.
2. **Write the curated release notes** at `docs/releases/vX.Y.Z.md`
   (copy an existing one like `docs/releases/v0.4.2.md` as a template).
   This file is mandatory — without it the release build fails.
3. `docs/releases/vX.Y.Z.md` is committed to `main` (same commit or earlier
   than the one you will tag).
4. `uv run pytest -q` and `uv run ruff check .` are green on `main`.

## Release flow

```
feature/* → PR → release/0.5 → PR → main
                                     │
                                     ├─ ensure docs/releases/vX.Y.Z.md exists
                                     ▼
                              tag vX.Y.Z on main → push tag → release.yml builds & publishes
```

Commands (run on an up-to-date `main`):

```pwsh
git checkout main
git pull

# 1. Confirm the release notes exist for this exact tag
Test-Path docs/releases/v0.5.1.md    # must print True

# 2. Tag the merged commit that INCLUDES both the code and the notes
git tag -a v0.5.1 -m "WIA v0.5.1"
git push origin v0.5.1

# 3. Watch the release build
gh run watch
# or: gh run list --workflow=release.yml
```

### What the tag push triggers (`.github/workflows/release.yml`)

On any `v*` tag push the workflow:
1. Resolves the version from the tag (`v0.5.1` → `0.5.1`).
2. **Gate:** fails immediately if `docs/releases/v0.5.1.md` is missing.
3. Stamps `version.json` from the tag.
4. Builds the frozen exe (PyInstaller) and runs `--selfcheck`.
5. Builds the Windows installer (Inno Setup).
6. Generates SBOM + SHA256SUMS + provenance attestation.
7. Publishes a GitHub Release with the `.exe`, `.zip`, `SHA256SUMS.txt`,
   and SBOM attached, using `docs/releases/v0.5.1.md` as the body.

### (Optional) Validate the build locally before tagging

```pwsh
uv sync
uv pip install pyinstaller
uv run pyinstaller --noconfirm apps/wia-desktop/pyinstaller.spec
.\dist\wia-desktop\wia-desktop.exe --selfcheck   # must exit 0
# Installer (requires Inno Setup 'iscc' on PATH):
iscc /DMyAppVersion=0.5.1 installer\wia.iss
```

### (Optional) Rehearse the pipeline without writing notes

A tag ending in `-dryrun` skips the release-notes gate. A manual
`workflow_dispatch` run publishes a **draft** release instead of a public one:

```pwsh
gh workflow run release.yml -f tag=v0.5.1-dryrun
```

---

### Hotfix flow

```
tag v0.5.0
   ↓
hotfix/0.5.1 branch (off the tag or main)
   ↓
fix → uv run pytest -q → uv run ruff check .
   ↓
add docs/releases/v0.5.1.md   ← REQUIRED before tagging
   ↓
push → PR → merge → main
   ↓
tag v0.5.1 on main → push tag   (release.yml builds & publishes)
   ↓
merge main back into the active release/* branch (IMPORTANT — don't lose the fix)
   ↓
push
```

Commands:

```pwsh
# 1. Branch, fix, test
git checkout -b hotfix/0.5.1 main
# ...make the fix...
uv run pytest -q
uv run ruff check .

# 2. Add the mandatory release notes
#    Create docs/releases/v0.5.1.md (copy a previous one as a template)

# 3. Push and open a PR into main
git add -A
git commit -m "fix: <summary>"
git push -u origin hotfix/0.5.1
gh pr create --base main --fill

# 4. After the PR merges, tag the merged commit on main
git checkout main
git pull
Test-Path docs/releases/v0.5.1.md     # must be True
git tag -a v0.5.1 -m "WIA v0.5.1"
git push origin v0.5.1

# 5. Keep the active release branch in sync so the fix isn't lost
git checkout release/0.5
git merge main
git push
```

---

# Troubleshooting the release

**Symptom: I pushed a tag but no installer/assets appeared.**

Almost always one of:

1. **Missing release notes.** The `Require curated release notes` step
   failed because `docs/releases/<tag>.md` doesn't exist. Check:
   ```pwsh
   gh run list --workflow=release.yml
   gh run view <run-id> --log-failed
   ```
   Fix: add the notes file, commit to `main`, then re-point the tag (below).

2. **Tag is on the wrong commit** (e.g. it points at a commit that predates
   your fix or the notes). Building from it would ship the wrong code.

**Recovery: move a tag that was pushed on the wrong/incomplete commit.**

Only safe when no GitHub Release has been published from it yet (check with
`gh release view <tag>`). Moving a published tag is a force operation — be sure.

```pwsh
# Point the tag at the correct commit on main (HEAD here = latest main)
git checkout main
git pull
git tag -d v0.5.1                       # delete local tag
git tag -a v0.5.1 -m "WIA v0.5.1"       # re-create on current HEAD
git push origin v0.5.1 --force          # force-update the remote tag
```

This re-triggers `release.yml` from scratch on the corrected commit.

