# Release Types

This page describes release types and constraints. Guidance on how to release is in [lifecycle.md](lifecycle.md).

## Release Types

| Type | Purpose | Required API Status |
|------|---------|---------------------|
| `pre-release-alpha` | Early feedback | `alpha` or higher |
| `pre-release-rc` | Release candidate | `rc` or higher |
| `public-release` | Production-ready | `public` only |
| `maintenance-release` | Patch of a release cycle that has a public release | `public` only |

## API Status Levels

| Status | Meaning | Releasable? |
|--------|---------|-------------|
| `draft` | Declared, not implemented | No |
| `alpha` | Early implementation | Yes (alpha+) |
| `rc` | Feature-complete | Yes (rc+) |
| `public` | Production-ready | Yes |

## Public Release Variants

| Variant | API Version | Meta-release | Breaking Changes |
|---------|-------------|--------------|------------------|
| Initial | `0.y.z` | Optional | May occur |
| Stable | `x.y.z` (x≥1) | Required | Major versions only |

## Public and Maintenance Releases

API versions are `public` in both. The release type depends on the position in the release cycle:

- The public release is the first release of a release cycle `rX` with public API versions.
- Every later release of `rX` is a maintenance release, also when it is released from `main`. A release candidate of a patch is a `pre-release-rc`.

Maintenance releases provide bug fixes and security patches, normally with patch versions only (e.g., `1.0.0` → `1.0.1`). They are released from `main` or from a maintenance branch `maintenance/rX`.

→ [Maintenance release details](maintenance-releases.md)
