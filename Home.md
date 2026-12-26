## Variant legend

Daily jobs are grouped by CI variant:

- **default** — Operator under test built and installed from source for most operator dailies. Exceptions:
  - `rhwa-system-tests` bare-variant TLS/PQC jobs install via the Konflux FBC catalog (`medik8s-setup`).
  - WAO dailies install via optional-operators / CI index (not source-build).
  - On MDR/NHC/SNR release-branch jobs, peer operators may come from Quay while the SUT is still built from source.
- **upstream** — Operators installed from Quay upstream bundles/images.
- **konflux** — Operators installed from the Konflux FBC catalog (downstream/Konflux builds via OLM).

<!-- AUTO-GENERATED:DAILY-START -->
# Current CI Status

Only explicit `*-daily-*` periodics from `openshift/release` (excluding `*-candidate-*`), grouped by **version → variant**. Default table is Operators; WAO and Interop are always separate. Updated automatically.

## Version 5.1

### default

`5.1`

#### Operators

| Operator | Status |
| --- | --- |
| FAR — Fence Agents Remediation | [![e2e-system-tests-far-daily-aws](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-medik8s-fence-agents-remediation-medik8s-5.9-5.1-e2e-system-tests-far-daily-aws)](https://prow.ci.openshift.org/job-history/gs/test-platform-results-public/logs/periodic-ci-medik8s-fence-agents-remediation-medik8s-5.9-5.1-e2e-system-tests-far-daily-aws) |
| MDR — Machine Deletion Remediation | [![e2e-system-tests-mdr-daily-aws](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-medik8s-machine-deletion-remediation-medik8s-5.9-5.1-e2e-system-tests-mdr-daily-aws)](https://prow.ci.openshift.org/job-history/gs/test-platform-results-public/logs/periodic-ci-medik8s-machine-deletion-remediation-medik8s-5.9-5.1-e2e-system-tests-mdr-daily-aws) |
| NHC — Node Health Check | [![e2e-system-tests-nhc-daily-aws](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-medik8s-node-healthcheck-operator-medik8s-5.9-5.1-e2e-system-tests-nhc-daily-aws)](https://prow.ci.openshift.org/job-history/gs/test-platform-results-public/logs/periodic-ci-medik8s-node-healthcheck-operator-medik8s-5.9-5.1-e2e-system-tests-nhc-daily-aws) |
| NMO — Node Maintenance Operator | [![e2e-system-tests-nmo-daily-aws](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-medik8s-node-maintenance-operator-medik8s-5.9-5.1-e2e-system-tests-nmo-daily-aws)](https://prow.ci.openshift.org/job-history/gs/test-platform-results-public/logs/periodic-ci-medik8s-node-maintenance-operator-medik8s-5.9-5.1-e2e-system-tests-nmo-daily-aws) |
| SBR — Storage Based Remediation | [![e2e-system-tests-sbr-daily-aws-odf](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-medik8s-storage-based-remediation-medik8s-5.9-5.1-e2e-system-tests-sbr-daily-aws-odf)](https://prow.ci.openshift.org/job-history/gs/test-platform-results-public/logs/periodic-ci-medik8s-storage-based-remediation-medik8s-5.9-5.1-e2e-system-tests-sbr-daily-aws-odf) |
| SNR — Self Node Remediation | [![e2e-system-tests-snr-daily-aws](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-medik8s-self-node-remediation-medik8s-5.9-5.1-e2e-system-tests-snr-daily-aws)](https://prow.ci.openshift.org/job-history/gs/test-platform-results-public/logs/periodic-ci-medik8s-self-node-remediation-medik8s-5.9-5.1-e2e-system-tests-snr-daily-aws) |

#### WAO

| Operator | Status |
| --- | --- |
| FAR — Fence Agent Remediation Operand | [![install-wao-far-daily-aws](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-medik8s-workload-availability-operator-medik8s-5.9-5.1-install-wao-far-daily-aws)](https://prow.ci.openshift.org/job-history/gs/test-platform-results-public/logs/periodic-ci-medik8s-workload-availability-operator-medik8s-5.9-5.1-install-wao-far-daily-aws) |
| MDR — Machine Deletion Operand | [![install-wao-mdr-daily-aws](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-medik8s-workload-availability-operator-medik8s-5.9-5.1-install-wao-mdr-daily-aws)](https://prow.ci.openshift.org/job-history/gs/test-platform-results-public/logs/periodic-ci-medik8s-workload-availability-operator-medik8s-5.9-5.1-install-wao-mdr-daily-aws) |
| NHC — Node HealthCheck Operand | [![install-wao-nhc-daily-aws](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-medik8s-workload-availability-operator-medik8s-5.9-5.1-install-wao-nhc-daily-aws)](https://prow.ci.openshift.org/job-history/gs/test-platform-results-public/logs/periodic-ci-medik8s-workload-availability-operator-medik8s-5.9-5.1-install-wao-nhc-daily-aws) |
| NMO — Node Maintenance Operand | [![install-wao-nmo-daily-aws](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-medik8s-workload-availability-operator-medik8s-5.9-5.1-install-wao-nmo-daily-aws)](https://prow.ci.openshift.org/job-history/gs/test-platform-results-public/logs/periodic-ci-medik8s-workload-availability-operator-medik8s-5.9-5.1-install-wao-nmo-daily-aws) |
| SBR — Storage Based Remediation Operand | [![install-wao-sbr-daily-aws](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-medik8s-workload-availability-operator-medik8s-5.9-5.1-install-wao-sbr-daily-aws)](https://prow.ci.openshift.org/job-history/gs/test-platform-results-public/logs/periodic-ci-medik8s-workload-availability-operator-medik8s-5.9-5.1-install-wao-sbr-daily-aws) |
| SNR — Self Node Remediation Operand | [![install-wao-snr-daily-aws](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-medik8s-workload-availability-operator-medik8s-5.9-5.1-install-wao-snr-daily-aws)](https://prow.ci.openshift.org/job-history/gs/test-platform-results-public/logs/periodic-ci-medik8s-workload-availability-operator-medik8s-5.9-5.1-install-wao-snr-daily-aws) |

## Version 5.0

### default

`5.0`

#### Operators

| Operator | Status |
| --- | --- |
| FAR — Fence Agents Remediation | [![e2e-system-tests-far-daily-aws](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-medik8s-fence-agents-remediation-medik8s-5.8-5.0-e2e-system-tests-far-daily-aws)](https://prow.ci.openshift.org/job-history/gs/test-platform-results-public/logs/periodic-ci-medik8s-fence-agents-remediation-medik8s-5.8-5.0-e2e-system-tests-far-daily-aws) |
| MDR — Machine Deletion Remediation | [![e2e-system-tests-mdr-daily-aws](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-medik8s-machine-deletion-remediation-medik8s-5.8-5.0-e2e-system-tests-mdr-daily-aws)](https://prow.ci.openshift.org/job-history/gs/test-platform-results-public/logs/periodic-ci-medik8s-machine-deletion-remediation-medik8s-5.8-5.0-e2e-system-tests-mdr-daily-aws) |
| NHC — Node Health Check | [![e2e-system-tests-nhc-daily-aws](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-medik8s-node-healthcheck-operator-medik8s-5.8-5.0-e2e-system-tests-nhc-daily-aws)](https://prow.ci.openshift.org/job-history/gs/test-platform-results-public/logs/periodic-ci-medik8s-node-healthcheck-operator-medik8s-5.8-5.0-e2e-system-tests-nhc-daily-aws) |
| NMO — Node Maintenance Operator | [![e2e-system-tests-nmo-daily-aws](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-medik8s-node-maintenance-operator-medik8s-5.8-5.0-e2e-system-tests-nmo-daily-aws)](https://prow.ci.openshift.org/job-history/gs/test-platform-results-public/logs/periodic-ci-medik8s-node-maintenance-operator-medik8s-5.8-5.0-e2e-system-tests-nmo-daily-aws) |
| SBR — Storage Based Remediation | [![e2e-system-tests-sbr-daily-aws-odf](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-medik8s-storage-based-remediation-medik8s-5.8-5.0-e2e-system-tests-sbr-daily-aws-odf)](https://prow.ci.openshift.org/job-history/gs/test-platform-results-public/logs/periodic-ci-medik8s-storage-based-remediation-medik8s-5.8-5.0-e2e-system-tests-sbr-daily-aws-odf) |
| SNR — Self Node Remediation | [![e2e-system-tests-snr-daily-aws](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-medik8s-self-node-remediation-medik8s-5.8-5.0-e2e-system-tests-snr-daily-aws)](https://prow.ci.openshift.org/job-history/gs/test-platform-results-public/logs/periodic-ci-medik8s-self-node-remediation-medik8s-5.8-5.0-e2e-system-tests-snr-daily-aws) |

#### WAO

| Operator | Status |
| --- | --- |
| FAR — Fence Agent Remediation Operand | [![install-wao-far-daily-aws](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-medik8s-workload-availability-operator-main-5.0-install-wao-far-daily-aws)](https://prow.ci.openshift.org/job-history/gs/test-platform-results-public/logs/periodic-ci-medik8s-workload-availability-operator-main-5.0-install-wao-far-daily-aws) |
| MDR — Machine Deletion Operand | [![install-wao-mdr-daily-aws](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-medik8s-workload-availability-operator-main-5.0-install-wao-mdr-daily-aws)](https://prow.ci.openshift.org/job-history/gs/test-platform-results-public/logs/periodic-ci-medik8s-workload-availability-operator-main-5.0-install-wao-mdr-daily-aws) |
| NHC — Node HealthCheck Operand | [![install-wao-nhc-daily-aws](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-medik8s-workload-availability-operator-main-5.0-install-wao-nhc-daily-aws)](https://prow.ci.openshift.org/job-history/gs/test-platform-results-public/logs/periodic-ci-medik8s-workload-availability-operator-main-5.0-install-wao-nhc-daily-aws) |
| NMO — Node Maintenance Operand | [![install-wao-nmo-daily-aws](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-medik8s-workload-availability-operator-main-5.0-install-wao-nmo-daily-aws)](https://prow.ci.openshift.org/job-history/gs/test-platform-results-public/logs/periodic-ci-medik8s-workload-availability-operator-main-5.0-install-wao-nmo-daily-aws) |
| SBR — Storage Based Remediation Operand | [![install-wao-sbr-daily-aws](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-medik8s-workload-availability-operator-main-5.0-install-wao-sbr-daily-aws)](https://prow.ci.openshift.org/job-history/gs/test-platform-results-public/logs/periodic-ci-medik8s-workload-availability-operator-main-5.0-install-wao-sbr-daily-aws) |
| SNR — Self Node Remediation Operand | [![install-wao-snr-daily-aws](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-medik8s-workload-availability-operator-main-5.0-install-wao-snr-daily-aws)](https://prow.ci.openshift.org/job-history/gs/test-platform-results-public/logs/periodic-ci-medik8s-workload-availability-operator-main-5.0-install-wao-snr-daily-aws) |

### konflux

`5.0-konflux`

#### Operators

| Operator | Status |
| --- | --- |
| FAR — Fence Agents Remediation | [![e2e-far-daily-aws](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-rhwa-system-tests-main-5.0-konflux-e2e-far-daily-aws)](https://prow.ci.openshift.org/job-history/gs/test-platform-results-public/logs/periodic-ci-openshift-rhwa-system-tests-main-5.0-konflux-e2e-far-daily-aws) |
| MDR — Machine Deletion Remediation | [![e2e-mdr-daily-aws](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-rhwa-system-tests-main-5.0-konflux-e2e-mdr-daily-aws)](https://prow.ci.openshift.org/job-history/gs/test-platform-results-public/logs/periodic-ci-openshift-rhwa-system-tests-main-5.0-konflux-e2e-mdr-daily-aws) |
| NHC — Node Health Check | [![e2e-nhc-daily-aws](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-rhwa-system-tests-main-5.0-konflux-e2e-nhc-daily-aws)](https://prow.ci.openshift.org/job-history/gs/test-platform-results-public/logs/periodic-ci-openshift-rhwa-system-tests-main-5.0-konflux-e2e-nhc-daily-aws) |
| NMO — Node Maintenance Operator | [![e2e-nmo-daily-aws](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-rhwa-system-tests-main-5.0-konflux-e2e-nmo-daily-aws)](https://prow.ci.openshift.org/job-history/gs/test-platform-results-public/logs/periodic-ci-openshift-rhwa-system-tests-main-5.0-konflux-e2e-nmo-daily-aws) |
| SBR — Storage Based Remediation + ODF | [![e2e-sbr-daily-aws-odf](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-rhwa-system-tests-main-5.0-konflux-e2e-sbr-daily-aws-odf)](https://prow.ci.openshift.org/job-history/gs/test-platform-results-public/logs/periodic-ci-openshift-rhwa-system-tests-main-5.0-konflux-e2e-sbr-daily-aws-odf) |
| SNR — Self Node Remediation | [![e2e-snr-daily-aws](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-rhwa-system-tests-main-5.0-konflux-e2e-snr-daily-aws)](https://prow.ci.openshift.org/job-history/gs/test-platform-results-public/logs/periodic-ci-openshift-rhwa-system-tests-main-5.0-konflux-e2e-snr-daily-aws) |

### upstream

`5.0-upstream`

#### Operators

| Operator | Status |
| --- | --- |
| FAR — Fence Agents Remediation | [![e2e-far-daily-aws](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-rhwa-system-tests-main-5.0-upstream-e2e-far-daily-aws)](https://prow.ci.openshift.org/job-history/gs/test-platform-results-public/logs/periodic-ci-openshift-rhwa-system-tests-main-5.0-upstream-e2e-far-daily-aws) |
| MDR — Machine Deletion Remediation | [![e2e-mdr-daily-aws](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-rhwa-system-tests-main-5.0-upstream-e2e-mdr-daily-aws)](https://prow.ci.openshift.org/job-history/gs/test-platform-results-public/logs/periodic-ci-openshift-rhwa-system-tests-main-5.0-upstream-e2e-mdr-daily-aws) |
| NHC — Node Health Check | [![e2e-nhc-daily-aws](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-rhwa-system-tests-main-5.0-upstream-e2e-nhc-daily-aws)](https://prow.ci.openshift.org/job-history/gs/test-platform-results-public/logs/periodic-ci-openshift-rhwa-system-tests-main-5.0-upstream-e2e-nhc-daily-aws) |
| NMO — Node Maintenance Operator | [![e2e-nmo-daily-aws](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-rhwa-system-tests-main-5.0-upstream-e2e-nmo-daily-aws)](https://prow.ci.openshift.org/job-history/gs/test-platform-results-public/logs/periodic-ci-openshift-rhwa-system-tests-main-5.0-upstream-e2e-nmo-daily-aws) |
| SBR — Storage Based Remediation + ODF | [![e2e-sbr-daily-aws-odf](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-rhwa-system-tests-main-5.0-upstream-e2e-sbr-daily-aws-odf)](https://prow.ci.openshift.org/job-history/gs/test-platform-results-public/logs/periodic-ci-openshift-rhwa-system-tests-main-5.0-upstream-e2e-sbr-daily-aws-odf) |
| SNR — Self Node Remediation | [![e2e-snr-daily-aws](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-rhwa-system-tests-main-5.0-upstream-e2e-snr-daily-aws)](https://prow.ci.openshift.org/job-history/gs/test-platform-results-public/logs/periodic-ci-openshift-rhwa-system-tests-main-5.0-upstream-e2e-snr-daily-aws) |

## Version 4.23

### konflux

`4.23-konflux`

#### Operators

| Operator | Status |
| --- | --- |
| FAR — Fence Agents Remediation | [![e2e-far-daily-aws](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-rhwa-system-tests-main-4.23-konflux-e2e-far-daily-aws)](https://prow.ci.openshift.org/job-history/gs/test-platform-results-public/logs/periodic-ci-openshift-rhwa-system-tests-main-4.23-konflux-e2e-far-daily-aws) |
| MDR — Machine Deletion Remediation | [![e2e-mdr-daily-aws](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-rhwa-system-tests-main-4.23-konflux-e2e-mdr-daily-aws)](https://prow.ci.openshift.org/job-history/gs/test-platform-results-public/logs/periodic-ci-openshift-rhwa-system-tests-main-4.23-konflux-e2e-mdr-daily-aws) |
| NHC — Node Health Check | [![e2e-nhc-daily-aws](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-rhwa-system-tests-main-4.23-konflux-e2e-nhc-daily-aws)](https://prow.ci.openshift.org/job-history/gs/test-platform-results-public/logs/periodic-ci-openshift-rhwa-system-tests-main-4.23-konflux-e2e-nhc-daily-aws) |
| NMO — Node Maintenance Operator | [![e2e-nmo-daily-aws](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-rhwa-system-tests-main-4.23-konflux-e2e-nmo-daily-aws)](https://prow.ci.openshift.org/job-history/gs/test-platform-results-public/logs/periodic-ci-openshift-rhwa-system-tests-main-4.23-konflux-e2e-nmo-daily-aws) |
| SBR — Storage Based Remediation + ODF | [![e2e-sbr-daily-aws-odf](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-rhwa-system-tests-main-4.23-konflux-e2e-sbr-daily-aws-odf)](https://prow.ci.openshift.org/job-history/gs/test-platform-results-public/logs/periodic-ci-openshift-rhwa-system-tests-main-4.23-konflux-e2e-sbr-daily-aws-odf) |
| SNR — Self Node Remediation | [![e2e-snr-daily-aws](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-rhwa-system-tests-main-4.23-konflux-e2e-snr-daily-aws)](https://prow.ci.openshift.org/job-history/gs/test-platform-results-public/logs/periodic-ci-openshift-rhwa-system-tests-main-4.23-konflux-e2e-snr-daily-aws) |

## Version 4.21

### default

`4.21`

#### Operators

| Operator | Status |
| --- | --- |
| FAR — Fence Agents Remediation | [![e2e-far-daily-aws](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-medik8s-fence-agents-remediation-release-0.7-4.21-e2e-far-daily-aws)](https://prow.ci.openshift.org/job-history/gs/test-platform-results-public/logs/periodic-ci-medik8s-fence-agents-remediation-release-0.7-4.21-e2e-far-daily-aws) |
| MDR — Machine Deletion Remediation | [![e2e-mdr-daily-aws](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-medik8s-machine-deletion-remediation-release-0.6-4.21-e2e-mdr-daily-aws)](https://prow.ci.openshift.org/job-history/gs/test-platform-results-public/logs/periodic-ci-medik8s-machine-deletion-remediation-release-0.6-4.21-e2e-mdr-daily-aws) |
| NHC — Node Health Check | [![e2e-nhc-daily-aws](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-medik8s-node-healthcheck-operator-release-0.11-4.21-e2e-nhc-daily-aws)](https://prow.ci.openshift.org/job-history/gs/test-platform-results-public/logs/periodic-ci-medik8s-node-healthcheck-operator-release-0.11-4.21-e2e-nhc-daily-aws) |
| NMO — Node Maintenance Operator | [![e2e-nmo-daily-aws](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-medik8s-node-maintenance-operator-release-0.20-4.21-e2e-nmo-daily-aws)](https://prow.ci.openshift.org/job-history/gs/test-platform-results-public/logs/periodic-ci-medik8s-node-maintenance-operator-release-0.20-4.21-e2e-nmo-daily-aws) |
| SNR — Self Node Remediation | [![e2e-snr-daily-aws](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-medik8s-self-node-remediation-release-0.12-4.21-e2e-snr-daily-aws)](https://prow.ci.openshift.org/job-history/gs/test-platform-results-public/logs/periodic-ci-medik8s-self-node-remediation-release-0.12-4.21-e2e-snr-daily-aws) |

## Version 4.20

### default

`4.20`

#### Operators

| Operator | Status |
| --- | --- |
| FAR — Fence Agents Remediation | [![e2e-far-daily-aws](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-medik8s-fence-agents-remediation-release-0.6-4.20-e2e-far-daily-aws)](https://prow.ci.openshift.org/job-history/gs/test-platform-results-public/logs/periodic-ci-medik8s-fence-agents-remediation-release-0.6-4.20-e2e-far-daily-aws) |
| MDR — Machine Deletion Remediation | [![e2e-mdr-daily-aws](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-medik8s-machine-deletion-remediation-release-0.5-4.20-e2e-mdr-daily-aws)](https://prow.ci.openshift.org/job-history/gs/test-platform-results-public/logs/periodic-ci-medik8s-machine-deletion-remediation-release-0.5-4.20-e2e-mdr-daily-aws) |
| NHC — Node Health Check | [![e2e-nhc-daily-aws](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-medik8s-node-healthcheck-operator-release-0.10-4.20-e2e-nhc-daily-aws)](https://prow.ci.openshift.org/job-history/gs/test-platform-results-public/logs/periodic-ci-medik8s-node-healthcheck-operator-release-0.10-4.20-e2e-nhc-daily-aws) |
| NMO — Node Maintenance Operator | [![e2e-nmo-daily-aws](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-medik8s-node-maintenance-operator-release-0.19-4.20-e2e-nmo-daily-aws)](https://prow.ci.openshift.org/job-history/gs/test-platform-results-public/logs/periodic-ci-medik8s-node-maintenance-operator-release-0.19-4.20-e2e-nmo-daily-aws) |
| SNR — Self Node Remediation | [![e2e-snr-daily-aws](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-medik8s-self-node-remediation-release-0.11-4.20-e2e-snr-daily-aws)](https://prow.ci.openshift.org/job-history/gs/test-platform-results-public/logs/periodic-ci-medik8s-self-node-remediation-release-0.11-4.20-e2e-snr-daily-aws) |

### konflux

`4.20-konflux`

#### Operators

| Operator | Status |
| --- | --- |
| FAR — Fence Agents Remediation | [![e2e-far-daily-aws](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-medik8s-fence-agents-remediation-release-0.6-4.20-konflux-e2e-far-daily-aws)](https://prow.ci.openshift.org/job-history/gs/test-platform-results-public/logs/periodic-ci-medik8s-fence-agents-remediation-release-0.6-4.20-konflux-e2e-far-daily-aws) |
| MDR — Machine Deletion Remediation | [![e2e-mdr-daily-aws](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-medik8s-machine-deletion-remediation-release-0.5-4.20-konflux-e2e-mdr-daily-aws)](https://prow.ci.openshift.org/job-history/gs/test-platform-results-public/logs/periodic-ci-medik8s-machine-deletion-remediation-release-0.5-4.20-konflux-e2e-mdr-daily-aws) |
| NHC — Node Health Check | [![e2e-nhc-daily-aws](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-medik8s-node-healthcheck-operator-release-0.10-4.20-konflux-e2e-nhc-daily-aws)](https://prow.ci.openshift.org/job-history/gs/test-platform-results-public/logs/periodic-ci-medik8s-node-healthcheck-operator-release-0.10-4.20-konflux-e2e-nhc-daily-aws) |
| NMO — Node Maintenance Operator | [![e2e-nmo-daily-aws](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-medik8s-node-maintenance-operator-release-0.19-4.20-konflux-e2e-nmo-daily-aws)](https://prow.ci.openshift.org/job-history/gs/test-platform-results-public/logs/periodic-ci-medik8s-node-maintenance-operator-release-0.19-4.20-konflux-e2e-nmo-daily-aws) |
| SNR — Self Node Remediation | [![e2e-snr-daily-aws](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-medik8s-self-node-remediation-release-0.11-4.20-konflux-e2e-snr-daily-aws)](https://prow.ci.openshift.org/job-history/gs/test-platform-results-public/logs/periodic-ci-medik8s-self-node-remediation-release-0.11-4.20-konflux-e2e-snr-daily-aws) |

## Version 4.18

### default

`4.18`

#### Operators

| Operator | Status |
| --- | --- |
| FAR — Fence Agents Remediation | [![e2e-far-daily-aws](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-medik8s-fence-agents-remediation-release-0.6-4.18-e2e-far-daily-aws)](https://prow.ci.openshift.org/job-history/gs/test-platform-results-public/logs/periodic-ci-medik8s-fence-agents-remediation-release-0.6-4.18-e2e-far-daily-aws) |
| MDR — Machine Deletion Remediation | [![e2e-mdr-daily-aws](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-medik8s-machine-deletion-remediation-release-0.5-4.18-e2e-mdr-daily-aws)](https://prow.ci.openshift.org/job-history/gs/test-platform-results-public/logs/periodic-ci-medik8s-machine-deletion-remediation-release-0.5-4.18-e2e-mdr-daily-aws) |
| NHC — Node Health Check | [![e2e-nhc-daily-aws](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-medik8s-node-healthcheck-operator-release-0.10-4.18-e2e-nhc-daily-aws)](https://prow.ci.openshift.org/job-history/gs/test-platform-results-public/logs/periodic-ci-medik8s-node-healthcheck-operator-release-0.10-4.18-e2e-nhc-daily-aws) |
| NMO — Node Maintenance Operator | [![e2e-nmo-daily-aws](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-medik8s-node-maintenance-operator-release-0.19-4.18-e2e-nmo-daily-aws)](https://prow.ci.openshift.org/job-history/gs/test-platform-results-public/logs/periodic-ci-medik8s-node-maintenance-operator-release-0.19-4.18-e2e-nmo-daily-aws) |
| SNR — Self Node Remediation | [![e2e-snr-daily-aws](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-medik8s-self-node-remediation-release-0.11-4.18-e2e-snr-daily-aws)](https://prow.ci.openshift.org/job-history/gs/test-platform-results-public/logs/periodic-ci-medik8s-self-node-remediation-release-0.11-4.18-e2e-snr-daily-aws) |

### konflux

`4.18-konflux`

#### Operators

| Operator | Status |
| --- | --- |
| FAR — Fence Agents Remediation | [![e2e-far-daily-aws](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-medik8s-fence-agents-remediation-release-0.6-4.18-konflux-e2e-far-daily-aws)](https://prow.ci.openshift.org/job-history/gs/test-platform-results-public/logs/periodic-ci-medik8s-fence-agents-remediation-release-0.6-4.18-konflux-e2e-far-daily-aws) |
| MDR — Machine Deletion Remediation | [![e2e-mdr-daily-aws](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-medik8s-machine-deletion-remediation-release-0.5-4.18-konflux-e2e-mdr-daily-aws)](https://prow.ci.openshift.org/job-history/gs/test-platform-results-public/logs/periodic-ci-medik8s-machine-deletion-remediation-release-0.5-4.18-konflux-e2e-mdr-daily-aws) |
| NHC — Node Health Check | [![e2e-nhc-daily-aws](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-medik8s-node-healthcheck-operator-release-0.10-4.18-konflux-e2e-nhc-daily-aws)](https://prow.ci.openshift.org/job-history/gs/test-platform-results-public/logs/periodic-ci-medik8s-node-healthcheck-operator-release-0.10-4.18-konflux-e2e-nhc-daily-aws) |
| NMO — Node Maintenance Operator | [![e2e-nmo-daily-aws](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-medik8s-node-maintenance-operator-release-0.19-4.18-konflux-e2e-nmo-daily-aws)](https://prow.ci.openshift.org/job-history/gs/test-platform-results-public/logs/periodic-ci-medik8s-node-maintenance-operator-release-0.19-4.18-konflux-e2e-nmo-daily-aws) |
| SNR — Self Node Remediation | [![e2e-snr-daily-aws](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-medik8s-self-node-remediation-release-0.11-4.18-konflux-e2e-snr-daily-aws)](https://prow.ci.openshift.org/job-history/gs/test-platform-results-public/logs/periodic-ci-medik8s-self-node-remediation-release-0.11-4.18-konflux-e2e-snr-daily-aws) |

## Version 4.16

### default

`4.16`

#### Operators

| Operator | Status |
| --- | --- |
| FAR — Fence Agents Remediation | [![e2e-far-daily-aws](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-medik8s-fence-agents-remediation-release-0.6-4.16-e2e-far-daily-aws)](https://prow.ci.openshift.org/job-history/gs/test-platform-results-public/logs/periodic-ci-medik8s-fence-agents-remediation-release-0.6-4.16-e2e-far-daily-aws) |
| MDR — Machine Deletion Remediation | [![e2e-mdr-daily-aws](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-medik8s-machine-deletion-remediation-release-0.5-4.16-e2e-mdr-daily-aws)](https://prow.ci.openshift.org/job-history/gs/test-platform-results-public/logs/periodic-ci-medik8s-machine-deletion-remediation-release-0.5-4.16-e2e-mdr-daily-aws) |
| NHC — Node Health Check | [![e2e-nhc-daily-aws](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-medik8s-node-healthcheck-operator-release-0.10-4.16-e2e-nhc-daily-aws)](https://prow.ci.openshift.org/job-history/gs/test-platform-results-public/logs/periodic-ci-medik8s-node-healthcheck-operator-release-0.10-4.16-e2e-nhc-daily-aws) |
| NMO — Node Maintenance Operator | [![e2e-nmo-daily-aws](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-medik8s-node-maintenance-operator-release-0.19-4.16-e2e-nmo-daily-aws)](https://prow.ci.openshift.org/job-history/gs/test-platform-results-public/logs/periodic-ci-medik8s-node-maintenance-operator-release-0.19-4.16-e2e-nmo-daily-aws) |
| SNR — Self Node Remediation | [![e2e-snr-daily-aws](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-medik8s-self-node-remediation-release-0.11-4.16-e2e-snr-daily-aws)](https://prow.ci.openshift.org/job-history/gs/test-platform-results-public/logs/periodic-ci-medik8s-self-node-remediation-release-0.11-4.16-e2e-snr-daily-aws) |

### konflux

`4.16-konflux`

#### Operators

| Operator | Status |
| --- | --- |
| FAR — Fence Agents Remediation | [![e2e-far-daily-aws](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-medik8s-fence-agents-remediation-release-0.6-4.16-konflux-e2e-far-daily-aws)](https://prow.ci.openshift.org/job-history/gs/test-platform-results-public/logs/periodic-ci-medik8s-fence-agents-remediation-release-0.6-4.16-konflux-e2e-far-daily-aws) |
| MDR — Machine Deletion Remediation | [![e2e-mdr-daily-aws](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-medik8s-machine-deletion-remediation-release-0.5-4.16-konflux-e2e-mdr-daily-aws)](https://prow.ci.openshift.org/job-history/gs/test-platform-results-public/logs/periodic-ci-medik8s-machine-deletion-remediation-release-0.5-4.16-konflux-e2e-mdr-daily-aws) |
| NHC — Node Health Check | [![e2e-nhc-daily-aws](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-medik8s-node-healthcheck-operator-release-0.10-4.16-konflux-e2e-nhc-daily-aws)](https://prow.ci.openshift.org/job-history/gs/test-platform-results-public/logs/periodic-ci-medik8s-node-healthcheck-operator-release-0.10-4.16-konflux-e2e-nhc-daily-aws) |
| NMO — Node Maintenance Operator | [![e2e-nmo-daily-aws](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-medik8s-node-maintenance-operator-release-0.19-4.16-konflux-e2e-nmo-daily-aws)](https://prow.ci.openshift.org/job-history/gs/test-platform-results-public/logs/periodic-ci-medik8s-node-maintenance-operator-release-0.19-4.16-konflux-e2e-nmo-daily-aws) |
| SNR — Self Node Remediation | [![e2e-snr-daily-aws](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-medik8s-self-node-remediation-release-0.11-4.16-konflux-e2e-snr-daily-aws)](https://prow.ci.openshift.org/job-history/gs/test-platform-results-public/logs/periodic-ci-medik8s-self-node-remediation-release-0.11-4.16-konflux-e2e-snr-daily-aws) |
<!-- AUTO-GENERATED:DAILY-END -->

## Previous Versions

- ### [5.8](https://github.com/medik8s/.github/wiki/RHWA%E2%80%905.8-CI)