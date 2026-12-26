# API version ICM-compatibility

This document helps API Sub Projects to document the minimum ICM version of their API version in order to enable ICM-compatibility management.

Further details can be found in the `SupportingDocuments` folder in the [ICM Lifecycle and Compatibility](../../../SupportingDocuments/icm-lifecycle-and-compatibility.md) document.

1 [Minimum ICM version](#1-minimum-icm-version)  
2 [API Sub Project responsibilities](#2-api-sub-project-responsibilities)  
3 [Determining the x-camara-min-icm value](#3-determining-the-x-camara-min-icm-value)  
4 [CAMARA validation support](#4-camara-validation-support)
 

# 1 Minimum ICM version

An API version declares its minimum ICM version via the `x-camara-min-icm` field in its API definition (under the `x-camara-commonalities` field):

```yaml
info:
  x-camara-commonalities: 0.9.0
  # This API version is compatible with higher ICM versions with the same major version number.
  x-camara-min-icm: 1.2.0
```

This declared ICM version is the lowest ICM version that the API definition relies on and that is `Supported` at the time of public release of this API version.

- The value of the `x-camara-min-icm` field MUST be a SemVer valid ICM version.
- It identifies the ICM version that this API is initially compatible with by design (e.g., `1.2.0`). The API version is guaranteed ICM-compatible with any higher ICM version that has the same major version number. ICM-compatibility with different higher major ICM versions MUST be assessed at ICM version public release and MAY be extended on governance decision as described below.
- The value is fixed at API public release. It never changes after the API version is released.

Example: `x-camara-min-icm: 1.2.0` declared in an API definition means that the API version depends on ICM design info from ICM version 1.2.0 onward. The definition is guaranteed ICM-compatible with any `Supported` or `Deprecated` ICM version ≥ 1.2.0 with the same major version number (e.g. with 1.2.1, 1.3.0, but not with 2.0.0). Whether an API version remains ICM-compatible with a subsequent major ICM version 2.0.0 is a governed assessment made at the time of the ICM 2.0.0 public version release.

# 2 API Sub Project responsibilities

To maintain ICM-compatibility, an API Sub Project MUST release an update of the API version when it is no longer ICM-compatible. This incompatibility may be due to:

- Lifecycle state change of the referenced ICM version to Retired or Revoked. API Sub Projects MUST release a new API version referencing a `Supported` ICM version in its `x-camara-min-icm` field.
- Availability of a new major ICM version with changes that break either or both:
  - API version ICM-compatibility — affecting ICM design info (scope format, securitySchemes syntax, schemas, operations): API Sub Projects MUST release a new API version compatible with the new major ICM version. This new API version MUST set the new major ICM version in its `x-camara-min-icm` field.
  - API deployment ICM-compatibility — affecting ICM deployment info (auth flows, grant types, assertion format and lifetime, token processing): No need to release a new API version. Maintaining API deployment ICM-compatibility is the responsibility of API Providers and API Consumers.
- Availability of a new major ICM version with no impact on ICM design or deployment info:
  - API Sub Projects MUST assess the ICM-compatibility with the new major ICM version (using the ICM release notes).

# 3 Determining the `x-camara-min-icm` value

At each API version public release (new major, minor, or patch), the API Sub Project determines the value using the following formula:

```
x-camara-min-icm = max (
  lowest Supported ICM version (or its highest patch) available at API version public release,
  lowest Supported ICM version containing all features this API's definition requires,
  lowest ICM version required by the Commonalities version declared in `x-camara-commonalities`
)
```

Example:

- lowest `Supported` ICM version at API version public release (patched): 1.0.2
- lowest `Supported` ICM version containing all features this API's definition requires: 2.1.0
- lowest ICM version required by the Commonalities version declared in `x-camara-commonalities`: 2.0.0

-> **x-camara-min-icm: 2.1.0**  (== max (1.0.2, 2.1.0, 2.0.0))


For APIs with no ICM-version-specific feature dependencies beyond what Commonalities mandates, the second element is not applicable. This reduces the formula to `max (lowest Supported ICM version at API version public release, lowest ICM version required by the Commonalities version declared in x-camara-commonalities)`. 
Therefore, this formula ensures that releasing a new version of such an API always raises its `x-camara-min-icm` to a `Supported` ICM version.

Example:

- lowest `Supported` ICM version at API version public release (not patched): 1.0.0
- lowest `Supported` ICM version containing all features this API's definition requires: N/A
- lowest ICM version required by the Commonalities version declared in `x-camara-commonalities`: 2.0.0

-> **x-camara-min-icm: 2.0.0**  (== max (1.0.0, N/A, 2.0.0))

# 4 CAMARA validation support

The ICM-compatibility matrix records which pairs (API version, ICM version) are ICM-compatible. It is published by Release Management. This matrix is updated each time a new ICM version is released.

To know if an API version has become ICM-incompatible, a CAMARA linting rule, run at API version release, reads the current ICM lifecycle state and verifies:
1. `x-camara-min-icm` is present in the API definition.
2. Its value is a syntactically valid SemVer 2.0 version.
3. The value refers to a `Supported` ICM version at API version public release.
