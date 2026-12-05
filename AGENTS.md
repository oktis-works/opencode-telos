# Agent Instructions - Telos SDD Graph

## Release & Publish Workflow

This project uses a **manual release workflow** with CI validation. The publish to npm only happens after CI passes for the release commit.

### How It Works

1. **Push to main** → CI runs automatically (typecheck, lint, test, build)
2. **Wait for CI to pass** ✅ (check Actions tab)
3. **Create release manually** (tag + GitHub Release)
4. **Publish workflow triggers** → validates CI passed → publishes to npm + uploads .tgz to release

### ⚠️ CRITICAL: Version Sync Required Before Release

**ALWAYS run `bun run version:sync` after editing package.json version.**
This script syncs the version to:
- `src/version.ts` (PLUGIN_VERSION)
- `marketplace.json`

**Failure to run this causes:**
- Version mismatch between package.json, src/version.ts, and marketplace.json
- Build failures or incorrect version in published package
- CI/test failures due to version drift

### Required Steps for Release

Release branches must follow the pattern `release/vX.Y.Z` (for example `release/v3.4.7`).

```bash
# 1. Ensure you're on main with latest changes
git checkout main
git pull

# 2. Create release branch with the version pattern
git checkout -b release/vX.Y.Z

# 3. Bump version in package.json (follows semver)
# Edit package.json version field, then:
bun run version:sync  # ⚠️ MANDATORY - syncs version to src/version.ts and marketplace.json

# 4. Commit version bump (verify sync worked!)
git add -A
git commit -m "chore: bump version to X.Y.Z"
git push origin release/vX.Y.Z

# 5. Open PR → wait for CI to pass ✅
# Branch protection requires CI to pass before merge

# 6. Merge PR (squash or merge commit)
# This pushes merge commit to main

# 7. Wait for CI to complete successfully on the merge commit
# Check: https://github.com/<owner>/<repo>/actions

# 8. Create and push tag (must match version in package.json)
git tag vX.Y.Z
git push origin vX.Y.Z

# 9. Create GitHub Release (triggers publish workflow)
gh release create vX.Y.Z --generate-notes
# Or create via GitHub UI: Releases → Create new release → select tag → Generate notes → Publish
```

### Verify Version Sync After Running
```bash
# Quick verification - all three should match
cat package.json | grep '"version"'
cat src/version.ts | grep PLUGIN_VERSION
cat marketplace.json | grep '"version"'
```

### Publish Workflow Behavior

The `.github/workflows/publish.yml` workflow:
- **Triggers on**: `release: published` (manual release creation)
- **Validates**: CI workflow (`ci.yml`) passed for the exact commit tagged
- **If CI passed**: Runs typecheck, test, build → publishes to npm with provenance → uploads `.tgz` to release assets
- **If CI failed**: Blocks publish with clear error message

### Important Rules

1. **Never publish without CI passing** - the workflow enforces this automatically
2. **Release branch must follow `release/vX.Y.Z`** - for example `release/v3.4.7`
3. **Tag must match package.json version** - `v3.4.6` for version `3.4.6`
4. **Run `version:sync` after version bump** - keeps `src/version.ts` and `marketplace.json` in sync
5. **Release creation is manual** - gives you control over timing and release notes
6. **Trusted Publisher (OIDC)** - no npm token needed, uses GitHub Actions OIDC

### Commands Reference

```bash
# Development
bun install          # Install dependencies
bun run dev          # Watch mode TypeScript compilation
bun run typecheck    # TypeScript check
bun run lint         # Lint with oxlint
bun run test         # Run tests
bun run build        # Build (runs version:sync + tsc + copy assets)
bun run version:sync # Sync package.json version to src/version.ts and marketplace.json

# Release preparation (in release branch)
bun run version:sync  # After editing package.json version
git add -A && git commit -m "chore: bump version to X.Y.Z"
git push origin release/vX.Y.Z
# Open PR → wait for CI ✅ → merge → wait for CI on main → tag → release
git tag vX.Y.Z && git push origin vX.Y.Z
gh release create vX.Y.Z --generate-notes
```