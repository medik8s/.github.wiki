<!-- AUTO-GENERATED: Do not edit; overwritten by the wiki-ci-status workflow. -->
# Weekly CI Status

Weekly periodics from `openshift/release` (excluding `*-candidate-*`), grouped by **version → variant**. Default table is Operators; WAO and Interop are always separate. Updated automatically.

## Version 5.0

### default

`5.0`

#### Operators

| Operator | Cron | Status |
| --- | --- | --- |
| FAR — Fence Agents Remediation | `0 4 * * 1` | [![e2e-system-tests-far-weekly-aws](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-medik8s-fence-agents-remediation-medik8s-5.8-5.0-e2e-system-tests-far-weekly-aws)](https://prow.ci.openshift.org/job-history/gs/test-platform-results-public/logs/periodic-ci-medik8s-fence-agents-remediation-medik8s-5.8-5.0-e2e-system-tests-far-weekly-aws) |
| MDR — Machine Deletion Remediation | `0 4 * * 1` | [![e2e-system-tests-mdr-weekly-aws](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-medik8s-machine-deletion-remediation-medik8s-5.8-5.0-e2e-system-tests-mdr-weekly-aws)](https://prow.ci.openshift.org/job-history/gs/test-platform-results-public/logs/periodic-ci-medik8s-machine-deletion-remediation-medik8s-5.8-5.0-e2e-system-tests-mdr-weekly-aws) |
| NHC — Node Health Check | `0 4 * * 1` | [![e2e-system-tests-nhc-weekly-aws](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-medik8s-node-healthcheck-operator-medik8s-5.8-5.0-e2e-system-tests-nhc-weekly-aws)](https://prow.ci.openshift.org/job-history/gs/test-platform-results-public/logs/periodic-ci-medik8s-node-healthcheck-operator-medik8s-5.8-5.0-e2e-system-tests-nhc-weekly-aws) |
| NMO — Node Maintenance Operator | `0 4 * * 1` | [![e2e-system-tests-nmo-weekly-aws](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-medik8s-node-maintenance-operator-medik8s-5.8-5.0-e2e-system-tests-nmo-weekly-aws)](https://prow.ci.openshift.org/job-history/gs/test-platform-results-public/logs/periodic-ci-medik8s-node-maintenance-operator-medik8s-5.8-5.0-e2e-system-tests-nmo-weekly-aws) |
| RHWA System Tests | `0 10 * * 3` | [![tls-pqc-readiness-all](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-rhwa-system-tests-main-5.0-tls-pqc-readiness-all)](https://prow.ci.openshift.org/job-history/gs/test-platform-results-public/logs/periodic-ci-openshift-rhwa-system-tests-main-5.0-tls-pqc-readiness-all) |
| RHWA System Tests | `0 10 * * 1` | [![tls13-adherence-all](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-rhwa-system-tests-main-5.0-tls13-adherence-all)](https://prow.ci.openshift.org/job-history/gs/test-platform-results-public/logs/periodic-ci-openshift-rhwa-system-tests-main-5.0-tls13-adherence-all) |
| SBR — Storage Based Remediation | `0 4 * * 1` | [![e2e-system-tests-sbr-weekly-aws-odf](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-medik8s-storage-based-remediation-medik8s-5.8-5.0-e2e-system-tests-sbr-weekly-aws-odf)](https://prow.ci.openshift.org/job-history/gs/test-platform-results-public/logs/periodic-ci-medik8s-storage-based-remediation-medik8s-5.8-5.0-e2e-system-tests-sbr-weekly-aws-odf) |
| SNR — Self Node Remediation | `0 4 * * 1` | [![e2e-system-tests-snr-weekly-aws](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-medik8s-self-node-remediation-medik8s-5.8-5.0-e2e-system-tests-snr-weekly-aws)](https://prow.ci.openshift.org/job-history/gs/test-platform-results-public/logs/periodic-ci-medik8s-self-node-remediation-medik8s-5.8-5.0-e2e-system-tests-snr-weekly-aws) |

### disconnected

`5.0-disconnected`

#### Operators

| Operator | Cron | Status |
| --- | --- | --- |
| FAR — Fence Agents Remediation | `0 0 * * 5` | [![e2e-far-weekly-aws-disconnected](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-rhwa-system-tests-main-5.0-disconnected-e2e-far-weekly-aws-disconnected)](https://prow.ci.openshift.org/job-history/gs/test-platform-results-public/logs/periodic-ci-openshift-rhwa-system-tests-main-5.0-disconnected-e2e-far-weekly-aws-disconnected) |
| NHC — Node Health Check | `0 0 * * 3` | [![e2e-nhc-weekly-aws-disconnected](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-rhwa-system-tests-main-5.0-disconnected-e2e-nhc-weekly-aws-disconnected)](https://prow.ci.openshift.org/job-history/gs/test-platform-results-public/logs/periodic-ci-openshift-rhwa-system-tests-main-5.0-disconnected-e2e-nhc-weekly-aws-disconnected) |
| SBR — Storage Based Remediation | `0 4 * * 4` | [![e2e-sbr-weekly-aws-disconnected-nfs](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-rhwa-system-tests-main-5.0-disconnected-e2e-sbr-weekly-aws-disconnected-nfs)](https://prow.ci.openshift.org/job-history/gs/test-platform-results-public/logs/periodic-ci-openshift-rhwa-system-tests-main-5.0-disconnected-e2e-sbr-weekly-aws-disconnected-nfs) |
| SNR — Self Node Remediation | `0 0 * * 4` | [![e2e-snr-weekly-aws-disconnected](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-rhwa-system-tests-main-5.0-disconnected-e2e-snr-weekly-aws-disconnected)](https://prow.ci.openshift.org/job-history/gs/test-platform-results-public/logs/periodic-ci-openshift-rhwa-system-tests-main-5.0-disconnected-e2e-snr-weekly-aws-disconnected) |

#### Interop

| Operator | Cron | Status |
| --- | --- | --- |
| FAR — Fence Agents Remediation | `0 12 * * 5` | [![e2e-far-nhc-interop-weekly-aws-disconnected](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-rhwa-system-tests-main-5.0-disconnected-e2e-far-nhc-interop-weekly-aws-disconnected)](https://prow.ci.openshift.org/job-history/gs/test-platform-results-public/logs/periodic-ci-openshift-rhwa-system-tests-main-5.0-disconnected-e2e-far-nhc-interop-weekly-aws-disconnected) |

### konflux

`5.0-konflux`

#### Operators

| Operator | Cron | Status |
| --- | --- | --- |
| FAR — Fence Agents Remediation | `0 16 * * 2` | [![e2e-far-weekly-aws](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-rhwa-system-tests-main-5.0-konflux-e2e-far-weekly-aws)](https://prow.ci.openshift.org/job-history/gs/test-platform-results-public/logs/periodic-ci-openshift-rhwa-system-tests-main-5.0-konflux-e2e-far-weekly-aws) |
| MDR — Machine Deletion Remediation | `0 16 * * 4` | [![e2e-mdr-weekly-aws](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-rhwa-system-tests-main-5.0-konflux-e2e-mdr-weekly-aws)](https://prow.ci.openshift.org/job-history/gs/test-platform-results-public/logs/periodic-ci-openshift-rhwa-system-tests-main-5.0-konflux-e2e-mdr-weekly-aws) |
| NHC — Node Health Check | `0 16 * * 5` | [![e2e-nhc-weekly-aws](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-rhwa-system-tests-main-5.0-konflux-e2e-nhc-weekly-aws)](https://prow.ci.openshift.org/job-history/gs/test-platform-results-public/logs/periodic-ci-openshift-rhwa-system-tests-main-5.0-konflux-e2e-nhc-weekly-aws) |
| NMO — Node Maintenance Operator | `0 20 * * 4` | [![e2e-nmo-weekly-aws](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-rhwa-system-tests-main-5.0-konflux-e2e-nmo-weekly-aws)](https://prow.ci.openshift.org/job-history/gs/test-platform-results-public/logs/periodic-ci-openshift-rhwa-system-tests-main-5.0-konflux-e2e-nmo-weekly-aws) |
| SBR — Storage Based Remediation | `0 20 * * 3` | [![e2e-sbr-weekly-aws-efs](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-rhwa-system-tests-main-5.0-konflux-e2e-sbr-weekly-aws-efs)](https://prow.ci.openshift.org/job-history/gs/test-platform-results-public/logs/periodic-ci-openshift-rhwa-system-tests-main-5.0-konflux-e2e-sbr-weekly-aws-efs) |
| SBR — Storage Based Remediation + ODF | `0 20 * * 2` | [![e2e-sbr-weekly-aws-odf](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-rhwa-system-tests-main-5.0-konflux-e2e-sbr-weekly-aws-odf)](https://prow.ci.openshift.org/job-history/gs/test-platform-results-public/logs/periodic-ci-openshift-rhwa-system-tests-main-5.0-konflux-e2e-sbr-weekly-aws-odf) |
| SNR — Self Node Remediation | `0 16 * * 3` | [![e2e-snr-weekly-aws](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-rhwa-system-tests-main-5.0-konflux-e2e-snr-weekly-aws)](https://prow.ci.openshift.org/job-history/gs/test-platform-results-public/logs/periodic-ci-openshift-rhwa-system-tests-main-5.0-konflux-e2e-snr-weekly-aws) |

#### Interop

| Operator | Cron | Status |
| --- | --- | --- |
| RHWA System Tests | `0 0 * * 6` | [![e2e-interop-weekly-aws](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-rhwa-system-tests-main-5.0-konflux-e2e-interop-weekly-aws)](https://prow.ci.openshift.org/job-history/gs/test-platform-results-public/logs/periodic-ci-openshift-rhwa-system-tests-main-5.0-konflux-e2e-interop-weekly-aws) |

### upgrade

`5.0-upgrade`

#### Operators

| Operator | Cron | Status |
| --- | --- | --- |
| FAR — Fence Agents Remediation | `0 20 * * 5` | [![e2e-far-upgrade-aws](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-rhwa-system-tests-main-5.0-upgrade-e2e-far-upgrade-aws)](https://prow.ci.openshift.org/job-history/gs/test-platform-results-public/logs/periodic-ci-openshift-rhwa-system-tests-main-5.0-upgrade-e2e-far-upgrade-aws) |

## Version 4.22

### disconnected

`4.22-disconnected`

#### Operators

| Operator | Cron | Status |
| --- | --- | --- |
| FAR — Fence Agents Remediation | `0 12 * * 4` | [![e2e-far-weekly-aws-disconnected](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-rhwa-system-tests-main-4.22-disconnected-e2e-far-weekly-aws-disconnected)](https://prow.ci.openshift.org/job-history/gs/test-platform-results-public/logs/periodic-ci-openshift-rhwa-system-tests-main-4.22-disconnected-e2e-far-weekly-aws-disconnected) |
| NHC — Node Health Check | `0 12 * * 2` | [![e2e-nhc-weekly-aws-disconnected](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-rhwa-system-tests-main-4.22-disconnected-e2e-nhc-weekly-aws-disconnected)](https://prow.ci.openshift.org/job-history/gs/test-platform-results-public/logs/periodic-ci-openshift-rhwa-system-tests-main-4.22-disconnected-e2e-nhc-weekly-aws-disconnected) |
| SBR — Storage Based Remediation | `0 16 * * 3` | [![e2e-sbr-weekly-aws-disconnected-nfs](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-rhwa-system-tests-main-4.22-disconnected-e2e-sbr-weekly-aws-disconnected-nfs)](https://prow.ci.openshift.org/job-history/gs/test-platform-results-public/logs/periodic-ci-openshift-rhwa-system-tests-main-4.22-disconnected-e2e-sbr-weekly-aws-disconnected-nfs) |
| SNR — Self Node Remediation | `0 12 * * 3` | [![e2e-snr-weekly-aws-disconnected](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-rhwa-system-tests-main-4.22-disconnected-e2e-snr-weekly-aws-disconnected)](https://prow.ci.openshift.org/job-history/gs/test-platform-results-public/logs/periodic-ci-openshift-rhwa-system-tests-main-4.22-disconnected-e2e-snr-weekly-aws-disconnected) |

#### Interop

| Operator | Cron | Status |
| --- | --- | --- |
| FAR — Fence Agents Remediation | `0 12 * * 5` | [![e2e-far-nhc-interop-weekly-aws-disconnected](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-rhwa-system-tests-main-4.22-disconnected-e2e-far-nhc-interop-weekly-aws-disconnected)](https://prow.ci.openshift.org/job-history/gs/test-platform-results-public/logs/periodic-ci-openshift-rhwa-system-tests-main-4.22-disconnected-e2e-far-nhc-interop-weekly-aws-disconnected) |

### konflux

`4.22-konflux`

#### Operators

| Operator | Cron | Status |
| --- | --- | --- |
| FAR — Fence Agents Remediation | `0 4 * * 2` | [![e2e-far-weekly-aws](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-rhwa-system-tests-main-4.22-konflux-e2e-far-weekly-aws)](https://prow.ci.openshift.org/job-history/gs/test-platform-results-public/logs/periodic-ci-openshift-rhwa-system-tests-main-4.22-konflux-e2e-far-weekly-aws) |
| MDR — Machine Deletion Remediation | `0 4 * * 4` | [![e2e-mdr-weekly-aws](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-rhwa-system-tests-main-4.22-konflux-e2e-mdr-weekly-aws)](https://prow.ci.openshift.org/job-history/gs/test-platform-results-public/logs/periodic-ci-openshift-rhwa-system-tests-main-4.22-konflux-e2e-mdr-weekly-aws) |
| NHC — Node Health Check | `0 4 * * 5` | [![e2e-nhc-weekly-aws](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-rhwa-system-tests-main-4.22-konflux-e2e-nhc-weekly-aws)](https://prow.ci.openshift.org/job-history/gs/test-platform-results-public/logs/periodic-ci-openshift-rhwa-system-tests-main-4.22-konflux-e2e-nhc-weekly-aws) |
| NMO — Node Maintenance Operator | `0 8 * * 4` | [![e2e-nmo-weekly-aws](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-rhwa-system-tests-main-4.22-konflux-e2e-nmo-weekly-aws)](https://prow.ci.openshift.org/job-history/gs/test-platform-results-public/logs/periodic-ci-openshift-rhwa-system-tests-main-4.22-konflux-e2e-nmo-weekly-aws) |
| SBR — Storage Based Remediation | `0 8 * * 3` | [![e2e-sbr-weekly-aws-efs](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-rhwa-system-tests-main-4.22-konflux-e2e-sbr-weekly-aws-efs)](https://prow.ci.openshift.org/job-history/gs/test-platform-results-public/logs/periodic-ci-openshift-rhwa-system-tests-main-4.22-konflux-e2e-sbr-weekly-aws-efs) |
| SBR — Storage Based Remediation + ODF | `0 8 * * 2` | [![e2e-sbr-weekly-aws-odf](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-rhwa-system-tests-main-4.22-konflux-e2e-sbr-weekly-aws-odf)](https://prow.ci.openshift.org/job-history/gs/test-platform-results-public/logs/periodic-ci-openshift-rhwa-system-tests-main-4.22-konflux-e2e-sbr-weekly-aws-odf) |
| SNR — Self Node Remediation | `0 4 * * 3` | [![e2e-snr-weekly-aws](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-rhwa-system-tests-main-4.22-konflux-e2e-snr-weekly-aws)](https://prow.ci.openshift.org/job-history/gs/test-platform-results-public/logs/periodic-ci-openshift-rhwa-system-tests-main-4.22-konflux-e2e-snr-weekly-aws) |

#### Interop

| Operator | Cron | Status |
| --- | --- | --- |
| FAR — Fence Agents Remediation | `0 12 * * 5` | [![e2e-far-nhc-interop-weekly-aws](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-rhwa-system-tests-main-4.22-konflux-e2e-far-nhc-interop-weekly-aws)](https://prow.ci.openshift.org/job-history/gs/test-platform-results-public/logs/periodic-ci-openshift-rhwa-system-tests-main-4.22-konflux-e2e-far-nhc-interop-weekly-aws) |

### upgrade

`4.22-upgrade`

#### Operators

| Operator | Cron | Status |
| --- | --- | --- |
| FAR — Fence Agents Remediation | `0 8 * * 5` | [![e2e-far-upgrade-aws](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-rhwa-system-tests-main-4.22-upgrade-e2e-far-upgrade-aws)](https://prow.ci.openshift.org/job-history/gs/test-platform-results-public/logs/periodic-ci-openshift-rhwa-system-tests-main-4.22-upgrade-e2e-far-upgrade-aws) |

## Version 4.21

### disconnected

`4.21-disconnected`

#### Operators

| Operator | Cron | Status |
| --- | --- | --- |
| SBR — Storage Based Remediation | `0 12 * * 3` | [![e2e-sbr-weekly-aws-disconnected-nfs](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-rhwa-system-tests-main-4.21-disconnected-e2e-sbr-weekly-aws-disconnected-nfs)](https://prow.ci.openshift.org/job-history/gs/test-platform-results-public/logs/periodic-ci-openshift-rhwa-system-tests-main-4.21-disconnected-e2e-sbr-weekly-aws-disconnected-nfs) |
