# Changelog Release Management

## Table of Contents

- **[r4.2](#r42)**
- **[r4.1](#r41)**
- **[r3.1](#r31)**
- **[r2.2](#r22)**
- **[r2.1](#r21)**
- **[r1.2](#r12)**
- **[r1.1](#r11)**

# r4.2

## Release Notes

**This release captures the Release Management documents with version 0.6.0 at
the conclusion of the Sync26 meta-release (milestone M6).**

It adds the documentation of maintenance releases, the governance of ICM
versions and their compatibility with API versions, and the refinements of the
release process made during Sync26. The release progress data shows the public
releases of all 54 Sync26 APIs.

The documentation describes Release Automation `v1-rc`. Content that requires
`v1-rc2`, such as the maintenance releases page, is marked.

### Added

* Add the supporting document on ICM version lifecycle and API compatibility governance by @tanjadegroot and @hdamker in https://github.com/camaraproject/ReleaseManagement/pull/545
* Add the optional `seeded_from` section to the `release-plan.yaml` schema and documentation, for APIs that move to a new repository and continue their pre-release version numbers, by @hdamker in https://github.com/camaraproject/ReleaseManagement/pull/660
* Add the convention for recording release review findings to the API readiness checklist by @hdamker in https://github.com/camaraproject/ReleaseManagement/pull/651
* Add the release process update presentation for the TSC of 2026-12-17 by @hdamker in https://github.com/camaraproject/ReleaseManagement/pull/787

### Changed

* Rewrite the maintenance releases page for codeowners, covering releases from `main` or a `maintenance/rX` branch and the rules for Commonalities, ICM, and API versions; define the release cycle in the terminology; add the optional `repository.base_branch` field to the release metadata schema by @hdamker in https://github.com/camaraproject/ReleaseManagement/pull/788
* Describe the README Release Information as part of the release snapshot, so that only the CHANGELOG is edited during the release review, by @hdamker in https://github.com/camaraproject/ReleaseManagement/pull/654
* Update release progress tracker data to the conclusion of Sync26 through Release Collector bot updates

**Full Changelog**: https://github.com/camaraproject/ReleaseManagement/compare/r4.1...r4.2

# r4.1

## Release Notes

**This release captures the Release Management documents with version 0.5.0 as
the baseline for Sync26 and the forward-looking r4.x release process.**

This release consolidates the automated API release process documentation,
metadata schema artifacts, release progress tracking data, and validation
framework design material that landed after r3.1. It provides the Release
Management repository baseline for API teams preparing Sync26 releases and for
the continued evolution of the r4.x release process.

### Added

* Add the release workflow and metadata foundation, including concept material, release metadata schemas, and release plan schema artifacts by @hdamker in https://github.com/camaraproject/ReleaseManagement/pull/275 and https://github.com/camaraproject/ReleaseManagement/pull/339
* Add the automated release process documentation set, covering release creation, release publication, post-release sync, bot UX, API readiness checklist content, and pointer branch documentation by @hdamker in https://github.com/camaraproject/ReleaseManagement/pull/362, https://github.com/camaraproject/ReleaseManagement/pull/364, https://github.com/camaraproject/ReleaseManagement/pull/370, https://github.com/camaraproject/ReleaseManagement/pull/374, https://github.com/camaraproject/ReleaseManagement/pull/392, and https://github.com/camaraproject/ReleaseManagement/pull/394
* Add validation framework reference material, including Commonalities consumption and bundling design, requirements, detailed design, design-guide audit, and testing-guidelines audit by @hdamker in https://github.com/camaraproject/ReleaseManagement/pull/436, https://github.com/camaraproject/ReleaseManagement/pull/447, and https://github.com/camaraproject/ReleaseManagement/pull/463
* Add release progress tracker workflow and generated progress data by @hdamker in https://github.com/camaraproject/ReleaseManagement/pull/391
* Add the automated release process update presentation by @tanjadegroot in https://github.com/camaraproject/ReleaseManagement/pull/424

### Changed

* Refine release lifecycle and readiness documentation for the edit/review split, post-release sync step, CHANGELOG handling, breaking changes handling, validation results, warning deferrals, and API description requirements by @hdamker and @tanjadegroot in https://github.com/camaraproject/ReleaseManagement/pull/523, https://github.com/camaraproject/ReleaseManagement/pull/569, and https://github.com/camaraproject/ReleaseManagement/pull/586
* Update README content for the current Release Management documentation structure by @tanjadegroot in https://github.com/camaraproject/ReleaseManagement/pull/460
* Align naming and branch terminology with Sync26/Signal27, source branch terminology, and release branch naming by @hdamker in https://github.com/camaraproject/ReleaseManagement/pull/382, https://github.com/camaraproject/ReleaseManagement/pull/384, https://github.com/camaraproject/ReleaseManagement/pull/386, and https://github.com/camaraproject/ReleaseManagement/pull/402
* Maintain release progress tracker data through Release Collector bot updates

### Removed

* Remove the unused API review trigger workflow by @hdamker in https://github.com/camaraproject/ReleaseManagement/pull/488

**Full Changelog**: https://github.com/camaraproject/ReleaseManagement/compare/r3.1...r4.1

# r3.1

## Release Notes

**This release captures the Release Management documents with version 0.4.0 used in the Fall25 meta-release.**

This release includes updates to the API release process documentation, introduction of automated API review workflows, and enhancements to the API readiness checklist. This release provides a reference point before preparing the Spring26 meta-release.

### Added

* Add API description requirement to API-Readiness-Checklist by @tanjadegroot in https://github.com/camaraproject/ReleaseManagement/pull/209
* Add Sandbox related information to API Release Guidelines by @tanjadegroot in https://github.com/camaraproject/ReleaseManagement/pull/219
* Create api-review-trigger workflow for automated API compliance reviews by @hdamker in https://github.com/camaraproject/ReleaseManagement/pull/270

### Changed

* Update API-Readiness-Checklist with API description requirement and clarify API documentation field by @tanjadegroot and @hdamker in https://github.com/camaraproject/ReleaseManagement/pull/209
* Update API Release Guidelines to include Sandbox teams participation in meta-releases by @tanjadegroot in https://github.com/camaraproject/ReleaseManagement/pull/219
* Update CHANGELOG template to use camaraproject swagger-ui instead of editor.swagger.io in https://github.com/camaraproject/ReleaseManagement/pull/230
* Update Fall25 M3 review issue template by @rartych in https://github.com/camaraproject/ReleaseManagement/pull/222

**Full Changelog**: https://github.com/camaraproject/ReleaseManagement/compare/r2.2...r3.1

# r2.2

## Release Notes

**This is the public release of the Release Management documents for use in the Spring25 meta-release with version v0.3.0.**

It describes the processesand artifacts for use in the Release Management of the Spring25 meta-release. It includes the feedback from the Fall24 meta-release.

### Changed

* Update api release guidelines by @tanjadegroot in https://github.com/camaraproject/ReleaseManagement/pull/118
* Updates to API readiness checklist by @tanjadegroot in https://github.com/camaraproject/ReleaseManagement/pull/116
* Update changelog template & example by @tanjadegroot in https://github.com/camaraproject/ReleaseManagement/pull/117

**Full Changelog**: https://github.com/camaraproject/ReleaseManagement/compare/r1.2...r2.2

# r2.1

## Release Notes

**This is the pre-release of the Release Management documents for use in the Spring25 meta-release with version v0.3.0-rc.1.**

It describes the processes and artifacts for use in the Release Management of the Spring25 meta-release. It includes the feedback from the Fall24 meta-release.

### Changed
* update api release guidelines by @tanjadegroot in https://github.com/camaraproject/ReleaseManagement/pull/118
* updates to API readiness checklist by @tanjadegroot in https://github.com/camaraproject/ReleaseManagement/pull/116
* Update changelog template & example by @tanjadegroot in https://github.com/camaraproject/ReleaseManagement/pull/117

**Full Changelog**: https://github.com/camaraproject/ReleaseManagement/compare/r1.2...r2.1


# r1.2

## Release Notes

**This is the first public release of the Release Management documents with version v0.2.0.**

It describes the processes and artifacts for use in the Release Management of the Fall24 meta-release.

It contains the Release Management approved documents in the **documentation** folder:
   - [API_Release_Guidelines.md](https://github.com/camaraproject/ReleaseManagement/blob/r1.2/documentation/API_Release_Guidelines.md) - An extract of the API Release Management process from the CAMARA wiki.
   - [API-Readiness-Checklist.md](https://github.com/camaraproject/ReleaseManagement/blob/r1.2/documentation/API-Readiness-Checklist.md) - The checklist to ensure release readiness of the API according to its release type (alpha, release-candidate, public).
   - [CHANGELOG_TEMPLATE.md](https://github.com/camaraproject/ReleaseManagement/blob/r1.2/documentation/CHANGELOG_TEMPLATE.md) - The template for creating CHANGELOG history of an API repository.

It also contains the following in the **documentation/SupportingDocuments** folder:
   - [CHANGELOG_EXAMPLE.md](https://github.com/camaraproject/ReleaseManagement/blob/r1.2/documentation/SupportingDocuments/CHANGELOG_EXAMPLE.md) - An example of the content of and API repository's CHANGELOG.md file over various releases.

The following are all the updates since the start of the Release Management Working Group and includes the updates for [r1.1](#r11).

### Added
* Added API-Readiness-Checklist.md by @tanjadegroot in https://github.com/camaraproject/ReleaseManagement/pull/29
* Added API Release Guidelines to GitHub - extract of the API Release Process by @tanjadegroot in https://github.com/camaraproject/ReleaseManagement/pull/31
* Added changelog template and example by @tanjadegroot in https://github.com/camaraproject/ReleaseManagement/pull/36 and @hdamker in https://github.com/camaraproject/ReleaseManagement/pull/38
* Created API repository release review issue template by @tanjadegroot in https://github.com/camaraproject/ReleaseManagement/pull/45
* Uploaded Fall24 Meta-release presentation material by @hdamker in https://github.com/camaraproject/ReleaseManagement/pull/96

### Changed

* Updated public release name by @tanjadegroot in https://github.com/camaraproject/ReleaseManagement/pull/35
* Updated release review issue template by @tanjadegroot and @hdamker in https://github.com/camaraproject/ReleaseManagement/pull/47, https://github.com/camaraproject/ReleaseManagement/pull/50, https://github.com/camaraproject/ReleaseManagement/pull/60, and https://github.com/camaraproject/ReleaseManagement/pull/62
* Updated README.md and further links in release management material by @tanjadegroot in https://github.com/camaraproject/ReleaseManagement/pull/42
  
### Fixed

* Update README.md with updated URLs to new Cloud based wiki by @wrathwolf in https://github.com/camaraproject/ReleaseManagement/pull/102

## New Contributors

* @wrathwolf made their first contribution in https://github.com/camaraproject/ReleaseManagement/pull/102

**Full Changelog**: https://github.com/camaraproject/ReleaseManagement/commits/r1.2

# r1.1

## Release Notes

**This is the first pre-release of the Release Management documents with version 0.1.0.** 

Content is based on the work done by the [Release Management Working Group](https://lf-camaraproject.atlassian.net/l/cp/scZC1AYy) and the results are located in the [Release Management repository](https://github.com/camaraproject/ReleaseManagement).

**It provides the initial version of de guidelines describing how to release an API version, as well as the API-Readiness-Checklist template in which to record the availability of the artefacts required for the API release.**

It contains the Release Management approved documents in the **documentation** folder:
   - **[API_Release_Guidelines.md](https://github.com/camaraproject/ReleaseManagement/blob/r1.1/documentation/API_Release_Guidelines.md)** - An extract of the API Release Management process form the CAMARA wiki.
   - **[API-Readiness-Checklist.md](https://github.com/camaraproject/ReleaseManagement/blob/r1.1/documentation/API-Readiness-Checklist.md)** - The checklist to ensure release readiness of the API according to its release type (alpha, release-candidate, public).

### Added
* Add API-Readiness-Checklist.md to RM project by @tanjadegroot in https://github.com/camaraproject/ReleaseManagement/pull/29
* Add API Release Guidelines to GitHub - extract of the API Release Process by @tanjadegroot in https://github.com/camaraproject/ReleaseManagement/pull/31
* Added changelog template and example by @tanjadegroot in https://github.com/camaraproject/ReleaseManagement/pull/36 and @hdamker in https://github.com/camaraproject/ReleaseManagement/pull/38

### Changed

* Updated public release name by @tanjadegroot in https://github.com/camaraproject/ReleaseManagement/pull/35
  
### Fixed
N/A

### Removed
N/A

## New Contributors
* @hdamker made their first contribution in https://github.com/camaraproject/ReleaseManagement/pull/8
* @MarkusKuemmerle made their first contribution in https://github.com/camaraproject/ReleaseManagement/pull/21
* @tanjadegroot made their first contribution in https://github.com/camaraproject/ReleaseManagement/pull/29

Full Changelog: https://github.com/nokia/camaraproject-ReleaseManagement/commits/r1.1
