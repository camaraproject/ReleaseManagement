# Maintenance Releases

> **Requires `v1-rc2`.** See the [v1-rc2 preview](https://github.com/camaraproject/tooling/blob/main/documentation/v1-rc2-preview.md).

A maintenance release patches a release cycle `rX` that already has a public release, for example `r4.2` after the public release `r4.1`. It contains the same APIs as the release it patches. You raise the patch version of the APIs you fix (`1.0.0` → `1.0.1`); a release candidate of the patch can come first. CAMARA Validation reports a plan that does not fit.

## When to Use

| Use a maintenance release for | Don't use it for |
| --- | --- |
| Critical bug fix | New features |
| Security vulnerability | Enhancements |
| Commonalities or ICM alignment within the same Commonalities / ICM release cycle | Breaking changes |

Changes that need a new minor or major API version go into the next release cycle on `main`.

## Option A or Option B

You can do a maintenance release from `main` (Option A) or on a maintenance branch `maintenance/rX` (Option B).

| | Option A: from `main` | Option B: on `maintenance/rX` |
| --- | --- | --- |
| Possible when | No release of a later cycle is published, `maintenance/rX` does not exist, and `main` holds only changes meant for the maintenance release | Always, once `main` plans a later release cycle (step 1 of Option B). For exceptions, see "What can block you" below |
| Choose it when | `main` has not moved on | `main` already has changes for the next cycle, a later cycle has a published release, or the maintenance release contains changes that are not meant for `main` |

### Option A: From `main`

**What you do:**

1. If a release of the next cycle is in progress on `main`, return it to PLANNED with `/discard-snapshot <reason>` or `/delete-draft <reason>`. A plan for the next cycle that is not published yet can be changed.
2. Plan the maintenance release in [`release-plan.yaml`](../metadata/release-plan.md) on `main`: the next tag of the cycle (for example `r4.3`) and `target_release_type: maintenance-release`. Raise the patch version of the APIs you fix.
3. Continue with the [release process](lifecycle.md).

### Option B: On `maintenance/rX`

**What you do:**

1. Plan a tag of the next cycle in `release-plan.yaml` on `main`, for example `target_release_tag: r5.1`. `target_release_type: none` is enough. `main` and the maintenance branch must not plan the same cycle, so this comes first.
2. Create the maintenance branch `maintenance/rX`: **Actions** → **CAMARA Release Automation** → **Run workflow** on `main`, action `create-maintenance-branch`, cycle `rX` (for example `r4`). This needs write access.
3. Plan the maintenance release with a PR on `maintenance/rX` that sets `target_release_type: maintenance-release` in [`release-plan.yaml`](../metadata/release-plan.md) and raises the patch version of the APIs you fix. Do the fixes with their own PRs on `maintenance/rX`.
4. Continue with the [release process](lifecycle.md) on the Release Issue of the branch.

**What you see:**

- The summary of the workflow run names the next step, or says why the maintenance branch was not created.
- `maintenance/rX` starts at the source commit of the release it patches. Its `release-plan.yaml` is set to the next tag of the cycle with `target_release_type: none`. No PR is opened.
- After the plan PR is merged, the branch has its own Release Issue, for example "Release r4.3 (maintenance) on maintenance/r4". `main` keeps its own Release Issue for the next cycle.
- After publication, post-release sync PRs carry `CHANGELOG-rX.md` into `maintenance/rX` and into `main`.

**What can block you:**

- The maintenance branch is not created if `main` still plans a tag of cycle `rX`, if the newest release of `rX` is a release candidate (finish it from `main` first with Option A), if that release was published without Release Automation, or if `maintenance/rX` already exists.
- Changes to a maintenance branch need a pull request with code owner review.

## Commonalities, ICM and API Versions

> CAMARA Validation does not check these rules yet. Check them when you plan the release.

- **Commonalities and ICM:** a maintenance release can move to a later release of the same Commonalities or ICM release cycle, for example Commonalities `r4.3` (`0.8.0`) → `r4.4` (`0.9.0`). It cannot move to a release of a later cycle, or to a release earlier than the one used by the release it patches. Adopting a later Commonalities or ICM release cycle starts a new release cycle of the repository. Like a public release, it must use [public versions of Commonalities and ICM](../metadata/release-plan.md#dependencies).
- **New Commonalities release, new API versions:** the Commonalities version is part of each API definition. An API keeps its version only if its definition is unchanged, so a change of the Commonalities release requires a new version of every API.
- **A later release cycle has the next patch version:** once a later cycle has published the next patch version of an API (for example `r5` has `1.0.1` and `r4` has `1.0.0`), that API gets no further maintenance release in `r4`; the fix ships in `r5`. If `r5` has only a release candidate of that version, `r4` can still publish the version as a maintenance release, but not as a release candidate. An API that `r5` raised to a new minor or major version can still be patched in `r4`.

## Porting a Fix to Later Release Cycles

A fix published in a maintenance release of an earlier cycle must also be in the next release of every later cycle that has the same defect. Port it with a separate PR per branch. This is not checked by CAMARA Validation.

→ [Full release process](lifecycle.md)
