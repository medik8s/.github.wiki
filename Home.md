# Current CI Status

Daily e2e jobs. Each run installs the operator bundle from the operator's `main` branch. Schedule: 04:00 UTC.

## OCP 5.0 - Branch: main

| Operator | Test Status |
| --- | --- |
| FAR — Fence Agents Remediation | [![e2e-far-daily-aws](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-rhwa-system-tests-main-5.0-upstream-e2e-far-daily-aws)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-rhwa-system-tests-main-5.0-upstream-e2e-far-daily-aws) |
| MDR — Machine Deletion Remediation | [![e2e-mdr-daily-aws](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-rhwa-system-tests-main-5.0-upstream-e2e-mdr-daily-aws)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-rhwa-system-tests-main-5.0-upstream-e2e-mdr-daily-aws) |
| NHC — Node Health Check | [![e2e-nhc-daily-aws](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-rhwa-system-tests-main-5.0-upstream-e2e-nhc-daily-aws)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-rhwa-system-tests-main-5.0-upstream-e2e-nhc-daily-aws) |
| NMO — Node Maintenance Operator | [![e2e-nmo-daily-aws](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-rhwa-system-tests-main-5.0-upstream-e2e-nmo-daily-aws)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-rhwa-system-tests-main-5.0-upstream-e2e-nmo-daily-aws) |
| SNR — Self Node Remediation | [![e2e-snr-daily-aws](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-rhwa-system-tests-main-5.0-upstream-e2e-snr-daily-aws)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-rhwa-system-tests-main-5.0-upstream-e2e-snr-daily-aws) |
| SBR — Storage Based Remediation + ODF | [![e2e-sbr-daily-aws-odf](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-rhwa-system-tests-main-5.0-upstream-e2e-sbr-daily-aws-odf)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-rhwa-system-tests-main-5.0-upstream-e2e-sbr-daily-aws-odf) |


## OCP 5.0 — branch medik8s-5.8

Daily e2e jobs. Each run uses the operator from its `medik8s-5.8` branch. Schedule: 04:00 UTC.

| Operator | Test Status |
| --- | --- |
| FAR — Fence Agents Remediation | [![e2e-far-daily-aws](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-medik8s-fence-agents-remediation-medik8s-5.8-5.0-e2e-system-tests-far-daily-aws)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-medik8s-fence-agents-remediation-medik8s-5.8-5.0-e2e-system-tests-far-daily-aws) |
| MDR — Machine Deletion Remediation | [![e2e-mdr-daily-aws](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-medik8s-machine-deletion-remediation-medik8s-5.8-5.0-e2e-system-tests-mdr-daily-aws)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-medik8s-machine-deletion-remediation-medik8s-5.8-5.0-e2e-system-tests-mdr-daily-aws) |
| NHC — Node Health Check | [![e2e-nhc-daily-aws](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-medik8s-node-healthcheck-operator-medik8s-5.8-5.0-e2e-system-tests-nhc-daily-aws)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-medik8s-node-healthcheck-operator-medik8s-5.8-5.0-e2e-system-tests-nhc-daily-aws) |
| NMO — Node Maintenance Operator | [![e2e-nmo-daily-aws](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-medik8s-node-maintenance-operator-medik8s-5.8-5.0-e2e-system-tests-nmo-daily-aws)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-medik8s-node-maintenance-operator-medik8s-5.8-5.0-e2e-system-tests-nmo-daily-aws) |
| SNR — Self Node Remediation | [![e2e-snr-daily-aws](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-medik8s-self-node-remediation-medik8s-5.8-5.0-e2e-system-tests-snr-daily-aws)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-medik8s-self-node-remediation-medik8s-5.8-5.0-e2e-system-tests-snr-daily-aws) |
| SBR — Storage Based Remediation + ODF | [![e2e-sbr-daily-aws-odf](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-medik8s-storage-based-remediation-medik8s-5.8-5.0-e2e-system-tests-sbr-daily-aws-odf)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-medik8s-storage-based-remediation-medik8s-5.8-5.0-e2e-system-tests-sbr-daily-aws-odf) |

## OCP 5.0 — medik8s-5.8 (Konflux)

Daily e2e jobs. Each run installs operators from Konflux artifacts for the medik8s-5.8 line. Schedule: 01:00 UTC.

| Operator | Test Status |
| --- | --- |
| FAR — Fence Agents Remediation | [![e2e-far-daily-aws](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-rhwa-system-tests-main-5.0-konflux-e2e-far-daily-aws)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-rhwa-system-tests-main-5.0-konflux-e2e-far-daily-aws) |
| MDR — Machine Deletion Remediation | [![e2e-mdr-daily-aws](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-rhwa-system-tests-main-5.0-konflux-e2e-mdr-daily-aws)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-rhwa-system-tests-main-5.0-konflux-e2e-mdr-daily-aws) |
| NHC — Node Health Check | [![e2e-nhc-daily-aws](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-rhwa-system-tests-main-5.0-konflux-e2e-nhc-daily-aws)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-rhwa-system-tests-main-5.0-konflux-e2e-nhc-daily-aws) |
| NMO — Node Maintenance Operator | [![e2e-nmo-daily-aws](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-rhwa-system-tests-main-5.0-konflux-e2e-nmo-daily-aws)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-rhwa-system-tests-main-5.0-konflux-e2e-nmo-daily-aws) |
| SNR — Self Node Remediation | [![e2e-snr-daily-aws](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-rhwa-system-tests-main-5.0-konflux-e2e-snr-daily-aws)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-rhwa-system-tests-main-5.0-konflux-e2e-snr-daily-aws) |
| SBR — Storage Based Remediation + ODF | [![e2e-sbr-daily-aws-odf](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-rhwa-system-tests-main-5.0-konflux-e2e-sbr-daily-aws-odf)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-rhwa-system-tests-main-5.0-konflux-e2e-sbr-daily-aws-odf) |

## OCP 5.0 upgrade tests

The scheduled jobs are pending [openshift/release#87804](https://github.com/openshift/release/pull/87804).
Badges will populate after that PR merges and the scheduled jobs run.

Each job runs once a day on a fresh cluster and upgrades from a GA operator release.
Source jobs build the operator's `main` branch into an FBC. Downstream FBC jobs
select the latest complete public Konflux catalog build. Both run the
`tier:upgrade-operator` tests from `openshift/rhwa-system-tests` main.

All times below are UTC. Click a badge for run history, logs, and reports.

| Operator | Source upgrade | Downstream FBC upgrade |
| --- | --- | --- |
| NHC - Node Health Check | 06:00 [![NHC source upgrade](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-medik8s-node-healthcheck-operator-main-5.0-e2e-system-tests-nhc-upstream-pr-upgrade)](https://prow.ci.openshift.org/job-history/gs/test-platform-results-public/logs/periodic-ci-medik8s-node-healthcheck-operator-main-5.0-e2e-system-tests-nhc-upstream-pr-upgrade) | 06:30 [![NHC FBC upgrade](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-medik8s-node-healthcheck-operator-main-5.0-e2e-system-tests-nhc-fbc-upgrade)](https://prow.ci.openshift.org/job-history/gs/test-platform-results-public/logs/periodic-ci-medik8s-node-healthcheck-operator-main-5.0-e2e-system-tests-nhc-fbc-upgrade) |
| SBR - Storage Based Remediation | 07:00 [![SBR source upgrade](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-medik8s-storage-based-remediation-main-5.0-e2e-system-tests-sbr-upstream-pr-upgrade)](https://prow.ci.openshift.org/job-history/gs/test-platform-results-public/logs/periodic-ci-medik8s-storage-based-remediation-main-5.0-e2e-system-tests-sbr-upstream-pr-upgrade) | 07:30 [![SBR FBC upgrade](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-medik8s-storage-based-remediation-main-5.0-e2e-system-tests-sbr-fbc-upgrade)](https://prow.ci.openshift.org/job-history/gs/test-platform-results-public/logs/periodic-ci-medik8s-storage-based-remediation-main-5.0-e2e-system-tests-sbr-fbc-upgrade) |
| SNR - Self Node Remediation | 08:00 [![SNR source upgrade](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-medik8s-self-node-remediation-main-5.0-e2e-system-tests-snr-upstream-pr-upgrade)](https://prow.ci.openshift.org/job-history/gs/test-platform-results-public/logs/periodic-ci-medik8s-self-node-remediation-main-5.0-e2e-system-tests-snr-upstream-pr-upgrade) | 08:30 [![SNR FBC upgrade](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-medik8s-self-node-remediation-main-5.0-e2e-system-tests-snr-fbc-upgrade)](https://prow.ci.openshift.org/job-history/gs/test-platform-results-public/logs/periodic-ci-medik8s-self-node-remediation-main-5.0-e2e-system-tests-snr-fbc-upgrade) |
| FAR - Fence Agents Remediation | 09:00 [![FAR source upgrade](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-medik8s-fence-agents-remediation-main-5.0-e2e-system-tests-far-upstream-pr-upgrade)](https://prow.ci.openshift.org/job-history/gs/test-platform-results-public/logs/periodic-ci-medik8s-fence-agents-remediation-main-5.0-e2e-system-tests-far-upstream-pr-upgrade) | 09:30 [![FAR FBC upgrade](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-medik8s-fence-agents-remediation-main-5.0-e2e-system-tests-far-fbc-upgrade)](https://prow.ci.openshift.org/job-history/gs/test-platform-results-public/logs/periodic-ci-medik8s-fence-agents-remediation-main-5.0-e2e-system-tests-far-fbc-upgrade) |
| MDR - Machine Deletion Remediation | 10:00 [![MDR source upgrade](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-medik8s-machine-deletion-remediation-main-5.0-e2e-system-tests-mdr-upstream-pr-upgrade)](https://prow.ci.openshift.org/job-history/gs/test-platform-results-public/logs/periodic-ci-medik8s-machine-deletion-remediation-main-5.0-e2e-system-tests-mdr-upstream-pr-upgrade) | 10:30 [![MDR FBC upgrade](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-medik8s-machine-deletion-remediation-main-5.0-e2e-system-tests-mdr-fbc-upgrade)](https://prow.ci.openshift.org/job-history/gs/test-platform-results-public/logs/periodic-ci-medik8s-machine-deletion-remediation-main-5.0-e2e-system-tests-mdr-fbc-upgrade) |
| NMO - Node Maintenance Operator | 11:00 [![NMO source upgrade](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-medik8s-node-maintenance-operator-main-5.0-e2e-system-tests-nmo-upstream-pr-upgrade)](https://prow.ci.openshift.org/job-history/gs/test-platform-results-public/logs/periodic-ci-medik8s-node-maintenance-operator-main-5.0-e2e-system-tests-nmo-upstream-pr-upgrade) | 11:30 [![NMO FBC upgrade](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-medik8s-node-maintenance-operator-main-5.0-e2e-system-tests-nmo-fbc-upgrade)](https://prow.ci.openshift.org/job-history/gs/test-platform-results-public/logs/periodic-ci-medik8s-node-maintenance-operator-main-5.0-e2e-system-tests-nmo-fbc-upgrade) |

Badges report Prow's status once the scheduled jobs have run. Check the latest
run's date in the job history when assessing whether a result is current.

- [Job configuration](https://github.com/openshift/release/tree/main/ci-operator/config/medik8s)
- [Upgrade test coverage](https://github.com/openshift/rhwa-system-tests/blob/main/docs/fbc-upgrades.md)
