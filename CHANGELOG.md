# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- Add a `policies.kyverno.io/v1` PolicyException next to the `kyverno.io/v2` one, so the exception also applies to the CEL (ValidatingPolicy) versions of the policies. The CEL one is always rendered; set `kyvernoPolicyExceptions.legacy.enabled: false` to stop rendering the legacy one.
- Label the `kyverno.io/v2` PolicyException with `policy.giantswarm.io/migrated-to-cel: "true"`, to mark it as migrated to CEL.

### Changed

- Move the PolicyExceptions from the `giantswarm` namespace to `kube-system`, as the `giantswarm` namespace is going away. They still match the operator in `giantswarm`.

### Fixed

- Update the Kubernetes modules to v0.37.4 and `golang.org/x/net` to v0.64.0, to fix known vulnerabilities.
- Install the Ginkgo CLI at the version in `go.mod` instead of `@latest`, as Ginkgo CLI v2.39 hangs on the parallel unit test run with the v2.34 library.

### Removed

- Remove unused RBAC permissions for the deprecated `aadpodidentity.k8s.io` API group (`AzureIdentity`, `AzureIdentityBinding`).

## [0.8.3] - 2026-11-19

### Fixed

- Use optimistic locking when adding or removing the ProviderConfig finalizer on the Cluster, so a patch built from an outdated object fails with a conflict instead of overwriting other controllers' finalizers.
- Do the same for the finalizer on the workload AzureCluster, which is now written with its own patch instead of by the scopes' patch helpers.
- Look up the cluster identity of the Crossplane ProviderConfig in the namespace of the `identityRef`, falling back to the Cluster's namespace.

## [0.8.2] - 2026-11-17

### Fixed

- Create the Kyverno `PolicyException` as a `pre-install,pre-upgrade` hook, so Kyverno no longer denies the `hostNetwork` Deployment on a fresh install. Skip it when the `kyverno.io/v2` API isn't served.
- CI: push the image to the China registry from `sync-china-registry` (`split-china-push: true`).
- Bump `golang.org/x/net` to v0.62.0 for CVE-2026-97045 and CVE-2026-78661, which fail the nancy scan.

## [0.8.1] - 2026-10-02

### Fixed

- The `helm.sh/chart` label is valid for long chart versions: the 63-character cut trims the whole trailing run of `-`, `.` and `_`.

## [0.8.0] - 2026-09-18

### Added

- Detect cluster network mode from annotation.

### Changed

- This release aggregates all changes from release candidate 0.8.0-rc.1.

## [0.8.0-rc.1] - 2026-09-16

### Added

- Detect cluster network mode from annotation.

## [0.7.0] - 2026-06-25

### Added

- Support generating Crossplane ProviderConfigs for AzureASOManagedControlPlanes.

## [0.6.0] - 2026-06-09

### Added

- Generate Crossplane ProviderConfig for workload clusters.

### Changed

- Update CAPI dependency from v1.9.4 to v1.12.4.
- Update CAPZ dependency from 1.12.4 to v1.23.0.
- Update controller-runtime from v0.19.4 to v0.22.5.

## [0.5.1] - 2026-05-19

### Changed

- Configure AzureCluster gates to pause KubeadmControlPlane until the gates are met.

## [0.5.0] - 2026-05-13

### Breaking changes

- Remove ingress private endpoint (`<wc>-to-<mc>-privatelink-privateendpoint`). Only the gateway private endpoint (`<wc>-to-<mc>-gateway-privateendpoint`) is now created.
- Remove `--mc-ingress-ip-source` flag. The gateway private endpoint IP is now always written to the `azure-private-endpoint-operator.giantswarm.io/private-link-mc-ingress-ip` annotation.
- Remove `operator.mcIngressIPSource` Helm value.

## [0.4.0] - 2026-04-24

### Added

- Support migration to Gateway API
  - Add gateway private endpoint (`<wc>-to-<mc>-gateway-privateendpoint`) connecting to `<mc>-gateway-privatelink` alongside the existing ingress private endpoint in each workload cluster.
  - Add `--mc-ingress-ip-source` flag (`ingress` or `gateway`, default `ingress`) to control which private endpoint's IP is written to the `azure-private-endpoint-operator.giantswarm.io/private-link-mc-ingress-ip` annotation on the WC `AzureCluster` CR.
  - Expose `operator.mcIngressIPSource` Helm value (default `ingress`) to configure the flag.

### Removed

- Removed `PodSecurityPolicy`.
- Removed `global.podSecurityStandards.enforced` helm value.

## [0.3.2] - 2026-01-30

### Changed

- Build with up-to-date pipelines.
- Migrate to App Build Suite (ABS).

## [0.3.1] - 2025-08-29

### Changed

- Update PolicyException to v2.

## [0.3.0] - 2025-06-26

### Added

- Add azure workload identity annotations and labels.

## [0.2.5] - 2025-06-11

### Added

- Add support for worklad identity to be used for authentication.

### Fixed

- Update github.com/Azure/azure-service-operator/v2 from v2.8.0 to v2.9.0 to resolve build issue

## [0.2.4] - 2025-01-10

### Fixed

- Disable logger development mode to avoid panicking, use zap as logger.

## [0.2.3] - 2024-07-18

## [0.2.2] - 2024-04-22

## [0.2.1] - 2024-04-22

### Added

- Add toleration for `node.cluster.x-k8s.io/uninitialized` taint.
- Add node affinity to prefer schedule to `control-plane` nodes.

## [0.2.0] - 2024-03-21

### Added

- Add a new feature that injects private endpoint to workload clusters for WC-to-MC ingress communication for private MCs.

## [0.1.1] - 2024-01-22

### Changed

- Configure `gsoci.azurecr.io` as the default container image registry.
- Add toggle for PSPs.

## [0.1.0] - 2023-07-21

### Fixed

- Add required values for pss policies.

### Added

- Add `privatelinks` package with `Scope` object that is providing functionality to access and update private links info in AzureCluster CR.
- Add custom Makefile
- Add CircleCI config
- Add this changelog
- Add Helm chart
- Add `privateendpoints` package with `scope` object that is providing functionality to access and update private endpoints in AzureCluster CR.
- Add private endpoints reconciler Service
- Add AzureCluster controller

### Changed

- Updated Dockerfile

[Unreleased]: https://github.com/giantswarm/azure-private-endpoint-operator/compare/v0.8.3...HEAD
[0.8.3]: https://github.com/giantswarm/azure-private-endpoint-operator/compare/v0.8.2...v0.8.3
[0.8.2]: https://github.com/giantswarm/azure-private-endpoint-operator/compare/v0.8.1...v0.8.2
[0.8.1]: https://github.com/giantswarm/azure-private-endpoint-operator/compare/v0.8.0...v0.8.1
[0.8.0]: https://github.com/giantswarm/azure-private-endpoint-operator/compare/v0.8.0-rc.1...v0.8.0
[0.8.0-rc.1]: https://github.com/giantswarm/azure-private-endpoint-operator/compare/v0.7.0...v0.8.0-rc.1
[0.7.0]: https://github.com/giantswarm/azure-private-endpoint-operator/compare/v0.6.0...v0.7.0
[0.6.0]: https://github.com/giantswarm/azure-private-endpoint-operator/compare/v0.5.1...v0.6.0
[0.5.1]: https://github.com/giantswarm/azure-private-endpoint-operator/compare/v0.5.0...v0.5.1
[0.5.0]: https://github.com/giantswarm/azure-private-endpoint-operator/compare/v0.4.0...v0.5.0
[0.4.0]: https://github.com/giantswarm/azure-private-endpoint-operator/compare/v0.3.2...v0.4.0
[0.3.2]: https://github.com/giantswarm/azure-private-endpoint-operator/compare/v0.3.1...v0.3.2
[0.3.1]: https://github.com/giantswarm/azure-private-endpoint-operator/compare/v0.3.0...v0.3.1
[0.3.0]: https://github.com/giantswarm/azure-private-endpoint-operator/compare/v0.2.5...v0.3.0
[0.2.5]: https://github.com/giantswarm/azure-private-endpoint-operator/compare/v0.2.4...v0.2.5
[0.2.4]: https://github.com/giantswarm/azure-private-endpoint-operator/compare/v0.2.3...v0.2.4
[0.2.3]: https://github.com/giantswarm/azure-private-endpoint-operator/compare/v0.2.2...v0.2.3
[0.2.2]: https://github.com/giantswarm/azure-private-endpoint-operator/compare/v0.2.1...v0.2.2
[0.2.1]: https://github.com/giantswarm/azure-private-endpoint-operator/compare/v0.2.0...v0.2.1
[0.2.0]: https://github.com/giantswarm/azure-private-endpoint-operator/compare/v0.1.1...v0.2.0
[0.1.1]: https://github.com/giantswarm/azure-private-endpoint-operator/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/giantswarm/azure-private-endpoint-operator/releases/tag/v0.1.0
